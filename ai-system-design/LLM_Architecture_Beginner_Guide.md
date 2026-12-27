# LLM Architecture and Inference: A Beginner's Guide

**Who this is for:** engineers who are completely new to LLMs. You need basic Python. You do not need machine learning experience.

**What you will be able to do at the end:** follow a request from the moment a user presses Enter to the last word of the answer, and explain what each optimization does, why it exists and what it costs.

**How each topic is laid out:**

1. The idea in plain words, usually with an analogy
2. The problem it solves
3. A diagram and the step-by-step flow
4. A worked example with real numbers
5. Trade-offs and common mistakes
6. A question to test yourself (answers are at the end)

Code examples use only Python and NumPy, so they run on any laptop.

---

## Contents

**Part A: How a model works**
1. [Tokenization](#1-tokenization)
2. [Embeddings](#2-embeddings)
3. [Attention mechanisms](#3-attention-mechanisms)
4. [Mixture of Experts (MoE)](#4-mixture-of-experts-moe)

**Part B: How text is generated**

5. [Prefill vs. decode (TTFT and TPOT)](#5-prefill-vs-decode-ttft-and-tpot)
6. [KV caching](#6-kv-caching)
7. [GQA and MLA](#7-gqa-and-mla)
8. [FlashAttention](#8-flashattention)

**Part C: Managing memory**

9. [GPU memory management](#9-gpu-memory-management)
10. [PagedAttention](#10-pagedattention)
11. [Prefix caching and cache offloading](#11-prefix-caching-and-cache-offloading)
12. [Quantization (weights and KV cache)](#12-quantization-weights-and-kv-cache)

**Part D: Serving many users quickly**

13. [Continuous batching](#13-continuous-batching)
14. [Chunked prefill](#14-chunked-prefill)
15. [Speculative decoding](#15-speculative-decoding)
16. [Tensor and pipeline parallelism](#16-tensor-and-pipeline-parallelism)
17. [Disaggregated prefill and decode](#17-disaggregated-prefill-and-decode)
18. [Inference optimization and goodput](#18-inference-optimization-and-goodput)

**Part E: The application around the model**

19. [Model routing](#19-model-routing)
20. [Semantic caching](#20-semantic-caching)
21. [Constrained decoding](#21-constrained-decoding)
22. [Hybrid search and reranking](#22-hybrid-search-and-reranking)

**Part F: Adapting models**

23. [LoRA, QLoRA and distillation](#23-lora-qlora-and-distillation)

**Wrap-up:** [Everything together](#everything-together) · [Which technique fixes which problem](#which-technique-fixes-which-problem) · [Study plan](#study-plan) · [Glossary](#glossary) · [Answers](#answers-to-the-self-tests)

---

## Before you start: five ideas

**1. An LLM predicts the next piece of text.** That is all it does. You give it text, it scores every possible next piece, one is chosen, that piece is added to the text, and the process repeats.

```
"The sky is"  ->  [ MODEL ]  ->  blue   81%
                                 clear   9%
                                 falling 2%
                                 ...
Pick "blue", then ask again with "The sky is blue"
```

**2. A model is a very large collection of numbers.** These numbers are called **parameters** or **weights**. "8B" means 8 billion of them. They were learned during training. Using the finished model is called **inference**, and most of this guide is about making inference fast and cheap.

**3. The main operation is matrix multiplication.** A vector is a list of numbers. A matrix is a table of numbers. Multiplying a vector by a matrix produces a new vector, and each output number is a weighted sum of the inputs. LLMs do this billions of times per word.

**4. A GPU has two different limits.** Think of a kitchen:

```
  STORAGE ROOM  ===== corridor =====>  CHEFS
  (GPU memory)      (memory bandwidth)     (compute)

  Capacity:  how much food the room holds     80 GB
  Bandwidth: how fast food gets to the chefs  3,350 GB/s
  Compute:   how fast the chefs can cook      ~989 trillion
                                              operations/s
  (Approximate figures for an NVIDIA H100)
```

If the chefs stand waiting for ingredients, the job is **memory-bound**. If ingredients pile up because the chefs are busy, it is **compute-bound**. Almost every technique here attacks one of these two situations, or the capacity of the storage room.

**5. Our running example.** Most calculations use **Llama-3-8B** on one H100:

| Property | Value |
|---|---|
| Parameters | about 8 billion |
| Layers | 32 |
| Vector size per token (hidden size) | 4,096 |
| Attention heads / KV heads | 32 / 8 |
| Size per head | 128 |
| Vocabulary | 128,256 tokens |
| Size in 16-bit format (2 bytes each) | about 16 GB |

---

# Part A: How a model works

Here is the whole model on one screen. Topics 1 to 4 explain the boxes.

```
"The cat sat"
      |
      v
+---------------+
|  TOKENIZER    |  text -> ID numbers          (topic 1)
+---------------+
      | [791, 8415, 7731]
      v
+---------------+
|  EMBEDDING    |  ID -> vector of 4,096 numbers (topic 2)
+---------------+
      |
      v
+----------------------------------+
|  TRANSFORMER LAYER   (x 32)      |
|                                  |
|   ATTENTION                      |
|   tokens look at each other      |  (topic 3)
|          |                       |
|          v                       |
|   FEED-FORWARD (or MoE)          |
|   each token is processed alone  |  (topic 4)
+----------------------------------+
      |
      v
+---------------+
|  OUTPUT HEAD  |  a score for each of 128,256 tokens
+---------------+
      |
      v
   choose one -> "on" -> append it and repeat
```

(The ID numbers are illustrative.)

---

## 1. Tokenization

### The idea

A model only understands numbers. **Tokenization** cuts text into small pieces called **tokens** and replaces each piece with an ID number from a fixed list, the **vocabulary**.

A token can be a word, part of a word, a space plus a word, or a punctuation mark.

### Why not use whole words or single letters?

| Choice | Problem |
|---|---|
| Whole words | Millions of words, plus names and typos. An unseen word cannot be represented |
| Single letters | Every sentence becomes very long, so everything is slow |
| **Sub-word pieces** | Common words stay whole and rare words split into parts. Any text can be represented |

```
"unbelievable tokenizers!"
        |
        v
[un] [believ] [able] [ token] [izers] [!]
  |      |       |       |        |     |
 359   32898    481    4037     12509   0     <- illustrative IDs
```

### How the vocabulary is built: Byte Pair Encoding (BPE)

BPE is like inventing shorthand. You notice which two symbols appear together most often, give the pair its own symbol, and repeat.

```
Training text: low low low lower lowest

Start:   l o w | l o w | l o w | l o w e r | l o w e s t
Merge 1: "l"+"o"   (5 times)  -> lo
Merge 2: "lo"+"w"  (5 times)  -> low
Merge 3: "low"+"e" (2 times)  -> lowe
...stop when the vocabulary is the size you want
```

Run it yourself:

```python
from collections import Counter

words = ["low", "low", "low", "lower", "lowest"]
corpus = [list(w) for w in words]          # start from single letters

for step in range(3):
    pairs = Counter()
    for w in corpus:
        pairs.update(zip(w, w[1:]))        # count neighbouring pairs
    (a, b), count = pairs.most_common(1)[0]
    print(f"merge {step + 1}: {a!r} + {b!r}  (seen {count} times)")
    merged = []
    for w in corpus:
        new, i = [], 0
        while i < len(w):
            if i + 1 < len(w) and (w[i], w[i + 1]) == (a, b):
                new.append(a + b)
                i += 2
            else:
                new.append(w[i])
                i += 1
        merged.append(new)
    corpus = merged

print(corpus[3], corpus[4])
```

### Flow at runtime

1. The chat is converted into one text string, with special markers showing who is speaking (the **chat template**).
2. The tokenizer applies its learned merges.
3. Each piece becomes an ID.
4. The model runs and produces a new ID.
5. The ID is converted back to text (**detokenization**) and sent to the user.

### What to remember

- **Cost, speed and context limits are measured in tokens, not words.** English is roughly 1.3 tokens per word. Code and many non-English languages need more.
- Models can be bad at counting the letters in a word because they see token IDs, not letters.
- Every model has its own tokenizer. Mixing them produces nonsense.
- A wrong chat template is a common reason a model seems "dumber" on your server than in a demo.

**Test yourself:** Why might the same sentence cost more to process in Hindi than in English?

---

## 2. Embeddings

### The idea

A token ID is only a label. ID 500 is not "bigger" than ID 499 in any useful sense. An **embedding** turns each ID into a list of numbers (a vector) that carries meaning. **Tokens used in similar ways get similar vectors.**

Think of a map. Paris and Lyon are close together, and Tokyo is far away. Embeddings place words on a map with thousands of dimensions instead of two.

```
        royal
          ^
   king * |
  queen * |
          |
----------+-----------------> person
          |
          |  * banana
          |    * mango
```

### How it works: a lookup table

The model stores one row per token in its vocabulary. Embedding a token means fetching its row.

```
            4,096 columns
          +-------------------------+
 row 0    | 0.01  -0.33  0.80 ...   |
 row 1    | 0.52   0.10 -0.07 ...   |
 ...      |                         |
 row 8415 | 0.91   0.12  0.44 ...   | <-- "cat"
 ...      |                         |
          +-------------------------+
  ID 8415 -> copy that row -> the vector for "cat"
```

**Size check:** 128,256 rows × 4,096 columns ≈ 525 million numbers. At 2 bytes each, the table alone takes about 1.05 GB.

### Measuring similarity

**Cosine similarity** compares the direction of two vectors: 1 means the same direction, 0 unrelated, −1 opposite.

```python
import numpy as np

def cosine(a, b):
    return float(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))

king   = np.array([0.9,  0.8])
queen  = np.array([0.9,  0.7])
banana = np.array([0.1, -0.6])

print("king vs queen :", round(cosine(king, queen), 3))    # 0.998
print("king vs banana:", round(cosine(king, banana), 3))   # -0.532
```

### Position matters too

"Dog bites man" and "man bites dog" contain the same tokens. The model also needs to know the **order**. Most modern models use **RoPE** (Rotary Position Embedding), which rotates each token's query and key vectors by an angle that depends on its position. The difference between two angles tells the model how far apart two tokens are.

```
position 0: ->     position 1: /     position 2: ^
            0°               θ                2θ
```

### Two meanings of the word "embedding"

| | Token embedding | Text embedding |
|---|---|---|
| Represents | One token | A whole sentence or document |
| Where | First step inside the LLM | Output of a separate embedding model |
| Used for | Feeding the transformer | Search, RAG, semantic caching (topics 20 and 22) |

**Common mistake:** comparing vectors from two different embedding models. Each model has its own private "map", so the distances mean nothing.

**Test yourself:** "Bank" can mean a riverbank or a money bank, but it has only one row in the table. Which part of the model works out the right meaning?

---

## 3. Attention mechanisms

### The idea

**Attention lets each token gather information from other tokens.** Read this sentence:

> The animal did not cross the street because **it** was tired.

You know "it" means the animal. Attention is how the model makes that connection: the token "it" looks back at the earlier tokens, decides which ones matter, and pulls in their information.

### Query, Key and Value

Think of a library:

| Name | Library version | In the model |
|---|---|---|
| **Query (Q)** | What you are looking for | "What information do I need?" |
| **Key (K)** | The label on a book's spine | "What do I contain?" |
| **Value (V)** | The text inside the book | "Here is my information" |

Each token's vector is multiplied by three learned matrices to produce its own Q, K and V.

### The flow

```
token vector x
    |
    +--> x * Wq = Q --+
    |                 +--> Q · K   (1) match scores
    +--> x * Wk = K --+      |
    |                        v
    |                 ÷ sqrt(size)  (2) keep numbers stable
    |                        |
    |                        v
    |                   causal mask  (3) hide future tokens
    |                        |
    |                        v
    |                     softmax    (4) turn into percentages
    |                        |
    +--> x * Wv = V ---------x       (5) weighted mix of values
                             |
                             v
                     new, richer vector
```

As a formula: `Attention(Q, K, V) = softmax(Q·Kᵀ / √d) · V`

**Softmax** turns any list of scores into positive numbers that add up to 1. Bigger scores get much bigger shares.

### Worked example: the token "sat" looks back

Using tiny 2-number vectors:

| Token | Key | Value | Q·K with Q = [1, 1] | ÷ √2 | After softmax |
|---|---|---|---|---|---|
| The | [0, 0.5] | [1, 0] | 0.5 | 0.35 | **12%** |
| cat | [2, 1] | [0, 1] | 3.0 | 2.12 | **71%** |
| sat | [1, 0] | [0.5, 0.5] | 1.0 | 0.71 | **17%** |

"sat" pays most attention to "cat", which makes sense: the cat is what sat.

Output = 0.12 × [1, 0] + 0.71 × [0, 1] + 0.17 × [0.5, 0.5] ≈ **[0.21, 0.79]**

```python
import numpy as np

q = np.array([1.0, 1.0])
K = np.array([[0, 0.5], [2, 1], [1, 0]], dtype=float)
V = np.array([[1, 0], [0, 1], [0.5, 0.5]], dtype=float)

scores = K @ q / np.sqrt(2)
weights = np.exp(scores) / np.exp(scores).sum()

print("weights:", weights.round(3))          # [0.121 0.707 0.172]
print("output :", (weights @ V).round(3))    # [0.207 0.793]
```

### The causal mask

When predicting the next word, the model must not see the future. So each token may look only at itself and earlier tokens:

```
              looks at:
            The  cat  sat  on
   The       ✓    .    .    .
   cat       ✓    ✓    .    .
   sat       ✓    ✓    ✓    .
   on        ✓    ✓    ✓    ✓
```

This has a very useful consequence: **adding a new token never changes the results for old tokens.** Topic 6 depends on this.

### Multi-head attention

One attention pass captures one kind of relationship. Models run many in parallel, called **heads**. One head might track grammar, another might link pronouns to nouns, another might match quotation marks. Llama-3-8B has 32 heads per layer, and their outputs are joined together.

### The cost

Every token compares itself with every earlier token, so the work grows with the **square** of the length. Double the text and you have about four times the attention comparisons.

### What happens after attention

Attention **moves information between tokens**. The feed-forward block that follows **processes each token on its own**, and it holds most of the model's parameters. A layer is attention plus feed-forward, and the layers are stacked. Each block's output is *added* to its input (a **residual connection**), so information is not lost on the way through 32 layers.

**Test yourself:** What would go wrong during training if you removed the causal mask?

---

## 4. Mixture of Experts (MoE)

### The idea

A hospital does not send each patient to every doctor. A receptionist sends each patient to the one or two specialists they need. The hospital employs many doctors, but each visit is quick.

MoE does this with the feed-forward block. Instead of one large block, a layer has many smaller ones called **experts**, and a **router** picks a few for each token.

### Diagram

```
DENSE MODEL                    MoE MODEL

  token                          token
    |                              |
    v                              v
+--------+                    +--------+
| one    |                    | ROUTER |  scores the experts
| large  |                    +--------+
| block  |                     |      |   picks the top 2
+--------+                     v      v
    |                 [E1] [E2] [E3] [E4] [E5] [E6]
    v                       ^^^^      ^^^^
  output                    70%       30%
                               \      /
All weights used               v    v
for every token             weighted sum -> output

                            Only 2 of 6 experts did any work
```

### The flow

1. The router gives every expert a score for this token.
2. The best *k* experts are chosen (for example 2 of 8, or 8 of 256).
3. Only those experts run.
4. Their outputs are added together, weighted by the router's scores.

Despite the name, experts are not neat subjects such as "history" or "maths". The specialization is learned and is often hard for people to interpret.

### Total vs. active parameters

| Model | Total parameters | Active per token |
|---|---|---|
| Mixtral 8x7B | about 47B | about 13B |
| DeepSeek-V3 | 671B | 37B |

> **Key rule:** memory depends on **total** parameters because every expert must be loaded and ready. Compute per token depends on **active** parameters.

DeepSeek-V3 has the knowledge capacity of a 671B model but does only about 5.5% of that work per token (37 ÷ 671).

### Trade-offs

| Advantage | Cost |
|---|---|
| Much more capacity for the same compute | Needs a lot of GPU memory, often many GPUs |
| Fast generation for its quality | Popular experts can be overloaded while others sit idle |
| Efficient with large batches | With few users, each expert gets too few tokens to be efficient |

**Test yourself:** You have one 80 GB GPU. Can you run DeepSeek-V3 on it because only 37B parameters are active?

---

# Part B: How text is generated

## 5. Prefill vs. decode (TTFT and TPOT)

### The idea

Answering a request happens in two very different phases:

- **Prefill** reads your whole prompt in one go.
- **Decode** writes the answer one token at a time.

Imagine an exam. First you read the question, taking in the whole page quickly. Then you write the answer, one word after another.

### Diagram

```
time -->

 request                first token
    |                       |
    v                       v
    [queue][=== PREFILL ===][D][D][D][D][D][D][D] done
            all prompt        one token per step
            tokens at once

    |<------- TTFT -------->|  |<->|
                               TPOT (one step)
```

### The two metrics

- **TTFT (Time To First Token):** how long the user stares at an empty screen. It includes waiting in the queue plus prefill.
- **TPOT (Time Per Output Token):** the gap between tokens, which is the speed of the "typing". Also called inter-token latency.

```
Total time = TTFT + TPOT × (output tokens − 1)

Example: TTFT 0.2 s, TPOT 0.02 s, 300 output tokens
0.2 + 0.02 × 299 = 6.18 seconds
```

### Why the phases behave so differently

| | Prefill | Decode |
|---|---|---|
| Tokens processed per step | Hundreds or thousands | 1 per user |
| Limited by | **Compute** (chefs are busy) | **Memory bandwidth** (chefs are waiting) |
| Metric it affects | TTFT | TPOT |
| Gets slower with | Longer prompts | Bigger models, longer conversations |

**The key insight about decode:** to produce *one* token, the GPU has to read the *entire* model from memory. For our 16 GB model:

```
16 GB ÷ 3,350 GB per second = 0.0048 s  ->  at most ~209 tokens/s
```

That is a ceiling for one user, however powerful the chips are. The compute units are nearly idle.

**Prefill for comparison:** a token needs about 2 operations per parameter. A 2,000-token prompt needs 2 × 8 billion × 2,000 = 32 trillion operations. At a realistic half of the H100's peak, that takes about 65 ms. It reads the model once and uses it for all 2,000 tokens.

### Why this matters

This split explains most of the rest of the guide:

- Decode wastes compute, so **batch many users together** (topic 13).
- Decode reads too many bytes, so **shrink the model** (topic 12).
- Decode has spare compute, so **guess several tokens and check them at once** (topic 15).
- The phases disturb each other, so **mix them carefully** (topic 14) or **separate them** (topic 17).

**Test yourself:** Users say "it takes ages to start, but then it types quickly." Which phase would you investigate?

---

## 6. KV caching

### The idea

When you write the tenth sentence of an essay, you do not re-read and re-analyze the first nine from scratch. You remember them. The **KV cache** is the model's memory of the tokens it has already processed.

### The problem

To generate each new token, attention needs the **Key** and **Value** of every earlier token. Without a cache, the model recalculates all of them at every step.

Because of the causal mask (topic 3), those old Keys and Values **never change**. So calculate them once and store them.

```
WITHOUT CACHE (recompute everything)
step 1: [The][cat][sat]              -> on
step 2: [The][cat][sat][on]          -> the
step 3: [The][cat][sat][on][the]     -> mat

WITH KV CACHE (compute only the new token)
prefill: [The][cat][sat]  -> save K,V  -> on
step 2:  (saved........)[on]           -> the
step 3:  (saved............)[the]      -> mat
```

**How much work is saved?** Take a 100-token prompt and 100 output tokens:

- Without a cache: 100 + 101 + ... + 199 = **14,950** token computations
- With a cache: 100 for the prompt + 99 for decode = **199**
- That is about **75 times less work**, and the gap grows with length.

### The flow for one decode step

1. Calculate Q, K and V for the one new token only.
2. Append its K and V to the cache.
3. Compare its Q with **all** the cached Keys.
4. Mix the cached Values to get the output.
5. Choose the next token and repeat.

Why is Q not cached? A token's query is used only once, at the moment that token looks back. Its K and V are used again by every later token.

### The price: memory

```
bytes per token = 2 × layers × KV heads × head size × bytes per number
                  ^ one K and one V

Llama-3-8B: 2 × 32 × 8 × 128 × 2 = 131,072 bytes = 128 KiB
```

| Conversation length | KV cache for one user |
|---|---|
| 1,000 tokens | 125 MiB |
| 8,192 tokens | 1 GiB |
| 131,072 tokens | 16 GiB (as big as the model itself) |

```python
def kv_bytes_per_token(layers, kv_heads, head_dim, bytes_per_number=2):
    return 2 * layers * kv_heads * head_dim * bytes_per_number

per_token = kv_bytes_per_token(32, 8, 128)
print(per_token / 1024, "KiB per token")            # 128.0
print(per_token * 8192 / 1024**3, "GiB for 8K")     # 1.0
```

> **The trade:** KV caching spends memory to save compute. As a result, memory becomes the main limit on how many users you can serve. Topics 7, 9, 10, 11 and 12 all deal with that consequence.

**Test yourself:** Why does the KV cache get bigger while an answer is being generated?

---

## 7. GQA and MLA

### The idea

The KV cache is large, so can we make each token's entry smaller? **GQA** and **MLA** are changes to the attention design that do this.

### From MHA to GQA

In the original design, **Multi-Head Attention (MHA)**, every query head has its own Key and Value head. All of those are stored.

Picture 32 researchers, each with a private copy of the same reference notes. They could instead share one set of notes among every four researchers and lose very little.

```
MHA: each query head has its own KV head
Q  Q  Q  Q  Q  Q  Q  Q
|  |  |  |  |  |  |  |
KV KV KV KV KV KV KV KV        8 stored

GQA: groups of query heads share a KV head
Q  Q  Q  Q  Q  Q  Q  Q
 \ |  | /    \ |  | /
    KV          KV              2 stored

MQA: all query heads share one KV head
Q  Q  Q  Q  Q  Q  Q  Q
 \  \  \  \ /  /  /  /
          KV                    1 stored
```

For a model shaped like Llama-3-8B (32 query heads):

| Design | KV heads | Cache per token | Quality |
|---|---|---|---|
| MHA | 32 | 512 KiB | Baseline |
| **GQA** (what it really uses) | 8 | **128 KiB** | Very close to baseline |
| MQA | 1 | 16 KiB | Can drop noticeably |

GQA is a widely used middle ground: four times less memory here for very little quality loss.

### MLA: store a compressed summary

**Multi-head Latent Attention (MLA)** comes from DeepSeek. Instead of sharing heads, it stores one small compressed vector (the **latent**) for each token and expands it into Keys and Values when needed. It is like keeping a ZIP file and unpacking it on use.

```
token vector
     |  compress
     v
 [ small latent ]  <--- only this is cached
     |  expand
     +-------> Keys for all heads
     +-------> Values for all heads
```

**DeepSeek-V3 numbers:** each layer caches a 512-number latent plus 64 numbers of position information, so 576 numbers per token.

- MLA: 576 × 61 layers × 2 bytes ≈ **69 KiB** per token
- MHA at the same shape (128 heads × 128 × 2 for K and V) ≈ **3,900 KiB** per token
- About **57 times smaller**

### Trade-offs

- GQA is simple and widely supported.
- MLA saves far more but is more complex, needs specialized GPU code and does some extra compute.
- Both are fixed when the model is trained. You cannot switch them on later with a server setting. You benefit by choosing a model that has them.

**Test yourself:** GQA reduces the number of KV heads. Why does it not reduce the number of query heads too?

---

## 8. FlashAttention

### The idea

FlashAttention calculates **exactly the same answer** as normal attention, but in an order that avoids moving huge amounts of data in and out of slow memory.

Imagine adding up a very long column of numbers. You could copy the whole column onto a giant whiteboard first and then add it up. Or you could read a few numbers at a time and keep a running total in your head. The answer is the same, and the second way needs no whiteboard.

### The problem

Normal attention builds a full table of scores with one entry for each pair of tokens.

```
32,768 tokens -> 32,768 × 32,768 = 1.07 billion scores
at 2 bytes each ≈ 2.1 GB, for ONE head in ONE layer
```

A GPU has a large slow memory and a tiny fast memory next to the compute units:

```
+-----------------------------+
| compute units               |
|   ^                         |
|   | extremely fast          |
|   v                         |
| on-chip memory (tiny)       |  FlashAttention works here
+-----------------------------+
        ^
        | much slower
        v
+-----------------------------+
| main GPU memory, HBM (80 GB)|  normal attention writes
+-----------------------------+  the giant table here
```

The arithmetic was never the slow part. **Moving the table was.**

### How it works

1. Split the Keys and Values into small blocks (**tiles**) that fit in the fast memory.
2. Score one block.
3. Update a **running result**.
4. Discard the block's scores and move on to the next.

```
Keys:  [ block 1 ][ block 2 ][ block 3 ][ block 4 ]
            |          |          |          |
            v          v          v          v
running:  max,sum -> max,sum -> max,sum -> final answer
          (never store the full table)
```

The difficulty is that softmax seems to need all scores at once, because it divides by their total. The solution is **online softmax**: keep the largest score so far and the sum so far, and rescale earlier results whenever a larger score appears.

```python
import numpy as np

def full_attention(q, K, V):
    s = K @ q / np.sqrt(len(q))
    w = np.exp(s - s.max())
    return (w / w.sum()) @ V

def tiled_attention(q, K, V, block=4):
    best, total, out = -np.inf, 0.0, np.zeros(V.shape[1])
    for i in range(0, len(K), block):
        s = K[i:i + block] @ q / np.sqrt(len(q))   # one small tile
        new_best = max(best, s.max())
        fix = np.exp(best - new_best)              # rescale old results
        w = np.exp(s - new_best)
        total = total * fix + w.sum()
        out = out * fix + w @ V[i:i + block]
        best = new_best
    return out / total

rng = np.random.default_rng(0)
q, K, V = rng.normal(size=8), rng.normal(size=(20, 8)), rng.normal(size=(20, 8))
print("same answer:", np.allclose(full_attention(q, K, V), tiled_attention(q, K, V)))
```

### What to remember

- It is **exact**, not an approximation, so quality is unchanged.
- Memory for the scores grows in line with length instead of with its square.
- The number of calculations **still** grows with the square of the length. FlashAttention removes the memory traffic, not the arithmetic.
- Modern frameworks and serving engines generally use it, or a close relative, for you.

**FlashAttention and PagedAttention sound alike but are different.** FlashAttention is about *how attention is calculated*. PagedAttention (topic 10) is about *where the KV cache is stored*.

**Test yourself:** A colleague says "FlashAttention makes attention linear instead of quadratic." What is right and what is wrong about that?

---

# Part C: Managing memory

## 9. GPU memory management

### The idea

GPU memory is like a suitcase with a strict size limit. Before serving a model you need to know what goes in and how much room is left. Too much and the server crashes with an **out of memory (OOM)** error.

### What fills the suitcase

```
80 GB GPU
+--------------------------------------+
| Safety margin                  8 GB  |
+--------------------------------------+
| Overhead and work space       ~4 GB  |
+--------------------------------------+
| Model weights                 16 GB  |  fixed
+--------------------------------------+
|                                      |
| KV cache                      52 GB  |  shared by all users,
|                                      |  grows and shrinks
+--------------------------------------+
```

| Part | How to estimate it |
|---|---|
| Weights | parameters × bytes per parameter |
| KV cache | KV bytes per token × all active tokens |
| Work space (activations) | Temporary results; a peak during long prefills |
| Overhead | GPU software, communication buffers; often 1 to 4 GB |

### Worked example: how many users fit?

Llama-3-8B, 16-bit, 80 GB GPU, each conversation 8,192 tokens:

1. Use 90% of the GPU: 72 GB
2. Subtract 16 GB of weights and 4 GB of overhead: **52 GB for KV**
3. One conversation: 1 GiB ≈ 1.07 GB
4. 52 ÷ 1.07 ≈ **48 conversations at once**

```python
def max_users(gpu_gb, weights_gb, kv_bytes_per_token, tokens_each,
              usable=0.90, overhead_gb=4):
    kv_room = (gpu_gb * usable - weights_gb - overhead_gb) * 1e9
    return int(kv_room // (kv_bytes_per_token * tokens_each))

print(max_users(80, 16, 131072, 8192))    # 48  (16-bit)
print(max_users(80, 8, 65536, 8192))      # 111 (8-bit weights and 8-bit KV)
```

The second line shows why topic 12 matters: more than twice the users on the same GPU.

### What happens when the KV cache fills up

```
KV cache full
     |
     +--> new requests wait in the queue     (TTFT rises)
     |
     +--> a running request is PREEMPTED (paused)
             |
             +--> recompute: delete its cache, redo it later
             +--> swap: copy its cache to CPU memory, bring it back
```

Occasional preemption is fine. Frequent preemption means you have accepted too many requests.

### Checklist when you run out of memory

1. Lower the maximum context length if users do not need all of it.
2. Lower the number of simultaneous requests.
3. Quantize the weights and KV cache (topic 12).
4. Use chunked prefill to reduce work-space peaks (topic 14).
5. Use a bigger GPU, or split the model over several (topic 16).

**Test yourself:** A 70B model in 16-bit format needs about 140 GB for weights. How many 80 GB GPUs do you need at minimum, and why would you probably want more?

---

## 10. PagedAttention

### The idea

PagedAttention stores the KV cache in many **small fixed-size blocks** instead of one long continuous strip per user. It borrows the trick your operating system uses for ordinary memory.

Think of a restaurant that must reserve one long table for 20 people for every booking, because it does not know how many will come. Most seats stay empty. Now imagine small tables, given out as guests arrive. The same room serves many more people.

### The problem

Nobody knows how long an answer will be, so older systems reserved space for the maximum length.

```
BEFORE: reserve the maximum for everyone
User A [####............................]  300 used of 4,096
User B [########........................]
User C  no room! (although most space is empty)

AFTER: hand out small blocks as needed
memory: [A1][B1][A2][C1][B2][A3][C2][B3][  ][  ]
         blocks may sit anywhere, in any order
```

**The waste in numbers** for User A, with 16-token blocks:

- Reserved strip: 300 of 4,096 used, so **93% is wasted**
- Blocks: 300 ÷ 16 → 19 blocks = 304 slots, so **4 slots are wasted (1.3%)**

### How it works: the block table

Each request has a small table that says where its pieces are.

```
User A's text:  [tokens 0-15][16-31][32-47]
                     |          |      |
Block table:         7          2      9
                     |          |      |
GPU memory:  ...[2]......[7]......[9]...
```

### The flow

1. At startup, the server divides all KV memory into equal blocks.
2. A new request receives just enough blocks for its prompt.
3. During decode, when the last block fills up, the request receives one more.
4. The attention code follows the block table to find each piece.
5. When the request finishes, its blocks return to the free pool.

### Bonus: sharing

If two users have the same system prompt, both tables can point to the **same** blocks. A counter records how many are using each block, so it is freed only when nobody needs it. If one user must change a shared block, it gets its own copy first (**copy-on-write**).

```
User A table: [7, 2, 9]
User B table: [7, 4]
               ^
               both point to block 7 (shared system prompt)
```

This sharing is what makes prefix caching possible.

**What to remember:** PagedAttention does not make one request faster. It wastes much less memory, so more requests fit, and that raises the total throughput. It was introduced with the vLLM serving engine.

**Test yourself:** Why not use blocks of a single token, so that nothing is ever wasted?

---

## 11. Prefix caching and cache offloading

### Prefix caching: the idea

Many requests begin with exactly the same text: a system prompt, tool instructions, a long document or earlier chat messages. **Prefix caching** keeps the KV cache for that beginning and reuses it, so the model reads it only once.

It is like a teacher who explains the rules of a game once to the whole class instead of repeating them for every pupil.

```
Request 1: [ system prompt: 3,000 tokens ][ question A: 200 ]
            compute and SAVE               compute

Request 2: [ system prompt: 3,000 tokens ][ question B: 200 ]
            REUSE, skip                    compute

Prefill work for request 2: 200 tokens instead of 3,200 (16× less)
```

### How a match is found

Text is divided into blocks. Each block's fingerprint (**hash**) includes the fingerprint of everything before it, so a match means the *whole beginning* is identical.

```
[block 1] -> hash1
[block 2] -> hash2 = f(hash1, block 2)
[block 3] -> hash3 = f(hash2, block 3)

New request: compare hash1 ✓, hash2 ✓, hash3 ✗
             reuse blocks 1 and 2, compute from block 3 onward
```

vLLM uses this hash approach. SGLang uses a tree of prefixes (**RadixAttention**), which has the same purpose.

### The rule that makes or breaks it

**Matching stops at the first difference.** Put stable content first and changing content last.

```
BAD:  [Time: 10:42:07][system prompt][documents][question]
       ^ changes every time, so nothing after it is reused

GOOD: [system prompt][documents][Time: 10:42:07][question]
       ^ reused every time
```

Moving one timestamp can be the best optimization you make all week.

### Cache offloading: the idea

GPU memory is small. When a cached prefix is not needed right now, do not delete it. Move it to a bigger, slower place and bring it back later, as you would move winter clothes to the attic.

```
          speed        size
GPU memory  fastest     tens of GB     active requests
   |  ^
   v  |
CPU memory  fast        hundreds of GB  recent conversations
   |  ^
   v  |
SSD         slower      terabytes       older conversations
   |  ^
   v  |
Remote      slowest     very large      shared by many servers
```

### Is moving it back worth it?

For an 8,192-token conversation (1 GiB of KV) on our example setup:

- Recompute: 2 × 8 billion × 8,192 ≈ 131 trillion operations ≈ **260 ms**
- Copy back from CPU memory at about 50 GB/s ≈ **21 ms**

Copying is about 12 times faster. For a very short prompt or a slow disk, recomputing can win.

### Trade-offs

- Great for chat, agents, document Q&A and shared system prompts. Little use when every prompt is unique.
- It speeds up **prefill** (TTFT). It does not directly speed up decode.
- With several servers, send a user back to the server that holds their cache (see topic 19).
- Take care when sharing caches between different customers. Faster responses can reveal that someone else recently used the same text.

**Test yourself:** A chat app puts the user's name on the first line, before a 5,000-token system prompt. What is the problem and how do you fix it?

---

## 12. Quantization (weights and KV cache)

### The idea

Quantization stores numbers with **fewer bits**. A price of $19.8734 can be stored as "$20". You lose a little precision and save a lot of space. JPEG does something similar for photos.

### Why it helps twice

1. **Less memory:** bigger models and more users fit.
2. **Less data to move:** decode is limited by memory bandwidth (topic 5), so a model half the size can decode up to about twice as fast.

| Format | Bytes per number | 8B model | 70B model |
|---|---|---|---|
| FP32 | 4 | 32 GB | 280 GB |
| **BF16 / FP16** (usual starting point) | 2 | 16 GB | 140 GB |
| **FP8 / INT8** | 1 | 8 GB | 70 GB |
| **INT4 / FP4** | 0.5 | 4 GB + small extra | 35 GB + small extra |

### How it works

Choose a **scale**, divide by it, round to a whole number and store that.

```
store:    q = round(weight ÷ scale)
restore:  weight ≈ q × scale
```

**Worked example, 4-bit, whole numbers from −7 to 7:**

Largest absolute value is 1.10, so scale = 1.10 ÷ 7 = 0.157

| Original | ÷ scale | Stored | Restored | Error |
|---|---|---|---|---|
| 0.42 | 2.67 | 3 | 0.471 | 0.051 |
| −1.10 | −7.00 | −7 | −1.100 | 0.000 |
| 0.07 | 0.45 | 0 | 0.000 | 0.070 |
| 0.95 | 6.05 | 6 | 0.943 | 0.007 |

```python
import numpy as np

def quantize(w, levels=7):
    scale = np.abs(w).max() / levels
    return np.round(w / scale).astype(int), scale

w = np.array([0.42, -1.10, 0.07, 0.95])
q, scale = quantize(w)
print(q, (q * scale).round(3))         # [ 3 -7  0  6] [ 0.471 -1.1  0.  0.943]

# One huge outlier ruins the others
q, scale = quantize(np.append(w, 50.0))
print(q)                               # [0 0 0 0 7]
```

### The outlier problem

The last line of the code shows the central difficulty. One huge value forces a huge scale, and every normal value rounds to zero. Good methods work around this:

- Use a separate scale for each small group of numbers.
- **GPTQ** adjusts the remaining weights to make up for rounding errors.
- **AWQ** protects the few weights that matter most.
- **SmoothQuant** moves the difficulty from activations into weights.
- **FP8** is a floating-point format, so it handles a wide range of sizes more gracefully.

### Weights vs. KV cache

| | Weight quantization | KV cache quantization |
|---|---|---|
| What shrinks | The model, a fixed size | Each user's memory |
| When it happens | Once, before serving | Continuously, during serving |
| Main benefit | Fits on smaller GPUs, faster decode | More users, longer conversations |
| Main risk | Weaker maths, code or reasoning | Weaker recall in very long contexts |

For Llama-3-8B, an 8-bit KV cache takes 64 KiB per token instead of 128 KiB, so twice as many conversations fit in the same KV space.

### Choosing

- Good general starting point on recent data-center GPUs: **FP8**, usually very close to the original quality.
- Limited memory or a laptop: **4-bit**.
- **Always test quality on your own task.** A model can seem fine in a quick chat and still be worse at maths or code.

**Test yourself:** Why does 4-bit weight quantization speed up decode more clearly than prefill?

---

# Part D: Serving many users quickly

## 13. Continuous batching

### The idea

A **batch** is a group of requests processed together. In decode, the GPU must read the whole model for each step. If 32 users share that step, one read produces 32 tokens instead of one. It is a bus instead of 32 taxis.

**Continuous batching** also lets passengers get on and off at every stop.

### The problem with static batching

Answers have different lengths. If the group must finish together, short requests wait for the longest, and new requests wait for everybody.

```
STATIC BATCHING            (■ working, . wasted)
slot 1  R1 ■■■■■■■■■■
slot 2  R2 ■■■.......
slot 3  R3 ■■■■■.....      R4 and R5 wait outside
        18 of 30 slots useful = 60%

CONTINUOUS BATCHING
slot 1  R1 ■■■■■■■■■■
slot 2  R2 ■■■ R4 ■■■■■■■
slot 3  R3 ■■■■■ R5 ■■■■■
        30 of 30 slots useful = 100%
```

### The flow: the scheduler loop

This loop runs many times per second and is the heart of an LLM server:

```
     +------------------------------------+
     |                                    |
     v                                    |
1. Remove finished requests,              |
   free their KV blocks                   |
     |                                    |
     v                                    |
2. Admit waiting requests                 |
   if there is memory and room            |
     |                                    |
     v                                    |
3. Run ONE step on the GPU                |
     |                                    |
     v                                    |
4. Send each user their new token --------+
```

Try a tiny simulation:

```python
import math

lengths = [10, 3, 5, 7, 5, 2, 8, 4]     # output tokens per request
slots = 3

# Static: each group takes as long as its longest member
static = sum(max(lengths[i:i + slots]) for i in range(0, len(lengths), slots))

# Continuous: refill a slot as soon as it becomes free
waiting, running, steps = lengths[:], [], 0
while waiting or running:
    while waiting and len(running) < slots:
        running.append(waiting.pop(0))
    running = [r - 1 for r in running if r - 1 > 0]
    steps += 1

print("static steps:", static, "| continuous steps:", steps,
      "| theoretical best:", math.ceil(sum(lengths) / slots))
```

### Trade-offs

- **Throughput** (total tokens per second for everyone) rises a lot.
- With a bigger batch, each step takes a little longer, so each user's typing speed (TPOT) drops slightly. Past a certain point it drops sharply.
- The batch size is limited by KV cache memory, which is why Part C came first.

**Test yourself:** Why does batching help decode so much more than prefill?

---

## 14. Chunked prefill

### The idea

At the supermarket, one person with three overflowing trolleys can block the checkout. **Chunked prefill** splits a long prompt into pieces, so that short jobs continue in between.

### The problem

Twenty users are happily watching their answers stream in. Someone pastes in a 16,000-token document. On our example setup, that prefill takes about half a second, and everyone else's text freezes.

```
WITHOUT CHUNKING
step:    [D][D][======= 16,000-token prefill =======][D][D]
others:   ok ok   FROZEN for about 0.5 seconds        ok ok

WITH CHUNKING (1,024 tokens per chunk)
step:    [D+c1][D+c2][D+c3][D+c4] ... [D+c16][D]
others:    ok    ok    ok    ok         ok    ok
          every step does one chunk AND one token for everyone
```

A 1,024-token chunk adds roughly 33 ms to a step, which users hardly notice.

### The flow

1. Each step has a **token budget**, for example 1,044 tokens.
2. Running decodes go first, one token each (20 users = 20 tokens).
3. The remaining budget (1,024) goes to a chunk of the waiting prompt.
4. Repeat until the prompt is finished. It then joins the decoders.

### Why it is efficient

Decode leaves compute idle, and prefill needs compute. Combining them in one step fills the gap. This is a good example of topic 5's insight in action.

### Choosing the chunk size

| Smaller chunks | Larger chunks |
|---|---|
| Smoother typing for others (better TPOT) | Long prompts finish sooner (better TTFT) |
| Slower start for the long prompt | More noticeable pauses for others |

In vLLM the setting that controls this budget is `max_num_batched_tokens`.

**Test yourself:** Your users complain that text sometimes "stutters" halfway through an answer. What might be happening, and what would you change?

---

## 15. Speculative decoding

### The idea

A junior writer drafts the next few words quickly. A senior editor reads them all at once, keeps the good ones and corrects the first mistake. The result is what the editor would have written, but faster.

- The junior is a small, fast **draft model**.
- The senior is your large **target model**.

### Why checking is cheaper than writing

Decode is slow because each token needs a full read of the model (topic 5). But one read can process several tokens almost as cheaply as one. **Checking five guesses costs about the same as writing one token.**

```
NORMAL: 4 slow steps for 4 tokens
[BIG]->the  [BIG]->cat  [BIG]->sat  [BIG]->on

SPECULATIVE:
1. draft guesses quickly:   the  cat  sat  in
2. BIG model checks all:     ✓    ✓    ✓   ✗ -> "on"
3. result: the cat sat on    (4 tokens from 1 slow step)
```

### The flow

1. The draft proposes *k* tokens, for example 4.
2. The target model processes them all in one pass.
3. Go left to right and accept while the target agrees. The real rule is based on probabilities.
4. At the first rejection, use the target's own token and discard the rest.
5. If all are accepted, the same pass gives one **bonus** token for free.

With the correct acceptance rule, the output follows **exactly the same probabilities** as the target model alone. A poor draft makes it slower, never worse.

### How much faster?

If each guess is accepted with probability α and you draft *k* tokens:

```
average tokens per big step = (1 − α^(k+1)) ÷ (1 − α)
```

```python
def tokens_per_step(alpha, k):
    return (1 - alpha ** (k + 1)) / (1 - alpha)

for alpha in (0.8, 0.5, 0.2):
    t = tokens_per_step(alpha, k=4)
    speedup = t / (1 + 4 * 0.05)        # each draft token costs 5% of a big step
    print(f"accept {alpha:.0%}: {t:.2f} tokens per step, about {speedup:.1f}x faster")
```

| Acceptance rate | Tokens per step | Speedup |
|---|---|---|
| 80% | 3.36 | 2.8× |
| 50% | 1.94 | 1.6× |
| 20% | 1.25 | 1.0× (no gain) |

These are ideal figures. Real systems gain less.

### Where the guesses come from

| Method | Source |
|---|---|
| Draft model | A small model that uses the same tokenizer |
| N-gram / prompt lookup | Copies phrases already in the prompt. Good for summaries and code edits |
| Medusa, EAGLE | Small extra parts attached to the big model |
| Multi-token prediction | Built in when the model is trained |

### When not to use it

It uses *spare* compute. With many simultaneous users the GPU has little to spare, and rejected guesses become pure waste. It works best with few users and predictable text such as code.

**Test yourself:** Would you expect a higher acceptance rate for JSON output or for poetry?

---

## 16. Tensor and pipeline parallelism

### The idea

A 70B model needs about 140 GB in 16-bit form. It does not fit on an 80 GB GPU, so you must split it. There are two main ways to cut it.

Picture a car factory:

- **Tensor parallelism:** four workers build each part *together*, each doing a quarter of it.
- **Pipeline parallelism:** an assembly line. Each worker does different stages and passes the car on.

```
TENSOR PARALLELISM (split every layer)

          GPU0    GPU1    GPU2    GPU3
Layer 1   [1/4]   [1/4]   [1/4]   [1/4]  --> combine
Layer 2   [1/4]   [1/4]   [1/4]   [1/4]  --> combine
  ...     GPUs talk after every block

PIPELINE PARALLELISM (split between layers)

GPU0: layers 1-20  -->  GPU1: layers 21-40
                            |
                            v
GPU3: layers 61-80 <--  GPU2: layers 41-60
          GPUs talk only at the hand-over
```

### How a split matrix still gives the right answer

Each GPU calculates part of the result, and adding the parts gives the full answer. That adding step is called **all-reduce**.

```python
import numpy as np

rng = np.random.default_rng(0)
x = rng.normal(size=8)
W1, W2 = rng.normal(size=(8, 16)), rng.normal(size=(16, 8))

one_gpu = np.maximum(x @ W1, 0) @ W2

# "GPU 0" owns the first half, "GPU 1" the second half
part0 = np.maximum(x @ W1[:, :8], 0) @ W2[:8, :]
part1 = np.maximum(x @ W1[:, 8:], 0) @ W2[8:, :]

print("same result:", np.allclose(one_gpu, part0 + part1))   # all-reduce = add
```

### Comparison

| | Tensor parallelism | Pipeline parallelism |
|---|---|---|
| Splits | Inside each layer | Between layers |
| Communication | Constant, about twice per layer | Small, only at hand-overs |
| Speeds up one request? | **Yes**, each GPU reads less | **No**, the token still visits every stage |
| Needs a very fast link (NVLink)? | Yes | Less important |
| Weak point | Communication delays | GPUs sit idle if there are too few requests |
| Typical use | Inside one machine | Between machines |

**Common combination:** tensor parallelism among the 8 GPUs inside a machine, and pipeline parallelism between machines.

### Two more kinds you will meet

- **Data parallelism (replicas):** run complete copies of the model and share the users between them. It is the simplest option. **Prefer it whenever the model fits on fewer GPUs.**
- **Expert parallelism:** for MoE models, put different experts on different GPUs.

**Test yourself:** Your 8B model fits easily on one GPU, and you have four GPUs and lots of users. Should you use tensor parallelism over 4 GPUs or 4 separate copies?

---

## 17. Disaggregated prefill and decode

### The idea

In a restaurant, the person preparing ingredients and the person plating dishes have different jobs and need different equipment. **Disaggregation** gives prefill and decode their own GPUs.

### Why separate them?

- Prefill needs **compute** and comes in bursts.
- Decode needs **memory bandwidth** and is steady.
- On the same GPU they get in each other's way, and no single configuration is ideal for both.

Chunked prefill (topic 14) *reduces* the interference. Disaggregation *removes* it.

```
              +----------+
 request ---> |  ROUTER  |
              +----------+
                   |
                   v
        +---------------------+
        |   PREFILL GPUs      |  read the prompt,
        |   (tuned for TTFT)  |  build the KV cache
        +---------------------+
                   |
                   |  send the KV cache over a fast network
                   v
        +---------------------+
        |   DECODE GPUs       |  write the answer
        |   (tuned for TPOT)  |  token by token
        +---------------------+
                   |
                   v
              user sees text
```

### The flow

1. The router sends the request to a prefill GPU.
2. That GPU reads the prompt and builds the KV cache.
3. The KV cache is copied to a decode GPU.
4. The decode GPU adds the request to its running batch and streams the answer.
5. Each pool grows or shrinks independently, depending on traffic.

### The cost: moving the cache

An 8,192-token prompt on Llama-3-8B has 1 GiB of KV. Over a 50 GB/s network link, that takes about **21 ms**. Systems often send it layer by layer while prefill is still running, which hides much of the delay.

### When it is worth it

| Good fit | Poor fit |
|---|---|
| Large deployments with steady traffic | A few GPUs |
| Long prompts and strict TPOT targets | Short prompts |
| A very fast network between GPUs | An ordinary network |

For most beginners and smaller teams, chunked prefill is the right answer. Disaggregation adds real operational complexity.

**Test yourself:** A summarization service has 20,000-token inputs and 100-token outputs. Which pool would need more GPUs?

---

## 18. Inference optimization and goodput

### The idea

A restaurant that serves 100 meals an hour, 40 of them cold, does not have a capacity of 100. It has a capacity of 60 good meals. **Goodput** counts only requests that meet your quality-of-service target.

### The vocabulary

| Term | Meaning |
|---|---|
| **Latency** | How long one user waits (TTFT, TPOT, total time) |
| **Throughput** | Total work per second over all users |
| **SLO** | Your promise, for example "TTFT under 1 s and TPOT under 50 ms" |
| **Goodput** | Requests per second that keep the promise |
| **p50 / p99** | Half of requests are faster than p50; 99% are faster than p99 |

Always look at **p99**, not only the average. An average of 0.5 s can hide 1 user in 100 waiting for 10 s.

### Why throughput alone misleads

| Setting | Throughput | Meet the SLO | Goodput |
|---|---|---|---|
| A: very large batches | 100 req/s | 60% | 60 req/s |
| B: moderate batches | 80 req/s | 98% | **78.4 req/s** |

A looks better on paper. B serves more happy users.

```
goodput
  ^
  |             ___ <- the best operating point
  |          __/   \
  |       __/       \
  |    __/           \___  users wait too long
  |  _/                  \____
  +-----------------------------> load
    GPU underused    GPU overloaded
```

### A method for optimizing

```
1. SET THE TARGET    TTFT? TPOT? cost?
        |
2. MEASURE           use realistic prompt and answer lengths
        |
3. FIND THE BOTTLENECK
        |
        +-- slow first token?  -> queue or prefill
        +-- slow typing?       -> decode
        +-- requests waiting?  -> KV memory
        |
4. CHANGE ONE THING
        |
5. MEASURE AGAIN     speed AND answer quality
        |
        +--> repeat
```

### Two formulas worth knowing

**Little's Law** tells you how many requests are in progress:

```
in progress = arrivals per second × seconds each one takes
20 per second × 6 seconds = 120 at the same time
```

With 8K tokens each on our example GPU (48 users maximum), you would need at least 3 GPUs.

**Cost per million tokens:**

```
GPU price per hour ÷ (tokens per second × 3,600) × 1,000,000

$2.50 per hour at 3,000 tokens/s = $0.23 per million tokens
```

(The price and speed are examples. Use your own measurements.)

### Order of things to try

Start with the cheap ones: shorter prompts, prefix caching, a smaller model that is good enough, FP8 quantization, then batch settings. After that, consider speculative decoding, more GPUs and disaggregation.

**Test yourself:** You doubled the batch size. Throughput rose 30%, but goodput fell. What happened?

---

# Part E: The application around the model

## 19. Model routing

### The idea

You would not ask a senior surgeon to put on a plaster. **Model routing** sends each request to the cheapest model that can handle it well.

```
                  +----------+
   request -----> |  ROUTER  |
                  +----------+
                  /    |     \
           easy  /     |      \  hard
                v      |       v
        +---------+    |   +-----------+
        | SMALL   |    |   | LARGE     |
        | fast,   |    |   | slower,   |
        | cheap   |    |   | expensive |
        +---------+    v   +-----------+
                 +------------+
                 | SPECIALIST |
                 | e.g. code  |
                 +------------+
```

### Ways to decide

| Method | How it works | Good / bad |
|---|---|---|
| Rules | "Contains code → code model", "Free user → small model" | Simple and predictable / crude |
| Classifier | A small trained model estimates the difficulty | Smarter / needs data and upkeep |
| Embedding similarity | Compare with example questions for each route | Easy to extend / struggles with difficulty |
| **Cascade** | Try the small model first and escalate if the answer looks weak | Uses the real answer / hard cases wait twice |

### The savings

Suppose 1,000 requests cost $1 on the small model and $10 on the large one.

- Everything on the large model: **$10.00**
- Router sends 70% to the small one: 0.7 × 1 + 0.3 × 10 = **$3.70** (63% cheaper)
- Cascade where 30% escalate: 1 + 0.3 × 10 = **$4.00** (all of them try small first)

### A second meaning: routing between copies

When you run several **copies of the same model**, you also need to choose which copy gets a request. Taking turns (round-robin) works badly, because LLM requests vary enormously in size and because it ignores prefix caches (topic 11).

Better: prefer the copy that already holds this conversation's cache, unless it is much busier than the others.

### Common mistakes

- Making the router slow. If it adds 500 ms, it may cost more than it saves.
- Not measuring quality for each route. A cheap wrong answer is expensive.
- Having no fallback for when a model is unavailable.

**Test yourself:** In a cascade, how might you decide automatically that the small model's answer is not good enough?

---

## 20. Semantic caching

### The idea

A good receptionist who has answered "When do you open?" does not need to think again when somebody asks "What are your opening hours?" **Semantic caching** stores earlier answers and returns them for questions with the **same meaning**, even when the words differ.

### The flow

```
question
   |
   v
[ turn into an embedding ]            (topic 2)
   |
   v
[ search for similar past questions ]
   |
   v
similarity above the threshold?
   |                      |
  YES                     NO
   |                      |
   v                      v
return the saved      ask the LLM,
answer, no LLM call   then save question + answer
```

### Do not confuse it with prefix caching

| | Prefix caching (topic 11) | Semantic caching |
|---|---|---|
| Matches | Exactly the same beginning | Similar meaning |
| Reuses | The model's internal KV | The final answer |
| LLM still runs? | Yes, with less prefill | No |
| Can give a wrong answer? | No | **Yes** |

### The savings

An LLM call takes 2,000 ms, a cache lookup takes 50 ms, and 30% of questions hit the cache:

```
0.30 × 50 + 0.70 × (50 + 2,000) = 1,450 ms on average
```

That is 27% faster on average, with 30% fewer LLM calls.

### The danger: similar is not the same

```
"How do I cancel my order?"
"How do I stop my order being cancelled?"
       ^ very similar vectors, opposite needs
```

Choosing the threshold is a trade-off. Too low and users get wrong answers. Too high and the cache almost never helps. Test with real pairs of questions.

### Safety rules

1. **Never share personal answers between users.** "What is my balance?" must not be answered from another person's cache.
2. Give entries an expiry time, because answers go out of date.
3. Clear the entries when the source information changes.
4. Skip the cache for live data, account questions and creative requests.
5. Keep separate caches for each customer, language and model version.

**Good for:** FAQs, product support, documentation. **Bad for:** long personal conversations and tasks that take actions.

**Test yourself:** Why is a wrong hit in a semantic cache worse than a miss?

---

## 21. Constrained decoding

### The idea

Paper forms have boxes: only a date fits in the date box. **Constrained decoding** forces a model's output to follow a format, such as valid JSON, by making every invalid next token impossible.

### The problem

Your program expects:

```json
{"name": "Asha", "age": 31}
```

The model sometimes writes:

```
Sure! Here is the JSON: {"name": "Asha", "age": "thirty-one"}
```

Your code crashes. Asking politely in the prompt helps, but it guarantees nothing.

### How it works

Before each token is chosen, a **grammar checker** works out which tokens are allowed. All others get a score of minus infinity, which means a probability of zero.

```
Written so far:  {"age":

  Model's scores        Allowed?      After the mask
  "thirty"   5.0          ✗              -∞
  31         4.0          ✓              4.0   <- chosen
  hello      2.0          ✗              -∞
  7          1.0          ✓              1.0
```

```python
import numpy as np

tokens = ['"thirty"', "31", "hello", "7"]
scores = np.array([5.0, 4.0, 2.0, 1.0])
allowed = np.array([False, True, False, True])     # the schema says: a number

masked = np.where(allowed, scores, -np.inf)
p = np.exp(masked - masked.max())
p = p / p.sum()

print("without a mask:", tokens[scores.argmax()])   # "thirty"
print("with a mask   :", tokens[masked.argmax()])   # 31
print("probabilities :", p.round(3))                # [0. 0.953 0. 0.047]
```

### The checker is a state machine

It always knows where it is in the format and what may follow:

```
START --"{"--> KEY --"age"--> COLON --":"--> NUMBER --"}"--> END
                                              ^   |
                                              +---+
                                            more digits
```

### The flow

1. You supply a JSON schema, regular expression or grammar.
2. It is compiled into a state machine before generation starts.
3. At each step, the current state gives the list of allowed tokens.
4. All other tokens are blocked, and one allowed token is chosen.
5. The state moves forward.

Libraries such as XGrammar, llguidance and Outlines do this. Many APIs offer it under the name "structured outputs".

### What it does not do

- It guarantees the **format**, not the **truth**. `{"age": 900}` is valid JSON. Still check the values.
- If the output reaches its token limit, the JSON may be cut off halfway.
- A very strict format can hurt reasoning. Give the model a free-text field to think in before the final fields.

**Test yourself:** The schema allows only `"yes"` or `"no"`, but the right answer is "I don't know". What will happen, and how do you improve the design?

---

## 22. Hybrid search and reranking

### The idea

An LLM does not know your company's documents. In **RAG** (Retrieval-Augmented Generation), you search for relevant passages first and put them in the prompt. If the search brings back the wrong passages, even an excellent model gives a poor answer. Hybrid search and reranking improve that search.

### Two kinds of search, two blind spots

| | Keyword search (BM25) | Vector search (embeddings) |
|---|---|---|
| Finds | The same **words** | The same **meaning** |
| Strong at | Codes, names, "error E-4021" | "laptop won't start" ↔ "computer does not boot" |
| Weak at | Synonyms | Exact codes and rare names |

**Hybrid search** runs both and merges the results.

### Reranking: a careful second look

The first search has to be fast, because it covers millions of documents. A **reranker** then reads the question together with each of the best candidates and scores them much more carefully.

Think of hiring. First, a quick scan of 1,000 CVs gives a shortlist of 50. Then you interview those 50 and choose 5.

```
                 question
                /        \
               v          v
        +----------+  +----------+
        | KEYWORD  |  | VECTOR   |   millions of documents
        | search   |  | search   |   very fast
        +----------+  +----------+
               \          /
                v        v
            +--------------+
            | MERGE (RRF)  |        ~50 to 100 candidates
            +--------------+
                    |
                    v
            +--------------+
            |  RERANKER    |        slower, more accurate
            +--------------+
                    |  best 5
                    v
            +--------------+
            |     LLM      |  question + 5 passages
            +--------------+
                    |
                    v
           answer with sources
```

### Merging with Reciprocal Rank Fusion (RRF)

Keyword scores and vector scores use different scales, so you cannot simply add them. RRF uses only the **position** in each list:

```
score = sum of 1 ÷ (60 + position)
```

```python
def rrf(*rankings, k=60):
    scores = {}
    for ranking in rankings:
        for position, doc in enumerate(ranking, start=1):
            scores[doc] = scores.get(doc, 0) + 1 / (k + position)
    return sorted(scores.items(), key=lambda item: -item[1])

keyword = ["A", "B", "C"]
vector  = ["C", "A", "D"]
for doc, score in rrf(keyword, vector):
    print(doc, round(score, 5))
```

Result: **A** (0.03252), **C** (0.03227), B (0.01613), D (0.01587). Documents found by *both* searches rise to the top.

### Why not rerank everything?

| | Bi-encoder (vector search) | Cross-encoder (reranker) |
|---|---|---|
| Reads | Question and document **separately** | Both **together** |
| Document work | Done once, in advance | Repeated for every question |
| Speed | Millions of documents | Tens or hundreds |
| Accuracy | Good | Better |

### Common mistakes

- **Bad chunking.** If you cut documents in the middle of an idea, no search can repair it. Overlapping chunks or splitting at headings helps.
- Sending too many passages to the LLM. It costs more, and good passages get lost among weak ones.
- Judging only the final answer. Measure search separately: was the right passage among the top 5?
- Forgetting permissions. Filter out documents the user may not see **before** they reach the model.

**Test yourself:** Users search for part number "XR-7781-B" and vector search returns similar but wrong parts. Which component fixes this?

---

# Part F: Adapting models

## 23. LoRA, QLoRA and distillation

These three change the model through **training**, unlike most topics so far.

### Do you need training at all?

```
What is the problem?
   |
   +-- The model lacks facts          -> RAG (topic 22)
   |
   +-- It ignores your instructions   -> better prompt first
   |
   +-- It needs a consistent style,
   |   format or special skill        -> LoRA / QLoRA
   |
   +-- It is good, but too slow
       or too expensive               -> distillation
```

### LoRA: add sticky notes to the book

Fully retraining 8 billion numbers is expensive. **LoRA** (Low-Rank Adaptation) freezes the original model and trains a small add-on beside it. You are not rewriting a textbook, only adding sticky notes.

```
              input x
              /     \
             v       v
      +---------+   +---+
      | W       |   | A |  shrink 4,096 -> 16
      | FROZEN  |   +---+
      | 4,096 × |     |
      | 4,096   |     v
      +---------+   +---+
             |      | B |  expand 16 -> 4,096
             |      +---+
              \     /
               v   v
               ( + )  ->  output
```

The trick is that the *change* a model needs is usually simple enough to be described by two thin matrices.

| | Numbers to train for one 4,096 × 4,096 matrix |
|---|---|
| Full training | 16,777,216 |
| LoRA, rank 16 | 2 × 4,096 × 16 = 131,072 (**0.78%**) |

```python
import numpy as np

rng = np.random.default_rng(0)
d, r = 512, 8
W = rng.normal(size=(d, d))                 # frozen
A = rng.normal(size=(r, d)) * 0.01          # trained
B = np.zeros((d, r))                        # trained, starts at zero
x = rng.normal(size=d)

before = W @ x
after = W @ x + B @ (A @ x)
print("unchanged at the start:", np.allclose(before, after))
print(f"trainable: {(A.size + B.size) / W.size:.2%}")
```

B starts at zero, so at first the adapted model behaves exactly like the original. Training then changes it gradually.

**Two benefits when serving:**

- An adapter is small, often megabytes instead of gigabytes.
- One base model can serve many adapters at once: one for legal text, one for support, one for each customer.

### QLoRA: LoRA on a small budget

**QLoRA** loads the frozen base model in **4-bit** form (topic 12) and trains the LoRA parts in higher precision.

| Method for an 8B model | Memory for base weights |
|---|---|
| LoRA with a 16-bit base | about 16 GB |
| QLoRA with a 4-bit base | about 4 to 5 GB |

Training needs extra memory on top, but QLoRA can bring fine-tuning within reach of a single consumer GPU. It is usually slower per step, because weights must be unpacked during the calculation.

### Distillation: a teacher and a student

**Distillation** trains a small **student** model to imitate a large **teacher**.

```
              same question
              /           \
             v             v
     +-------------+  +-------------+
     | TEACHER     |  | STUDENT     |
     | large, slow |  | small, fast |
     +-------------+  +-------------+
             |             |
      cat 70%, dog 25%   cat 50%, dog 20%
      car 5%             car 30%
             \             /
              v           v
           compare the two and
           adjust the student
```

**Why it works better than plain correct answers:** the normal label says only "cat". The teacher says "cat 70%, dog 25%, car 5%". That also teaches the student that cats resemble dogs much more than cars.

A simpler version collects the teacher's written answers and trains the student on them.

**Watch out for:** students copy the teacher's mistakes too, they usually perform well only on the kind of task they practiced, and some model licenses do not allow their output to be used for training other models.

### Side by side

| | LoRA | QLoRA | Distillation |
|---|---|---|---|
| Purpose | Adapt behaviour | Adapt behaviour with less memory | Get a smaller, faster model |
| Resulting model | Same size + small add-on | Same size + small add-on | **Smaller** |
| Faster to run? | No | No | **Yes** |
| Training effort | Low | Low | High |

**Test yourself:** Your fine-tuned 70B model is excellent but costs too much to run. Would LoRA help?

---

# Everything together

Here is what happens when a user asks: **"What is your refund policy?"**

```
User presses Enter
   |
   v
[Semantic cache]  same meaning seen before? ---yes--> instant answer
   | no                                                 (topic 20)
   v
[Hybrid search + reranker]  find policy passages        (22)
   |
   v
[Model router]  simple question -> small model          (19)
   |
   v
[Tokenizer]  text -> IDs                                 (1)
   |
   v
[Prefix cache]  system prompt already processed? skip it (11)
   |
   v
[Scheduler]  join the running batch                     (13)
   |         split long prompts into chunks             (14)
   v
+----------------- GPU --------------------+
| PREFILL: embeddings -> layers            |  (2, 3, 5)
|          FlashAttention, MoE             |  (8, 4)
|              |                           |
|              v                           |
| KV cache in small blocks                 |  (6, 10)
|    kept small by GQA/MLA + quantization  |  (7, 12)
|              |                           |
|              v                           |
| DECODE: one token at a time              |  (5)
|    speculative decoding                  |  (15)
|    constrained decoding for JSON         |  (21)
+------------------------------------------+
   |   spread over several GPUs if needed     (16, 17)
   v
[Detokenizer] -> text streams to the user
   |
   v
[Metrics]  TTFT, TPOT, goodput                          (18)
```

Real systems use only the parts they need. Start simple and add one piece at a time.

---

# Which technique fixes which problem

| Symptom | Try first | Then |
|---|---|---|
| Slow first token, long prompt | Prefix caching | Shorter prompts, more compute, disaggregation |
| Slow first token, under heavy load | Look for queueing; add copies | Continuous batching settings, KV quantization |
| Slow typing | Weight quantization | Speculative decoding, tensor parallelism, smaller model |
| Text stutters | Chunked prefill | Disaggregation |
| Out of memory while loading | Weight quantization | Tensor parallelism |
| Out of memory with many users | KV quantization, limit context length | Offloading, more GPUs |
| Too expensive | Smaller model, routing, caching | Distillation |
| Broken JSON | Constrained decoding | Validate values as well |
| Wrong facts about your data | Hybrid search + reranking | Better chunking |
| Wrong style or format | Better prompt | LoRA |

### Which ones can change the answers?

| Do not change the model's answers* | Can change the answers (test quality) |
|---|---|
| KV caching, prefix caching, PagedAttention | Quantization |
| FlashAttention | Semantic caching |
| Continuous batching, chunked prefill | Model routing |
| Speculative decoding (correct acceptance rule) | Constrained decoding |
| Tensor and pipeline parallelism, disaggregation | LoRA, QLoRA, distillation |

*Mathematically. In practice, tiny rounding differences can occasionally lead to a different word.

---

# Study plan

About six weeks at roughly an hour a day.

| Week | Topics | Build this |
|---|---|---|
| 1 | 1 to 4 | Run the BPE and attention code. Change the numbers and predict the result first |
| 2 | 5 to 8 | Write a KV cache calculator for three different models |
| 3 | 9 to 12 | Run a 4-bit model on your laptop and compare its answers with an 8-bit version |
| 4 | 13 to 15 | Start a vLLM server on a rented or free cloud GPU. Measure TTFT and TPOT with 1, 8 and 32 users |
| 5 | 16 to 19 | Sketch a system for 1,000 users and calculate the GPUs needed |
| 6 | 20 to 23 | Build a small RAG app with hybrid search, reranking and JSON output |

**How to know you understand a topic:** explain it aloud in one minute, without jargon, to someone who is not an engineer. If you get stuck, reread that section.

When you are ready for more, continue with `Inference_Engineering_Complete_Guide.md` in this project. It covers the same ideas with GPU code, serving-engine settings and interview practice.

---

# Glossary

| Term | Meaning |
|---|---|
| **Activation** | A temporary result calculated while the model runs |
| **All-reduce** | GPUs add up their partial results so that all have the total |
| **Bandwidth** | How much data can be moved per second |
| **Batch** | Requests processed together |
| **Context length** | The maximum number of tokens a model can handle at once |
| **Decode** | Writing the answer, one token at a time |
| **Embedding** | A list of numbers that represents meaning |
| **HBM** | The GPU's main memory |
| **Head** | One of several parallel attention calculations |
| **Inference** | Using a trained model |
| **KV cache** | Stored Keys and Values of earlier tokens |
| **Latency** | The time one user waits |
| **Layer** | One attention block plus one feed-forward block |
| **Logits** | The raw scores for each possible next token |
| **Parameter / weight** | One learned number in the model |
| **Prefill** | Reading the prompt in one go |
| **RAG** | Finding relevant documents and adding them to the prompt |
| **RoPE** | A way to tell the model where each token is |
| **SLO** | A performance target you promise to meet |
| **Softmax** | Turns scores into percentages that add up to 100% |
| **Throughput** | Total work completed per second |
| **Token** | A small piece of text |
| **TPOT** | Time per output token |
| **TTFT** | Time to first token |

---

# Answers to the self-tests

1. **Tokenization:** The tokenizer's vocabulary usually contains fewer long Hindi pieces, so the text splits into more tokens. More tokens mean more cost and time.
2. **Embeddings:** Attention. The starting vector for "bank" is always the same. Attention mixes in nearby words such as "river" or "loan".
3. **Attention:** During training the model could look at the next word it is supposed to predict. It would learn to copy, and it would fail when no future text exists.
4. **MoE:** No. All 671B parameters must be available in memory, because any token may need any expert. Even at 8 bits, that is about 671 GB.
5. **Prefill vs. decode:** Prefill, and also the queue, because TTFT includes both.
6. **KV caching:** Each generated token adds its own Key and Value, and later tokens will need them.
7. **GQA and MLA:** Queries are not stored in the cache, so removing them saves no cache memory, and it would reduce the model's ability to look for different things.
8. **FlashAttention:** Memory for the scores becomes linear, which is right. The number of calculations is still quadratic, so the claim about attention as a whole is wrong.
9. **GPU memory:** At least two (160 GB). After weights, margin and overhead almost nothing remains for the KV cache, so you would want four, or quantization.
10. **PagedAttention:** The block tables would become huge, and reading memory one scattered token at a time is slow. Around 16 tokens is a common compromise.
11. **Prefix caching:** The name differs at the very beginning, so the 5,000 tokens after it can never be shared between users. Move the name below the system prompt.
12. **Quantization:** Decode is limited by moving weights, so smaller weights help directly. Prefill is limited by compute, and 4-bit weights are often expanded to 16 bits before the calculation, so there is less to gain.
13. **Continuous batching:** Prefill already processes many tokens for each read of the model. Decode for one user processes only one token, so sharing that read helps enormously.
14. **Chunked prefill:** Someone's long prompt is probably interrupting the decode steps. Enable chunked prefill or reduce the chunk size.
15. **Speculative decoding:** JSON. Its structure is predictable, so the draft guesses correctly more often.
16. **Parallelism:** Four copies. They need no communication between GPUs, give more total throughput, and one failure does not stop everything.
17. **Disaggregation:** Prefill, because inputs are 200 times longer than outputs. Confirm with measurements.
18. **Goodput:** Larger batches made each request slower, so more of them missed the SLO.
19. **Model routing:** Options include checking that the format is valid, running tests on generated code, looking for low probabilities, detecting "I'm not sure", or using a small judge model.
20. **Semantic caching:** A miss costs only some time and money. A wrong hit gives the user a confident, incorrect answer.
21. **Constrained decoding:** The model is forced to choose "yes" or "no", so it will guess. Add a third option such as `"unknown"`.
22. **Hybrid search:** The keyword search part, because it matches the exact code.
23. **LoRA:** No. LoRA does not make a model smaller or faster. Distill it into a smaller model, and consider quantization too.
