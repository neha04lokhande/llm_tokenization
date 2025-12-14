# 🚀  Tokenization in Large Language Models


---

## 📚 Table of Contents

1. [Introduction to Tokenization](#introduction)
2. [Why Tokenization Matters](#why-tokenization-matters)
3. [Tokenization Pipeline](#tokenization-pipeline)
4. [Types of Tokenization](#types-of-tokenization)
5. [Popular Algorithms](#popular-algorithms)
6. [Resources](#resources)

---

## 🎯 Introduction

**Tokenization** is the process of breaking down text into smaller units called **tokens**. These tokens are the fundamental building blocks that Large Language Models (LLMs) use to understand and generate text.

### What is a Token?

A token can be:
- A word: `"hello"`
- A subword: `"ing"` in "running"
- A character: `"a"`
- A byte: Used in some modern tokenizers

**Example:**
```
Text: "Tokenization is fascinating!"
Tokens: ["Token", "ization", " is", " fascinating", "!"]
```

---

## 💡 Why Tokenization Matters

### 1. **Vocabulary Size Management**
- Raw vocabulary: Millions of unique words
- Tokenized vocabulary: 32k-100k tokens
- Makes models computationally feasible

### 2. **Handling Unknown Words**
```python
# Word-level tokenization fails
"supercalifragilisticexpialidocious" → [UNK]

# Subword tokenization succeeds
"supercalifragilisticexpialidocious" → ["super", "cal", "ifrag", "ilistic", ...]
```

### 3. **Multilingual Support**
Subword tokenization naturally handles multiple languages and scripts.

### 4. **Cost & Speed**
- Fewer tokens = Lower API costs
- Faster inference and training

---

## 🔄 Tokenization Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                     TOKENIZATION PIPELINE                    │
└─────────────────────────────────────────────────────────────┘

1. RAW TEXT
   "Hello, World! 🌍"
        ↓
2. NORMALIZATION
   - Convert to lowercase (optional)
   - Unicode normalization (NFC, NFD, NFKC, NFKD)
   - Remove accents (optional)
   "hello, world! 🌍"
        ↓
3. PRE-TOKENIZATION
   - Split on whitespace
   - Split on punctuation
   ["hello", ",", "world", "!", "🌍"]
        ↓
4. TOKENIZATION ALGORITHM
   - BPE / WordPiece / Unigram / SentencePiece
   [15496, 11, 2159, 0, 12520]
        ↓
5. POST-PROCESSING
   - Add special tokens [CLS], [SEP], [PAD]
   - Create attention masks
   [101, 15496, 11, 2159, 0, 12520, 102]
        ↓
6. MODEL INPUT
   Ready for embedding layer!
```

---

## 🎨 Types of Tokenization

### 1. Character-Level Tokenization
**Pros:** Small vocabulary, no unknown tokens  
**Cons:** Long sequences, loses word meaning

```python
text = "Hello"
tokens = ['H', 'e', 'l', 'l', 'o']
```

### 2. Word-Level Tokenization
**Pros:** Preserves word meaning  
**Cons:** Huge vocabulary, many unknown tokens

```python
text = "Hello World"
tokens = ['Hello', 'World']
```

### 3. Subword Tokenization ⭐ (Most Popular)
**Pros:** Balance between vocabulary size and semantic meaning  
**Cons:** Slightly more complex

```python
text = "unhappiness"
tokens = ['un', 'happiness']
```

---

## 🧮 Popular Algorithms

### 1. Byte-Pair Encoding (BPE)
**Used by:** GPT-2, GPT-3, GPT-4, RoBERTa

**How it works:**
1. Start with character vocabulary
2. Find most frequent adjacent pair
3. Merge into single token
4. Repeat until desired vocabulary size

**Example:**
```
Iteration 0: ['l', 'o', 'w', 'e', 'r']
Most frequent pair: 'e' + 'r'
Iteration 1: ['l', 'o', 'w', 'er']
Most frequent pair: 'l' + 'o'
Iteration 2: ['lo', 'w', 'er']
...
```

### 2. WordPiece
**Used by:** BERT, DistilBERT

Similar to BPE but uses likelihood-based scoring:
```
Score = freq(pair) / (freq(first) × freq(second))
```

### 3. Unigram Language Model
**Used by:** AlBERT, T5

- Starts with large vocabulary
- Iteratively removes tokens with least impact

### 4. SentencePiece
**Used by:** LLaMA, T5, XLNet

- Treats text as raw byte stream
- Language-agnostic
- No pre-tokenization needed

---


### 2. **Tokenization Challenges**

#### Numbers
```python
# Poor tokenization
"3.14159" → ['3', '.', '14', '15', '9']

# Better approach: numeric encoding
"3.14159" → ['3.14159']
```

#### Code
```python
# Whitespace matters!
"def hello():" vs "def hello( ):"
```

#### Multilingual
- Different scripts (Latin, Cyrillic, Chinese)
- Right-to-left languages
- Emoji and special characters

### 3. **Tokenization Artifacts**

**SolidGoldMagikarp Problem:**
Some tokens were trained on corrupted data and cause bizarre model behavior.

**Example:** Certain Reddit usernames became tokens that models couldn't properly handle.

### 4. **Byte-Level BPE**
- Operates on UTF-8 bytes instead of characters
- Guarantees any input can be tokenized
- Used in GPT-2 and later models

---

## 📊 Tokenizer Comparison

| Tokenizer | Model | Vocab Size | Algorithm | Best For |
|-----------|-------|------------|-----------|----------|
| GPT-2 | GPT-2/3/4 | 50,257 | BPE | English text, code |
| BERT | BERT | 30,522 | WordPiece | Masked language modeling |
| SentencePiece | T5, LLaMA | 32,000 | Unigram/BPE | Multilingual |
| Tiktoken | GPT-3.5/4 | 100,000+ | BPE | General purpose |

---

