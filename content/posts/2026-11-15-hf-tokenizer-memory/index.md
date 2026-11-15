+++
title = "从源码看 HF token 计数的内存差异"
summary = ""
description = ""
categories = ["source-code-reading"]
tags = ["Python", "Rust", "tokenizers", "transformers", "memory"]
date = 2026-11-15T09:10:33+09:00
draft = false

+++



本文基于

- [huggingface/transformers](https://github.com/huggingface/transformers) v5.19.0
- [huggingface/tokenizers](https://github.com/huggingface/tokenizers) v0.23.2，commit [`88a4498`](https://github.com/huggingface/tokenizers/tree/88a4498ad4ea1a9487b0a9b0ff881383fd5a06a3)
- [PyO3/pyo3](https://github.com/PyO3/pyo3) v0.29.0，tokenizers 的 Python binding 依赖 PyO3 0.29，只在分析 UTF-8 转换时引用



我们来看一下获取 token 数量的两种方法



方法1:

```python
output = tokenizer.apply_chat_template(
    messages,
    tokenize=True,
    add_generation_prompt=True,
    tokenizer_kwargs={
        "return_attention_mask": False,
        "return_token_type_ids": False,
    },
)
count = len(output["input_ids"])
```

方法2:

```python
prompt = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True,
)
encoding = tokenizer.backend_tokenizer.encode_batch_fast(
    [prompt],
    add_special_tokens=False,
)[0]
count = len(encoding)
```



第一种方法是 `apply_chat_template(tokenize=True)` 拿到 `BatchEncoding`，再 `len(output["input_ids"])`。`tokenizer_kwargs` 关掉了 `attention_mask` 和 `token_type_ids`，只留 `input_ids`，让两种方法的差异只在编码这一步。不关的话，默认的 `model_input_names` 会让它多返回一个 `attention_mask`。第二种方法是改成 `apply_chat_template(tokenize=False)` 拿到 prompt 字符串，再用底层 tokenizer 的 `encode_batch_fast` 编码，直接 `len(encoding)` 取长度。第二种可以降低内存占用，本文从源码追踪一下这两条路径的差异



`attention_mask` 和 `token_type_ids` 是 tokenizer 在 `input_ids` 之外附带返回的两个字段，给模型的 forward 用，计算 token 数量时候用不到

1. `attention_mask`: 标记每个位置是不是真实 token，1 是真实 token，0 是 padding。同一个 batch 里句子长度不同，短的要补齐，模型靠它跳过补出来的位置。没有 padding 时全是 1
2. `token_type_ids`: 标记每个 token 属于输入的第几段，主要给 BERT 这类 encoder 模型的句子对输入用，第一段全是 0，第二段全是 1。单段输入全是 0

```python
# 举个栗子
from transformers import PreTrainedTokenizerFast

tokenizer = PreTrainedTokenizerFast(
    tokenizer_file="data/tokenizer.json", pad_token="<pad>"
)

tokenizer(["good morning", "hello"], padding=True)["attention_mask"]
# [[1, 1, 0], [1, 1, 1]]，第一条只有 2 个 token，补了 1 个 <pad>

tokenizer("good morning", "hello world", return_token_type_ids=True)["token_type_ids"]
# [0, 0, 1, 1, 1, 1]，前 2 个 token 属于第一段，后 4 个属于第二段
```



是否返回这两个字段由 `return_attention_mask` 和 `return_token_type_ids` 决定，不显式指定则看 `model_input_names` 里有没有它们。基类的默认值是 `["input_ids", "attention_mask"]`，GPT-2、Llama 沿用了这个默认值，BERT 的是 `["input_ids", "token_type_ids", "attention_mask"]`

两条路径的前半段是一样的，`apply_chat_template` 先用 Jinja 模板把 messages 渲染成一个 prompt 字符串。差异从编码开始，下面分别进行分析



## 方法一



`apply_chat_template(tokenize=True)` 内部调用 `self(...)`，即 `PreTrainedTokenizerBase.__call__`，经过参数处理后进入 `TokenizersBackend._encode_plus`（`PreTrainedTokenizerFast` 是它的别名），在这里调到底层 tokenizer 的 `encode_batch`

```python
# https://github.com/huggingface/transformers/blob/v5.19.0/src/transformers/tokenization_utils_tokenizers.py?plain=1#L1063

encodings = self._tokenizer.encode_batch(
    batch_text_or_text_pairs,
    add_special_tokens=add_special_tokens,
    is_pretokenized=is_split_into_words,
)
```



这里的 `self._tokenizer` 是 tokenizers 包提供的原生 `Tokenizer` 对象（也就是 `backend_tokenizer`）。后面的调用链是 Python binding -> Rust core，我们从 binding 开始看



Python binding 里 `encode_batch` 实际调用的是 `encode_batch_char_offsets`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/bindings/python/src/tokenizer.rs?plain=1#L1312

fn encode_batch(
    &self,
    py: Python<'_>,
    input: Vec<Bound<'_, PyAny>>,
    is_pretokenized: bool,
    add_special_tokens: bool,
) -> PyResult<Vec<PyEncoding>> {
    // ...
    py.detach(|| {
        ToPyResult(
            self.tokenizer
                .read()
                .unwrap()
                .encode_batch_char_offsets(items, add_special_tokens)  // 注意这里
                .map(|encodings| encodings.into_iter().map(|e| e.into()).collect()),
        )
        .into()
    })
}
```



Rust 的 `encode_batch_char_offsets` 并行对每个输入调用 `encode_char_offsets`：

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/mod.rs?plain=1#L1360

pub fn encode_batch_char_offsets<'s, E>(
    &self,
    inputs: Vec<E>,
    add_special_tokens: bool,
) -> Result<Vec<Encoding>> {
    let mut encodings = inputs
        .into_maybe_par_iter()
        .map(|input| self.encode_char_offsets(input, add_special_tokens))
        .collect::<Result<Vec<Encoding>>>()?;
    // ...
}
```



`encode_char_offsets` 给 `encode_single_sequence` 传入 `OffsetType::Char`：

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/mod.rs?plain=1#L914

pub fn encode_char_offsets<'s, E>(&self, input: E, add_special_tokens: bool) -> Result<Encoding>
{
    let (sequence, pair) = match input.into() {
        EncodeInput::Single(s1) => (s1, None),
        EncodeInput::Dual(s1, s2) => (s1, Some(s2)),
    };
    let encoding = self.encode_single_sequence(sequence, 0, OffsetType::Char)?;
    // ...
}
```



`encode_single_sequence` 执行 normalization、pre-tokenization、model tokenization，这些步骤两种方法完全一致。最后在 `do_tokenize` 里调到 `into_encoding`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/mod.rs?plain=1#L1197

self.model.tokenize_in_pretokenized(&mut pretokenized, truncation)?;
pretokenized.into_encoding(word_idx, type_id, offsets_type)
```



`into_encoding` 根据传入的 `OffsetType` 走不同分支 。`OffsetType::Char` 的分支会创建一个 `BytesToCharOffsetConverter`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/pre_tokenizer.rs?plain=1#L209

let offset_converter = match offset_type {
    OffsetType::Char => Some(BytesToCharOffsetConverter::new(&self.original)),
    // ...
};
```



这个转换器为输入文本的每个 UTF-8 字节建立到位置的映射，存进 `HashMap<usize, usize>`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/pre_tokenizer.rs?plain=1#L329

struct BytesToCharOffsetConverter {
    map: HashMap<usize, usize>,
}

impl BytesToCharOffsetConverter {
    pub fn new(sequence: &str) -> Self {
        Self {
            map: sequence
                .char_indices()
                .enumerate()
                .flat_map(|(i, (b, c))| {
                    let mut n = 0;
                    std::iter::repeat_with(move || {
                        let o = (b + n, i);
                        n += 1;
                        o
                    })
                    .take(c.len_utf8())
                })
                .collect(),
        }
    }
}
```



表里每个 UTF-8 字节对应一条映射，数量就是 prompt 的字节数，`collect()` 没有预先分配容量，是边插入边扩容。这张表是临时的，`into_encoding` 返回时释放，但存在期间会抬高进程内存峰值。这开销发生在 Rust 侧，不会被 `tracemalloc` 跟踪，但会体现在 RSS 中



之后在 `Char` 分支中，遍历所有 split 的 token，用这个 converter 把字节 offset 转成字符 offset，并保留 token 文本

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/pre_tokenizer.rs?plain=1#L227

Ok(self
    .splits
    .into_iter()
    .enumerate()
    .flat_map(|(idx, split)| {
        let normalized = split.normalized;
        let offsets = normalized.offsets_original();
        let offset_converter = &offset_converter;

        split.tokens.unwrap().into_iter().map(move |token| {
            let mut offsets = normalized
                .convert_offsets(Range::Normalized(token.offsets.0..token.offsets.1))
                .map_or(token.offsets, |range| {
                    (offsets.0 + range.start, offsets.0 + range.end)
                });

            if let Some(converter) = offset_converter {
                offsets = converter.convert(offsets).unwrap_or(offsets);  // 使用 HashMap 转换
            }

            (
                token.id,
                token.value,     // 保留 token 文本
                offsets,         // 转换后的字符 offset
                if word_idx.is_some() { word_idx } else { Some(idx as u32) },
                type_id,
            )
        })
    })
    .collect())
```



所有 tuple 通过 `FromIterator` 构造成最终的 `Encoding`，其中 `ids`、`tokens`（带文本）、`offsets`（真实字符位置）、`type_ids`、`words`、`special_tokens_mask`、`attention_mask` 各有一个 Vec。`attention_mask` 在这里对每个 token 都写 1，`type_ids` 写 `encode_single_sequence` 传进来的段编号，单句是 0，句子对的第二句是 1，padding 补出来的位置才由 `Encoding::pad` 写成 0



到这里 Rust 侧的编码就结束了。回到 Python，`_convert_encoding` 要从 `Encoding` 取出 token IDs

```python
# https://github.com/huggingface/transformers/blob/v5.19.0/src/transformers/tokenization_utils_tokenizers.py?plain=1#L804-L811

encoding_dict = defaultdict(list)
for e in encodings:
    encoding_dict["input_ids"].append(e.ids)  # 无论其他参数如何，这行始终执行

    if return_token_type_ids:
        encoding_dict["token_type_ids"].append(e.type_ids)
    if return_attention_mask:
        encoding_dict["attention_mask"].append(e.attention_mask)
```



后面两个字段由 `return_token_type_ids` 和 `return_attention_mask` 控制，上面的 `tokenizer_kwargs` 把它们都关了



`e.ids` 则是 Python property，对应的 getter 在 tokenizers 的 Python binding 里：

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/bindings/python/src/encoding.rs?plain=1#L133-L136

#[getter]
fn get_ids(&self) -> Vec<u32> {
    self.encoding.get_ids().to_vec()
}
```



`get_ids()` 返回 Rust 侧 `&[u32]` 的引用，`.to_vec()` 复制出一份新的 `Vec<u32>`，再由 PyO3 转成 Python `list[int]`。200k 个 token IDs 就这样经历了 Rust slice -> Rust Vec 复制 -> Python list + Python int 对象

拿到 `input_ids` list 后，Transformers 把它包进 `BatchEncoding` 返回。调用方执行 `len(output["input_ids"])`，读一下这个 Python list 的长度。`BatchEncoding` 还会把 Rust 的 `Encoding` 列表存进 `self._encodings`，所以 Rust 侧保留下来的 token 文本和 offsets，会一直活到调用方释放 `output`：



```python
# https://github.com/huggingface/transformers/blob/v5.19.0/src/transformers/tokenization_utils_base.py?plain=1#L236

self._encodings = encoding
```



## 方法二



方法二同样先通过 `apply_chat_template(tokenize=False)` 渲染出同一个 prompt 字符串，但是跳过 Transformers 的 `__call__` 和 `_encode_plus`，直接调用底层 tokenizer 的 `encode_batch_fast`



Python binding 的 `encode_batch_fast` 结构和方法一的 `encode_batch` 完全一样，区别只在调用的 Rust 方法不同：

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/bindings/python/src/tokenizer.rs?plain=1#L1433

fn encode_batch_fast(
    &self,
    py: Python<'_>,
    input: Vec<Bound<'_, PyAny>>,
    is_pretokenized: bool,
    add_special_tokens: bool,
) -> PyResult<Vec<PyEncoding>> {
    // ... input 解析同 encode_batch ...
    py.detach(|| {
        ToPyResult(
            self.tokenizer
                .read()
                .unwrap()
                .encode_batch_fast(items, add_special_tokens)  // 对比方法一的 encode_batch_char_offsets
                .map(|encodings| encodings.into_iter().map(|e| e.into()).collect()),
        )
        .into()
    })
}
```



Rust 的 `encode_batch_fast` 结构和方法一的 `encode_batch_char_offsets` 一样，并行 map 每个输入，但调的是 `encode_fast`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/mod.rs?plain=1#L1382

pub fn encode_batch_fast<'s, E>(
    &self,
    inputs: Vec<E>,
    add_special_tokens: bool,
) -> Result<Vec<Encoding>> {
    let mut encodings = inputs
        .into_maybe_par_iter()
        .map(|input| self.encode_fast(input, add_special_tokens))
        .collect::<Result<Vec<Encoding>>>()?;
    // ...
}
```



`encode_fast` 给 `encode_single_sequence` 传入 `OffsetType::None`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/mod.rs?plain=1#L829

pub fn encode_fast<'s, E>(&self, input: E, add_special_tokens: bool) -> Result<Encoding>
{
    let (sequence, pair) = match input.into() {
        EncodeInput::Single(s1) => (s1, None),
        EncodeInput::Dual(s1, s2) => (s1, Some(s2)),
    };
    let encoding = self.encode_single_sequence(sequence, 0, OffsetType::None)?;
    // ...
}
```



`encode_single_sequence` 的流程和方法一完全一致，区别在最后 `into_encoding` 遇到 `OffsetType::None` 时走了一个完全不同的分支

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/pre_tokenizer.rs?plain=1#L212

OffsetType::None => {
    let tokens = self
        .splits
        .into_iter()
        .flat_map(|split| {
            split.tokens.unwrap().into_iter().map(|token| {
                (token.id, String::with_capacity(0), (0, 0), None, 0)
            })
        })
        .collect();
    return Ok(tokens);
}
```



对比方法一的 `OffsetType::Char`，这里少做了三件事：

1. `BytesToCharOffsetConverter`: 那张按字节数增长的临时 HashMap 不再创建
2. 保留 token 文本: `String::with_capacity(0)` 不分配堆内存，方法一的 `token.value` 会存进 `Encoding`，这里的 `token` 在闭包结束时就丢掉了
3. offset 转换: offset 写 `(0, 0)`，word 写 `None`，直接提前返回



最终的 `Encoding` 仍然有 `ids`、`tokens`、`offsets` 等 Vec，只是部分字段的内容被省掉了



第二点省掉的是保留，不是创建。上面 `do_tokenize` 里的 `tokenize_in_pretokenized`，在 Python binding 的 `PyModel` 里只是一次性拿读锁，没有 truncation 时仍然走 `PreTokenizedString::tokenize`，给每个 split 调一遍 model 的 `tokenize`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/tokenizers/src/tokenizer/pre_tokenizer.rs?plain=1#L119

pub fn tokenize<F>(&mut self, tokenize: F) -> Result<()>
where
    F: Fn(&NormalizedString) -> Result<Vec<Token>>,
{
    for split in self.splits.iter_mut().filter(|s| s.tokens.is_none()) {
        split.tokens = Some(tokenize(&split.normalized)?);
    }

    Ok(())
}
```





`None` 分支只是边遍历边把这些字符串丢掉，不再存进 `Encoding`。回到 Python 后，方法二不读 `.ids`，而是直接 `len(encoding)`

```rust
// https://github.com/huggingface/tokenizers/blob/88a4498/bindings/python/src/encoding.rs?plain=1#L82

fn __len__(&self) -> PyResult<usize> {
    Ok(self.encoding.len())
}
```



`Encoding::len()` 只返回 `self.ids.len()`——读 Rust Vec 的长度字段，不复制数据，不创建 Python 对象。没有 Rust Vec 复制，没有 Python list，没有 `BatchEncoding`




## 差异总结

| 开销                                      | 方法一 | 方法二   | `tracemalloc` 可见 |
| ----------------------------------------- | ------ | -------- | ------------------ |
| 渲染后的 prompt 字符串                    | 有     | 有       | 是                 |
| Rust `ids: Vec<u32>`                      | 有     | 有       | 否                 |
| `BytesToCharOffsetConverter` 临时 HashMap | 有     | 没有     | 否                 |
| token 文本保留在 Encoding                 | 有     | 空字符串 | 否                 |
| `.ids` 复制成 Python list                 | 有     | 没有     | 是                 |
| `BatchEncoding` 包装                      | 有     | 没有     | 是                 |



RSS 高的大部分在于方法一的那个 HashMap，对象转换成 Python 相较于其只占一小部分。

