# The Complete Inference Engineering Guide
### From Zero to Job-Ready: Every Concept, Tutorial, Code Example and Interview Topic in One File

> **Who this is for:** anyone who wants to become an **AI Inference Engineer**, the person who makes trained AI models fast, cheap and reliable in production. You can start with basic programming knowledge. Each module builds on the previous one.
>
> **How it's written:** every topic has (1) the intuition, (2) the math, (3) runnable code, (4) a hands-on exercise and (5) a self-check. Read the explanation, type the code yourself (don't copy-paste), run it and measure.
>
> **Last updated:** December 2026. Tool flags and hardware specs change often, so always confirm against `--help` and the official docs. Numbers marked "≈" are approximate.

---

## Master Table of Contents

- **Part 0 — Orientation**
  - 0.1 What an inference engineer does
  - 0.2 How to use this guide, schedule and hardware
  - 0.3 Setting up your environment
- **Part 1 — Prerequisites**
  - 1.1 Python for systems work (asyncio, streaming)
  - 1.2 Linux, networking and HTTP streaming
  - 1.3 Floating point and number formats
  - 1.4 Linear algebra and FLOP counting
  - 1.5 Just enough C++
- **Part 2 — Transformers From the Inside**
  - 2.1 Tokenization
  - 2.2 Embeddings and the forward pass
  - 2.3 Self-attention step by step
  - 2.4 Multi-head, MQA, GQA and MLA
  - 2.5 Positional encoding and RoPE
  - 2.6 Normalization and the MLP (SwiGLU)
  - 2.7 Building a full Llama model from scratch
  - 2.8 Counting parameters and FLOPs
  - 2.9 Mixture of Experts
  - 2.10 Sampling and the generation loop
- **Part 3 — LLM Inference Fundamentals**
  - 3.1 Prefill vs decode
  - 3.2 The KV cache (with implementation)
  - 3.3 Memory math for deployments
  - 3.4 Performance metrics
  - 3.5 Latency vs throughput, and Little's Law
  - 3.6 Structured output and constrained decoding
  - 3.7 The OpenAI-compatible API and chat templates
  - 3.8 Writing your own benchmark client
- **Part 4 — GPU Architecture and Performance Engineering**
  - 4.1 How a GPU works
  - 4.2 The memory hierarchy
  - 4.3 The Roofline model
  - 4.4 CUDA programming tutorial
  - 4.5 Triton programming tutorial
  - 4.6 CUDA Graphs and launch overhead
  - 4.7 Profiling
  - 4.8 Benchmarking hygiene
  - 4.9 The hardware landscape
- **Part 5 — Model-Level Optimization**
  - 5.1 Quantization theory
  - 5.2 Quantization in practice (GPTQ, AWQ, SmoothQuant, FP8, FP4)
  - 5.3 KV cache quantization
  - 5.4 Evaluating quality
  - 5.5 FlashAttention and online softmax
  - 5.6 Speculative decoding
  - 5.7 Compilation (`torch.compile`, TensorRT)
  - 5.8 Distillation, pruning, LoRA serving
- **Part 6 — Serving Systems and Inference Engines**
  - 6.1 Batching strategies
  - 6.2 PagedAttention and block management
  - 6.3 Prefix caching and RadixAttention
  - 6.4 Scheduling, chunked prefill and preemption
  - 6.5 Build a mini inference engine
  - 6.6 vLLM in depth
  - 6.7 SGLang in depth
  - 6.8 TensorRT-LLM, llama.cpp and others
  - 6.9 Tuning playbook
- **Part 7 — Distributed and Multi-GPU Inference**
  - 7.1 Collective communication
  - 7.2 Tensor parallelism (with code)
  - 7.3 Pipeline parallelism
  - 7.4 Expert parallelism
  - 7.5 Data, context and sequence parallelism
  - 7.6 Prefill/decode disaggregation
  - 7.7 Choosing a parallelism strategy
- **Part 8 — Production Infrastructure**
  - 8.1 Docker for GPU inference
  - 8.2 Kubernetes for GPU inference
  - 8.3 Cold starts and model loading
  - 8.4 Autoscaling
  - 8.5 Load balancing and routing
  - 8.6 Observability
  - 8.7 Load testing and capacity planning
  - 8.8 Reliability engineering
  - 8.9 Cost engineering
  - 8.10 Security
- **Part 9 — Beyond Text LLMs**
- **Part 10 — The Research Frontier**
- **Part 11 — Becoming Job-Ready**
  - 11.1 Portfolio projects
  - 11.2 Back-of-the-envelope problems (with solutions)
  - 11.3 System design walkthroughs
  - 11.4 Interview question bank (with answers)
  - 11.5 Debugging scenarios
  - 11.6 Job search strategy
- **Appendices**
  - A. Formula cheat sheet
  - B. Hardware reference
  - C. Resource library
  - D. Glossary
  - E. 36-week schedule and progress checklist

---

# PART 0 — ORIENTATION

## 0.1 What an Inference Engineer Does

Training a model is a large, one-time cost. **Inference**, running the model to answer requests, happens every time a user does anything, for the life of the product. At scale, inference usually costs far more than training. An inference engineer owns the path from "the model works in a notebook" to "the model answers 10,000 requests per second, with the first word in under 300 ms, at the lowest possible cost per token, without going down."

### The three layers

```
┌──────────────────────────────────────────────────────────────┐
│  PLATFORM LAYER   Kubernetes, autoscaling, routing, gateways │
│                   observability, cost, reliability, SLOs     │
├──────────────────────────────────────────────────────────────┤
│  ENGINE LAYER     vLLM / SGLang / TensorRT-LLM               │
│                   batching, KV cache, scheduling,            │
│                   parallelism, speculative decoding          │
├──────────────────────────────────────────────────────────────┤
│  MODEL/KERNEL     quantization, attention kernels,           │
│  LAYER            CUDA/Triton, compilers, numerics           │
├──────────────────────────────────────────────────────────────┤
│  HARDWARE         GPUs (NVIDIA/AMD), TPUs, NVLink, InfiniBand│
└──────────────────────────────────────────────────────────────┘
```

Most roles want **depth in one layer and working fluency in the others.**

| Role title | Main layer | Typical day |
|---|---|---|
| Inference Engineer / ML Inference Engineer | Engine + Platform | Deploy new models, tune vLLM/SGLang, benchmark, fix latency regressions |
| Model Performance Engineer | Model/Kernel + Engine | Profile, write kernels, quantize, squeeze out speedups |
| GPU Kernel Engineer | Model/Kernel | CUDA/Triton/CUTLASS kernels for attention, GEMM, MoE |
| ML Infrastructure / Platform Engineer | Platform | Kubernetes, autoscaling, multi-region serving, cost |
| Forward Deployed Engineer (Inference) | All, customer-facing | Help customers deploy and optimize models |
| Member of Technical Staff, Inference (AI labs) | All | Serve frontier models at massive scale |

### What 2026 job postings consistently ask for
- Production experience with **vLLM, SGLang and/or TensorRT-LLM**
- **Quantization** (FP8, INT8, INT4 such as AWQ/GPTQ, FP4) plus the evaluation discipline to prove quality was kept
- Deep understanding of **batching, latency vs throughput and parallelism (TP/PP/EP)**
- **Kubernetes with GPUs**, Docker, at least one major cloud
- **Profiling** with Nsight and the PyTorch profiler, and rigorous benchmarking
- Supporting many model classes: dense, **MoE**, hybrid attention/SSM, multimodal, embedding and reward models
- Python (required), C++/CUDA or Triton (kernel roles), sometimes Rust or Go (routers and gateways)

---

## 0.2 How to Use This Guide

### The learning loop for every topic
1. **Read** the intuition and math.
2. **Type** the code yourself.
3. **Run and measure.** Get a number.
4. **Explain** the number. Why is it that value? What is the theoretical limit?
5. **Write it down** in your lab notebook (a GitHub repo). This becomes your portfolio.

> The rule of the field: *you are hired for what you measured and explained, not for what you read.*

### Time budget
About **36 weeks at 15–20 hours per week**. Appendix E has a week-by-week plan. If you already know ML, skip Parts 1–2 quickly. If you already know systems or DevOps, move through Part 8 quickly.

### Hardware options (you do not need to own a GPU)

| Option | Use for | Cost |
|---|---|---|
| Google Colab / Kaggle free tier (T4, P100) | Parts 1–3, small models | Free |
| Colab Pro, Lightning AI, Modal, RunPod, Vast.ai, Lambda | Parts 4–7 (A100/H100 by the hour) | ≈ $0.50–$4 per GPU-hour |
| Consumer GPU (RTX 3090/4090/5090) | Kernels, quantization, llama.cpp | One-time purchase |
| Apple silicon Mac | llama.cpp, MLX | Already owned |

Budget **$100–$300** of cloud GPU time for the whole guide. **Always shut instances down** when you finish.

---

## 0.3 Setting Up Your Environment

```bash
# 1. Install uv (fast Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Create a project
mkdir inference-lab && cd inference-lab
uv venv --python 3.12
source .venv/bin/activate

# 3. Core packages (on a CUDA machine)
uv pip install torch transformers accelerate safetensors \
               numpy matplotlib pandas jupyter httpx openai fastapi uvicorn

# 4. Engines (install in separate venvs; they pin different torch versions)
#    uv venv .venv-vllm && source .venv-vllm/bin/activate && uv pip install vllm
#    uv venv .venv-sglang && source .venv-sglang/bin/activate && uv pip install "sglang[all]"

# 5. Check the GPU
nvidia-smi
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

**Hugging Face access:** create a free account, create a read token and run `huggingface-cli login`. Some models (such as Llama) need you to accept a license on the model page first.

**Repository layout for your lab notebook:**
```
inference-lab/
├── 01-prereqs/
├── 02-transformer/
├── 03-inference-basics/
├── 04-gpu-kernels/
├── 05-optimization/
├── 06-mini-engine/
├── 07-distributed/
├── 08-production/
└── README.md        ← index of all your results with graphs
```

---

# PART 1 — PREREQUISITES

## 1.1 Python for Systems Work

You need strong Python, especially **`asyncio`**, because every LLM server (vLLM, SGLang, FastAPI gateways) is built on async I/O.

### 1.1.1 Why async?
An LLM server holds thousands of open connections, each streaming tokens slowly. One thread per connection wastes memory. `asyncio` runs thousands of connections on one thread by switching tasks whenever one waits for I/O.

```python
import asyncio, time

async def fake_request(i: int) -> str:
    await asyncio.sleep(1)          # simulates waiting on the network or GPU
    return f"request {i} done"

async def main():
    t0 = time.perf_counter()
    results = await asyncio.gather(*(fake_request(i) for i in range(1000)))
    print(len(results), "requests in", round(time.perf_counter() - t0, 2), "s")  # ≈ 1 s, not 1000 s

asyncio.run(main())
```

### 1.1.2 Async generators: the core of token streaming
```python
async def generate_tokens(prompt: str):
    for word in ["Hello", " there", ",", " how", " can", " I", " help", "?"]:
        await asyncio.sleep(0.05)     # pretend this is one decode step
        yield word

async def main():
    async for tok in generate_tokens("hi"):
        print(tok, end="", flush=True)

asyncio.run(main())
```

### 1.1.3 Queues: how a server hands requests to a GPU worker
The pattern used in every engine: HTTP handlers put requests on a queue, a single **engine loop** takes them off, batches them, runs the model and pushes tokens back to each request's own output queue.

```python
import asyncio, random

class Request:
    def __init__(self, rid, prompt):
        self.rid, self.prompt = rid, prompt
        self.out = asyncio.Queue()       # tokens for this request go here

request_queue: asyncio.Queue = asyncio.Queue()

async def engine_loop():
    active = []
    while True:
        # admit new requests without blocking
        while not request_queue.empty():
            active.append(request_queue.get_nowait())
        if not active:
            active.append(await request_queue.get())
        await asyncio.sleep(0.02)                         # one "batched forward pass"
        for r in list(active):
            await r.out.put(f"tok{random.randint(0, 9)} ")
            if random.random() < 0.1:                     # request finished
                await r.out.put(None)
                active.remove(r)

async def handle(rid):
    r = Request(rid, "prompt")
    await request_queue.put(r)
    text = ""
    while (tok := await r.out.get()) is not None:
        text += tok
    print(rid, "->", text)

async def main():
    asyncio.create_task(engine_loop())
    await asyncio.gather(*(handle(i) for i in range(5)))

asyncio.run(main())
```

You have just written the skeleton of **continuous batching**. Part 6 turns this into a real engine.

### 1.1.4 Other Python you must know
- **The GIL:** only one thread runs Python bytecode at a time. CPU-heavy work (tokenization, detokenization) can block the event loop, so engines move it into separate processes.
- **`multiprocessing` vs `threading`**: use processes for CPU-bound work and threads or async for I/O.
- **Type hints and `dataclasses`**: production engine code uses them everywhere.
- **Packaging**: `pyproject.toml`, wheels, and why CUDA wheels are tied to specific versions.

**Exercise 1.1:** extend the queue example so each request has a `max_tokens` limit and the engine loop never runs more than 8 requests at once.

---

## 1.2 Linux, Networking and HTTP Streaming

### 1.2.1 Commands you will use every day
```bash
nvidia-smi                       # GPU memory, utilization, processes
nvidia-smi dmon -s pucm          # live power, utilization, clocks, memory
watch -n 1 nvidia-smi            # refresh every second
nvtop                            # htop for GPUs
htop                             # CPU and RAM
df -h ; du -sh ~/.cache/huggingface   # disk (model weights are large)
free -g                          # RAM
ss -tlnp                         # which ports are listening
journalctl -u myservice -f       # service logs
tmux new -s bench                # keep long jobs running after SSH disconnects
nvidia-smi topo -m               # GPU interconnect topology (NVLink vs PCIe)
```

### 1.2.2 Networking basics
- **HTTP/1.1**: one request per connection at a time (keep-alive reuses connections).
- **HTTP/2 and gRPC**: many streams over one connection; used inside clusters (such as the Triton Inference Server gRPC API).
- **Server-Sent Events (SSE)**: a one-way stream of `data: ...\n\n` lines over HTTP. **This is how OpenAI-style APIs stream tokens.**
- **WebSockets**: two-way; used for real-time voice.

### 1.2.3 Tutorial: build a streaming SSE server
```python
# sse_server.py   run: uvicorn sse_server:app --port 8000
import asyncio, json, time
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI()

class ChatRequest(BaseModel):
    prompt: str
    max_tokens: int = 20

async def fake_model(prompt, max_tokens):
    for i in range(max_tokens):
        await asyncio.sleep(0.03)             # 30 ms per token ≈ 33 tokens/s
        yield f" word{i}"

@app.post("/v1/stream")
async def stream(req: ChatRequest):
    async def event_gen():
        async for tok in fake_model(req.prompt, req.max_tokens):
            yield f"data: {json.dumps({'token': tok})}\n\n"
        yield "data: [DONE]\n\n"
    return StreamingResponse(event_gen(), media_type="text/event-stream")
```

Client that measures **time to first token (TTFT)**:
```python
# sse_client.py
import httpx, time, json
t0 = time.perf_counter(); first = None; n = 0
with httpx.stream("POST", "http://localhost:8000/v1/stream",
                  json={"prompt": "hi", "max_tokens": 50}, timeout=None) as r:
    for line in r.iter_lines():
        if not line.startswith("data: ") or line == "data: [DONE]":
            continue
        n += 1
        if first is None:
            first = time.perf_counter() - t0
total = time.perf_counter() - t0
print(f"TTFT={first*1000:.0f} ms, tokens={n}, TPOT={(total-first)/(n-1)*1000:.1f} ms")
```

**Exercise 1.2:** run 200 concurrent clients with `asyncio` and `httpx.AsyncClient`. Does TTFT stay flat? It should, because the server is async.

---

## 1.3 Floating Point and Number Formats

Inference is largely the art of **using fewer bits without losing quality**, so number formats are essential.

### 1.3.1 How a float is stored
A float has a **sign** bit, **exponent** bits (range) and **mantissa** bits (precision):
`value = (-1)^sign × 1.mantissa × 2^(exponent − bias)`

| Format | Bits | Exponent | Mantissa | Max value | Notes |
|---|---|---|---|---|---|
| FP32 | 32 | 8 | 23 | ≈ 3.4e38 | Training master weights |
| FP16 | 16 | 5 | 10 | 65,504 | Overflows easily |
| **BF16** | 16 | 8 | 7 | ≈ 3.4e38 | Same range as FP32, less precision. The default for LLMs |
| **FP8 E4M3** | 8 | 4 | 3 | 448 | Weights and activations for inference |
| FP8 E5M2 | 8 | 5 | 2 | 57,344 | Gradients; sometimes KV cache |
| **FP4 E2M1** | 4 | 2 | 1 | 6 | Used with block scales (NVFP4, MXFP4) |
| INT8 | 8 | — | — | −128…127 | Needs a scale factor |
| INT4 | 4 | — | — | −8…7 | Needs scales (and often zero points) |

### 1.3.2 See it yourself
```python
import torch
x = torch.tensor([1/3, 1000.0, 70000.0, 1e-8])
for dt in [torch.float32, torch.float16, torch.bfloat16]:
    print(dt, x.to(dt).float().tolist())
# float16: 70000 → inf (overflow), 1e-8 → 0 (underflow)
# bfloat16: keeps the range, but 1/3 becomes 0.333984375 (less precise)

if hasattr(torch, "float8_e4m3fn"):
    y = torch.tensor([0.1, 1.0, 3.7, 100.0, 500.0])
    print("fp8", y.to(torch.float8_e4m3fn).float().tolist())   # note how coarse it is; 500 saturates at 448
```

### 1.3.3 Key lessons
- **Range vs precision:** BF16 rarely overflows, which is why it replaced FP16 for LLMs.
- **Low-bit formats need scale factors.** To store weights in INT8 or FP8 you store `q = round(w / scale)` and recover `w ≈ q × scale`. Part 5 covers this in depth.
- **Accumulation matters:** matmuls on low-precision inputs accumulate in FP32 internally, otherwise errors explode.
- **Non-determinism:** floating-point addition is not associative, `(a+b)+c ≠ a+(b+c)`. Different batch sizes change the summation order, which is why the same prompt can give slightly different outputs at different loads.

```python
a, b, c = torch.tensor(1e8, dtype=torch.float32), torch.tensor(-1e8), torch.tensor(1.0)
print((a + b) + c, a + (b + c))   # 1.0 vs 0.0
```

---

## 1.4 Linear Algebra and FLOP Counting

### 1.4.1 The one formula you will use most
A matrix multiply of `(M × K) @ (K × N)` takes **`2 × M × K × N` FLOPs** (one multiply plus one add per element of each dot product).

```python
M = K = N = 4096
print(2 * M * K * N / 1e9, "GFLOPs")   # 137.4 GFLOPs
```

### 1.4.2 Measuring achieved TFLOPS
```python
import torch, time
def bench_matmul(n, dtype=torch.bfloat16, iters=50):
    a = torch.randn(n, n, device="cuda", dtype=dtype)
    b = torch.randn(n, n, device="cuda", dtype=dtype)
    for _ in range(5): a @ b                      # warmup
    torch.cuda.synchronize()
    t0 = time.perf_counter()
    for _ in range(iters): a @ b
    torch.cuda.synchronize()
    dt = (time.perf_counter() - t0) / iters
    return 2 * n**3 / dt / 1e12

for n in [256, 1024, 4096, 8192]:
    print(n, f"{bench_matmul(n):.1f} TFLOPS")
```
Small matrices get a tiny fraction of peak; large ones approach it. **That is the whole story of batching in one experiment.**

### 1.4.3 Matrix-vector vs matrix-matrix
- **Matrix × vector** (batch size 1 decode): each weight is loaded from memory and used **once**, so the operation is memory-bound.
- **Matrix × matrix** (large batch or prefill): each weight is loaded once and used **many times**, so the operation is compute-bound.

Part 4.3 (Roofline) makes this precise.

### 1.4.4 Probability you need
- **Softmax:** `softmax(x)_i = exp(x_i) / Σ_j exp(x_j)`. Always subtract `max(x)` first for numerical stability.
- **Log-probabilities:** add log-probs instead of multiplying probabilities.
- **KL divergence:** measures how far a quantized model's output distribution drifts from the original.

```python
import torch
x = torch.tensor([1000.0, 1001.0, 1002.0])
print(torch.exp(x) / torch.exp(x).sum())          # nan (overflow)
z = x - x.max()
print(torch.exp(z) / torch.exp(z).sum())          # correct
```

---

## 1.5 Just Enough C++

You need C++ to read and write CUDA kernels and to read engine internals (TensorRT-LLM, llama.cpp, FlashInfer).

Learn: pointers and pointer arithmetic, `new`/`delete` vs smart pointers, references, templates, `struct`/`class`, header and source files, compiling with `g++`/`nvcc`, and basic CMake.

```cpp
// pointers.cpp   compile: g++ -O2 pointers.cpp -o p && ./p
#include <cstdio>
#include <vector>
template <typename T>
T sum(const T* data, int n) {          // raw pointer + length: how kernels see memory
    T s = 0;
    for (int i = 0; i < n; ++i) s += data[i];
    return s;
}
int main() {
    std::vector<float> v(1000, 0.5f);
    printf("%f\n", sum(v.data(), (int)v.size()));
}
```

Resource: learncpp.com, chapters 1–12.

### Part 1 Self-Check
- [ ] Write an async server that streams tokens over SSE, and a client that measures TTFT.
- [ ] Explain why BF16 replaced FP16 for LLMs.
- [ ] How many FLOPs is a `(1 × 4096) @ (4096 × 4096)` matvec? (≈ 33.5 MFLOPs) And why is it slow relative to its FLOP count?
- [ ] Why must softmax subtract the max?


---

# PART 2 — TRANSFORMERS FROM THE INSIDE

You cannot optimize what you do not understand. By the end of this part you will have written a Llama-style model from scratch that matches Hugging Face's output exactly.

We use **TinyLlama-1.1B** (`TinyLlama/TinyLlama-1.1B-Chat-v1.0`) as the running example, because it uses the standard Llama architecture with no special scaling tricks and fits on any GPU, including free Colab.

| Config value | TinyLlama-1.1B | Llama-3-8B | Llama-3-70B |
|---|---|---|---|
| `hidden_size` (d) | 2048 | 4096 | 8192 |
| `num_hidden_layers` (L) | 22 | 32 | 80 |
| `num_attention_heads` | 32 | 32 | 64 |
| `num_key_value_heads` | 4 | 8 | 8 |
| `head_dim` | 64 | 128 | 128 |
| `intermediate_size` (MLP) | 5632 | 14336 | 28672 |
| `vocab_size` | 32000 | 128256 | 128256 |

---

## 2.1 Tokenization

Models do not see text. They see **token IDs**. A tokenizer splits text into sub-word pieces using an algorithm such as **BPE (Byte Pair Encoding)**, which starts from bytes and repeatedly merges the most frequent adjacent pair.

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("TinyLlama/TinyLlama-1.1B-Chat-v1.0")
ids = tok.encode("Inference engineering is fun!")
print(ids)
print([tok.decode([i]) for i in ids])
print(len("Inference engineering is fun!".split()), "words ->", len(ids), "tokens")
```

**Why it matters for inference:**
- **Cost and latency are measured in tokens, not words.** English averages about 1.3 tokens per word; code and non-English languages often use more.
- **Larger vocabularies** (such as Llama-3's 128K) compress text into fewer tokens, but make the embedding and output (`lm_head`) matrices bigger.
- **Detokenization is CPU work** that can bottleneck an engine at high throughput. Engines do it incrementally and often in a separate process.
- **Special tokens** (BOS, EOS, chat-role markers) must be exactly right, or quality silently breaks.

---

## 2.2 Embeddings and the Forward Pass

The full forward pass of a decoder-only LLM:

```
token ids (B, S)
   │  embedding lookup
   ▼
x (B, S, d)
   │  repeat L times:
   │    x = x + Attention(RMSNorm(x))
   │    x = x + MLP(RMSNorm(x))
   ▼
RMSNorm → lm_head (d → vocab)
   ▼
logits (B, S, vocab) → take the last position → sample next token
```

`B` = batch size, `S` = sequence length, `d` = hidden size. The **embedding** is a lookup table of shape `(vocab, d)`: row `i` is the vector for token `i`.

---

## 2.3 Self-Attention Step by Step

Attention lets each token gather information from previous tokens.

1. Project the input into **Queries, Keys and Values:** `Q = xW_q`, `K = xW_k`, `V = xW_v`.
2. Score every query against every key: `scores = QKᵀ / √d_head`.
3. **Causal mask:** token *i* may only see tokens ≤ *i*. Set future positions to −∞.
4. `weights = softmax(scores)`.
5. `output = weights @ V`, then project with `W_o`.

```python
import torch, torch.nn.functional as F, math

def naive_attention(q, k, v):
    # q, k, v: (B, H, S, D)
    S, D = q.shape[-2], q.shape[-1]
    scores = (q @ k.transpose(-2, -1)) / math.sqrt(D)          # (B, H, S, S)
    mask = torch.triu(torch.ones(S, S, dtype=torch.bool, device=q.device), diagonal=1)
    scores = scores.masked_fill(mask, float("-inf"))
    return torch.softmax(scores, dim=-1) @ v                     # (B, H, S, D)

q, k, v = (torch.randn(1, 2, 5, 8) for _ in range(3))
ref = F.scaled_dot_product_attention(q, k, v, is_causal=True)
print(torch.allclose(naive_attention(q, k, v), ref, atol=1e-5))   # True
```

**Cost:** the `scores` matrix is `S × S` per head, so attention is **O(S²)** in compute and, if materialized, in memory. At S = 128K that is 16 billion entries per head. This is why FlashAttention (Part 5.5) exists.

---

## 2.4 Multi-Head, MQA, GQA and MLA

**Multi-Head Attention (MHA):** split `d` into `H` heads of size `d/H`. Each head attends independently, and outputs are concatenated.

The problem for inference: during generation we must store **K and V for every past token** (the KV cache). With MHA that is `2 × H × head_dim` values per token per layer, which is a lot of memory.

| Variant | K/V heads | KV cache size | Used by |
|---|---|---|---|
| **MHA** | H (one per query head) | 1× (baseline) | GPT-2, older models |
| **MQA** (Multi-Query) | 1, shared by all query heads | 1/H | PaLM, Falcon |
| **GQA** (Grouped-Query) | G groups (e.g., 8) | G/H | Llama-2-70B, Llama-3, Qwen, Mistral |
| **MLA** (Multi-head Latent) | Compressed latent vector, re-expanded | Much smaller | DeepSeek-V2/V3 and successors |

**GQA in code:** each K/V head is shared by `H / G` query heads, which we implement with `repeat_interleave`:

```python
B, S, H, G, D = 1, 10, 32, 8, 128
q = torch.randn(B, H, S, D)
k = torch.randn(B, G, S, D)           # only 8 KV heads stored
v = torch.randn(B, G, S, D)
k_exp = k.repeat_interleave(H // G, dim=1)   # (B, 32, S, D), done at compute time only
v_exp = v.repeat_interleave(H // G, dim=1)
out = F.scaled_dot_product_attention(q, k_exp, v_exp, is_causal=True)
```

Llama-3-8B: 32 query heads, 8 KV heads, so its **KV cache is 4× smaller than MHA** with almost no quality loss. Real kernels skip the explicit `repeat_interleave` and index the shared head directly.

---

## 2.5 Positional Encoding and RoPE

Attention itself has no idea of word order. **RoPE (Rotary Position Embedding)** encodes position by **rotating** pairs of dimensions of Q and K by an angle proportional to position. The dot product of two rotated vectors then depends only on their **relative distance**.

For each pair of dimensions `i`, frequency `θ_i = base^(−2i/D)`, and at position `p` the pair is rotated by angle `p × θ_i`.

```python
def precompute_rope(head_dim, max_len, base=10000.0, device="cpu"):
    inv_freq = 1.0 / (base ** (torch.arange(0, head_dim, 2, device=device).float() / head_dim))
    t = torch.arange(max_len, device=device).float()
    freqs = torch.outer(t, inv_freq)                  # (max_len, head_dim/2)
    return freqs.cos(), freqs.sin()

def apply_rope(x, cos, sin):
    # x: (B, H, S, D). Uses the "rotate half" layout that Hugging Face Llama uses.
    half = x.shape[-1] // 2
    x1, x2 = x[..., :half], x[..., half:]
    cos, sin = cos[None, None].to(x.dtype), sin[None, None].to(x.dtype)   # (1, 1, S, D/2)
    return torch.cat([x1 * cos - x2 * sin, x1 * sin + x2 * cos], dim=-1)
```

**Why it matters for inference:**
- RoPE is applied to K **before** it is stored in the KV cache, so cached keys already carry their position.
- **Context extension** methods (NTK scaling, YaRN, and Llama-3.1's `rope_scaling`) change the frequencies so a model can handle longer contexts than it was trained on. Getting these settings wrong is a common cause of "the model goes crazy after 8K tokens."

---

## 2.6 Normalization and the MLP (SwiGLU)

**RMSNorm** (used instead of LayerNorm in modern LLMs; cheaper because it does not subtract the mean):
`RMSNorm(x) = x / sqrt(mean(x²) + ε) × weight`

**SwiGLU MLP:** `down( SiLU(gate(x)) ⊙ up(x) )`, where gate and up go from `d` to `intermediate_size` and down goes back.

The MLP holds **about two-thirds of the parameters** of a dense LLM. Its matmuls dominate both FLOPs and memory traffic.

---

## 2.7 Tutorial: Build a Full Llama Model From Scratch

This is the most important exercise in Part 2. Type it out.

```python
# llama_scratch.py
import torch, torch.nn as nn, torch.nn.functional as F
from dataclasses import dataclass

@dataclass
class Config:
    vocab_size: int = 32000
    hidden_size: int = 2048
    intermediate_size: int = 5632
    num_hidden_layers: int = 22
    num_attention_heads: int = 32
    num_key_value_heads: int = 4
    rms_norm_eps: float = 1e-5
    rope_theta: float = 10000.0
    max_position_embeddings: int = 2048

    @property
    def head_dim(self): return self.hidden_size // self.num_attention_heads

class RMSNorm(nn.Module):
    def __init__(self, dim, eps):
        super().__init__()
        self.weight = nn.Parameter(torch.ones(dim)); self.eps = eps
    def forward(self, x):
        dtype = x.dtype
        x = x.float()
        x = x * torch.rsqrt(x.pow(2).mean(-1, keepdim=True) + self.eps)
        return self.weight * x.to(dtype)

class KVCache:
    """Pre-allocated, contiguous KV cache: (layers, B, kv_heads, max_len, head_dim)."""
    def __init__(self, cfg, batch, max_len, device, dtype):
        shape = (cfg.num_hidden_layers, batch, cfg.num_key_value_heads, max_len, cfg.head_dim)
        self.k = torch.zeros(shape, device=device, dtype=dtype)
        self.v = torch.zeros(shape, device=device, dtype=dtype)
    def update(self, layer, k, v, start):
        S = k.shape[2]
        self.k[layer, :, :, start:start + S] = k
        self.v[layer, :, :, start:start + S] = v
        return self.k[layer, :, :, :start + S], self.v[layer, :, :, :start + S]

def apply_rope(x, cos, sin):
    half = x.shape[-1] // 2
    x1, x2 = x[..., :half], x[..., half:]
    cos, sin = cos[None, None].to(x.dtype), sin[None, None].to(x.dtype)
    return torch.cat([x1 * cos - x2 * sin, x1 * sin + x2 * cos], dim=-1)

class Attention(nn.Module):
    def __init__(self, cfg, layer_idx):
        super().__init__()
        self.cfg, self.layer_idx = cfg, layer_idx
        H, G, D, d = cfg.num_attention_heads, cfg.num_key_value_heads, cfg.head_dim, cfg.hidden_size
        self.q_proj = nn.Linear(d, H * D, bias=False)
        self.k_proj = nn.Linear(d, G * D, bias=False)
        self.v_proj = nn.Linear(d, G * D, bias=False)
        self.o_proj = nn.Linear(H * D, d, bias=False)

    def forward(self, x, cos, sin, cache=None, start=0):
        B, S, _ = x.shape
        H, G, D = self.cfg.num_attention_heads, self.cfg.num_key_value_heads, self.cfg.head_dim
        q = self.q_proj(x).view(B, S, H, D).transpose(1, 2)
        k = self.k_proj(x).view(B, S, G, D).transpose(1, 2)
        v = self.v_proj(x).view(B, S, G, D).transpose(1, 2)
        q = apply_rope(q, cos[start:start + S], sin[start:start + S])
        k = apply_rope(k, cos[start:start + S], sin[start:start + S])
        if cache is not None:
            k, v = cache.update(self.layer_idx, k, v, start)
        k = k.repeat_interleave(H // G, dim=1)
        v = v.repeat_interleave(H // G, dim=1)
        # Prefill from position 0 needs a causal mask. Decoding 1 token attends to everything.
        # (This simple model supports exactly those two cases.)
        out = F.scaled_dot_product_attention(q, k, v, is_causal=(S > 1 and start == 0))
        return self.o_proj(out.transpose(1, 2).reshape(B, S, H * D))

class MLP(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        d, f = cfg.hidden_size, cfg.intermediate_size
        self.gate_proj = nn.Linear(d, f, bias=False)
        self.up_proj = nn.Linear(d, f, bias=False)
        self.down_proj = nn.Linear(f, d, bias=False)
    def forward(self, x):
        return self.down_proj(F.silu(self.gate_proj(x)) * self.up_proj(x))

class Block(nn.Module):
    def __init__(self, cfg, i):
        super().__init__()
        self.input_layernorm = RMSNorm(cfg.hidden_size, cfg.rms_norm_eps)
        self.self_attn = Attention(cfg, i)
        self.post_attention_layernorm = RMSNorm(cfg.hidden_size, cfg.rms_norm_eps)
        self.mlp = MLP(cfg)
    def forward(self, x, cos, sin, cache, start):
        x = x + self.self_attn(self.input_layernorm(x), cos, sin, cache, start)
        return x + self.mlp(self.post_attention_layernorm(x))

class Llama(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.cfg = cfg
        self.embed_tokens = nn.Embedding(cfg.vocab_size, cfg.hidden_size)
        self.layers = nn.ModuleList(Block(cfg, i) for i in range(cfg.num_hidden_layers))
        self.norm = RMSNorm(cfg.hidden_size, cfg.rms_norm_eps)
        self.lm_head = nn.Linear(cfg.hidden_size, cfg.vocab_size, bias=False)
        inv = 1.0 / (cfg.rope_theta ** (torch.arange(0, cfg.head_dim, 2).float() / cfg.head_dim))
        freqs = torch.outer(torch.arange(cfg.max_position_embeddings).float(), inv)
        self.register_buffer("cos", freqs.cos(), persistent=False)
        self.register_buffer("sin", freqs.sin(), persistent=False)

    def forward(self, ids, cache=None, start=0):
        x = self.embed_tokens(ids)
        for layer in self.layers:
            x = layer(x, self.cos, self.sin, cache, start)
        return self.lm_head(self.norm(x))
```

### Load real weights and verify against Hugging Face
```python
# verify.py
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from llama_scratch import Llama, Config

name = "TinyLlama/TinyLlama-1.1B-Chat-v1.0"
dev, dt = "cuda", torch.float32          # FP32 for an exact comparison
hf = AutoModelForCausalLM.from_pretrained(name, torch_dtype=dt).to(dev).eval()
tok = AutoTokenizer.from_pretrained(name)

mine = Llama(Config()).to(dev, dt).eval()
sd = {k.removeprefix("model."): v for k, v in hf.state_dict().items()}
missing, unexpected = mine.load_state_dict(sd, strict=False)
print("missing:", missing, "unexpected:", unexpected)        # both should be empty

ids = tok("The capital of France is", return_tensors="pt").input_ids.to(dev)
with torch.no_grad():
    a = hf(ids).logits
    b = mine(ids)
print("max abs diff:", (a - b).abs().max().item())            # ≈ 1e-4 or smaller
print("next token:", tok.decode(b[0, -1].argmax()))
```

If the difference is large, check in this order: weight names, the RoPE layout, the RMSNorm epsilon, and the GQA repeat order.

---

## 2.8 Counting Parameters and FLOPs

For a Llama-style dense model (d = hidden, f = intermediate, L = layers, V = vocab, G·D = KV width):

| Component | Parameters per layer |
|---|---|
| Q and O projections | `2 × d × d` |
| K and V projections | `2 × d × (G × D)` |
| MLP (gate, up, down) | `3 × d × f` |
| Two RMSNorms | `2 × d` (negligible) |
| **Global:** embeddings + lm_head | `2 × V × d` (or `V × d` if tied) |

**Worked example, Llama-3-8B:** d=4096, f=14336, L=32, V=128256, G·D=8×128=1024
- Attention: 2×4096² + 2×4096×1024 = 33.6M + 8.4M = 41.9M
- MLP: 3×4096×14336 = 176.2M
- Per layer ≈ 218.1M, × 32 = **6.98B**
- Embeddings + lm_head: 2×128256×4096 = **1.05B**
- **Total ≈ 8.03B** ✓

```python
def llama_params(d, f, L, V, H, G, tied=False):
    D = d // H
    per_layer = 2*d*d + 2*d*G*D + 3*d*f + 2*d
    return L*per_layer + (1 if tied else 2)*V*d + d
print(llama_params(4096, 14336, 32, 128256, 32, 8) / 1e9, "B")   # ≈ 8.03
```

**FLOPs per token (forward pass) ≈ 2 × parameters** (every weight does one multiply-add), plus attention, which grows with context length: about `4 × L × d × context` FLOPs per token (QKᵀ and attention × V).

So for an 8B model: ≈ 16 GFLOPs per generated token, plus a context-dependent attention term.

---

## 2.9 Mixture of Experts (MoE)

An MoE layer replaces the single MLP with **E expert MLPs** and a **router** that sends each token to its top-k experts (often k = 2 to 8 out of 8 to 256+ experts).

```python
class MoE(nn.Module):
    def __init__(self, d, f, n_experts=8, top_k=2):
        super().__init__()
        self.router = nn.Linear(d, n_experts, bias=False)
        self.experts = nn.ModuleList(
            nn.Sequential(nn.Linear(d, f, bias=False), nn.SiLU(), nn.Linear(f, d, bias=False))
            for _ in range(n_experts))
        self.top_k = top_k

    def forward(self, x):                       # x: (T, d), tokens flattened
        logits = self.router(x)                  # (T, E)
        weights, idx = logits.topk(self.top_k, dim=-1)
        weights = weights.softmax(dim=-1)
        out = torch.zeros_like(x)
        for e, expert in enumerate(self.experts):
            token_ids, slot = (idx == e).nonzero(as_tuple=True)
            if token_ids.numel():
                out[token_ids] += weights[token_ids, slot, None] * expert(x[token_ids])
        return out
```

**Inference consequences:**
- **Memory scales with total parameters** (all experts must be loaded), but **compute per token scales with active parameters**. A model with hundreds of billions of total parameters may activate only tens of billions per token.
- At **small batch**, each token touches different experts, so you pay to load many experts' weights while doing little math, which makes MoE decode memory-bound.
- At **large batch**, every expert gets enough tokens to be efficient. That is why MoE models shine in high-throughput serving with **expert parallelism** (Part 7.4).
- **Load imbalance:** popular experts become hot spots. Production systems use load-balancing techniques and sometimes replicate hot experts.
- Real kernels use **grouped GEMMs** (fused MoE kernels) rather than the Python loop above.

---

## 2.10 Sampling and the Generation Loop

The model outputs **logits** (unnormalized scores over the vocabulary). Sampling turns them into the next token.

| Method | What it does |
|---|---|
| Greedy | Always pick the highest-probability token (deterministic) |
| Temperature T | Divide logits by T. T<1 is sharper, T>1 is more random |
| Top-k | Keep only the k most likely tokens |
| Top-p (nucleus) | Keep the smallest set whose probabilities sum to ≥ p |
| Min-p | Keep tokens with probability ≥ min_p × max probability |
| Repetition / presence / frequency penalties | Down-weight tokens already generated |

```python
def sample(logits, temperature=1.0, top_k=0, top_p=1.0, min_p=0.0):
    # logits: (B, vocab)
    if temperature == 0:
        return logits.argmax(dim=-1)
    logits = logits / temperature
    if top_k > 0:
        kth = torch.topk(logits, top_k, dim=-1).values[:, -1, None]
        logits = logits.masked_fill(logits < kth, float("-inf"))
    probs = logits.softmax(dim=-1)
    if min_p > 0:
        probs = probs.masked_fill(probs < min_p * probs.max(dim=-1, keepdim=True).values, 0)
    if top_p < 1.0:
        sp, si = probs.sort(dim=-1, descending=True)
        cum = sp.cumsum(dim=-1)
        sp = sp.masked_fill(cum - sp > top_p, 0)          # keep tokens until we pass top_p
        probs = torch.zeros_like(probs).scatter(-1, si, sp)
    probs = probs / probs.sum(dim=-1, keepdim=True)
    return torch.multinomial(probs, 1).squeeze(-1)
```

### The naive generation loop (no KV cache)
```python
@torch.no_grad()
def generate_naive(model, ids, max_new=50):
    for _ in range(max_new):
        logits = model(ids)                         # recomputes the WHOLE sequence every step
        nxt = sample(logits[:, -1], temperature=0)
        ids = torch.cat([ids, nxt[:, None]], dim=1)
    return ids
```
This is **O(n²)** in total work: step 1000 reprocesses all 1000 tokens. Part 3 fixes this with the KV cache.

### Part 2 Self-Check
- [ ] Write the shapes of Q, K, V and the scores for batch B, sequence S, heads H, KV heads G, head dim D.
- [ ] Why does GQA cut memory but barely affect quality?
- [ ] Count Llama-3-70B's parameters by hand (≈ 70.6B).
- [ ] Why is memory set by total parameters but compute by active parameters in MoE?
- [ ] Your from-scratch model matches Hugging Face logits.


---

# PART 3 — LLM INFERENCE FUNDAMENTALS

This part is the core mental model of the whole field. Learn it until you can explain it at a whiteboard.

## 3.1 Prefill vs Decode

Generating a response happens in two very different phases.

| | **Prefill** | **Decode** |
|---|---|---|
| What happens | The whole prompt is processed in **one** forward pass | Tokens are generated **one at a time**, one forward pass each |
| Tokens per forward pass | Hundreds to hundreds of thousands | 1 per sequence |
| Hardware bottleneck | **Compute** (large matrix-matrix multiplies) | **Memory bandwidth** (all weights re-read to make one token) |
| Latency metric | **TTFT**, time to first token | **TPOT / ITL**, time per output token |
| Gets slower with | Longer prompts (roughly linear, plus quadratic attention) | Bigger models, longer context (KV reads), larger batches |

**Intuition:** in decode, the GPU has to stream the entire model from memory (16 GB for an 8B model in BF16) just to produce **one** token per sequence. The math units mostly sit idle waiting for data. Batching many sequences together lets one weight load serve many tokens. That single idea drives most of inference engineering.

---

## 3.2 The KV Cache

### Why it exists
When generating token *t*, attention needs K and V for all tokens *1…t*. Those K and V values never change once computed (the model is causal), so we **compute them once and store them**. Each decode step then only computes Q, K, V for the **one new token** and reads the cached K and V for the rest.

### Implementation using the Part 2 model
```python
# generate_cached.py
import torch, time
from transformers import AutoModelForCausalLM, AutoTokenizer
from llama_scratch import Llama, Config, KVCache

name = "TinyLlama/TinyLlama-1.1B-Chat-v1.0"
dev, dt = "cuda", torch.bfloat16
hf = AutoModelForCausalLM.from_pretrained(name, torch_dtype=dt)
tok = AutoTokenizer.from_pretrained(name)
model = Llama(Config()).to(dev, dt).eval()
model.load_state_dict({k.removeprefix("model."): v for k, v in hf.state_dict().items()}, strict=False)
del hf

@torch.no_grad()
def generate_cached(ids, max_new=200):
    B, S = ids.shape
    cache = KVCache(model.cfg, B, S + max_new, dev, dt)
    logits = model(ids, cache, start=0)             # PREFILL: whole prompt, fills the cache
    nxt = logits[:, -1].argmax(-1, keepdim=True)
    out = [nxt]
    for pos in range(S, S + max_new - 1):           # DECODE: 1 token per step
        logits = model(nxt, cache, start=pos)
        nxt = logits[:, -1].argmax(-1, keepdim=True)
        out.append(nxt)
    return torch.cat(out, dim=1)

@torch.no_grad()
def generate_naive(ids, max_new=200):
    for _ in range(max_new):
        nxt = model(ids)[:, -1].argmax(-1, keepdim=True)
        ids = torch.cat([ids, nxt], dim=1)
    return ids

ids = tok("Write a story about a GPU:", return_tensors="pt").input_ids.to(dev)
for fn in (generate_naive, generate_cached):
    torch.cuda.synchronize(); t0 = time.perf_counter()
    fn(ids, 200); torch.cuda.synchronize()
    print(fn.__name__, f"{200 / (time.perf_counter() - t0):.1f} tok/s")
```
You should see a large speedup, and the gap grows with sequence length.

### The KV cache size formula (memorize this)

```
KV bytes per token = 2 × num_layers × num_kv_heads × head_dim × bytes_per_element
                     ↑ K and V
```

| Model | Layers | KV heads | head_dim | KV per token (BF16) | 8K tokens | 128K tokens |
|---|---|---|---|---|---|---|
| TinyLlama-1.1B | 22 | 4 | 64 | 22 KiB | 176 MiB | 2.75 GiB |
| Llama-3-8B | 32 | 8 | 128 | **128 KiB** | 1 GiB | 16 GiB |
| Llama-3-70B | 80 | 8 | 128 | **320 KiB** | 2.5 GiB | 40 GiB |
| Same 70B with MHA (64 KV heads) | 80 | 64 | 128 | 2.5 MiB | 20 GiB | 320 GiB |

```python
def kv_bytes_per_token(layers, kv_heads, head_dim, bytes_per_el=2):
    return 2 * layers * kv_heads * head_dim * bytes_per_el
print(kv_bytes_per_token(32, 8, 128) / 1024, "KiB")    # 128.0
```

**Key insight:** for long contexts and many users, the **KV cache, not the weights, decides how many requests fit on a GPU.**

---

## 3.3 Memory Math for Deployments

```
Total GPU memory ≈ weights + KV cache + activations/workspace + framework overhead (CUDA context, CUDA graphs)
```

- **Weights** = parameters × bytes per parameter
- **KV cache** = KV bytes per token × total tokens held by all active sequences
- **Activations**: temporary buffers, which peak during long prefills (chunked prefill limits this)
- **Overhead**: typically 1–4 GB (CUDA context, NCCL buffers, CUDA graphs)

Engines such as vLLM take a fraction of GPU memory (`--gpu-memory-utilization`, default about 0.9), load the weights, profile peak activation memory, and give **everything left to the KV cache.**

### Worked example: how many users fit?
**Llama-3-8B in BF16 on one 80 GB H100, each conversation uses 8K tokens.**
1. Usable memory: 80 × 0.9 = 72 GB
2. Weights: 8.03B × 2 = 16 GB
3. Overhead and activations: about 4 GB
4. KV budget: 72 − 16 − 4 ≈ 52 GB
5. One conversation: 8,192 × 128 KiB = 1 GiB ≈ 1.07 GB
6. **≈ 48 concurrent 8K-token conversations**

Now apply optimizations:
- **FP8 KV cache** (1 byte instead of 2): about 96 conversations
- **FP8 weights** (8 GB instead of 16): about 60 more GB for KV, so with an FP8 KV cache too, roughly 110 conversations

That is more than twice the capacity on the same hardware, which is why quantization is so valuable.

```python
def max_concurrent(gpu_gb, util, weight_gb, overhead_gb, kv_per_tok_bytes, tokens_per_req):
    kv_budget = (gpu_gb * util - weight_gb - overhead_gb) * 1e9
    return int(kv_budget // (kv_per_tok_bytes * tokens_per_req))

kv = kv_bytes_per_token(32, 8, 128, 2)
print(max_concurrent(80, 0.9, 16, 4, kv, 8192))       # 48
print(max_concurrent(80, 0.9, 8, 4, kv / 2, 8192))    # 111 (FP8 weights + FP8 KV)
```

**Exercise 3.3:** build a small CLI or web calculator: model config + GPU + dtype + context + concurrency → fits or not, and the max users. This is a good first portfolio item.

---

## 3.4 Performance Metrics

| Metric | Definition | Typical target (chat) |
|---|---|---|
| **TTFT** | Time from request arrival to the first output token. Includes queueing plus prefill | p99 < 0.5–2 s |
| **TPOT / ITL** | Average time between output tokens (decode speed) | 20–50 ms (≈ 20–50 tokens/s per user) |
| **E2E latency** | TTFT + TPOT × (output tokens − 1) | Depends on output length |
| **Throughput** | Total tokens/s across all requests (report input and output separately) | Maximize |
| **RPS / QPS** | Requests per second handled | Maximize |
| **Goodput** | Throughput counting only requests that meet **all** SLOs | The number that matters |
| **Percentiles** | p50, p90, p99, p99.9 | Always report p50 and p99 |

**Rules:**
1. **Never report only the mean.** Latency distributions have long tails; users notice p99.
2. **State the workload:** input length, output length, concurrency or request rate, and model and hardware. A number without its workload is meaningless.
3. **Distinguish closed-loop** (fixed concurrency: a new request starts when one finishes) from **open-loop** (requests arrive at a fixed rate, usually Poisson). Open-loop shows queueing behavior honestly.

---

## 3.5 Latency vs Throughput, and Little's Law

### The fundamental trade-off
- Bigger batch → each forward pass serves more tokens → **higher throughput and lower cost per token**
- Bigger batch → each forward pass takes longer and requests may queue → **higher per-user latency**

Typical shape when you increase concurrency on one GPU:

```
throughput ▲                          ________ (saturates: compute-bound)
           │                    _____/
           │              _____/
           │        _____/
           │   ____/
           │__/
           └──────────────────────────────────► concurrency
TPOT       ▲                                 /
           │                              __/
           │________________________ ____/     (rises slowly, then sharply)
           └──────────────────────────────────► concurrency
```

Your job is to find the **knee**: the highest throughput that still meets the latency SLO.

### Little's Law
```
L = λ × W
average concurrency = arrival rate × average time in system
```
Example: 20 requests/s arriving, each takes 6 s end to end, so on average 120 requests are in flight. Use this to sanity-check benchmarks and to size systems.

### Cost per token
```
$ per 1M tokens = GPU $ per hour ÷ (tokens per second × 3600) × 1,000,000
```
H100 at $2.50 per hour producing 3,000 output tokens/s: 10.8M tokens/hour, so **$0.23 per 1M tokens**.

---

## 3.6 Structured Output and Constrained Decoding

Production applications (tool calls, agents, data extraction) need output that **always** parses as valid JSON or matches a schema.

**How it works:** at each decode step, a grammar engine computes which tokens are allowed next (given the JSON schema, regex or grammar) and sets the logits of all other tokens to −∞ before sampling.

```python
def constrained_step(logits, allowed_token_ids):
    mask = torch.full_like(logits, float("-inf"))
    mask[..., allowed_token_ids] = 0
    return logits + mask
```

Libraries: **xgrammar** (default in vLLM and SGLang), **llguidance**, **Outlines**. The hard engineering problem is making the "allowed tokens" computation fast enough (microseconds per step) to run on the CPU while the GPU computes the forward pass, which these libraries do with precompiled automata and token-mask caching.

```bash
# vLLM: guided JSON via the OpenAI API (field names change between versions; check the docs)
curl localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "Qwen/Qwen2.5-1.5B-Instruct",
  "messages": [{"role":"user","content":"Give me a person as JSON"}],
  "response_format": {"type":"json_schema","json_schema":{"name":"person","schema":{
     "type":"object","properties":{"name":{"type":"string"},"age":{"type":"integer"}},
     "required":["name","age"]}}}
}'
```

---

## 3.7 The OpenAI-Compatible API and Chat Templates

The OpenAI API format is the de facto standard. vLLM, SGLang, TensorRT-LLM (`trtllm-serve`), llama.cpp server and most providers implement it.

| Endpoint | Purpose |
|---|---|
| `POST /v1/chat/completions` | Chat (messages in, message out), streaming via SSE |
| `POST /v1/completions` | Raw text completion |
| `POST /v1/embeddings` | Embedding vectors |
| `GET /v1/models` | List models |

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
stream = client.chat.completions.create(
    model="Qwen/Qwen2.5-1.5B-Instruct",
    messages=[{"role": "user", "content": "Explain the KV cache in one paragraph."}],
    max_tokens=200, temperature=0.7, stream=True)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

### Chat templates
The server converts `messages` into a single prompt string using the model's **Jinja chat template** (stored in `tokenizer_config.json`):

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-1.5B-Instruct")
print(tok.apply_chat_template(
    [{"role": "system", "content": "You are helpful."},
     {"role": "user", "content": "Hi"}],
    tokenize=False, add_generation_prompt=True))
```
A wrong template is one of the most common causes of "the model is much dumber on our server than in the demo."

---

## 3.8 Tutorial: Write Your Own Benchmark Client

Engines ship benchmark tools (Part 6), but writing your own teaches you what the numbers mean.

```python
# bench.py   usage: python bench.py --concurrency 16 --num 200
import asyncio, time, argparse, statistics as st, random
from openai import AsyncOpenAI

p = argparse.ArgumentParser()
p.add_argument("--url", default="http://localhost:8000/v1")
p.add_argument("--model", default="Qwen/Qwen2.5-1.5B-Instruct")
p.add_argument("--concurrency", type=int, default=16)
p.add_argument("--num", type=int, default=200)
p.add_argument("--input-words", type=int, default=500)
p.add_argument("--max-tokens", type=int, default=256)
args = p.parse_args()

client = AsyncOpenAI(base_url=args.url, api_key="EMPTY")
WORDS = "the quick brown fox jumps over a lazy dog while engineers profile kernels".split()

async def one_request():
    prompt = " ".join(random.choices(WORDS, k=args.input_words))   # random text defeats prefix caching
    t0 = time.perf_counter(); ttft = None; n = 0; usage = None
    stream = await client.chat.completions.create(
        model=args.model, messages=[{"role": "user", "content": prompt}],
        max_tokens=args.max_tokens, temperature=0, stream=True,
        stream_options={"include_usage": True},
        extra_body={"ignore_eos": True})          # vLLM-specific: force exactly max_tokens outputs
    async for ch in stream:
        if ch.usage: usage = ch.usage
        if ch.choices and ch.choices[0].delta.content:
            n += 1
            if ttft is None: ttft = time.perf_counter() - t0
    e2e = time.perf_counter() - t0
    out_toks = usage.completion_tokens if usage else n
    tpot = (e2e - ttft) / max(out_toks - 1, 1)
    return ttft, tpot, e2e, out_toks

async def main():
    sem = asyncio.Semaphore(args.concurrency)
    async def guarded():
        async with sem: return await one_request()
    t0 = time.perf_counter()
    res = await asyncio.gather(*(guarded() for _ in range(args.num)))
    wall = time.perf_counter() - t0
    ttft = sorted(r[0] for r in res); tpot = sorted(r[1] for r in res)
    pct = lambda xs, q: xs[min(int(q * len(xs)), len(xs) - 1)]
    print(f"concurrency={args.concurrency}")
    print(f"TTFT  p50={pct(ttft,.5)*1e3:.0f}ms  p99={pct(ttft,.99)*1e3:.0f}ms")
    print(f"TPOT  p50={pct(tpot,.5)*1e3:.1f}ms  p99={pct(tpot,.99)*1e3:.1f}ms")
    print(f"output throughput = {sum(r[3] for r in res)/wall:.0f} tok/s, RPS = {args.num/wall:.2f}")

asyncio.run(main())
```

Start a server (`vllm serve Qwen/Qwen2.5-1.5B-Instruct`) and run concurrency 1, 4, 16, 64 and 256. Plot TTFT p99, TPOT p50 and throughput against concurrency. **Find the knee.**

### Part 3 Self-Check
- [ ] Why is decode memory-bound? Explain it with numbers for an 8B model on an H100.
- [ ] Compute the KV cache for Llama-3-70B with 32 users at 8K context (≈ 80 GiB in BF16).
- [ ] A user says "the first token is slow, then it's fast." What are the likely causes?
- [ ] What is goodput, and why is it better than throughput?
- [ ] Use Little's Law: 50 RPS at 4 s latency means what concurrency?


---

# PART 4 — GPU ARCHITECTURE AND PERFORMANCE ENGINEERING

This part separates people who **use** inference tools from people who can **make them faster.**

## 4.1 How a GPU Works

A CPU has a few powerful cores optimized for low latency on one task. A GPU has **thousands of simple cores** optimized for throughput on many identical tasks.

```
GPU (e.g., H100 SXM: 132 SMs)
├── SM (Streaming Multiprocessor) × 132
│   ├── 4 warp schedulers
│   ├── CUDA cores (FP32/INT32 units)
│   ├── Tensor Cores (matrix-multiply units, the source of most FLOPs)
│   ├── Register file (very fast, per thread)
│   └── Shared memory / L1 cache (≈ 228 KB, shared within a thread block)
├── L2 cache (≈ 50 MB, shared by all SMs)
└── HBM (80 GB, ≈ 3.35 TB/s)  ← where weights and the KV cache live
```

### The execution model
- **Thread**: runs your kernel code on one element (or a few).
- **Warp**: 32 threads that execute **the same instruction together** (SIMT). If threads in a warp take different branches, the branches run one after another (*warp divergence*).
- **Thread block** (CTA): up to 1024 threads, all on one SM, able to share **shared memory** and synchronize with `__syncthreads()`.
- **Grid**: all the blocks of one kernel launch, spread across SMs.
- **Occupancy**: how many warps are active per SM. More warps help hide memory latency, but each warp uses registers and shared memory, which limits how many fit.

### Tensor Cores
Specialized units that do small matrix multiplies (for example 16×16 tiles) in a single operation. Almost all LLM FLOPs come from them. Each GPU generation adds lower-precision support:

| Generation | Example GPUs | New Tensor Core formats |
|---|---|---|
| Ampere | A100, A10, RTX 30xx | TF32, BF16, INT8, 2:4 sparsity |
| Ada | L4, L40S, RTX 40xx | FP8 |
| Hopper | H100, H200 | FP8, TMA, warp-group MMA (wgmma) |
| Blackwell | B200, GB200, B300/GB300, RTX 50xx | FP4 (NVFP4, MXFP4), 5th-gen Tensor Cores |

---

## 4.2 The Memory Hierarchy

| Level | Size (H100, approx.) | Bandwidth / latency | Scope |
|---|---|---|---|
| Registers | 256 KB per SM | Fastest | Per thread |
| Shared memory / L1 | up to ≈ 228 KB per SM | ≈ 20–30 cycles | Per block |
| L2 cache | ≈ 50 MB | ≈ 200 cycles | Whole GPU |
| **HBM** | 80 GB | **≈ 3.35 TB/s**, ≈ 400–800 cycles | Whole GPU |
| Host RAM over PCIe Gen5 | Hundreds of GB | ≈ 64 GB/s per direction | Across the bus |
| Another GPU over NVLink (Hopper) | — | ≈ 900 GB/s total per GPU | Within the node |
| Another node over InfiniBand | — | ≈ 50 GB/s per 400 Gb/s port | Across the cluster |

**The golden rule of GPU performance:** move data from HBM as few times as possible, and do as much math as possible on each byte once it is in registers or shared memory. Almost every inference optimization (FlashAttention, kernel fusion, quantization, batching) is an application of this rule.

---

## 4.3 The Roofline Model

The single most useful mental tool in performance engineering.

**Arithmetic intensity (AI)** = FLOPs performed ÷ bytes moved from memory.

```
attainable FLOP/s = min( peak FLOP/s ,  AI × peak memory bandwidth )
```

```
FLOP/s ▲
 peak  │                 ______________________  ← compute roof
       │               /
       │             /   compute-bound region →
       │           /
       │         /  ← memory roof (slope = bandwidth)
       │       /
       │     /   ← memory-bound region
       └─────────┼───────────────────────────► arithmetic intensity (FLOPs/byte)
             ridge point = peak FLOPs / bandwidth
```

**H100 SXM ridge point (BF16 dense):** ≈ 989 TFLOPS ÷ 3.35 TB/s ≈ **295 FLOPs per byte.**

### Applying it to LLM layers
A linear layer with batch B (tokens), weight matrix `d_in × d_out` in BF16 (2 bytes):
- FLOPs = `2 × B × d_in × d_out`
- Bytes ≈ `2 × d_in × d_out` (weights dominate when B is small)
- **AI ≈ B**

| Situation | Tokens per weight load | AI | Regime |
|---|---|---|---|
| Decode, batch 1 | 1 | ≈ 1 | Heavily memory-bound (≈ 0.3% of peak FLOPs possible) |
| Decode, batch 64 | 64 | ≈ 64 | Still memory-bound |
| Decode, batch ≈ 300 | 300 | ≈ 300 | Near the ridge |
| Prefill, 2,000-token prompt | 2,000 | ≈ 2,000 | Compute-bound |

With FP8 weights (1 byte), the AI doubles for the same batch, so you hit the compute roof at about half the batch size.

**Consequences:**
1. **Batch-1 decode speed limit** ≈ bandwidth ÷ model size. An 8B BF16 model on an H100 manages at most 3.35 TB/s ÷ 16 GB ≈ **210 tokens/s**, regardless of FLOPs. In practice you get 60–80% of this.
2. **Batching is nearly free** until you reach the ridge: going from batch 1 to batch 32 barely changes step time, so throughput rises about 32×.
3. **Quantizing weights speeds up decode** because there are fewer bytes to move, even if the math is no faster.
4. **Attention during decode** reads the KV cache, which is per-sequence (not shared across the batch), so its AI stays low no matter the batch size. Long contexts make decode more memory-bound.

```python
def roofline(peak_tflops, bw_tbs, ai):
    return min(peak_tflops, ai * bw_tbs)          # TFLOPS achievable

for B in [1, 8, 64, 256, 1024]:
    print(f"batch {B:5d}: {roofline(989, 3.35, B):7.1f} TFLOPS attainable")
```

**Exercise 4.3:** take your Part 3 vLLM benchmark at concurrency 1. Compute the theoretical tokens/s ceiling (bandwidth ÷ weight bytes) and the percentage you achieved.

---

## 4.4 CUDA Programming Tutorial

We use PyTorch's `load_inline` so you can write CUDA and call it from Python without build files.

### 4.4.1 Kernel 1: vector add
```python
# cuda_vecadd.py
import torch
from torch.utils.cpp_extension import load_inline

cuda_src = r"""
__global__ void vec_add_kernel(const float* a, const float* b, float* c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;   // global thread index
    if (i < n) c[i] = a[i] + b[i];                     // bounds check!
}
torch::Tensor vec_add(torch::Tensor a, torch::Tensor b) {
    auto c = torch::empty_like(a);
    int n = a.numel();
    int threads = 256;
    int blocks = (n + threads - 1) / threads;
    vec_add_kernel<<<blocks, threads>>>(a.data_ptr<float>(), b.data_ptr<float>(), c.data_ptr<float>(), n);
    return c;
}
"""
cpp_src = "torch::Tensor vec_add(torch::Tensor a, torch::Tensor b);"
mod = load_inline("vecadd", cpp_sources=cpp_src, cuda_sources=cuda_src, functions=["vec_add"])

a = torch.randn(10_000_000, device="cuda"); b = torch.randn_like(a)
assert torch.allclose(mod.vec_add(a, b), a + b)

# measure achieved bandwidth: 3 arrays × 4 bytes × n
import triton.testing
ms = triton.testing.do_bench(lambda: mod.vec_add(a, b))
print(f"{3 * 4 * a.numel() / (ms / 1e3) / 1e9:.0f} GB/s")   # compare with your GPU's peak bandwidth
```

**Concepts learned:** grid and block indexing, bounds checks, and the fact that this kernel is purely memory-bound (1 FLOP per 12 bytes), so the only metric that matters is GB/s.

### 4.4.2 Kernel 2: row-wise softmax with a shared-memory reduction
```python
cuda_src = r"""
__global__ void softmax_kernel(const float* x, float* y, int cols) {
    extern __shared__ float smem[];
    int row = blockIdx.x, tid = threadIdx.x;
    const float* xr = x + (long)row * cols;
    float* yr = y + (long)row * cols;

    // 1) row max (each thread scans a strided slice, then tree reduction)
    float m = -INFINITY;
    for (int i = tid; i < cols; i += blockDim.x) m = fmaxf(m, xr[i]);
    smem[tid] = m; __syncthreads();
    for (int s = blockDim.x / 2; s > 0; s >>= 1) {
        if (tid < s) smem[tid] = fmaxf(smem[tid], smem[tid + s]);
        __syncthreads();
    }
    m = smem[0]; __syncthreads();

    // 2) sum of exp
    float sum = 0.f;
    for (int i = tid; i < cols; i += blockDim.x) sum += expf(xr[i] - m);
    smem[tid] = sum; __syncthreads();
    for (int s = blockDim.x / 2; s > 0; s >>= 1) {
        if (tid < s) smem[tid] += smem[tid + s];
        __syncthreads();
    }
    sum = smem[0];

    // 3) normalize
    for (int i = tid; i < cols; i += blockDim.x) yr[i] = expf(xr[i] - m) / sum;
}
torch::Tensor softmax(torch::Tensor x) {
    auto y = torch::empty_like(x);
    int rows = x.size(0), cols = x.size(1), threads = 256;   // threads must be a power of 2
    softmax_kernel<<<rows, threads, threads * sizeof(float)>>>(x.data_ptr<float>(), y.data_ptr<float>(), cols);
    return y;
}
"""
mod = load_inline("softmax_cuda", cpp_sources="torch::Tensor softmax(torch::Tensor x);",
                  cuda_sources=cuda_src, functions=["softmax"])
x = torch.randn(4096, 8192, device="cuda")
assert torch.allclose(mod.softmax(x), torch.softmax(x, -1), atol=1e-6)
```

**Concepts learned:** one block per row, strided loops, shared-memory tree reductions, `__syncthreads()`. **Improvements to try:** warp-level reductions with `__shfl_down_sync` (no shared memory needed for the last 32 values), vectorized `float4` loads, and the *online softmax* that computes max and sum in one pass (Part 5.5).

### 4.4.3 Kernel 3: tiled matrix multiply
The naive matmul reads each element of A and B from HBM many times. **Tiling** loads a tile into shared memory once and reuses it for every thread in the block.

```python
cuda_src = r"""
#define TILE 32
__global__ void matmul_tiled(const float* A, const float* B, float* C, int M, int N, int K) {
    __shared__ float As[TILE][TILE];
    __shared__ float Bs[TILE][TILE];
    int row = blockIdx.y * TILE + threadIdx.y;
    int col = blockIdx.x * TILE + threadIdx.x;
    float acc = 0.f;
    for (int t = 0; t < (K + TILE - 1) / TILE; ++t) {
        int ak = t * TILE + threadIdx.x, bk = t * TILE + threadIdx.y;
        As[threadIdx.y][threadIdx.x] = (row < M && ak < K) ? A[row * K + ak] : 0.f;
        Bs[threadIdx.y][threadIdx.x] = (col < N && bk < K) ? B[bk * N + col] : 0.f;
        __syncthreads();
        #pragma unroll
        for (int k = 0; k < TILE; ++k) acc += As[threadIdx.y][k] * Bs[k][threadIdx.x];
        __syncthreads();
    }
    if (row < M && col < N) C[row * N + col] = acc;
}
torch::Tensor matmul(torch::Tensor A, torch::Tensor B) {
    int M = A.size(0), K = A.size(1), N = B.size(1);
    auto C = torch::zeros({M, N}, A.options());
    dim3 threads(TILE, TILE), blocks((N + TILE - 1) / TILE, (M + TILE - 1) / TILE);
    matmul_tiled<<<blocks, threads>>>(A.data_ptr<float>(), B.data_ptr<float>(), C.data_ptr<float>(), M, N, K);
    return C;
}
"""
mod = load_inline("mm_tiled", cpp_sources="torch::Tensor matmul(torch::Tensor A, torch::Tensor B);",
                  cuda_sources=cuda_src, functions=["matmul"])
A = torch.randn(4096, 4096, device="cuda"); B = torch.randn(4096, 4096, device="cuda")
assert torch.allclose(mod.matmul(A, B), A @ B, atol=1e-2)
import triton.testing
for name, fn in [("tiled", lambda: mod.matmul(A, B)), ("cuBLAS fp32", lambda: A @ B)]:
    ms = triton.testing.do_bench(fn)
    print(name, f"{2 * 4096**3 / (ms / 1e3) / 1e12:.1f} TFLOPS")
```

Your tiled kernel will reach a small fraction of cuBLAS. Closing the gap teaches you GPU optimization: register tiling (each thread computes several outputs), vectorized loads, double buffering, avoiding shared-memory bank conflicts, and finally Tensor Cores (WMMA or `mma` instructions, or libraries such as CUTLASS/CuTe). Simon Boehm's blog post "How to Optimize a CUDA Matmul Kernel" walks through every step.

### 4.4.4 Other CUDA concepts to learn
- **Memory coalescing:** consecutive threads should access consecutive addresses, so a warp's loads combine into a few large transactions.
- **Bank conflicts:** shared memory has 32 banks. Threads in a warp hitting the same bank are serialized. Padding arrays (`[TILE][TILE+1]`) is a common fix.
- **Streams and events:** overlap compute with data transfers, and time things accurately.
- **Pinned (page-locked) host memory:** needed for fast asynchronous CPU↔GPU copies (KV cache offloading uses this).
- **Atomics:** for scatter-add operations such as MoE combine.

---

## 4.5 Triton Programming Tutorial

**Triton** (from OpenAI) lets you write GPU kernels in Python at the **block level**. You describe what one program instance does with a block of data, and the compiler handles threads, coalescing and shared memory. vLLM, SGLang and `torch.compile` use Triton heavily.

### 4.5.1 Fused softmax
```python
import torch, triton, triton.language as tl

@triton.jit
def softmax_kernel(y_ptr, x_ptr, x_stride, y_stride, n_cols, BLOCK: tl.constexpr):
    row = tl.program_id(0)                               # one program per row
    offs = tl.arange(0, BLOCK)
    mask = offs < n_cols
    x = tl.load(x_ptr + row * x_stride + offs, mask=mask, other=-float("inf"))
    x = x - tl.max(x, axis=0)
    num = tl.exp(x)
    y = num / tl.sum(num, axis=0)
    tl.store(y_ptr + row * y_stride + offs, y, mask=mask)

def triton_softmax(x):
    rows, cols = x.shape
    y = torch.empty_like(x)
    softmax_kernel[(rows,)](y, x, x.stride(0), y.stride(0), cols, BLOCK=triton.next_power_of_2(cols))
    return y

x = torch.randn(4096, 4096, device="cuda")
assert torch.allclose(triton_softmax(x), torch.softmax(x, -1), atol=1e-6)
for name, fn in [("triton", lambda: triton_softmax(x)), ("torch", lambda: torch.softmax(x, -1))]:
    ms = triton.testing.do_bench(fn)
    print(name, f"{2 * x.numel() * 4 / (ms / 1e3) / 1e9:.0f} GB/s")
```
It reads each row **once** and writes it **once**. A naive multi-op PyTorch implementation (max, subtract, exp, sum, divide) would read and write the data several times.

### 4.5.2 Fused RMSNorm
```python
@triton.jit
def rmsnorm_kernel(x_ptr, w_ptr, y_ptr, stride, N, eps, BLOCK: tl.constexpr):
    row = tl.program_id(0)
    offs = tl.arange(0, BLOCK)
    mask = offs < N
    x = tl.load(x_ptr + row * stride + offs, mask=mask, other=0.0).to(tl.float32)
    rstd = tl.rsqrt(tl.sum(x * x, axis=0) / N + eps)
    w = tl.load(w_ptr + offs, mask=mask, other=0.0).to(tl.float32)
    tl.store(y_ptr + row * stride + offs, (x * rstd * w).to(y_ptr.dtype.element_ty), mask=mask)

def triton_rmsnorm(x, w, eps=1e-5):
    x2 = x.reshape(-1, x.shape[-1]).contiguous()
    y = torch.empty_like(x2)
    rmsnorm_kernel[(x2.shape[0],)](x2, w, y, x2.stride(0), x2.shape[1], eps,
                                   BLOCK=triton.next_power_of_2(x2.shape[1]))
    return y.view_as(x)

x = torch.randn(8, 512, 4096, device="cuda", dtype=torch.bfloat16)
w = torch.randn(4096, device="cuda", dtype=torch.bfloat16)
ref = (x.float() * torch.rsqrt(x.float().pow(2).mean(-1, keepdim=True) + 1e-5) * w.float()).to(x.dtype)
print((triton_rmsnorm(x, w) - ref).abs().max())
```

**Exercise 4.5:** write a fused "residual add + RMSNorm" kernel (`h = x + residual; y = rmsnorm(h)`, returning both). This exact fusion appears in every production engine.

**Next steps in Triton:** the official tutorials on matmul with autotuning (`@triton.autotune`), FlashAttention, and layer norm.

### Other kernel tools to recognize
- **CUTLASS / CuTe** (C++ templates for high-performance GEMMs) and **CuTe DSL** (Python)
- **ThunderKittens**, **TileLang**: tile-based kernel DSLs
- **FlashInfer**: an attention kernel library used by vLLM and SGLang
- **DeepGEMM**: FP8 GEMMs from DeepSeek
- AMD: **HIP** (CUDA-like), **Composable Kernel**, and Triton (which also targets AMD)

---

## 4.6 CUDA Graphs and Launch Overhead

Each kernel launch costs several microseconds of CPU time. A decode step of a 32-layer model may launch hundreds of kernels, each finishing in a few microseconds at small batch. **The GPU sits idle waiting for the CPU.**

**CUDA Graphs** record a sequence of kernel launches once and replay them with a single launch.

```python
import torch, time
layers = [torch.nn.Linear(2048, 2048).cuda().half() for _ in range(64)]
def step(x):
    for l in layers: x = torch.relu(l(x))
    return x

static_x = torch.randn(1, 2048, device="cuda", dtype=torch.half)

# warm up on a side stream (required before capture)
s = torch.cuda.Stream(); s.wait_stream(torch.cuda.current_stream())
with torch.cuda.stream(s):
    for _ in range(3): step(static_x)
torch.cuda.current_stream().wait_stream(s)

g = torch.cuda.CUDAGraph()
with torch.cuda.graph(g):
    static_out = step(static_x)

def timeit(fn, n=200):
    torch.cuda.synchronize(); t0 = time.perf_counter()
    for _ in range(n): fn()
    torch.cuda.synchronize(); return (time.perf_counter() - t0) / n * 1e6

print(f"eager: {timeit(lambda: step(static_x)):.0f} µs")
print(f"graph: {timeit(g.replay):.0f} µs")
# To run on new data: static_x.copy_(new_x); g.replay(); result = static_out.clone()
```

**Constraints:** shapes and memory addresses are fixed at capture time. That is why engines capture **one graph per batch size** (for example 1, 2, 4, 8 … 512) and pad each real batch up to the nearest captured size. vLLM's "CUDA graph capture sizes" setting controls this. Graphs help decode greatly and prefill very little, because prefill kernels are large and long-running.

---

## 4.7 Profiling

### 4.7.1 PyTorch Profiler
```python
from torch.profiler import profile, ProfilerActivity, record_function
with profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA], record_shapes=True) as prof:
    with record_function("decode_step"):
        for _ in range(10): step(static_x)
    torch.cuda.synchronize()
print(prof.key_averages().table(sort_by="cuda_time_total", row_limit=15))
prof.export_chrome_trace("trace.json")     # open in https://ui.perfetto.dev
```

### 4.7.2 Nsight Systems: the timeline ("where is time going?")
```bash
nsys profile -t cuda,nvtx,osrt,cudnn,cublas -o decode_report --force-overwrite true \
     python generate_cached.py
nsys stats decode_report.nsys-rep          # summary tables, or open the file in the Nsight Systems GUI
```
Look for: **gaps between kernels** (CPU or launch overhead), long memory copies, NCCL kernels (communication), and which kernels dominate. Add labels to your code with `torch.cuda.nvtx.range_push("prefill")` / `range_pop()`.

### 4.7.3 Nsight Compute: one kernel in depth ("why is this kernel slow?")
```bash
ncu --set full -k regex:softmax -c 5 -o softmax_report python bench_softmax.py
```
Key sections: **Speed of Light** (% of peak compute and memory reached), **Memory Workload Analysis** (achieved bandwidth, cache hit rates), **Occupancy**, and **Warp State Statistics** (why warps are stalled).

| Question | Tool |
|---|---|
| Is the GPU idle between kernels? | Nsight Systems |
| Which kernels take the most time overall? | PyTorch Profiler or Nsight Systems |
| Is this kernel memory-bound or compute-bound? How close to peak? | Nsight Compute |
| Is communication overlapping with compute? | Nsight Systems |
| Is the GPU healthy (thermals, clocks, ECC errors)? | `nvidia-smi`, DCGM |

---

## 4.8 Benchmarking Hygiene

Wrong benchmarks are worse than none. Always:
1. **Warm up** (the first runs include compilation, autotuning and memory allocation).
2. **Synchronize** before reading the clock (`torch.cuda.synchronize()`), because CUDA calls are asynchronous. Or use CUDA events or `triton.testing.do_bench`.
3. **Repeat** many times and report the median and spread.
4. **Check clocks and power**: GPUs throttle when hot. Note the GPU model, driver and CUDA version.
5. **Isolate**: nothing else running on the GPU.
6. **Check correctness** before speed. A fast wrong kernel is worthless.
7. **Record everything**: commit hash, versions, flags and workload.

```python
start, end = torch.cuda.Event(enable_timing=True), torch.cuda.Event(enable_timing=True)
start.record(); fn(); end.record(); torch.cuda.synchronize()
print(start.elapsed_time(end), "ms")
```

---

## 4.9 The Hardware Landscape

| Accelerator | Memory | Bandwidth | Notes |
|---|---|---|---|
| NVIDIA A100 80GB | 80 GB HBM2e | ≈ 2.0 TB/s | Still widely deployed; no FP8 |
| NVIDIA L40S | 48 GB GDDR6 | ≈ 0.86 TB/s | PCIe, FP8, cheaper, good for small models |
| NVIDIA H100 SXM | 80 GB HBM3 | ≈ 3.35 TB/s | The workhorse of 2023–2025 |
| NVIDIA H200 | 141 GB HBM3e | ≈ 4.8 TB/s | H100 compute with more memory |
| NVIDIA B200 | ≈ 180–192 GB HBM3e | ≈ 8 TB/s | FP4, 2nd-gen Transformer Engine |
| NVIDIA GB200 / GB300 NVL72 | 72 GPUs in one NVLink domain | Rack-scale | Enables very large EP and TP |
| AMD MI300X | 192 GB HBM3 | ≈ 5.3 TB/s | ROCm; large memory suits big models |
| AMD MI325X / MI355X | 256 / 288 GB | ≈ 6–8 TB/s | MI355X adds FP4/FP6 |
| Google TPU (v5e, v5p, Trillium, Ironwood) | Varies | — | JAX/XLA; also served through vLLM's TPU backend |
| AWS Trainium / Inferentia | Varies | — | Neuron SDK |
| Groq, Cerebras, SambaNova and others | SRAM-heavy or wafer-scale | Very high on-chip bandwidth | Very fast decode; offered mostly as cloud APIs |
| Apple M-series | Unified memory | ≈ 100–800 GB/s | llama.cpp and MLX; local inference |

Always check vendor datasheets for exact figures, and note whether a FLOPS number assumes sparsity (marketing numbers often do, which doubles them).

### Part 4 Self-Check
- [ ] Place prefill and decode on the roofline diagram for an H100.
- [ ] What is the batch-1 decode ceiling for a 70B BF16 model on one H200?
- [ ] Why do CUDA Graphs help decode far more than prefill?
- [ ] What do Nsight Systems and Nsight Compute each tell you?
- [ ] Write a Triton kernel, verify it is correct, and report its GB/s against the hardware peak.


---

# PART 5 — MODEL-LEVEL OPTIMIZATION

Making the model itself cheaper to run: fewer bytes, fewer passes and fewer wasted FLOPs.

## 5.1 Quantization Theory

**Quantization** stores numbers in fewer bits. Fewer bits mean (a) less memory, so more room for the KV cache and bigger batches, (b) less data to move, so faster memory-bound decode, and (c) on supported hardware, faster low-precision math.

### 5.1.1 The basic recipe
```
Quantize:    q = clamp( round(w / scale) + zero_point, qmin, qmax )
Dequantize:  w ≈ (q − zero_point) × scale
```
- **Symmetric** (zero_point = 0): `scale = max|w| / qmax`. Simple and common for weights.
- **Asymmetric**: `scale = (max − min) / (qmax − qmin)`. Better for skewed data such as post-activation values.

### 5.1.2 Granularity: how many values share one scale

| Granularity | One scale per | Accuracy | Overhead |
|---|---|---|---|
| Per-tensor | Whole matrix | Lowest | Tiny |
| Per-channel | Each output row | Good | Small |
| Per-group / block | Every 32–128 values | Best | ≈ 0.25–0.5 extra bits per weight |
| Per-token (activations) | Each token's vector | Good for activations | Computed at runtime |

### 5.1.3 The outlier problem
LLM **activations** have a few channels with huge values (100× typical). With a per-tensor scale, those outliers force a large scale and crush all the small values to zero. This is why naive INT8 activation quantization fails, and why methods such as SmoothQuant and FP8 (which has an exponent, so it handles wide ranges better) exist.

### 5.1.4 Tutorial: implement quantization from scratch
```python
import torch

def quant_int8_per_channel(w):                         # w: (out, in)
    scale = w.abs().amax(dim=1, keepdim=True).clamp(min=1e-8) / 127
    q = torch.clamp(torch.round(w / scale), -128, 127).to(torch.int8)
    return q, scale

def quant_int4_group(w, group=128):                    # asymmetric, per-group
    out, inp = w.shape
    wg = w.reshape(out, inp // group, group)
    mn, mx = wg.amin(-1, keepdim=True), wg.amax(-1, keepdim=True)
    scale = ((mx - mn) / 15).clamp(min=1e-8)
    zero = torch.round(-mn / scale)
    q = torch.clamp(torch.round(wg / scale) + zero, 0, 15).to(torch.uint8)
    return q, scale, zero                               # real kernels pack 2 int4 values per byte

def dequant_int4_group(q, scale, zero, shape):
    return ((q.float() - zero) * scale).reshape(shape)

torch.manual_seed(0)
w = torch.randn(4096, 4096) * 0.02
x = torch.randn(16, 4096)
ref = x @ w.T

q8, s8 = quant_int8_per_channel(w)
y8 = x @ (q8.float() * s8).T
q4, s4, z4 = quant_int4_group(w)
y4 = x @ dequant_int4_group(q4, s4, z4, w.shape).T

rel = lambda y: ((y - ref).norm() / ref.norm()).item()
print(f"INT8 per-channel rel. error: {rel(y8):.4%}")
print(f"INT4 group-128 rel. error:   {rel(y4):.4%}")   # ≈ 1% vs ≈ 10% on random weights: why INT4 needs smarter methods (GPTQ/AWQ) and evals
print(f"memory: bf16={w.numel()*2/1e6:.1f}MB int8={w.numel()/1e6:.1f}MB int4={w.numel()/2e6:.1f}MB")
```

Now plant an outlier channel in the activations and watch per-tensor activation quantization break:
```python
x_out = x.clone(); x_out[:, 7] *= 100
s = x_out.abs().max() / 127                                  # per-tensor activation scale
xq = torch.round(x_out / s).clamp(-128, 127) * s
print("activation error with outlier:",
      ((xq - x_out).norm() / x_out.norm()).item(),
      "  error on the normal channels:",
      ((xq[:, 8:] - x_out[:, 8:]).norm() / x_out[:, 8:].norm()).item())
```

### 5.1.5 Naming scheme: `WxAy`
- **W4A16**: 4-bit weights, 16-bit activations (weights are dequantized on the fly inside the matmul). Best for **memory-bound** decode at small batch.
- **W8A8**: 8-bit weights and activations (INT8 or FP8). Uses faster 8-bit Tensor Core math, so it also helps **compute-bound** prefill and large batches.
- **W4A4 / FP4**: both 4-bit (NVFP4 or MXFP4 on Blackwell-class hardware).

---

## 5.2 Quantization in Practice

### 5.2.1 Methods you must know

| Method | Type | Key idea |
|---|---|---|
| **LLM.int8()** | W8A8 mixed | Keep outlier channels in FP16, the rest in INT8 |
| **SmoothQuant** | W8A8 INT8 | Mathematically move outlier magnitude from activations into weights (`x·W = (x/s)·(s·W)`) so both quantize well |
| **GPTQ** | W4A16 / W3 | Quantize weights column by column, using second-order (Hessian) information from calibration data to adjust the remaining weights and compensate for error |
| **AWQ** | W4A16 | Find the roughly 1% of "salient" weight channels (those with large activations) and scale them up before quantizing to protect them |
| **FP8 (E4M3)** | W8A8 | Per-tensor or per-channel scales, static or dynamic activation scales. Close to lossless for most models. The standard on Hopper and newer |
| **NVFP4 / MXFP4** | W4A4 or W4A16 | 4-bit floats with small-block scales; native on Blackwell |
| **GGUF k-quants** (Q4_K_M, Q5_K_M, Q8_0 …) | Weight-only | llama.cpp formats for CPUs, Apple silicon and consumer GPUs |
| **QAT** (quantization-aware training) | Any | Train or fine-tune with simulated quantization for the best low-bit quality; some model releases ship QAT checkpoints |

**Calibration data:** GPTQ, AWQ and static FP8 need a few hundred representative samples. Using data that matches your real traffic (code for a code model, your language for a multilingual app) improves quality.

### 5.2.2 Tutorial: quantize with llm-compressor (from the vLLM project)
```bash
pip install llmcompressor
```
```python
# quantize_fp8.py  — FP8 weights + dynamic per-token FP8 activations; no calibration data needed
from transformers import AutoModelForCausalLM, AutoTokenizer
from llmcompressor import oneshot
from llmcompressor.modifiers.quantization import QuantizationModifier

model_id = "Qwen/Qwen2.5-7B-Instruct"
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype="auto")
tok = AutoTokenizer.from_pretrained(model_id)

recipe = QuantizationModifier(targets="Linear", scheme="FP8_DYNAMIC", ignore=["lm_head"])
oneshot(model=model, recipe=recipe)

out = "Qwen2.5-7B-Instruct-FP8-Dynamic"
model.save_pretrained(out, save_compressed=True)
tok.save_pretrained(out)
```

```python
# quantize_w4a16.py  — GPTQ INT4 weights, with calibration data
from llmcompressor import oneshot
from llmcompressor.modifiers.quantization import GPTQModifier

recipe = GPTQModifier(targets="Linear", scheme="W4A16", ignore=["lm_head"])
oneshot(model="Qwen/Qwen2.5-7B-Instruct", dataset="open_platypus", recipe=recipe,
        output_dir="Qwen2.5-7B-Instruct-W4A16", max_seq_length=2048, num_calibration_samples=512)
```
The llm-compressor API evolves; check its `examples/` folder for the current recipe for each scheme (AWQ, W8A8 INT8 with SmoothQuant, NVFP4, and so on).

Serve the result: `vllm serve ./Qwen2.5-7B-Instruct-FP8-Dynamic`. vLLM detects the format from the model's config.

**Shortcuts:**
- vLLM can quantize to FP8 on the fly at load time: `vllm serve <model> --quantization fp8`
- NVIDIA **TensorRT Model Optimizer** (ModelOpt) produces FP8, INT4-AWQ and NVFP4 checkpoints for TensorRT-LLM, vLLM and SGLang
- llama.cpp:
  ```bash
  python convert_hf_to_gguf.py ./model_dir --outtype f16 --outfile model-f16.gguf
  ./llama-quantize model-f16.gguf model-Q4_K_M.gguf Q4_K_M
  ./llama-server -m model-Q4_K_M.gguf -ngl 99 --port 8080
  ```

### 5.2.3 Choosing a scheme

| Situation | Good default |
|---|---|
| Hopper/Blackwell GPU, quality-sensitive, high throughput | **FP8 W8A8** (+ FP8 KV cache) |
| Small batch, memory-limited, latency-focused | **W4A16** (AWQ or GPTQ) |
| Ampere (A100) high throughput | W8A8 INT8 (SmoothQuant) or W4A16 |
| Blackwell, maximum throughput | **NVFP4** (evaluate carefully) |
| CPU / Mac / consumer GPU | GGUF Q4_K_M or Q5_K_M |
| Model fits easily and quality is paramount | Stay in BF16 |

---

## 5.3 KV Cache Quantization

Storing the KV cache in FP8 instead of BF16 **halves its memory**, roughly doubling the number of concurrent long-context requests, and reduces the bytes read in decode attention.

```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --kv-cache-dtype fp8
```
Quality impact is usually small, but test long-context tasks. Calibrated per-layer scales (from llm-compressor or ModelOpt) do better than default scales. Research methods go further (INT4/INT2 KV, token eviction); see Part 10.

---

## 5.4 Evaluating Quality (Never Skip This)

**Every optimization that changes numerics must be evaluated.** Quantization can look fine on a few prompts while badly hurting math, code or long-context ability.

### Layers of evaluation
1. **Perplexity** on a held-out text set: cheap, catches gross breakage.
2. **Standard benchmarks** via **lm-evaluation-harness**: MMLU or MMLU-Pro (knowledge), GSM8K (math), ARC, HellaSwag, IFEval (instruction following), HumanEval (code).
3. **Your own domain evals** built from real production prompts (the most important).
4. **Distribution checks:** KL divergence between the original and optimized models' token distributions, and the token-level agreement rate.
5. **Long-context tests** (needle-in-a-haystack, RULER) when you change attention or KV handling.

```bash
pip install "lm_eval[vllm]"
lm_eval --model vllm \
  --model_args pretrained=./Qwen2.5-7B-Instruct-FP8-Dynamic,dtype=auto,gpu_memory_utilization=0.85 \
  --tasks gsm8k,arc_challenge,mmlu --batch_size auto --output_path results/fp8
```

**Report it like this:**

| Variant | GSM8K | MMLU | ARC-C | Weights | TPOT @ c=16 | Max throughput |
|---|---|---|---|---|---|---|
| BF16 | … | … | … | 15.2 GB | … | … |
| FP8 | … (Δ) | … | … | 8.1 GB | … | … |
| W4A16 | … (Δ) | … | … | 5.0 GB | … | … |

A typical acceptance rule: **recover ≥ 99% of the baseline score** on the evals you care about.

---

## 5.5 FlashAttention and Online Softmax

### The problem
Standard attention writes the full `S × S` score matrix to HBM, reads it back for the softmax, writes the probabilities, and reads them again for `× V`. For long sequences that is enormous memory traffic, even though the FLOPs are modest. **Attention was an I/O problem, not a compute problem.**

### The solution: tiling plus online softmax
FlashAttention processes K and V in blocks, keeping a **running max** and **running sum** for each query row, so the softmax can be computed incrementally **without ever materializing the full matrix**. Everything stays in fast on-chip memory.

**Online softmax reference implementation:**
```python
import torch, math

def flash_attention_reference(q, k, v, block=64):
    """q: (Sq, D), k/v: (Sk, D). Non-causal for clarity. Never builds the Sq×Sk matrix."""
    Sq, D = q.shape
    scale = 1.0 / math.sqrt(D)
    out = torch.zeros_like(q)
    m = torch.full((Sq, 1), float("-inf"))     # running max per row
    l = torch.zeros((Sq, 1))                    # running softmax denominator per row
    for j in range(0, k.shape[0], block):
        kj, vj = k[j:j + block], v[j:j + block]
        s = (q @ kj.T) * scale                  # (Sq, block) — only one tile at a time
        m_new = torch.maximum(m, s.max(dim=-1, keepdim=True).values)
        p = torch.exp(s - m_new)
        correction = torch.exp(m - m_new)       # rescale the old accumulators to the new max
        l = l * correction + p.sum(dim=-1, keepdim=True)
        out = out * correction + p @ vj
        m = m_new
    return out / l

q, k, v = torch.randn(128, 64), torch.randn(1000, 64), torch.randn(1000, 64)
ref = torch.softmax(q @ k.T / 8, dim=-1) @ v
print(torch.allclose(flash_attention_reference(q, k, v), ref, atol=1e-5))   # True
```

### Versions and related kernels
- **FlashAttention-1 (2022):** tiling and online softmax; large speedups and linear memory use.
- **FlashAttention-2 (2023):** better parallelism and work partitioning.
- **FlashAttention-3 (2024):** Hopper-specific (asynchronous TMA, warp specialization, FP8).
- Newer versions target Blackwell.
- **FlashDecoding / split-KV:** at decode there is only one query per sequence, so FlashDecoding parallelizes across the **KV sequence length** (split, then combine partial results with the same max/sum trick). This is essential for long-context decode.
- **FlashInfer:** a library of attention kernels for serving (paged KV, ragged batches, cascade attention for shared prefixes).
- **FlashMLA:** kernels for DeepSeek-style MLA.

In practice you **use** these through `F.scaled_dot_product_attention` or the engines. You should be able to **explain** them, and kernel roles will expect you to implement them, at least in Triton.

**Exercise 5.5:** add causal masking to the reference implementation (skip blocks entirely above the diagonal and mask the diagonal block). Then port it to Triton by following the official Triton FlashAttention tutorial.

---

## 5.6 Speculative Decoding

### The idea
Decode is memory-bound: verifying **5 tokens** in one forward pass costs about the same as generating **1**. So a cheap **draft** proposes *k* tokens and the big **target** model checks all of them in one pass. Accepted tokens are free speed.

**It is lossless.** With the right acceptance rule, the output distribution is exactly the target model's.

### The acceptance rule
For each draft token `t` with draft probability `q(t)` and target probability `p(t)`:
- Accept with probability `min(1, p(t) / q(t))`.
- On the first rejection, sample a replacement from the normalized `max(0, p − q)` and stop.
- If all *k* are accepted, sample one **bonus** token from the target's next distribution.

```python
import torch

def speculative_verify(p_target, q_draft, draft_tokens):
    """
    p_target: (k+1, V) target probabilities at each draft position, plus one extra position
    q_draft:  (k, V)   draft probabilities
    draft_tokens: list of k token ids proposed by the draft
    returns the tokens to append (between 1 and k+1 of them)
    """
    out = []
    for i, t in enumerate(draft_tokens):
        p, q = p_target[i, t], q_draft[i, t]
        if torch.rand(()) < torch.clamp(p / q, max=1.0):
            out.append(t)                                    # accepted
        else:
            residual = torch.clamp(p_target[i] - q_draft[i], min=0)
            out.append(torch.multinomial(residual / residual.sum(), 1).item())
            return out                                       # stop at the first rejection
    out.append(torch.multinomial(p_target[len(draft_tokens)], 1).item())   # bonus token
    return out
```

**Expected tokens per target forward pass** with acceptance rate α and draft length k:
`E = (1 − α^(k+1)) / (1 − α)`. With α = 0.8 and k = 4: E ≈ 3.4 tokens per pass.

### Types of drafts

| Method | Draft source | Notes |
|---|---|---|
| Draft model | A small model of the same family (e.g., 1B drafting for 70B) | Needs the same tokenizer |
| **N-gram / prompt lookup** | Copy continuations of n-grams found in the prompt | Free; great for summarization, code editing and RAG |
| **Medusa** | Extra prediction heads on the target model | Tree-based verification |
| **EAGLE / EAGLE-2 / EAGLE-3** | A lightweight head that predicts using the target's hidden features | Among the best acceptance rates; widely supported in vLLM, SGLang and TensorRT-LLM |
| **MTP** (multi-token prediction) | Prediction modules trained with the model (e.g., DeepSeek-V3) | Built into the checkpoint |

### When it helps (and when it doesn't)
- Helps most at **low batch sizes** (memory-bound decode with spare compute).
- Gains **shrink or turn negative at high batch sizes**, because the GPU becomes compute-bound and the rejected draft tokens become wasted compute.
- Depends heavily on **acceptance rate**, which depends on the task (code and structured text are predictable; creative writing is not).

```bash
# vLLM n-gram speculation (configuration format changes between versions; check the docs)
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config '{"method": "ngram", "num_speculative_tokens": 5, "prompt_lookup_max": 4}'
```

**Exercise 5.6:** benchmark with and without speculation at concurrency 1, 8, 32 and 128 on (a) a summarization workload and (b) open-ended chat. Plot the speedup and explain the curve.

---

## 5.7 Compilation

### 5.7.1 `torch.compile`
Traces your PyTorch code into a graph, **fuses** operations (for example RMSNorm + multiply + cast into one kernel), generates **Triton** kernels with Inductor, and can use CUDA graphs.

```python
import torch
model = model.eval()
compiled = torch.compile(model, mode="max-autotune")   # "reduce-overhead" uses CUDA graphs
with torch.no_grad():
    for _ in range(3): compiled(ids)                    # the first calls compile (slow)
```
Watch out for **recompilations** caused by changing shapes. Use `torch._dynamo.mark_dynamic` or padding. Set `TORCH_LOGS=recompiles` to see them. vLLM uses `torch.compile` internally for many models.

### 5.7.2 Other compilers and runtimes
- **TensorRT / TensorRT-LLM:** NVIDIA's optimizing compiler and runtime (layer fusion, kernel autotuning, FP8/FP4).
- **ONNX + ONNX Runtime:** portable format; still common for embedding models, classifiers and edge devices.
- **XLA** (JAX, TPUs), **Apache TVM**, **MLIR**-based stacks, **Mojo/MAX** (Modular).

---

## 5.8 Distillation, Pruning and LoRA Serving

- **Distillation:** train a smaller "student" to imitate a larger "teacher." Often the **biggest** cost win available (an 8B model that matches a 70B model on your task is about 9× cheaper). It is mostly a training task, but inference engineers often drive the decision.
- **Pruning / sparsity:** remove weights. **2:4 structured sparsity** (2 of every 4 weights are zero) has Tensor Core support. Unstructured sparsity rarely gives real speedups on GPUs.
- **Multi-LoRA serving:** serve hundreds of fine-tuned **LoRA adapters** on one base model. Requests for different adapters share a batch, and special kernels (from the S-LoRA and Punica research, now built into vLLM, SGLang and others) apply each request's adapter.
  ```bash
  vllm serve meta-llama/Llama-3.1-8B-Instruct --enable-lora \
    --lora-modules support-bot=./adapters/support sql-bot=./adapters/sql --max-loras 8
  ```
- **Prompt engineering for cost:** shorter system prompts, prompt caching and output length limits. The cheapest token is the one you never process.

### Part 5 Self-Check
- [ ] When would you choose W4A16 over FP8 W8A8, and vice versa?
- [ ] Why do activation outliers break naive INT8, and how does SmoothQuant fix this?
- [ ] Explain online softmax, and why FlashAttention is an I/O optimization.
- [ ] Prove (informally) that speculative decoding preserves the target distribution.
- [ ] Why does speculative decoding help less at high batch sizes?
- [ ] Produce a quantization bake-off table with both quality and speed columns.


---

# PART 6 — SERVING SYSTEMS AND INFERENCE ENGINES

How one server handles thousands of concurrent users efficiently.

## 6.1 Batching Strategies

| Strategy | How it works | Problem |
|---|---|---|
| **No batching** | One request at a time | GPU nearly idle in decode (AI ≈ 1) |
| **Static batching** | Wait for N requests, run them together until **all** finish | Short requests wait for the longest one, and new arrivals wait for the whole batch |
| **Dynamic batching** | Batch whatever arrives within a time window | Fine for fixed-cost models (classifiers, embeddings); still wasteful for generation |
| **Continuous batching** (iteration-level, in-flight) | **Every decode step**, finished sequences leave and new ones join | The modern standard (first described in the Orca paper, OSDI 2022) |

```
Static batching (each row is a request; ■ = working, □ = wasted slot)
R1 ■■■■■■■■■■
R2 ■■■□□□□□□□
R3 ■■■■■□□□□□     R4 must wait until the whole batch ends

Continuous batching
R1 ■■■■■■■■■■
R2 ■■■ R4 ■■■■■■■
R3 ■■■■■ R5 ■■■■■   new requests fill freed slots immediately
```

Continuous batching commonly gives **several times** more throughput than static batching for chat workloads with varied output lengths.

---

## 6.2 PagedAttention and Block Management

### The problem before vLLM
Systems reserved a **contiguous** KV buffer for each request sized to the maximum possible length. Since output length is unknown, most of that memory was wasted: internal fragmentation (reserved but unused), external fragmentation (gaps between buffers), and no sharing. The vLLM paper (SOSP 2023) reported that existing systems wasted a large share of KV memory this way.

### The solution: virtual memory for the KV cache
- Split the KV cache into fixed-size **blocks** (for example 16 tokens each).
- Each sequence has a **block table** that maps logical block *i* to a physical block anywhere in GPU memory, just like an OS page table.
- Allocate blocks **on demand** as the sequence grows. Waste is at most one partly filled block per sequence.
- Blocks can be **shared** between sequences (common prefixes, parallel sampling, beam search) with **reference counts** and copy-on-write.
- The attention kernel reads K and V by following the block table (paged attention kernels).

```
Sequence A block table: [7, 2, 9]          Physical KV blocks in GPU memory
Sequence B block table: [7, 4]             ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
                                            │  │  │A2│  │B2│  │  │A1│  │A3│
(block 7 = shared system-prompt prefix,     │  │  │  │  │  │  │  │B1│  │  │
 refcount 2)                                └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                                              0  1  2  3  4  5  6  7  8  9
```

---

## 6.3 Prefix Caching and RadixAttention

Many requests share prefixes: the same system prompt, the same few-shot examples, the earlier turns of a multi-turn chat, or the same document in RAG, and agents re-send their growing history every step. **Prefix caching** keeps the KV blocks of previous requests and reuses them, skipping that part of the prefill.

- **vLLM (automatic prefix caching):** each full block is identified by a **hash of its tokens plus the hash of all previous blocks**. A new request looks up its blocks by hash. Unused cached blocks are evicted in LRU order only when memory is needed.
- **SGLang (RadixAttention):** keeps all cached prefixes in a **radix tree**, which allows matching at token granularity and supports cache-aware scheduling (serving requests with the longest cached prefix first).

**Impact:** for a 4,000-token system prompt, a cache hit removes almost all prefill work, so TTFT can drop from hundreds of milliseconds to a few tens, and the saved compute goes to other users. For agentic and multi-turn workloads this is often the **single biggest optimization**.

**Design implication:** put static content (system prompt, tool definitions, documents) **first** and variable content **last** so prefixes match. Route requests from the same conversation to the same replica (Part 8.5).

---

## 6.4 Scheduling, Chunked Prefill and Preemption

### The scheduling loop
Every iteration the scheduler decides **which sequences run and how many tokens each processes**, subject to:
- a **token budget** per step (`max_num_batched_tokens`),
- a **sequence limit** (`max_num_seqs`),
- **free KV blocks.**

### Chunked prefill
A 32K-token prompt prefilled in one step would freeze every other user's token stream for that whole step (a TPOT spike). **Chunked prefill** splits long prompts into chunks (for example 2,048 tokens) and mixes **one chunk plus all running decodes** into each step. Decodes keep flowing, and the GPU stays well utilized because the chunk keeps the step compute-bound (from the Sarathi-Serve paper). It is on by default in modern vLLM.

### Preemption
When KV blocks run out mid-generation, the scheduler must **evict** a running sequence:
- **Recompute:** free its blocks and re-run its prefill later (simple, usually preferred).
- **Swap:** copy its blocks to CPU memory and copy them back later.
Frequent preemption is a sign the server is overloaded or `max_num_seqs` is too high. Watch the preemption metric.

### Scheduling policies
FCFS (default), priority classes (paid vs free users), **SLO-aware** scheduling, shortest-job-first approximations, and cache-aware ordering (SGLang's longest-prefix-match). **Admission control** (rejecting or queueing excess load at the gateway) protects latency for everyone.

---

## 6.5 Tutorial: Build a Mini Inference Engine

This is your **flagship portfolio project**. We build the engine core in pure Python first, with a paged block allocator, prefix caching, continuous batching, chunked prefill and preemption, and test it against a fake model. Then you connect a real model.

```python
# mini_engine.py
import asyncio, hashlib, random, time, itertools
from collections import deque, OrderedDict
from dataclasses import dataclass, field

BLOCK_SIZE = 16

# ---------------------------------------------------------------- memory manager
class BlockManager:
    """Paged KV block allocator with reference counts and hash-based prefix caching."""
    def __init__(self, num_blocks):
        self.free = deque(range(num_blocks))
        self.ref = [0] * num_blocks
        self.cache = OrderedDict()          # block_hash -> block id (LRU order)
        self.block_hash = {}                # block id -> hash

    def num_free(self):
        evictable = sum(1 for b in self.cache.values() if self.ref[b] == 0)
        return len(self.free) + evictable

    def _take(self):
        if self.free:
            return self.free.popleft()
        for h, b in self.cache.items():                 # evict the least recently used idle block
            if self.ref[b] == 0:
                del self.cache[h]; del self.block_hash[b]
                return b
        raise MemoryError("out of KV blocks")

    def allocate(self):
        b = self._take(); self.ref[b] = 1
        return b

    def lookup(self, h):
        b = self.cache.get(h)
        if b is not None:
            self.cache.move_to_end(h)
            self.ref[b] += 1
        return b

    def register(self, b, h):                            # a full block becomes cacheable
        if h not in self.cache:
            self.cache[h] = b; self.block_hash[b] = h

    def release(self, b):
        self.ref[b] -= 1
        if self.ref[b] == 0 and b not in self.block_hash:
            self.free.append(b)                          # uncached blocks go straight back

def chain_hash(prev, tokens):
    return hashlib.sha256((prev + ",".join(map(str, tokens))).encode()).hexdigest()

# ---------------------------------------------------------------- sequences
_ids = itertools.count()

@dataclass
class Sequence:
    prompt: list
    max_tokens: int
    sid: int = field(default_factory=lambda: next(_ids))
    output: list = field(default_factory=list)
    blocks: list = field(default_factory=list)
    num_computed: int = 0                                # tokens whose KV is in the cache
    arrival: float = field(default_factory=time.perf_counter)
    first_token_time: float = None
    queue: asyncio.Queue = field(default_factory=asyncio.Queue)

    @property
    def tokens(self): return self.prompt + self.output
    @property
    def done(self): return len(self.output) >= self.max_tokens

# ---------------------------------------------------------------- scheduler
class Scheduler:
    def __init__(self, bm, max_num_seqs=64, max_batched_tokens=2048):
        self.bm, self.max_seqs, self.budget = bm, max_num_seqs, max_batched_tokens
        self.waiting, self.running = deque(), []
        self.preemptions = 0

    def _blocks_needed(self, seq, upto):
        return max(0, -(-upto // BLOCK_SIZE) - len(seq.blocks))     # ceil division

    def _match_prefix(self, seq):
        """Reuse cached full blocks of the prompt (prefix caching)."""
        h = ""
        n_full = (len(seq.prompt) - 1) // BLOCK_SIZE     # always leave >= 1 token to compute
        for i in range(n_full):
            h = chain_hash(h, seq.prompt[i * BLOCK_SIZE:(i + 1) * BLOCK_SIZE])
            b = self.bm.lookup(h)
            if b is None: break
            seq.blocks.append(b); seq.num_computed += BLOCK_SIZE

    def _preempt(self, seq):
        for b in seq.blocks: self.bm.release(b)
        seq.blocks, seq.num_computed = [], 0             # recompute later (prompt + output so far)
        self.running.remove(seq); self.waiting.appendleft(seq)
        self.preemptions += 1

    def schedule(self):
        """Returns a list of (seq, num_tokens_to_process) for this step."""
        batch, budget = [], self.budget
        # 1) running sequences: decode 1 token each (or continue a chunked prefill)
        for seq in list(self.running):
            if seq not in self.running: continue      # was preempted earlier in this loop
            n = min(len(seq.tokens) - seq.num_computed, budget)
            if n <= 0: continue
            need = self._blocks_needed(seq, seq.num_computed + n)
            while need > self.bm.num_free() and len(self.running) > 1:
                victim = self.running[-1]
                if victim is seq: break
                self._preempt(victim)
            if need > self.bm.num_free(): continue
            for _ in range(need): seq.blocks.append(self.bm.allocate())
            batch.append((seq, n)); budget -= n
        # 2) admit waiting sequences with whatever budget is left (chunked prefill)
        while self.waiting and budget > 0 and len(self.running) < self.max_seqs:
            seq = self.waiting[0]
            if not seq.blocks: self._match_prefix(seq)
            n = min(len(seq.tokens) - seq.num_computed, budget)
            need = self._blocks_needed(seq, seq.num_computed + n)
            if need > self.bm.num_free():
                break                                    # not enough memory: wait
            self.waiting.popleft()
            for _ in range(need): seq.blocks.append(self.bm.allocate())
            self.running.append(seq); batch.append((seq, n)); budget -= n
        return batch

    def finish_step(self, batch):
        for seq, n in batch:
            start = seq.num_computed
            seq.num_computed += n
            # register newly completed full blocks of the PROMPT for prefix caching
            h = ""
            for i in range(min(seq.num_computed, len(seq.prompt)) // BLOCK_SIZE):
                h = chain_hash(h, seq.prompt[i * BLOCK_SIZE:(i + 1) * BLOCK_SIZE])
                if (i + 1) * BLOCK_SIZE > start:
                    self.bm.register(seq.blocks[i], h)
        for seq in list(self.running):
            if seq.done:
                for b in seq.blocks: self.bm.release(b)
                self.running.remove(seq)

# ---------------------------------------------------------------- model runner
class FakeRunner:
    """Stands in for the GPU. Step time ≈ fixed overhead + per-token cost."""
    async def forward(self, batch):
        tokens = sum(n for _, n in batch)
        await asyncio.sleep(0.010 + tokens * 0.00001)
        return {seq.sid: random.randint(0, 31999) for seq, _ in batch}

# ---------------------------------------------------------------- engine
class Engine:
    def __init__(self, num_blocks=2000, runner=None, **kw):
        self.bm = BlockManager(num_blocks)
        self.sched = Scheduler(self.bm, **kw)
        self.runner = runner or FakeRunner()
        self.wakeup = asyncio.Event()

    async def generate(self, prompt, max_tokens):
        seq = Sequence(prompt, max_tokens)
        self.sched.waiting.append(seq); self.wakeup.set()
        while (tok := await seq.queue.get()) is not None:
            yield tok

    async def loop(self):
        while True:
            batch = self.sched.schedule()
            if not batch:
                self.wakeup.clear(); await self.wakeup.wait(); continue
            new_tokens = await self.runner.forward(batch)
            for seq, n in batch:
                if seq.num_computed + n == len(seq.tokens):     # finished its prefill/decode for this step
                    tok = new_tokens[seq.sid]
                    seq.output.append(tok)
                    if seq.first_token_time is None: seq.first_token_time = time.perf_counter()
                    await seq.queue.put(tok)
            self.sched.finish_step(batch)
            for seq, _ in batch:
                if seq.done: await seq.queue.put(None)

# ---------------------------------------------------------------- demo
async def main():
    eng = Engine(num_blocks=1500, max_num_seqs=64, max_batched_tokens=2048)
    asyncio.create_task(eng.loop())
    system_prompt = list(range(1000))                    # shared prefix → prefix-cache hits
    async def client(i):
        prompt = system_prompt + [random.randint(0, 31999) for _ in range(random.randint(20, 400))]
        t0 = time.perf_counter(); first = None; n = 0
        async for _ in eng.generate(prompt, max_tokens=random.randint(20, 300)):
            n += 1; first = first or time.perf_counter() - t0
        return first, (time.perf_counter() - t0), n
    t0 = time.perf_counter()
    res = await asyncio.gather(*(client(i) for i in range(300)))
    wall = time.perf_counter() - t0
    ttfts = sorted(r[0] for r in res)
    print(f"requests=300  wall={wall:.1f}s  throughput={sum(r[2] for r in res)/wall:.0f} tok/s")
    print(f"TTFT p50={ttfts[150]*1e3:.0f}ms p99={ttfts[296]*1e3:.0f}ms  preemptions={eng.sched.preemptions}")

if __name__ == "__main__":
    asyncio.run(main())
```

### Stages to complete the project
1. **Run the fake engine.** Change `num_blocks`, `max_num_seqs` and `max_batched_tokens` and observe TTFT, throughput and preemptions. Turn prefix caching off (skip `_match_prefix`) and compare.
2. **Add a real model (correct but simple):** keep one contiguous `KVCache` per sequence (from Part 3) and run each sequence's step separately. Correct, but slow.
3. **Batch the decodes:** pack all decoding sequences into one forward pass. Use a paged attention kernel that accepts a block table, such as `flash_attn_with_kvcache(..., block_table=...)` from the `flash-attn` package or FlashInfer's paged decode API, with a single global KV tensor of shape `(num_blocks, BLOCK_SIZE, kv_heads, head_dim)` per layer.
4. **Add an OpenAI-compatible HTTP layer** (FastAPI + SSE, from Part 1.2).
5. **Add CUDA Graphs** for decode at fixed batch sizes (Part 4.6).
6. **Benchmark against vLLM** with your Part 3.8 client and **write up the gap honestly.** What does vLLM do that you don't?

**Read next:** **nano-vllm** (a compact, readable reimplementation of vLLM's core ideas) and then vLLM's own scheduler and KV cache manager source.

---

## 6.6 vLLM in Depth

vLLM has the largest community and broadest model support among open-source engines. New open models usually get vLLM support on release day.

### Architecture (V1 engine, simplified)
```
HTTP (OpenAI API server, FastAPI)
   │  tokenization, chat templates, detokenization, streaming
   ▼
AsyncLLM (front-end process)
   │  ZeroMQ IPC
   ▼
EngineCore (separate process, busy loop)
   ├── Scheduler (continuous batching, chunked prefill, token budget)
   ├── KVCacheManager (paged blocks, prefix caching)
   └── Executor → Workers (one per GPU) → ModelRunner
                                          ├── torch.compile'd model + custom kernels
                                          ├── attention backends (FlashAttention, FlashInfer, …)
                                          └── CUDA graphs for decode
```
Splitting the CPU-heavy front end from the GPU loop keeps the GPU busy, which is important because Python overhead becomes a bottleneck at high throughput.

### Running it
```bash
pip install vllm
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --port 8000 \
  --max-model-len 16384 \
  --gpu-memory-utilization 0.90 \
  --max-num-seqs 256 \
  --max-num-batched-tokens 8192 \
  --enable-prefix-caching \
  --kv-cache-dtype fp8
```

Offline (batch) inference is much faster than going through HTTP for large jobs:
```python
from vllm import LLM, SamplingParams
llm = LLM(model="Qwen/Qwen2.5-7B-Instruct", gpu_memory_utilization=0.9)
params = SamplingParams(temperature=0.7, top_p=0.9, max_tokens=256)
outputs = llm.generate([f"Summarize topic {i}" for i in range(1000)], params)
print(outputs[0].outputs[0].text)
```

### Key flags

| Flag | What it controls | Tuning notes |
|---|---|---|
| `--gpu-memory-utilization` | Share of GPU memory vLLM may use | Higher means more KV cache; leave headroom if anything else uses the GPU |
| `--max-model-len` | Maximum context per request | Lower it if you don't need the full context; it reduces worst-case memory per request |
| `--max-num-seqs` | Maximum concurrent sequences in a batch | Higher means more throughput and more latency |
| `--max-num-batched-tokens` | Token budget per step (chunk size) | Higher improves prefill speed (TTFT) but increases decode stalls (TPOT spikes) |
| `--tensor-parallel-size` / `--pipeline-parallel-size` | Multi-GPU sharding | Part 7 |
| `--enable-expert-parallel`, `--data-parallel-size` | MoE and DP serving | Part 7 |
| `--quantization`, `--kv-cache-dtype` | Precision | Part 5 |
| `--enable-prefix-caching` | Prefix KV reuse | Enabled by default in recent versions |
| `--speculative-config` | Speculative decoding | Part 5.6 |
| `--enable-lora`, `--max-loras` | Multi-LoRA | Part 5.8 |

Flags change between releases. Always run `vllm serve --help` for your installed version.

### Benchmarking with the built-in tool
```bash
vllm bench serve --backend vllm --model meta-llama/Llama-3.1-8B-Instruct \
  --dataset-name random --random-input-len 1024 --random-output-len 256 \
  --num-prompts 500 --max-concurrency 64
# or open-loop: --request-rate 10  (Poisson arrivals)
```
Other tools: **guidellm** (sweeps request rates and finds the SLO knee), **NVIDIA genai-perf / AIPerf**, LLMPerf.

### Metrics endpoint
`GET /metrics` exposes Prometheus metrics, including running and waiting request counts, KV cache usage, TTFT and inter-token latency histograms, preemptions and prefix-cache hit rate. Exact names vary by version, so check `curl localhost:8000/metrics`. Part 8.6 shows how to build dashboards from them.

---

## 6.7 SGLang in Depth

SGLang (from LMSYS) is the other major open engine. It is known for **RadixAttention**, fast **structured output**, very large **MoE / expert-parallel** deployments, and strong multi-turn and agentic performance.

```bash
pip install "sglang[all]"
python -m sglang.launch_server --model-path meta-llama/Llama-3.1-8B-Instruct \
  --port 30000 --tp 1 --mem-fraction-static 0.85 \
  --chunked-prefill-size 8192 --schedule-policy lpm
```

| Flag | Meaning |
|---|---|
| `--tp`, `--dp`, `--ep` | Tensor, data and expert parallel sizes |
| `--mem-fraction-static` | Memory share for weights + KV pool |
| `--chunked-prefill-size` | Prefill chunk size |
| `--schedule-policy` | `lpm` (longest prefix match, cache-aware), `fcfs`, … |
| `--quantization`, `--kv-cache-dtype` | Precision |
| `--enable-torch-compile` | Compile for small batches |
| `--speculative-algorithm` (EAGLE etc.) | Speculative decoding |

```bash
python -m sglang.bench_serving --backend sglang --dataset-name random \
  --random-input-len 1024 --random-output-len 256 --num-prompts 500 --max-concurrency 64
```

It also exposes an OpenAI-compatible API, a native `/generate` endpoint and a Python front-end language for multi-call LLM programs (forks, joins and constrained generation) that benefit from the radix cache.

---

## 6.8 TensorRT-LLM, llama.cpp and Others

### TensorRT-LLM (NVIDIA)
- Often delivers the best raw performance on NVIDIA hardware, with first-class FP8 and FP4, custom kernels, in-flight batching, paged KV, speculative decoding and disaggregation.
- Recent versions provide a PyTorch-based workflow and a simple serving command, alongside the older "build an engine" flow:
  ```bash
  trtllm-serve meta-llama/Llama-3.1-8B-Instruct --port 8000
  trtllm-bench --model meta-llama/Llama-3.1-8B-Instruct throughput --dataset data.jsonl
  ```
- Often deployed behind **Triton Inference Server** or orchestrated by **NVIDIA Dynamo**.
- Trade-off: NVIDIA-only, a steeper learning curve, and new models can lag the community engines.

### NVIDIA Dynamo
A datacenter-scale serving framework that sits **above** engines (vLLM, SGLang, TensorRT-LLM): prefill/decode disaggregation, KV-cache-aware routing, KV transfer (NIXL) and multi-tier KV caching.

### llama.cpp and Ollama
- C/C++ inference for **CPUs, Apple silicon, consumer GPUs and edge devices**, using the GGUF format.
- `llama-server` provides an OpenAI-compatible API. **Ollama** wraps it in a friendly CLI and model registry.
- Know it for local, edge and on-premises use, and for teaching yourself quantization trade-offs.

### Others to recognize
- **TGI** (Hugging Face Text Generation Inference): integrated with the HF ecosystem and can front other backends.
- **LMDeploy** (TurboMind engine): strong quantized-model performance.
- **MLC-LLM**: compiler-based, runs on many devices including phones and browsers.
- **MAX** (Modular): Mojo-based engine and serving stack.
- **MLX / mlx-lm**: Apple silicon.
- **Triton Inference Server**: multi-framework model server (ONNX, TensorRT, PyTorch, Python backends), widely used in enterprises for non-LLM models too.
- **Ray Serve**, **KServe**, **BentoML**: serving frameworks and orchestration layers that often wrap the engines above.

### Choosing an engine (summary)

| Need | Usual first choice |
|---|---|
| Broadest model support, general production | vLLM |
| Heavy shared prefixes, agents, multi-turn, structured output | SGLang |
| Maximum NVIDIA performance and willing to invest in setup | TensorRT-LLM |
| Very large MoE across many nodes | SGLang or vLLM with wide EP, or Dynamo + an engine |
| CPU, Mac, edge, laptops | llama.cpp / Ollama / MLX |
| Non-LLM models (vision, classic ML) | Triton Inference Server, ONNX Runtime |

Experienced teams benchmark **their own workload** on two or three engines rather than trusting published numbers, because results swing a lot by model, hardware, input/output lengths and version.

---

## 6.9 Tuning Playbook

A repeatable method for "make this deployment as cheap as possible while meeting the SLO."

1. **Define the SLO and workload.** For example: p99 TTFT < 1 s, p99 TPOT < 50 ms; input ~2K tokens (p90 6K), output ~300 tokens; 40% shared system prompt.
2. **Build a realistic benchmark.** Replay real traffic or synthesize matching length distributions, use Poisson arrivals, and include prefix sharing.
3. **Establish a baseline** with default settings in BF16.
4. **Sweep load** (request rate or concurrency) and record goodput at the SLO.
5. **Change one thing at a time:**
   - Precision: FP8 weights, then FP8 KV cache → re-run evals.
   - Memory: `gpu-memory-utilization`, `max-model-len`.
   - Batching: `max-num-seqs`, `max-num-batched-tokens` (TTFT vs TPOT trade-off).
   - Prefix caching on, and request layout that maximizes hits.
   - Speculative decoding (if latency-bound at low load).
   - Parallelism: TP=1 with more replicas vs TP=2 or 4 (Part 7).
   - Engine: vLLM vs SGLang vs TensorRT-LLM.
6. **Compute cost:** GPUs needed for peak load at the SLO, then $ per 1M tokens.
7. **Write it up:** a table, graphs and a recommendation. This write-up is the actual deliverable of an inference engineer.

### Part 6 Self-Check
- [ ] Walk through a request's path inside vLLM from HTTP to streamed token.
- [ ] Why does continuous batching beat static batching so dramatically?
- [ ] How does PagedAttention eliminate fragmentation, and how does it allow sharing?
- [ ] When does SGLang's radix cache beat hash-based prefix caching?
- [ ] What does `max-num-batched-tokens` trade off?
- [ ] Your mini engine runs, and you have benchmarked it against vLLM.


---

# PART 7 — DISTRIBUTED AND MULTI-GPU INFERENCE

Large models (70B+ dense, big MoEs) don't fit on one GPU, and large-scale serving needs many GPUs cooperating efficiently.

## 7.1 Collective Communication

Multi-GPU inference relies on a few **collective operations**, implemented by **NCCL** on NVIDIA (RCCL on AMD).

| Collective | What it does | Used by |
|---|---|---|
| **All-reduce** | Every GPU ends with the sum of all GPUs' tensors | Tensor parallelism (after row-parallel layers) |
| **All-gather** | Every GPU ends with the concatenation of all shards | TP variants, sequence parallelism |
| **Reduce-scatter** | Sum, then each GPU keeps one shard | Sequence parallelism |
| **All-to-all** | Each GPU sends a different chunk to every other GPU | **Expert parallelism** (token dispatch and combine) |
| **Send / recv** (point-to-point) | One GPU to another | Pipeline parallelism, KV transfer |

**Cost model (ring all-reduce):** each GPU sends and receives about `2 × (N − 1)/N × message_size`. Time ≈ latency term + bytes ÷ bandwidth. For **small messages** (decode with small batches), the **latency** term dominates, which is why TP decode prefers NVLink and custom low-latency all-reduce kernels.

### Interconnects
| Link | Typical bandwidth | Scope |
|---|---|---|
| PCIe Gen4 / Gen5 x16 | ≈ 32 / 64 GB/s per direction | GPU↔CPU, cheap GPU↔GPU |
| NVLink 4 (Hopper) | ≈ 900 GB/s total per GPU | Within an 8-GPU node (via NVSwitch) |
| NVLink 5 (Blackwell) | ≈ 1.8 TB/s per GPU | Node or a whole NVL72 rack |
| InfiniBand NDR / XDR, RoCE | ≈ 50 / 100 GB/s per port (typically 8 ports per node) | Between nodes |

Check the topology of a machine with `nvidia-smi topo -m`. Tensor parallelism over PCIe-only GPUs (e.g., L40S servers) performs much worse than over NVLink.

---

## 7.2 Tensor Parallelism (TP)

Split **each weight matrix** across GPUs. Every GPU holds 1/N of every layer and works on every token.

### The Megatron pattern for an MLP
1. **Column-parallel** first layer (gate/up): split the output columns. Each GPU computes its slice of the hidden activations **with no communication.**
2. **Row-parallel** second layer (down): split the input rows. Each GPU produces a **partial sum** of the output.
3. **One all-reduce** combines the partial sums.

Attention is split the same way, by heads: Q/K/V column-parallel (each GPU owns H/N heads and their KV cache), O projection row-parallel, then one all-reduce. So **two all-reduces per transformer layer.**

### Tutorial: tensor-parallel MLP with `torch.distributed`
```python
# tp_mlp.py      run:  torchrun --nproc_per_node=2 tp_mlp.py
import torch, torch.distributed as dist, torch.nn.functional as F

dist.init_process_group("nccl")
rank, world = dist.get_rank(), dist.get_world_size()
torch.cuda.set_device(rank)

torch.manual_seed(0)                      # same seed → every rank builds the same full weights
d, f = 4096, 14336
x      = torch.randn(8, d, device="cuda")
W_gate = torch.randn(f, d, device="cuda") * 0.02
W_up   = torch.randn(f, d, device="cuda") * 0.02
W_down = torch.randn(d, f, device="cuda") * 0.02
reference = F.linear(F.silu(F.linear(x, W_gate)) * F.linear(x, W_up), W_down)

# each rank keeps only its shard
shard = f // world
cols = slice(rank * shard, (rank + 1) * shard)
g, u = W_gate[cols], W_up[cols]           # column-parallel: split output features
dn = W_down[:, cols]                       # row-parallel: split input features

h = F.silu(F.linear(x, g)) * F.linear(x, u)   # local, no communication
y = F.linear(h, dn)                            # partial result
dist.all_reduce(y)                             # the only communication
print(f"rank {rank}: matches single-GPU = {torch.allclose(y, reference, atol=1e-3)}")
dist.destroy_process_group()
```

### Trade-offs
- ✅ Cuts **per-GPU weight memory and per-step latency** (each GPU reads 1/N of the weights, so decode gets faster).
- ✅ The KV cache is also split by heads.
- ❌ Two all-reduces per layer, on the critical path. For an 80-layer model that is 160 all-reduces per decode step, which can add several milliseconds per token on slower links.
- ❌ TP is limited by the number of KV heads (8 KV heads cannot be cleanly split across 16 GPUs without replication).
- **Rule:** keep TP **inside one NVLink domain** (usually ≤ 8 GPUs per node).

### Worked example: speed limit for Llama-3-70B in BF16 on 8×H100 (TP=8)
- Weights: 140 GB ÷ 8 = 17.5 GB per GPU
- Aggregate bandwidth: 8 × 3.35 TB/s = 26.8 TB/s
- Batch-1 floor per token: 140 GB ÷ 26.8 TB/s ≈ 5.2 ms, about **190 tokens/s** theoretical
- Real systems reach perhaps 50–70% of this once communication and kernel overheads are included

---

## 7.3 Pipeline Parallelism (PP)

Split the model **by layers**: GPUs 0–3 run layers 1–40, GPUs 4–7 run layers 41–80, and activations pass between stages with point-to-point sends.

- ✅ Very little communication (only one activation tensor per stage boundary), so it works **across nodes** over slower links.
- ❌ It does **not** reduce single-request latency, since each token still goes through all stages in sequence.
- ❌ **Pipeline bubbles:** stages sit idle unless there are enough micro-batches in flight. In serving, continuous batching usually supplies them.
- **Typical use:** TP within a node and PP across nodes, for models too large for one node.

```bash
# 2 nodes × 8 GPUs (vLLM uses a Ray cluster for multi-node)
vllm serve <huge-model> --tensor-parallel-size 8 --pipeline-parallel-size 2
```

---

## 7.4 Expert Parallelism (EP)

For **MoE** models: place **different experts on different GPUs.**

```
Token router decides: token A → experts 3, 17   token B → experts 5, 40 …
        │ all-to-all DISPATCH (send each token to the GPUs holding its experts)
        ▼
GPU0: experts 0–31   GPU1: experts 32–63   …   (each runs a grouped GEMM on its tokens)
        │ all-to-all COMBINE (send results back, weighted sum)
        ▼
```

- ✅ Each GPU stores only some experts, so a huge MoE fits, and each expert receives a big enough batch to be compute-efficient.
- ❌ **All-to-all** traffic is irregular and latency-sensitive. Specialized libraries (such as DeepEP) and overlap techniques (two micro-batches: one communicates while the other computes) are used.
- ❌ **Load imbalance:** hot experts become stragglers. Expert-parallel load balancers replicate popular experts on extra GPUs.
- **Common pattern for large MoE:** **data-parallel attention** (each GPU runs attention for its own requests, avoiding TP all-reduces in attention) plus **expert-parallel MoE layers**. "Wide EP" deployments spread experts over many nodes.

```bash
# vLLM
vllm serve deepseek-ai/DeepSeek-V3 --tensor-parallel-size 8 --enable-expert-parallel
# SGLang
python -m sglang.launch_server --model-path deepseek-ai/DeepSeek-V3 --tp 8 --ep 8 --enable-dp-attention
```
(Exact flags change frequently; check the engine docs for the model you are deploying.)

---

## 7.5 Data, Context and Sequence Parallelism

- **Data parallelism (DP) / replicas:** run independent full copies and load-balance between them. The simplest and most robust way to scale throughput. **Prefer it whenever the model fits on fewer GPUs.**
- **Context parallelism (CP):** split a **single very long sequence** across GPUs (ring attention style: each GPU holds part of the sequence and KV blocks circulate). Used for prefill of very long contexts (hundreds of thousands to millions of tokens).
- **Sequence parallelism (SP):** splits non-tensor-parallel operations (norms, dropout) along the sequence dimension to save activation memory; it pairs with TP. Also used for diffusion and video models.

---

## 7.6 Prefill/Decode (P/D) Disaggregation

### Why
Prefill is compute-bound and bursty. Decode is memory-bound and steady. On the same GPU they **interfere**: a big prefill stalls everyone's decode (TPOT spikes), and you can't tune one GPU pool optimally for both.

### How
Run **separate pools**: prefill GPUs process prompts and produce the KV cache, which is **transferred** to decode GPUs that generate the tokens.

```
Request → Router ──► Prefill pool (compute-optimized, large batches of tokens)
                         │  KV cache transfer (NVLink / RDMA, e.g., via NIXL)
                         ▼
                     Decode pool (memory-optimized, large batches of sequences) ──► tokens to user
```

### KV transfer cost (worked example)
A 70B model with an 8K-token prompt: 8,192 × 320 KiB ≈ **2.5 GiB of KV**. Over a 50 GB/s InfiniBand port that is about 54 ms; over NVLink it is a few milliseconds. Transfers are pipelined layer by layer so they overlap compute. This is why disaggregation needs fast interconnects.

### When it is worth it
- ✅ Large scale, strict TPOT SLOs, long prompts, and enough traffic to keep both pools busy.
- ✅ Lets you size and parallelize each pool independently (for example more TP for decode, a different GPU type for prefill).
- ❌ Complexity, KV transfer overhead and the need for fast networking. Small deployments are usually better served by **chunked prefill** on combined servers.

**Research and systems:** DistServe (OSDI 2024), Splitwise (ISCA 2024), Mooncake (Kimi's KV-cache-centric architecture). **Production frameworks:** NVIDIA Dynamo, llm-d, SGLang P/D mode, vLLM's KV connector interface (often with LMCache or NIXL).

---

## 7.7 Choosing a Parallelism Strategy

| Situation | Typical choice |
|---|---|
| Model fits on 1 GPU with room for KV | **TP=1, many replicas (DP)** |
| Fits on 1 GPU, but latency is too high | TP=2 or 4 for faster per-token decode (costs throughput per GPU) |
| Doesn't fit on 1 GPU, fits in 1 node | **TP = smallest power of 2 that fits with good KV headroom**, then replicas |
| Doesn't fit in 1 node | TP within node + PP across nodes |
| Large MoE | DP attention + EP for experts; wide EP at large scale |
| Ultra-long context (≥ 256K) | Add context parallelism for prefill |
| Strict TPOT SLO at large scale | P/D disaggregation |

**Always benchmark**: for example, compare 2 replicas at TP=4 with 1 replica at TP=8 at your SLO. The answer depends on load.

### Part 7 Self-Check
- [ ] Why is TP usually limited to one node? How many all-reduces happen per layer?
- [ ] Explain the column-parallel → row-parallel trick and why it needs only one all-reduce.
- [ ] Why doesn't PP reduce single-request latency?
- [ ] What makes EP's all-to-all harder than TP's all-reduce?
- [ ] Estimate the KV transfer time for a 32K prompt on Llama-3-70B over 400 Gb/s InfiniBand.
- [ ] When is P/D disaggregation worth its complexity?


---

# PART 8 — PRODUCTION INFRASTRUCTURE, RELIABILITY AND COST

Most inference jobs at startups spend most of their time here: turning a fast engine into a dependable, scalable, cost-efficient service.

## 8.1 Docker for GPU Inference

### Key ideas
- Containers share the host's **NVIDIA driver**. The container brings the CUDA runtime libraries, and the **NVIDIA Container Toolkit** exposes the GPUs (`docker run --gpus all`).
- The host driver must be **new enough** for the container's CUDA version.
- **Do not bake model weights into images** (tens of GB make slow pulls and painful rollbacks). Load them from a volume, a cache or object storage.
- Pin versions (engine, CUDA, model revision) for reproducibility.

### Running an engine container
```bash
docker run --gpus all --rm -p 8000:8000 --ipc=host \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN=$HF_TOKEN \
  vllm/vllm-openai:latest \
  --model Qwen/Qwen2.5-7B-Instruct --max-model-len 16384
```
`--ipc=host` (or a large `/dev/shm`) is needed for multi-GPU tensor parallelism, which shares memory between worker processes.

### Custom image (when you need extra code: a custom router, plugins, patches)
```dockerfile
# Pin a specific engine release instead of "latest" in production
FROM vllm/vllm-openai:latest
RUN pip install --no-cache-dir prometheus-fastapi-instrumentator
COPY plugins/ /app/plugins/
ENV VLLM_LOGGING_LEVEL=INFO
# the base image's entrypoint already starts the OpenAI-compatible server
```

---

## 8.2 Kubernetes for GPU Inference

### GPU building blocks
- **NVIDIA GPU Operator:** installs drivers, the container toolkit, the device plugin and DCGM monitoring on GPU nodes.
- **Device plugin:** advertises `nvidia.com/gpu` as a schedulable resource.
- **Node pools and taints:** keep non-GPU pods off expensive GPU nodes.
- **MIG** (Multi-Instance GPU) and time-slicing: share one GPU between small models.

### A production-style vLLM Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llama-8b
spec:
  replicas: 2
  selector:
    matchLabels: {app: llama-8b}
  template:
    metadata:
      labels: {app: llama-8b}
    spec:
      tolerations:
        - {key: nvidia.com/gpu, operator: Exists, effect: NoSchedule}
      terminationGracePeriodSeconds: 120          # let in-flight streams finish
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest          # pin a version in production
          args:
            - --model=meta-llama/Llama-3.1-8B-Instruct
            - --max-model-len=16384
            - --gpu-memory-utilization=0.90
            - --enable-prefix-caching
          ports: [{containerPort: 8000, name: http}]
          env:
            - name: HF_TOKEN
              valueFrom: {secretKeyRef: {name: hf-token, key: token}}
          resources:
            limits: {nvidia.com/gpu: 1, memory: 64Gi}
            requests: {cpu: "8", memory: 32Gi}
          startupProbe:                            # model loading can take minutes
            httpGet: {path: /health, port: 8000}
            periodSeconds: 10
            failureThreshold: 60
          readinessProbe:
            httpGet: {path: /health, port: 8000}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /health, port: 8000}
            periodSeconds: 15
            failureThreshold: 4
          volumeMounts:
            - {name: hf-cache, mountPath: /root/.cache/huggingface}
            - {name: shm, mountPath: /dev/shm}
      volumes:
        - name: hf-cache
          persistentVolumeClaim: {claimName: hf-cache}
        - name: shm
          emptyDir: {medium: Memory, sizeLimit: 16Gi}
---
apiVersion: v1
kind: Service
metadata:
  name: llama-8b
spec:
  selector: {app: llama-8b}
  ports: [{port: 80, targetPort: 8000}]
```

### The LLM-on-Kubernetes ecosystem (know what each does)
| Project | Role |
|---|---|
| **KServe** | Model-serving custom resources (InferenceService), autoscaling, canaries |
| **llm-d** | Kubernetes-native distributed vLLM: KV-aware routing, P/D disaggregation |
| **NVIDIA Dynamo** | Distributed serving across engines; disaggregation and KV routing |
| **vLLM production-stack** | Helm charts: router, observability and vLLM deployment |
| **Gateway API Inference Extension** | Standard Kubernetes gateway for model-aware routing |
| **Ray Serve / KubeRay** | Python-native serving and multi-node orchestration |
| **AIBrix** | Control plane for vLLM on Kubernetes (autoscaling, LoRA management) |
| **Slurm** | Still common in research clusters and some GPU clouds |

Learn **Helm** and **Terraform** as well; most real deployments are templated and versioned.

---

## 8.3 Cold Starts and Model Loading

Scaling up an LLM replica can take **minutes**: node provisioning (if no warm GPU node), image pull (5–15 GB), weight download (16–140+ GB), loading weights into GPU memory, then `torch.compile` and CUDA graph capture.

| Technique | Saves |
|---|---|
| Pre-pulled images or image streaming | Image pull time |
| Weights on local NVMe or a fast shared filesystem | Download time |
| Streaming loaders (e.g., Run:ai Model Streamer, fastsafetensors) | Load time from object storage |
| Caching compile artifacts (`torch.compile` cache) | Compile time |
| Warm pools / minimum replicas > 0 | All of the above, at a standing cost |
| GPU snapshot / restore (emerging) | Engine initialization |

Measure each phase separately and report **time to ready**. It directly decides how aggressive your autoscaling can be.

---

## 8.4 Autoscaling

**CPU usage and `nvidia-smi` GPU utilization are bad scaling signals.** "GPU utilization" only means "some kernel was running", so a GPU at "100%" may be serving 2 requests or 200.

**Good signals:**
- **Waiting/queued requests** (`num_requests_waiting`)
- **KV cache usage** (near 100% leads to preemptions and queueing)
- **TTFT p90/p99** (the user-visible consequence of overload)
- In-flight tokens or requests per replica

### KEDA example: scale on queue depth from Prometheus
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: llama-8b-scaler
spec:
  scaleTargetRef: {name: llama-8b}
  minReplicaCount: 1
  maxReplicaCount: 12
  cooldownPeriod: 600                 # scale down slowly: scaling up again is expensive
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus-server.monitoring.svc:9090
        query: sum(vllm:num_requests_waiting)
        threshold: "8"                # target waiting requests per replica
```

**Autoscaling realities:**
- Scale-up latency of minutes means you **must keep headroom** or predict load (time-of-day schedules).
- GPUs may simply be **unavailable** in a region; have fallbacks (other regions, other GPU types, hosted APIs).
- Scale-to-zero suits rarely used models (internal tools, long-tail LoRAs) but not latency-sensitive production traffic.

---

## 8.5 Load Balancing and Routing

Round-robin load balancing works badly for LLMs because requests vary 1000× in cost and because it **destroys prefix-cache locality.**

**Better strategies:**
- **Least outstanding requests or tokens:** send to the replica with the least pending work.
- **Prefix/cache-aware routing:** send requests sharing a prefix (same conversation, same system prompt) to the replica that already has it cached.
- **Session affinity:** keep a conversation on one replica.
- **Combined:** prefer the cache-holding replica unless it is much more loaded than the others.

### Tutorial: a cache-aware router
```python
# router.py   uvicorn router:app --port 9000
import hashlib, httpx, json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

BACKENDS = ["http://replica-0:8000", "http://replica-1:8000", "http://replica-2:8000"]
inflight = {b: 0 for b in BACKENDS}
client = httpx.AsyncClient(timeout=None)
app = FastAPI()

def prefix_key(body):
    msgs = body.get("messages", [])
    head = json.dumps(msgs[:2], sort_keys=True)[:4000]   # system prompt + first user turn
    return int(hashlib.sha256(head.encode()).hexdigest(), 16)

def choose(body, slack=4):
    preferred = BACKENDS[prefix_key(body) % len(BACKENDS)]
    least = min(BACKENDS, key=inflight.get)
    # use the cache-holding replica unless it is clearly busier than the least-loaded one
    return preferred if inflight[preferred] - inflight[least] <= slack else least

@app.post("/v1/chat/completions")
async def chat(req: Request):
    body = await req.json()
    backend = choose(body)
    inflight[backend] += 1
    upstream = await client.send(
        client.build_request("POST", f"{backend}/v1/chat/completions", json=body), stream=True)
    async def relay():
        try:
            async for chunk in upstream.aiter_raw():
                yield chunk
        finally:
            await upstream.aclose()
            inflight[backend] -= 1
    return StreamingResponse(relay(), status_code=upstream.status_code,
                             media_type=upstream.headers.get("content-type"))
```
Production versions use consistent hashing (so adding a replica only moves a fraction of keys), real load metrics scraped from replicas, health checks and retries. Projects such as llm-d, Dynamo, the vLLM production-stack router and the Gateway API Inference Extension implement this properly.

### Gateway responsibilities
Authentication, per-tenant **rate limits and quotas** (in tokens, not just requests), request validation (max tokens and context), **fallbacks** across models or providers (e.g., LiteLLM, Envoy AI Gateway), usage metering for billing, and logging.

---

## 8.6 Observability

### The golden signals for LLM serving
| Category | Metrics |
|---|---|
| Latency | TTFT p50/p99, TPOT p50/p99, E2E, queue time |
| Traffic | Requests/s, input tokens/s, output tokens/s |
| Saturation | Running and waiting requests, **KV cache usage %**, preemptions |
| Errors | HTTP 4xx/5xx, timeouts, aborted (client disconnect) |
| Efficiency | Prefix-cache hit rate, spec-decode acceptance rate, tokens/s per GPU |
| GPU health (DCGM) | Temperature, power, clocks, memory errors, XID errors |
| Business | Cost per 1M tokens, tokens per tenant |

### Example PromQL queries (vLLM metric names vary by version; check `/metrics`)
```promql
# p99 time to first token over 5 minutes
histogram_quantile(0.99, sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le))

# output tokens per second across the fleet
sum(rate(vllm:generation_tokens_total[1m]))

# requests waiting in queue, per pod
sum by (pod) (vllm:num_requests_waiting)

# KV cache usage
avg by (pod) (vllm:kv_cache_usage_perc)
```

### Setup
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
# add a ServiceMonitor/PodMonitor that scrapes :8000/metrics on vLLM pods
# install NVIDIA's dcgm-exporter (included with the GPU Operator) for GPU health
```
Build a Grafana dashboard with **TTFT p99, TPOT p99, waiting requests, KV usage, tokens/s and errors**. Alert on **SLO burn rate**, not on single spikes. Add **OpenTelemetry tracing** across gateway → router → engine to see where latency is spent.

**Quality monitoring:** sample requests and responses (respecting privacy policies), track output length, refusal and empty-response rates, JSON validity rate, and run periodic canary evals against production endpoints to catch silent numerical regressions.

---

## 8.7 Load Testing and Capacity Planning

### Realistic load tests
- Use **real length distributions** (input and output histograms from logs), not just "1024 in / 256 out."
- Use **open-loop Poisson arrivals** at several rates, plus burst tests.
- Model **prefix sharing** as it occurs in your traffic.
- Run long enough (≥ 10 minutes) to reach steady state.
- Tools: `vllm bench serve`, guidellm, genai-perf/AIPerf, LLMPerf, or k6/Locust with custom scripts.

### Capacity planning
```python
# capacity.py
import math

def gpus_needed(peak_output_tok_s, tok_s_per_replica_at_slo, gpus_per_replica, headroom=0.3):
    replicas = math.ceil(peak_output_tok_s * (1 + headroom) / tok_s_per_replica_at_slo)
    return replicas, replicas * gpus_per_replica

daily_output_tokens = 2e9                     # 2B output tokens per day
avg = daily_output_tokens / 86400             # ≈ 23,148 tok/s average
peak = avg * 2.5                              # peak-to-average ratio from your traffic
replicas, gpus = gpus_needed(peak, tok_s_per_replica_at_slo=2500, gpus_per_replica=1)
print(f"avg={avg:,.0f} tok/s  peak={peak:,.0f} tok/s  → {replicas} replicas, {gpus} GPUs")
```
The key input, **tokens/s per replica at your SLO**, comes from your load test (the goodput knee), never from marketing numbers.

---

## 8.8 Reliability Engineering

**Failure modes specific to GPU inference:**
- **GPU hardware faults** (XID errors, ECC errors, falling off the bus) are common at scale. Use health checks, automatic node draining, DCGM diagnostics.
- **CUDA out-of-memory** from unexpected long contexts. Enforce `max-model-len` and request validation at the gateway.
- **Engine hangs** (NCCL deadlocks in multi-GPU setups). Use liveness probes that actually exercise the engine, and NCCL timeouts.
- **Client disconnects** while generating. Make sure generation is **cancelled** so GPU time isn't wasted (engines support this; verify your gateway propagates it).
- **Thundering herds** after an outage. Use admission control, queue limits and exponential backoff on clients.
- **Silent quality regressions** from new engine versions, kernels or quantizations. Run **evals in CI/CD** before rollout.

**Deployment practices:**
- Rolling updates with `maxUnavailable: 0`, graceful draining (stop accepting new requests, finish streams).
- **Canary and shadow deployments**: send 1–5% of traffic (or a mirrored copy) to the new version and compare latency **and** output quality.
- Version everything: model revision, engine version, config flags, quantization recipe.
- **Runbooks** for common incidents, and **postmortems** after each one.
- SLOs with error budgets (Google SRE book).

---

## 8.9 Cost Engineering

### The cost formula
```
$ per 1M output tokens = (GPU $/hour × GPUs per replica) ÷ (output tokens/s per replica × 3600) × 1e6
```

```python
def cost_per_million(gpu_hourly, gpus, tok_s):
    return gpu_hourly * gpus / (tok_s * 3600) * 1e6

for name, price, gpus, tps in [("H100 TP1, BF16", 2.5, 1, 2500),
                               ("H100 TP1, FP8", 2.5, 1, 4000),
                               ("H200 TP1, FP8", 3.5, 1, 5500)]:
    print(f"{name:16s} ${cost_per_million(price, gpus, tps):.3f} per 1M output tokens")
```
(Prices and throughputs above are placeholders. Plug in your own measured numbers and current quotes.)

### Levers, roughly in order of impact
1. **Right-size the model:** a smaller or distilled model that is good enough beats any kernel optimization.
2. **Quantization** (FP8, then INT4/FP4 where quality allows).
3. **Prefix caching** and prompt design (cache-friendly ordering, shorter prompts).
4. **Batching / utilization**: run near the SLO knee, not far below it.
5. **Hardware choice per workload**: L40S or older GPUs for small models; H200/B200/MI300X-class for big models and long contexts.
6. **Capacity type**: reserved/committed for baseline, on-demand for peaks, spot/preemptible for **batch/offline** work.
7. **Offline batch inference** for anything not interactive (often far cheaper than real-time).
8. **Build vs buy**: self-hosting pays off at steady, high volume; hosted inference APIs (Together, Fireworks, Baseten, Groq, Cerebras and others) or frontier model APIs often win at low or spiky volume. Do the math with real numbers.

---

## 8.10 Security

- **Never load untrusted pickle files** (`.bin`/`.pt` can execute code). Prefer **safetensors** and avoid `trust_remote_code=True` for unknown repos.
- Secrets (HF tokens, API keys) in a secret manager, never in images.
- Tenant isolation: separate rate limits, separate LoRA adapters, careful sharing of prefix caches between tenants (shared cache timing can leak information).
- PII handling in logs: redact or avoid logging prompts by default.
- Network policies: engines should not be reachable directly from the internet; put a gateway in front.
- Protect model weights (proprietary models): access control on storage, encrypted volumes.

### Part 8 Self-Check
- [ ] Why is `nvidia-smi` utilization a poor autoscaling signal? What would you use instead?
- [ ] Design routing for 20 replicas of a chat model with long shared system prompts.
- [ ] p99 TTFT doubled after a deploy but p50 is unchanged. How do you investigate?
- [ ] Compute $/1M tokens for a deployment from your own benchmark numbers.
- [ ] You have a Kubernetes deployment with dashboards, autoscaling and a load-test report.


---

# PART 9 — BEYOND TEXT LLMs

AI startups serve many kinds of models. Each has different bottlenecks.

## 9.1 Embedding and Reranker Models
- Usually **encoder-only** (BERT-style) or decoder models used as encoders. **No decode loop**: one forward pass per input, so the work is **prefill-only and compute-bound.**
- Optimize for **throughput**: dynamic batching by **total token count**, sorting or bucketing inputs by length to reduce padding, FP16/FP8 or INT8, ONNX/TensorRT.
- Servers: Hugging Face **Text Embeddings Inference (TEI)**, **Triton Inference Server**, vLLM and SGLang (which support embedding and pooling models), Infinity.
- Metrics: embeddings/s, p99 latency for single-query search, cost per million embeddings.

**Exercise 9.1:** serve an embedding model, then compare throughput with and without length bucketing at batch sizes 32 and 256.

## 9.2 Vision-Language Models (VLMs)
- Pipeline: **image encoder** (ViT) → projector → image tokens fed into the LLM.
- An image can become hundreds to thousands of tokens, so **TTFT rises with image resolution and count.**
- Optimizations: cache encoder outputs for repeated images, run the encoder separately from the LLM (encoder disaggregation), dynamic-resolution limits, preprocessing (resize/decode) on CPU workers so it doesn't block the engine.
- vLLM and SGLang support most open VLMs (Qwen-VL family, Llama vision models, Gemma vision variants and others).

## 9.3 Speech: ASR, TTS and Voice Agents
- **ASR (speech-to-text, e.g., Whisper-style):** encoder-decoder; measure the **real-time factor** (processing time ÷ audio length). Streaming ASR processes audio in chunks.
- **TTS (text-to-speech):** many modern TTS models are LLM-like (they generate audio tokens) plus a vocoder or codec decoder. The key metric is **time to first audio.**
- **Voice agents:** ASR → LLM → TTS (or a single speech-to-speech model). The total budget for a natural conversation is often well under a second, so every stage must **stream**, and endpointing (detecting when the user stopped speaking) matters as much as model speed.

## 9.4 Diffusion Models (Image and Video)
- Many **denoising steps** (tens), each a full forward pass of a large transformer (DiT) or U-Net, so the work is **compute-bound.**
- Optimizations: **step distillation** (fewer steps), caching intermediate features across steps, FP8 attention and GEMMs, `torch.compile`, CFG batching, **sequence/context parallelism** for long video sequences, VAE decode tiling.
- Serving: request latency is seconds to minutes, so asynchronous job queues are common rather than streaming APIs. vLLM and SGLang have begun extending their engines to image and video generation models.

## 9.5 Reasoning Models
- Generate long hidden "thinking" outputs (thousands of tokens) before answering, so **decode dominates** and requests hold KV cache for a long time.
- Optimizations: speculative decoding (high value here), FP8 KV cache, plenty of KV capacity, and output-length budgets ("thinking budget") exposed to the application.
- Measure **E2E latency** and **cost per completed task**, not just tokens/s.

## 9.6 Agents and Tool Use
- Many **sequential** LLM calls, each re-sending a growing context, so **prefix caching and low TTFT** matter most.
- Structured output for tool calls must be fast and reliable (Part 3.6).
- Session-affinity routing keeps each agent's context hot on one replica.

## 9.7 Edge and On-Device Inference
- Constraints: memory (4–16 GB), power, thermals, no datacenter interconnect.
- Tools: **llama.cpp**, **MLX** (Apple), **ExecuTorch** (PyTorch mobile), **ONNX Runtime Mobile**, **Core ML**, **MLC-LLM**, **LiteRT** (formerly TensorFlow Lite).
- Heavy quantization (4-bit and below), small models (≤ 4B), memory-mapped weights.
- Decode speed ≈ memory bandwidth ÷ model bytes, so it is the same roofline math as on GPUs.

**Exercise 9.7:** run a 4-bit 3B–8B model with llama.cpp or MLX on your laptop. Measure tokens/s and compare with your memory bandwidth ÷ model file size.

## 9.8 Inference for RL and Training Pipelines
AI labs and post-training teams run **massive inference inside training loops** (RL rollouts, synthetic data generation, LLM-as-judge evals). These need very high-throughput offline generation, fast **weight updates** pushed into running inference engines, and sometimes **deterministic / batch-invariant** inference so results are reproducible. This is a growing specialty.

---

# PART 10 — THE RESEARCH FRONTIER (ONGOING)

The field moves in months. Areas active as of late 2026:

| Area | What's happening | Where to read |
|---|---|---|
| **Disaggregation everywhere** | Prefill/decode split, attention/FFN split, KV cache as a distributed storage tier | DistServe, Splitwise, Mooncake; Dynamo and llm-d docs |
| **KV cache management** | Offloading to CPU/SSD/remote (LMCache, Mooncake store), compression, eviction (H2O, SnapKV, StreamingLLM-style) | MLSys / OSDI papers |
| **Low precision** | FP4 (NVFP4/MXFP4) inference, FP4/FP8 training, better PTQ/QAT methods | Vendor blogs, arXiv |
| **Long context** | Sparse attention, hybrid attention + SSM models, context parallelism | Model tech reports |
| **Speculative decoding** | EAGLE-3-style drafts, built-in multi-token prediction, tree speculation | arXiv, engine release notes |
| **Large MoE serving** | Wide EP, expert load balancing, expert offloading, low-latency all-to-all | DeepSeek reports; SGLang/vLLM blogs |
| **Hardware diversity** | AMD ROCm maturity, TPUs via vLLM, Trainium, SRAM-heavy chips, Apple silicon | Vendor docs, SemiAnalysis |
| **Kernel DSLs and compilers** | CuTe DSL, Triton evolution, TileLang, Mojo; AI-assisted kernel generation | GPU MODE community |
| **Deterministic inference** | Batch-invariant kernels for reproducibility in evals and RL | Thinking Machines blog, engine docs |

### How to keep up (a weekly habit)
1. Skim **release notes** for vLLM, SGLang and TensorRT-LLM monthly. They are a free changelog of the state of the art.
2. Read engineering blogs: vLLM, LMSYS/SGLang, PyTorch, NVIDIA Technical Blog, Baseten, Modal, Fireworks, Together, Anyscale.
3. Follow conference proceedings: **MLSys, OSDI, SOSP, NSDI, ASPLOS, EuroSys, NeurIPS, ICML.**
4. Join communities: **GPU MODE** Discord, vLLM and SGLang Slack workspaces.
5. Re-implement one idea per month in your lab repo.


---

# PART 11 — BECOMING JOB-READY

## 11.1 Portfolio Projects

Hiring managers in this field look for **evidence that you measured, optimized and explained something.** Build 4–6 of these, each with a README, graphs and a blog post.

| # | Project | What it proves | From part |
|---|---|---|---|
| 1 | **Mini inference engine** (continuous batching, paged KV, prefix caching, OpenAI API) benchmarked against vLLM ⭐ | You understand engine internals | 6.5 |
| 2 | **Llama from scratch** matching HF logits, plus KV cache and sampling | Transformer mastery | 2.7, 3.2 |
| 3 | **Quantization bake-off** (BF16 vs FP8 vs W4A16 vs GGUF: quality and speed table) | Optimization with evaluation discipline | 5 |
| 4 | **Custom Triton/CUDA kernel** (fused RMSNorm+residual, softmax or attention) with roofline analysis | Kernel skills | 4 |
| 5 | **Engine shoot-out** (vLLM vs SGLang vs TensorRT-LLM on 3 realistic workloads) | Practical judgment | 6 |
| 6 | **Production deployment** (Kubernetes + Helm + autoscaling + Grafana + load test + cost memo) | Platform skills | 8 |
| 7 | **Open-source contributions** (merged PRs to vLLM, SGLang, llama.cpp, FlashInfer, TensorRT-LLM, lm-eval) | You can work in real codebases | — |

**README template for every project:**
1. Problem and goal (one paragraph)
2. Setup (hardware, versions, model, workload)
3. Results (table + 1–3 graphs)
4. Analysis: *why* the numbers are what they are, compared with the theoretical limit
5. What you'd do next

---

## 11.2 Back-of-the-Envelope Problems (With Solutions)

These come up in almost every inference interview. Practice until you can do them in 3 minutes.

**Problem 1: Memory sizing.** Serve Llama-3-70B with FP8 weights to 32 concurrent users with 8K-token contexts. How many H100s?
- Weights: 70.6B × 1 byte ≈ 71 GB
- KV (BF16): 32 × 8,192 × 320 KiB = 80 GiB ≈ 86 GB
- Total ≈ 157 GB + ~8 GB overhead ≈ 165 GB. **Two H100s (160 GB) don't fit**, so use 4×H100 (TP=4) or 2×H200.
- With an **FP8 KV cache**: 43 GB of KV, total ≈ 122 GB, which **fits on 2×H100** at 90% utilization (144 GB).

**Problem 2: Decode speed limit.** Batch-1 tokens/s for Llama-3-70B in BF16 on 8×H100 with TP=8?
- 140 GB ÷ (8 × 3.35 TB/s) = 5.2 ms per token, so **≈ 190 tokens/s theoretical**; expect 50–70% in practice.

**Problem 3: Prefill time.** TTFT for a 4,096-token prompt on Llama-3-8B, one H100?
- Linear layers: 2 × 8B × 4,096 ≈ 65.5 TFLOP
- Attention (causal): ≈ 2 × L × d × S² = 2 × 32 × 4,096 × 4,096² ≈ 4.4 TFLOP
- ≈ 70 TFLOP at about 50% utilization of 989 TFLOPS (≈ 500 TFLOPS) gives **≈ 140 ms** plus queueing.

**Problem 4: Fleet sizing.** 1B output tokens/day, peak-to-average ratio 3, p99 TPOT < 50 ms. Load testing shows one H100 replica sustains 2,500 output tok/s within the SLO. How many GPUs?
- Average: 1e9 ÷ 86,400 ≈ 11,600 tok/s. Peak: ≈ 34,700 tok/s
- 34,700 ÷ 2,500 ≈ 14 replicas, plus 30% headroom → **≈ 18 GPUs**

**Problem 5: Cost.** At $2.50 per H100-hour and 2,500 tok/s, what is the cost per 1M tokens?
- 2,500 × 3,600 = 9M tokens/hour, so $2.50 ÷ 9 ≈ **$0.28 per 1M tokens** (at full utilization; divide by your real average utilization).

**Problem 6: KV transfer.** Disaggregated serving: a 32K-token prompt on Llama-3-70B over a 400 Gb/s (50 GB/s) link?
- 32,768 × 320 KiB = 10 GiB ≈ 10.7 GB, so **≈ 215 ms** unless overlapped layer by layer with prefill compute, or sent over NVLink.

**Problem 7: Large MoE.** A model with 671B total and 37B active parameters in FP8. Where does it fit, and what limits batch-1 decode?
- Weights ≈ 671 GB: **does not fit on 8×H100** (640 GB). Use 8×H200 (≈ 1.1 TB), 8×B200, or 16×H100 across two nodes.
- Batch-1 decode reads mostly the **active** weights (≈ 37 GB) plus attention and KV; on 8×H200 (≈ 38 TB/s aggregate) that is a floor of about 1 ms per token before communication. **All-to-all latency and expert imbalance** usually dominate in practice.

**Problem 8: Little's Law.** 40 requests/s, average E2E latency 8 s. What concurrency must the system hold?
- 40 × 8 = **320 concurrent requests.** At 8K tokens each on Llama-3-8B (1 GiB KV each), that is ≈ 320 GiB of KV, so you need several GPUs' worth of KV cache.

---

## 11.3 System Design Walkthroughs

Use this structure for every design question:
1. **Requirements:** functional, SLOs (TTFT/TPOT/availability), traffic, budget
2. **Estimation:** tokens/s, memory, GPUs (Part 11.2 math)
3. **Model and hardware choice**
4. **Engine and parallelism**
5. **Batching and caching**
6. **Routing, autoscaling and multi-region**
7. **Observability and evals**
8. **Failure modes**
9. **Cost and trade-offs**

### Design 1: Chat platform serving 10 open models to 1M daily users
- **Traffic:** suppose 1M DAU × 10 conversations × 1,500 output tokens ≈ 15B output tokens/day ≈ 174K tok/s average, roughly 500K tok/s peak, unevenly across models (traffic usually follows a power law: two or three models carry most of it).
- **Per model:** size each from its own load-test goodput. Popular small models get TP=1 replicas; 70B-class models get TP=4/8 on H100/H200; a large MoE gets EP across nodes.
- **Engine:** vLLM or SGLang with FP8 weights and KV, prefix caching and chunked prefill.
- **Routing:** gateway (auth, per-user token rate limits) → model router → cache-aware, least-loaded replica selection with session affinity.
- **Scaling:** KEDA on queue depth and KV usage; warm minimum replicas for popular models; scale-to-zero for long-tail models (accepting cold starts).
- **Reliability:** multi-region active-active for top models, health-based ejection, canary deploys with eval gates.
- **Cost:** reserved capacity for baseline, on-demand for peaks, track $/1M tokens per model.

### Design 2: Multi-tenant fine-tuned models (thousands of LoRA adapters)
- One base model per GPU pool with **multi-LoRA batching**; adapters stored in object storage and loaded on demand into GPU and CPU LRU caches.
- Route a tenant's requests to replicas that already hold its adapter (adapter-aware routing).
- Limit adapters per batch (`max-loras`) and the LoRA rank to protect latency.
- Per-tenant quotas, metering and isolation; evaluate each adapter on deploy.

### Design 3: Batch inference, 10B tokens/day at minimum cost
- No latency SLO, so maximize throughput: **offline engine mode** (no HTTP), very large batches, FP8/FP4, sort requests by length.
- **Spot/preemptible GPUs** with checkpointed progress (idempotent work units in a queue).
- Exploit shared prefixes (e.g., the same instructions over many documents).
- Measure **$/1M tokens** and job completion time; consider cheaper GPUs if memory allows.

### Design 4: Low-latency voice agent
- Streaming everything: streaming ASR → LLM with low TTFT (small/fast model, prefix-cached system prompt, speculative decoding, same-region or co-located GPUs) → streaming TTS that starts speaking after the first phrase.
- Budget each stage (for example ASR finalization + LLM first sentence + TTS first audio) and measure the end-to-end p95.
- WebSocket/WebRTC transport, barge-in (cancel generation when the user interrupts), regional deployment near users.

### Design 5: Serving a frontier-scale MoE model
- Hardware: an NVL72-class rack or several 8-GPU nodes with fast InfiniBand.
- **DP attention + wide EP** for MoE layers; expert load balancing with replicated hot experts.
- **P/D disaggregation**: prefill pool sized for TTFT, decode pool sized for TPOT and KV capacity; KV transfer over RDMA.
- KV cache tiering (GPU → CPU → SSD) for multi-turn reuse; KV-aware routing.
- Dynamo/llm-d/SGLang-style orchestration; heavy observability on per-expert load and all-to-all time.

---

## 11.4 Interview Question Bank (With Model Answers)

**Fundamentals**
1. **Why is decode memory-bound?** Each step generates one token per sequence but must read all the weights (and the KV cache) from HBM. Arithmetic intensity ≈ batch size, far below the GPU's ridge point (~300 FLOPs/byte on an H100).
2. **What is the KV cache and how big is it?** Stored keys and values of past tokens, so attention doesn't recompute them. Size = 2 × layers × KV heads × head dim × bytes, per token.
3. **TTFT vs TPOT: what affects each?** TTFT: queueing + prefill (prompt length, model size, prefill compute, prefix-cache hits). TPOT: decode (model bytes, batch size, KV length, interference from prefills).
4. **What is goodput?** Throughput counting only requests that met their SLOs. It stops you "winning" benchmarks by overloading the server.
5. **Why does batching help so much?** Weights loaded once serve every sequence in the batch, so throughput rises almost linearly until compute becomes the bottleneck.

**Engines**

6. **Explain continuous batching.** Scheduling at the level of each decode iteration: finished sequences leave and new ones join every step, instead of waiting for the whole batch.
7. **Explain PagedAttention.** The KV cache is split into fixed-size blocks with a per-sequence block table, like virtual memory. Almost no fragmentation; allows sharing and copy-on-write.
8. **What does chunked prefill solve?** Long prefills stalling decodes. It splits prompts into chunks mixed with decodes, smoothing TPOT while keeping the GPU busy.
9. **Prefix caching: when does it help and how do you maximize it?** Shared system prompts, multi-turn chats, agents and RAG. Put static content first and use session or cache-aware routing.
10. **What happens when the KV cache is full?** New requests wait; running ones may be preempted (recompute or swap). Latency spikes. Fix with more KV capacity (FP8 KV, more GPUs) or lower concurrency.

**Optimization**

11. **W4A16 vs W8A8 FP8?** W4A16 minimizes bytes (best for memory-bound, small-batch decode). FP8 W8A8 also speeds up compute (best for high throughput and prefill on Hopper+), and is usually closer to lossless.
12. **Why do activation outliers matter?** A few huge channels force large quantization scales, crushing the other values. SmoothQuant moves the scale into the weights; FP8's exponent tolerates wide ranges.
13. **How do you validate a quantized model?** lm-eval-harness on relevant tasks, domain evals from real traffic, KL divergence or token agreement, long-context tests; require ≥ 99% recovery.
14. **Explain FlashAttention.** Tiled attention with online softmax that never writes the S×S matrix to HBM. Reduces memory traffic; exact, not approximate.
15. **Explain speculative decoding and when it fails.** A draft proposes k tokens and the target verifies them in one pass; the acceptance rule preserves the distribution exactly. Gains shrink at high batch (compute-bound) or with low acceptance rates.
16. **What do CUDA Graphs fix?** CPU kernel-launch overhead, which dominates small-batch decode steps.

**Distributed**

17. **TP vs PP vs EP?** TP splits matrices (two all-reduces per layer, needs NVLink, lowers latency). PP splits layers (cheap communication, works across nodes, doesn't lower latency). EP splits MoE experts (all-to-all, load-balancing challenges).
18. **Why keep TP within a node?** Per-layer all-reduces are on the critical path; inter-node bandwidth and latency are much worse than NVLink.
19. **What is P/D disaggregation and when do you use it?** Separate prefill and decode pools with KV transfer. Use at scale with strict TPOT SLOs and fast interconnects.

**Production**

20. **How do you autoscale LLM servers?** On queue depth, KV usage or TTFT, not CPU or GPU utilization; keep headroom because cold starts take minutes.
21. **Why is round-robin load balancing bad for LLMs?** Request costs vary enormously, and it destroys prefix-cache locality. Use least-outstanding-tokens plus cache-aware routing.
22. **How do you reduce cold starts?** Pre-pulled images, local or streamed weights, compile caches, warm pools.
23. **How do you roll out a new engine version safely?** Benchmark and eval in staging, canary 1–5% with latency and quality comparison, automatic rollback, pinned versions.
24. **How do you compute cost per million tokens?** GPU $/hour × GPUs ÷ (tokens/s × 3,600) × 1M, at realistic utilization.

**Hardware and kernels**

25. **What is the roofline model?** Attainable FLOP/s = min(peak compute, arithmetic intensity × bandwidth). It tells you whether a kernel is memory- or compute-bound and how close to the limit it is.
26. **What is memory coalescing?** Neighboring threads accessing neighboring addresses so a warp's loads combine into few transactions.
27. **How would you speed up a memory-bound kernel?** Fuse it with neighbors (fewer HBM round trips), use lower precision, vectorize loads, improve coalescing, raise occupancy.
28. **What's the difference between Nsight Systems and Nsight Compute?** Systems shows the whole-program timeline (gaps, overlaps); Compute shows one kernel's achieved bandwidth, FLOPs, occupancy and stall reasons.

**Judgment**

29. **A customer wants lower latency: what do you try, in order?** Measure where the time goes (queue, prefill, decode). Then: prefix caching and prompt changes, FP8, speculative decoding, more TP, smaller or distilled model, better hardware, P/D disaggregation.
30. **Self-host or use an API?** Compare at your real volume and SLO: $/1M tokens, engineering time, utilization, data and compliance needs, and model availability.

---

## 11.5 Debugging Scenarios

Practice talking through these out loud. Interviewers care about your **method**.

| Symptom | Likely causes | How to investigate |
|---|---|---|
| Throughput dropped 30% after an engine upgrade | Changed defaults (batch limits, attention backend, CUDA graph sizes, prefix caching), a kernel regression, a different chat template causing longer outputs | Diff configs and logs; re-run a fixed benchmark on old and new; check output length distribution; profile with Nsight Systems |
| p99 TTFT spikes, p50 fine | Queueing under bursts, long prompts not chunked, preemptions, cold replicas joining, cache misses after rebalancing | Queue-time metric, preemption counter, prompt-length histogram, per-replica breakdown |
| TPOT jitters every few seconds | Large prefills interleaved with decode, garbage collection, Python stalls, CPU contention for detokenization | Chunk size, Nsight timeline gaps, CPU usage of the API server process |
| GPU "100% utilized" but low throughput | Small batches (memory-bound), launch overhead, slow kernels, waiting on communication | Batch-size metric, Nsight Systems, Nsight Compute on top kernels |
| Quantized model passes benchmarks but users complain | Evals don't cover the domain (code, other languages, long context), wrong calibration data, KV quantization hurting long contexts | Domain evals from logs, compare per-category, A/B with users |
| Model output is gibberish on the server, fine locally | Wrong chat template, missing BOS/EOS, wrong RoPE scaling or `max-model-len`, dtype mismatch, tokenizer mismatch | Render the exact prompt; compare logits for one prompt between HF and the server |
| OOM errors under load | `max-model-len` too high, memory utilization too aggressive, other processes on the GPU, large-batch activation peaks | Engine startup logs (KV blocks allocated), `nvidia-smi`, lower limits |
| Multi-GPU server hangs | NCCL issues (topology, `/dev/shm` too small, firewall between nodes), one GPU faulty | `NCCL_DEBUG=INFO`, check shm size, DCGM diagnostics, test each GPU alone |

---

## 11.6 Job Search Strategy

**Who hires inference engineers:**
- AI labs (inference and serving teams)
- Inference platforms and providers (serverless model APIs, dedicated deployment platforms)
- GPU clouds / neoclouds
- Hardware companies (NVIDIA, AMD, AI chip startups) for software, kernels and solutions roles
- Companies behind open-source engines
- Any AI product company that self-hosts models at scale

**How to stand out:**
1. **Visible open-source work** in inference projects is often the fastest route; maintainers and companies notice contributors.
2. **Public write-ups** of your benchmarks and optimizations (blog, GitHub, LinkedIn/X).
3. **Community presence:** GPU MODE Discord, vLLM/SGLang Slack, local ML systems meetups.
4. **Tailor your resume to numbers:** "Reduced p99 TTFT 42% by enabling prefix-aware routing" beats "worked on LLM serving."
5. **Apply to adjacent roles** (ML platform, MLOps, SRE for AI) if you are early-career, and grow into inference from there.

**Resume bullet examples:**
- "Built a continuous-batching inference engine with paged KV cache and prefix caching in Python; reached X% of vLLM throughput on Llama-3-8B."
- "Quantized Qwen-2.5-7B to FP8 and W4A16; FP8 retained 99.6% of GSM8K/MMLU accuracy and increased max throughput 1.7×."
- "Wrote a fused Triton RMSNorm+residual kernel achieving 85% of peak HBM bandwidth on an H100."
- "Deployed vLLM on Kubernetes with KEDA autoscaling on queue depth; cut GPU cost 35% at the same p99 SLO."
(Use your own real numbers.)

---

# APPENDICES

## Appendix A — Formula Cheat Sheet

```
Weights (bytes)                 = params × bytes_per_param
KV per token (bytes)            = 2 × layers × kv_heads × head_dim × bytes_per_elem
KV total                        = KV_per_token × Σ tokens of all active sequences
Forward FLOPs per token         ≈ 2 × active_params  (+ ≈ 4 × layers × d_model × context for attention)
Prefill FLOPs                   ≈ 2 × params × prompt_tokens  (+ ≈ 2 × layers × d_model × S² causal attention)
Matmul FLOPs (M×K @ K×N)        = 2 × M × K × N
Arithmetic intensity            = FLOPs ÷ bytes moved
Ridge point                     = peak FLOP/s ÷ peak bandwidth   (H100 BF16 ≈ 295 FLOPs/byte)
Decode intensity (16-bit wts)   ≈ batch size   (≈ 2 × batch for 8-bit weights)
Batch-1 decode ceiling (tok/s)  ≈ bandwidth ÷ bytes read per step
E2E latency                     = TTFT + TPOT × (output_tokens − 1)
Little's Law                    : concurrency = arrival_rate × latency
$ per 1M tokens                 = GPU_$/hr × GPUs ÷ (tok/s × 3600) × 1e6
Spec-decode tokens per pass     = (1 − α^(k+1)) ÷ (1 − α)
Ring all-reduce traffic per GPU ≈ 2 × (N−1)/N × message size
```

**Bytes per parameter:** FP32 4 · BF16/FP16 2 · FP8/INT8 1 · INT4/FP4 0.5 (+ scales)

**Model configs to memorize:**

| Model | Params | Layers | d | KV heads | head_dim | KV/token BF16 |
|---|---|---|---|---|---|---|
| Llama-3-8B | 8.0B | 32 | 4096 | 8 | 128 | 128 KiB |
| Llama-3-70B | 70.6B | 80 | 8192 | 8 | 128 | 320 KiB |

## Appendix B — Hardware Reference
See Part 4.9 for the accelerator table and Part 7.1 for interconnects. Always confirm specs in vendor datasheets and check whether FLOPS figures include sparsity.

## Appendix C — Resource Library

### Books (start with the first two)
- **Inference Engineering** — Philip Kiely (Baseten, 2026; free online): practitioner's overview of the whole field
- **How to Scale Your Model** — Google DeepMind (free online): roofline and parallelism thinking
- **The Ultra-Scale Playbook** — Hugging Face (free online): parallelism in depth
- **Machine Learning Engineering** — Stas Bekman (free on GitHub): hardware, debugging, networking
- **Programming Massively Parallel Processors** — Hwu, Kirk, El Hajj: the CUDA textbook
- **Build a Large Language Model (From Scratch)** — Sebastian Raschka
- **AI Engineering** — Chip Huyen (includes inference optimization)
- **Site Reliability Engineering** — Google (free online)
- **Fluent Python** — Luciano Ramalho

### Courses and videos
- Andrej Karpathy — *Neural Networks: Zero to Hero*
- **GPU MODE** lecture series (YouTube)
- Stanford **CS336** — Language Modeling from Scratch
- CMU **Deep Learning Systems** (dlsyscourse.org)
- MIT **6.5940 TinyML and Efficient Deep Learning** (Song Han)
- NVIDIA Deep Learning Institute courses on CUDA and TensorRT-LLM

### Essential papers (reading order)
1. Attention Is All You Need (2017)
2. Megatron-LM (2019)
3. FlashAttention (2022), FlashAttention-2 (2023), FlashAttention-3 (2024)
4. Orca: A Distributed Serving System for Transformer-Based Generative Models (OSDI 2022)
5. LLM.int8() (2022), SmoothQuant (2022), GPTQ (2022), AWQ (2023)
6. Fast Inference from Transformers via Speculative Decoding (2022)
7. Efficient Memory Management for LLM Serving with PagedAttention (SOSP 2023)
8. GQA (2023); DeepSeek-V2 (MLA, 2024)
9. Medusa (2024); EAGLE, EAGLE-2, EAGLE-3
10. SGLang: Efficient Execution of Structured Language Model Programs (2024)
11. Sarathi-Serve (OSDI 2024)
12. DistServe (OSDI 2024), Splitwise (ISCA 2024), Mooncake (2024)
13. DeepSeek-V3 Technical Report (2024)
14. S-LoRA / Punica (multi-LoRA serving)

### Blogs and articles
- Kipply — *Transformer Inference Arithmetic*
- Horace He — *Making Deep Learning Go Brrrr From First Principles*
- Lilian Weng — *Large Transformer Model Inference Optimization*
- Simon Boehm — *How to Optimize a CUDA Matmul Kernel*
- Maarten Grootendorst — *A Visual Guide to Quantization*
- Thinking Machines Lab — *Defeating Nondeterminism in LLM Inference*
- Engineering blogs: vLLM, LMSYS/SGLang, PyTorch, NVIDIA Technical Blog, Baseten, Modal, Fireworks, Together, Anyscale

### Code to read (in this order)
1. **nanoGPT / nanochat** (Karpathy)
2. **gpt-fast** (PyTorch): fast inference in about 1,000 lines
3. **nano-vllm**: compact vLLM-style engine
4. **Triton tutorials**
5. **vLLM** and **SGLang** (scheduler, KV cache manager, model runner)
6. **FlashInfer**, **FlashAttention**, **llama.cpp/ggml** (kernels)

### Tools to install and practice
vLLM · SGLang · TensorRT-LLM · llama.cpp · PyTorch · Triton · CUDA Toolkit · Nsight Systems/Compute · lm-evaluation-harness · llm-compressor · TensorRT Model Optimizer · guidellm / genai-perf · Docker · Kubernetes + Helm · KEDA · Prometheus + Grafana · Ray

## Appendix D — Glossary

| Term | Meaning |
|---|---|
| **Arithmetic intensity** | FLOPs per byte of memory traffic |
| **All-reduce / all-to-all** | Collective operations: sum across GPUs / personalized exchange between all GPUs |
| **AWQ / GPTQ** | Popular 4-bit weight-only quantization methods |
| **Block table** | Per-sequence map from logical to physical KV blocks (PagedAttention) |
| **Chunked prefill** | Splitting long prompts into chunks interleaved with decode steps |
| **Continuous batching** | Adding/removing requests at every decode iteration |
| **CUDA Graph** | A recorded sequence of kernel launches replayed with one launch |
| **Decode** | Generating output tokens one at a time; memory-bound |
| **DP / TP / PP / EP / CP** | Data / tensor / pipeline / expert / context parallelism |
| **FlashAttention** | Exact attention computed in tiles without materializing the S×S matrix |
| **FP8 / NVFP4 / MXFP4** | Low-precision floating-point formats for fast inference |
| **Goodput** | Throughput of requests that meet the SLO |
| **GQA / MQA / MLA** | Attention variants that shrink the KV cache |
| **HBM** | High-bandwidth memory on the GPU |
| **ITL / TPOT** | Inter-token latency / time per output token |
| **KV cache** | Stored keys and values of previous tokens |
| **LoRA** | Low-rank adapter for cheap fine-tuning; many can share one base model |
| **MoE** | Mixture of Experts; only some parameters are active per token |
| **NCCL** | NVIDIA's collective communication library |
| **NVLink / NVSwitch** | High-bandwidth GPU-to-GPU interconnect |
| **P/D disaggregation** | Prefill and decode on separate GPU pools |
| **PagedAttention** | Block-based KV cache management |
| **Prefill** | Processing the prompt in one pass; compute-bound |
| **Prefix caching / RadixAttention** | Reusing KV blocks across requests with shared prefixes |
| **Preemption** | Evicting a running sequence when KV memory runs out |
| **Roofline** | Model relating arithmetic intensity to attainable performance |
| **RoPE** | Rotary position embeddings |
| **SLO** | Service level objective (e.g., p99 TTFT < 1 s) |
| **Speculative decoding** | Draft several tokens cheaply and verify them in one target pass |
| **Tensor Core** | GPU unit specialized for matrix multiplication |
| **TTFT** | Time to first token |
| **Warp** | 32 GPU threads executing in lockstep |

## Appendix E — 36-Week Schedule and Progress Checklist

| Weeks | Part | Main deliverable | ✓ |
|---|---|---|---|
| 1–3 | 1. Prerequisites | Async SSE server + TTFT client; FP formats notebook | ☐ |
| 4–7 | 2. Transformers | Llama from scratch matching HF logits; sampling | ☐ |
| 8–10 | 3. Inference basics | KV cache speedup; KV calculator; first vLLM benchmark with graphs | ☐ |
| 11–15 | 4. GPU and kernels | CUDA vec-add/softmax/matmul; Triton softmax and RMSNorm; roofline write-up; CUDA Graph demo | ☐ |
| 16–19 | 5. Optimization | Quantization bake-off (quality + speed); FlashAttention reference; speculative decoding sweep | ☐ |
| 20–23 | 6. Serving engines | **Mini engine** + vLLM comparison; engine shoot-out; tuning report | ☐ |
| 24–26 | 7. Distributed | TP MLP with torchrun; 70B TP=4 vs TP=8 comparison; MoE experiment | ☐ |
| 27–30 | 8. Production | Kubernetes + Helm + KEDA + Grafana; load test; cost memo; chaos test | ☐ |
| 31–32 | 9. Other modalities | Embedding throughput; VLM TTFT vs resolution; laptop llama.cpp/MLX | ☐ |
| 33–36 | 11. Job prep | Portfolio READMEs, 3+ blog posts, mock interviews, OSS PRs | ☐ |
| Ongoing | 10. Frontier | One paper and one release-notes review per month | ☐ |

### Final job-ready checklist
- [ ] I can derive weight memory, KV cache size and batch-1 decode speed for any model and GPU from memory.
- [ ] I can explain prefill vs decode on a roofline diagram.
- [ ] I can deploy, configure, benchmark and tune vLLM **and** SGLang.
- [ ] I can quantize a model to FP8 and INT4 and prove its quality with evals.
- [ ] I can write, verify and profile a Triton kernel.
- [ ] I can choose TP/PP/EP/DP for a given model and cluster and justify it.
- [ ] I can deploy an autoscaled, observable LLM service on Kubernetes.
- [ ] I can produce a $/1M-tokens analysis and a hardware recommendation.
- [ ] I can explain continuous batching, PagedAttention, prefix caching, chunked prefill, speculative decoding, FlashAttention and P/D disaggregation at a whiteboard.
- [ ] I have 4+ portfolio projects with write-ups and at least one merged open-source PR.

---

> **Final advice:** the people who get hired in inference say things like *"I measured X, found the bottleneck was Y, changed Z and got a 2.3× improvement. Here's the graph, and here's why it can't go much further."* Build that habit from week one, and this field will reward you.
