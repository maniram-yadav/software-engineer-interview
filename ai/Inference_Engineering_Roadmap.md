# Inference Engineering: From Zero to Job-Ready

> A complete, self-paced curriculum for becoming an **AI Inference Engineer**: the person who makes trained models fast, cheap, and reliable in production.
>
> Last updated: December 2026. Hardware specs and tool versions change quickly, so check official docs before relying on any exact number.

---

## Table of Contents

0. [What an Inference Engineer Actually Does](#0-what-an-inference-engineer-actually-does)
1. [How to Use This Roadmap](#1-how-to-use-this-roadmap)
2. [Phase 0: Prerequisites](#phase-0-prerequisites-weeks-1-3)
3. [Phase 1: Deep Learning & Transformer Fundamentals](#phase-1-deep-learning--transformer-fundamentals-weeks-4-7)
4. [Phase 2: LLM Inference Fundamentals](#phase-2-llm-inference-fundamentals-weeks-8-10)
5. [Phase 3: GPU Architecture & Performance Engineering](#phase-3-gpu-architecture--performance-engineering-weeks-11-15)
6. [Phase 4: Model-Level Optimization](#phase-4-model-level-optimization-weeks-16-19)
7. [Phase 5: Serving Systems & Inference Engines](#phase-5-serving-systems--inference-engines-weeks-20-23)
8. [Phase 6: Distributed & Multi-GPU Inference](#phase-6-distributed--multi-gpu-inference-weeks-24-26)
9. [Phase 7: Production Infrastructure, Reliability & Cost](#phase-7-production-infrastructure-reliability--cost-weeks-27-30)
10. [Phase 8: Beyond Text LLMs](#phase-8-beyond-text-llms-weeks-31-32)
11. [Phase 9: The Research Frontier](#phase-9-the-research-frontier-ongoing)
12. [Phase 10: Becoming Job-Ready](#phase-10-becoming-job-ready-weeks-33-36)
13. [Cheat Sheet: Formulas & Numbers to Memorize](#cheat-sheet-formulas--numbers-to-memorize)
14. [Master Resource List](#master-resource-list)
15. [Glossary](#glossary)

---

## 0. What an Inference Engineer Actually Does

Training happens once; inference runs every time a user sends a request. An inference engineer owns the gap between **"the model works"** and **"the model works at 50 ms latency, 10,000 requests per second, at $0.20 per million tokens, with 99.9% uptime."**

### The three layers of the job

| Layer | You work on | Typical questions |
|---|---|---|
| **Model / kernel** | Quantization, attention kernels, CUDA/Triton, compilation | "Why is this matmul only hitting 40% of peak?" "Can we run FP8 without losing quality?" |
| **Engine / runtime** | Batching, KV cache, scheduling, speculative decoding, parallelism | "How many concurrent requests fit on one H100?" "Should we disaggregate prefill and decode?" |
| **Platform / production** | Kubernetes, autoscaling, routing, observability, cost | "Why did p99 latency spike at 3 AM?" "How many GPUs do we need for launch?" |

Most job postings want someone strong in **one** layer and comfortable in the other two. Common titles:

- Inference Engineer / ML Inference Engineer
- Model Performance Engineer / ML Performance Engineer
- ML Systems Engineer / ML Infrastructure Engineer
- GPU Kernel Engineer (deep end of the model layer)
- Member of Technical Staff, Inference (at AI labs)
- Forward Deployed Engineer, Inference (customer-facing at platform companies)

### What employers ask for (patterns from 2026 job postings)

- Hands-on production experience with **vLLM, SGLang, or TensorRT-LLM**
- **Quantization** (FP8, INT8, INT4/AWQ/GPTQ, FP4) and understanding of the quality trade-offs
- Understanding of **batching, latency vs throughput, and parallelism strategies** (TP, PP, EP)
- **Kubernetes + GPUs**, Docker, cloud (AWS/GCP/Azure), sometimes Slurm
- **Profiling** (Nsight Systems/Compute, PyTorch profiler) and benchmarking discipline
- Supporting many model classes: dense LLMs, **MoE**, hybrid attention/SSM, multimodal, embedding, reward models
- Strong **Python**; **C++/CUDA** or **Triton** for kernel-heavy roles; **Rust/Go** sometimes for routers and gateways

---

## 1. How to Use This Roadmap

- **Total time:** about 8–9 months at 15–20 hours/week. Faster if you already know ML or systems.
- **Each phase has:** Concepts → Resources → Hands-on Labs → Checkpoint (you're ready to move on when you can answer these without notes).
- **Rule of thumb:** for every hour of reading, spend one hour typing code and measuring things. Inference engineering is an empirical discipline; you're hired for what you've *measured*, not what you've read.
- **Keep a lab notebook** (a GitHub repo with markdown notes + benchmark results). It becomes your portfolio.

### Hardware access (you don't need to own a GPU)

| Option | Good for | Approximate cost |
|---|---|---|
| Google Colab / Kaggle (free T4/P100) | Phases 1–2, small models | Free |
| Colab Pro, Lightning AI, Modal, RunPod, Vast.ai, Lambda | Phases 3–6, A100/H100 by the hour | ~$0.50–$4/GPU-hour |
| Your own consumer GPU (RTX 3090/4090/5090) | Kernel work, llama.cpp, quantization | One-time |
| Mac with Apple silicon | llama.cpp, MLX, local inference | Already owned |

Budget around **$100–$300 total** in cloud GPU time for the whole roadmap if you shut instances down when finished.

---

## Phase 0: Prerequisites (Weeks 1–3)

Skip whatever you already know.

### 0.1 Python (strong)
- Data structures, generators, decorators, context managers, type hints
- `asyncio` (critical — every serving framework is async), threading vs multiprocessing, the GIL
- Packaging: `pip`, `uv`, virtual environments, `pyproject.toml`
- **Resources:** *Fluent Python* (Ramalho); Real Python's asyncio guide

### 0.2 Linux & systems basics
- Shell, processes, signals, `top`/`htop`, `nvidia-smi`, `ssh`, `tmux`, file descriptors
- Networking: TCP, HTTP/1.1 vs HTTP/2, gRPC, WebSockets, **Server-Sent Events (SSE)** — LLM streaming uses SSE
- Memory: virtual memory, pages, caches (L1/L2/L3), why memory bandwidth matters
- **Resources:** *The Linux Command Line* (free online); *Computer Systems: A Programmer's Perspective* chapters 1, 5, 6, 9

### 0.3 Math you actually need
- **Linear algebra:** matrix multiplication (and its FLOP count: an `(M×K) @ (K×N)` matmul costs `2·M·K·N` FLOPs), transposes, dot products
- **Probability:** softmax, distributions, sampling, log-probabilities, KL divergence
- **Numerics:** floating point (sign/exponent/mantissa), FP32 vs FP16 vs BF16 vs FP8 vs INT8, overflow/underflow, why BF16 is popular
- **Resources:** 3Blue1Brown *Essence of Linear Algebra*; "What Every Computer Scientist Should Know About Floating-Point Arithmetic"

### 0.4 C++ basics (needed later for CUDA)
- Pointers, memory allocation, templates, compilation & linking, CMake basics
- **Resources:** learncpp.com (chapters 1–12 are enough to start)

### Checkpoint
- [ ] Can you write an async HTTP server in Python that streams tokens via SSE?
- [ ] Can you explain why BF16 has the same range as FP32 but less precision?
- [ ] How many FLOPs is a `(4096×4096) @ (4096×4096)` matmul? (Answer: ~137 GFLOPs)

---

## Phase 1: Deep Learning & Transformer Fundamentals (Weeks 4–7)

You cannot optimize what you don't understand. Know the transformer down to every tensor shape.

### 1.1 Neural network basics
- Forward pass, backprop (enough to understand why inference doesn't need it), loss, optimizers
- Layers: Linear, Embedding, LayerNorm/RMSNorm, activations (GELU, SiLU/SwiGLU)

### 1.2 PyTorch fluency
- Tensors, dtypes, devices, `torch.no_grad()` / `torch.inference_mode()`
- `nn.Module`, `state_dict`, loading weights from `safetensors`
- Memory layout: contiguous vs strided tensors, views, `.to()` costs

### 1.3 The Transformer, deeply
Be able to draw it and write it from memory:
- **Tokenization:** BPE, SentencePiece, tiktoken; vocab size; why token count ≠ word count
- **Embeddings** and **positional encoding:** absolute, **RoPE** (rotary — used by almost all modern LLMs), ALiBi; context-extension tricks (YaRN, NTK scaling)
- **Self-attention:** Q, K, V projections; `softmax(QKᵀ/√d)·V`; causal mask; O(n²) cost
- **Multi-head attention (MHA)** → **Multi-Query (MQA)** → **Grouped-Query Attention (GQA)** → **Multi-head Latent Attention (MLA, DeepSeek)** — these exist mainly to **shrink the KV cache**
- **MLP / FFN block:** up-projection, activation, down-projection; SwiGLU (gate + up)
- **Residual connections**, pre-norm vs post-norm
- **Decoder-only** architecture (GPT, Llama, Qwen, Mistral, DeepSeek) vs encoder-only (BERT, embedding models) vs encoder-decoder (T5, Whisper)
- **Mixture of Experts (MoE):** router, top-k experts, total vs active parameters (e.g., a model may have hundreds of billions of total parameters but only tens of billions active per token)
- **Newer variants:** sliding-window attention, hybrid attention + state-space models (Mamba-style), linear attention

### 1.4 Parameter counting (do this by hand)
For a Llama-style dense model with hidden size `d`, `L` layers, FFN size `f`, vocab `V`:
- Attention per layer ≈ `d·d (Q) + 2·d·(n_kv·head_dim) (K,V) + d·d (O)`
- MLP per layer (SwiGLU) ≈ `3·d·f`
- Embeddings ≈ `V·d` (×2 if the output head isn't tied)

### Resources
- Andrej Karpathy, **"Neural Networks: Zero to Hero"** (YouTube) — especially "Let's build GPT" and "Let's build the GPT Tokenizer"
- **nanoGPT** / **nanochat** repos (Karpathy)
- Jay Alammar, *The Illustrated Transformer*
- "Attention Is All You Need" (Vaswani et al., 2017)
- Sebastian Raschka, *Build a Large Language Model (From Scratch)*
- Hugging Face `transformers` source for `modeling_llama.py` — read it line by line

### Hands-on Labs
1. **Implement a Llama-style decoder in ~300 lines of PyTorch** (RMSNorm, RoPE, GQA, SwiGLU). Load real weights from a small model (e.g., Llama-3.2-1B or Qwen-2.5-0.5B) and match Hugging Face's output logits.
2. **Write a naive generation loop** (greedy, then temperature + top-k + top-p). Notice how slow it is — you'll fix this in Phase 2.
3. **Count parameters by hand** for Llama-3-8B and verify against `sum(p.numel() for p in model.parameters())`.

### Checkpoint
- [ ] Write out the shapes of Q, K, V, and the attention scores for batch `B`, sequence `S`, heads `H`, head dim `D`.
- [ ] Why does GQA reduce memory but barely affect quality?
- [ ] For an MoE model, why is *memory* determined by total params but *compute per token* by active params?

---

## Phase 2: LLM Inference Fundamentals (Weeks 8–10)

This is the core mental model of the entire field. Master it.

### 2.1 The two phases of generation
| | **Prefill** | **Decode** |
|---|---|---|
| What | Process the whole prompt in one forward pass | Generate one token at a time |
| Parallelism | All prompt tokens at once | Sequential, one token per step |
| Bottleneck | **Compute-bound** (big matmuls) | **Memory-bandwidth-bound** (reload all weights to produce one token) |
| Drives which metric | **TTFT** (time to first token) | **TPOT / ITL** (time per output token) |

### 2.2 The KV cache
- Without it, every decode step recomputes attention over all previous tokens. With it, you store each token's K and V once and reuse them.
- **KV cache size per token** = `2 × n_layers × n_kv_heads × head_dim × bytes_per_element`
  - Llama-3-8B (32 layers, 8 KV heads, head_dim 128, FP16): `2×32×8×128×2 = 131,072 bytes ≈ 128 KiB/token`
  - Llama-3-70B (80 layers, 8 KV heads, 128, FP16): `≈ 320 KiB/token`
  - So a single 128K-token request on 70B needs about **40 GiB** of KV cache alone.
- The KV cache, not the weights, is usually what limits **how many users fit on one GPU.**

### 2.3 Memory math for a deployment
```
GPU memory needed ≈ weights + KV cache + activations + framework overhead
weights          = params × bytes_per_param      (8B × 2 bytes = 16 GB in BF16)
KV cache         = kv_bytes_per_token × total tokens across all concurrent requests
```

### 2.4 Performance metrics (know these cold)
- **TTFT** — Time To First Token (dominated by prefill + queueing)
- **TPOT / ITL** — Time Per Output Token / Inter-Token Latency (decode speed; ~20–50 ms feels like fast reading)
- **E2E latency** = TTFT + TPOT × (output_tokens − 1)
- **Throughput** — total tokens/sec across all users (input and output measured separately)
- **Goodput** — throughput of requests that *meet* the latency SLO (the metric that actually matters)
- **Percentiles:** p50, p90, p99. Never report only the average.
- **Concurrency vs request rate (QPS)** — related by **Little's Law**: `concurrency = arrival_rate × latency`
- **Cost:** $/1M tokens = (GPU $/hour) / (tokens/hour ÷ 1,000,000)

### 2.5 The fundamental trade-off
Bigger batches → higher throughput, lower cost per token, **but** higher per-user latency. Every inference decision is positioning on this curve. Learn to plot **throughput vs latency** curves for different batch sizes or concurrency levels.

### 2.6 Sampling & decoding
- Greedy, temperature, top-k, top-p (nucleus), min-p, repetition/presence/frequency penalties
- Beam search (rare for chat LLMs now)
- Logprobs, stop sequences, max tokens, EOS handling
- **Structured output / constrained decoding:** JSON schema, regex, grammar-based (xgrammar, Outlines, llguidance) — very common in production for tool calling

### 2.7 APIs and serving interface
- The **OpenAI-compatible API** (`/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`) is the de facto standard
- Chat templates (Jinja) and why getting them wrong silently ruins quality
- Streaming via SSE, tool/function calling, multimodal inputs

### Resources
- **"Inference Engineering"** by Philip Kiely (Baseten, 2026) — free online book; excellent practical overview of the whole field
- Lilian Weng, *Large Transformer Model Inference Optimization*
- Kipply's blog, *Transformer Inference Arithmetic* — the classic on inference math
- Horace He, *Making Deep Learning Go Brrrr From First Principles*
- Databricks / Anyscale / NVIDIA blogs on LLM inference performance metrics

### Hands-on Labs
1. **Add a KV cache to your Phase 1 model.** Measure tokens/sec before vs after (expect a large speedup on long sequences).
2. **Build a KV cache calculator** (CLI or small web page): input model config + context length + concurrency → output memory needed and max concurrent users per GPU.
3. **Benchmark a real server:** run vLLM with a small model, use its built-in benchmarking tool (or `genai-perf`/`guidellm`) at concurrency 1, 4, 16, 64, 256. Plot TTFT p50/p99, TPOT, and throughput. Write up what you see.
4. **Implement top-p and min-p sampling** from scratch and compare outputs.

### Checkpoint
- [ ] Why is decode memory-bound? Explain it with numbers for an 8B model on an H100.
- [ ] A user complains that "the first token is slow but then it's fast." What's likely happening and what would you look at?
- [ ] How many concurrent 8K-token conversations fit on an 80 GB GPU serving Llama-3-8B in BF16?

---

## Phase 3: GPU Architecture & Performance Engineering (Weeks 11–15)

This phase separates people who *use* inference tools from people who *build and tune* them.

### 3.1 GPU architecture
- **SMs** (streaming multiprocessors), warps (32 threads), thread blocks, grids
- **Memory hierarchy:** registers → shared memory / L1 (very fast, tiny) → L2 → **HBM** (large, "slow") → host RAM via PCIe (much slower)
- **Tensor Cores** — specialized matmul units; supported dtypes per generation (FP16/BF16 → FP8 on Hopper → FP4 on Blackwell)
- **Interconnects:** PCIe vs **NVLink**/NVSwitch (intra-node), **InfiniBand/RoCE** (inter-node)
- **Generations to know:** Ampere (A100), Hopper (H100, H200), Blackwell (B200, GB200/GB300 NVL72 rack systems), plus AMD Instinct (MI300X, MI325X, MI355X)

### 3.2 The Roofline model (the single most useful mental tool)
- **Arithmetic intensity** = FLOPs / bytes moved
- **Ridge point** = peak FLOPs / peak bandwidth. H100 SXM: ~989 TFLOPS (dense BF16) / ~3.35 TB/s ≈ **~295 FLOPs/byte**
- Below the ridge → memory-bound; above → compute-bound
- For decode with BF16 weights, arithmetic intensity ≈ **batch size**. So decode stays memory-bound until batch size reaches the hundreds. This is *why* batching is so powerful.
- **Batch-1 decode speed ceiling** ≈ memory bandwidth / model bytes. 8B BF16 (16 GB) on H100: 3.35 TB/s ÷ 16 GB ≈ **~210 tokens/s** theoretical max.

### 3.3 CUDA programming
- Kernels, `<<<grid, block>>>`, thread indexing, synchronization
- **Memory coalescing**, shared memory tiling, bank conflicts, occupancy
- Streams, events, async memcpy, pinned memory
- **CUDA Graphs** — capture a sequence of kernel launches and replay it; essential for decode where launch overhead dominates
- Reductions, softmax, matmul (naive → tiled → tensor-core)

### 3.4 Triton (OpenAI Triton)
- Python-based GPU kernel language, block-level programming
- Used heavily in vLLM, SGLang, and `torch.compile`'s backend
- Easier on-ramp than CUDA, and often good enough for production kernels

### 3.5 Libraries and abstractions to recognize
- **cuBLAS / cuBLASLt** (GEMMs), **cuDNN**, **CUTLASS / CuTe** (templated GEMM building blocks), **CuTe DSL** (Python)
- **FlashInfer** (attention kernels library used by many engines), **ThunderKittens**, **DeepGEMM** (FP8 GEMMs from DeepSeek)
- **NCCL** (collective communication), **NVSHMEM**
- AMD: **ROCm, HIP, rocBLAS, Composable Kernel**

### 3.6 Profiling & measurement
- `nvidia-smi`, `nvtop`, DCGM metrics
- **PyTorch Profiler** + Chrome trace / Perfetto
- **NVIDIA Nsight Systems** (timeline: where is time going? GPU idle gaps? CPU overhead?)
- **NVIDIA Nsight Compute** (single-kernel deep dive: achieved bandwidth, occupancy, stalls)
- Benchmarking hygiene: warmup, `torch.cuda.synchronize()`, CUDA events, many iterations, report variance

### Resources
- **GPU MODE** (formerly CUDA MODE) — YouTube lectures + Discord; the best community for this
- *Programming Massively Parallel Processors* (Hwu, Kirk, El Hajj) — the CUDA textbook
- NVIDIA CUDA C++ Programming Guide & Best Practices Guide
- Simon Boehm, *How to Optimize a CUDA Matmul Kernel for cuBLAS-like Performance* (blog)
- Official Triton tutorials (vector add → fused softmax → matmul → FlashAttention)
- Google DeepMind, *How to Scale Your Model* (online book; TPU-focused but the roofline chapters are universal)
- Stas Bekman, *Machine Learning Engineering* (open book on GitHub)
- LeetGPU / Tensara — practice GPU programming problems online

### Hands-on Labs
1. **CUDA:** vector add → reduction → softmax → tiled matmul. Compare your matmul to cuBLAS and write up the gap.
2. **Triton:** implement a fused softmax and a fused RMSNorm. Benchmark against PyTorch eager.
3. **Roofline exercise:** for your Phase 2 vLLM benchmark, compute the theoretical bandwidth-bound ceiling and how close you got.
4. **Profile a decode step** with Nsight Systems. Identify kernel launch overhead, then enable CUDA Graphs and measure the change.
5. **Write a fused kernel** (e.g., RoPE + something, or dequant + matmul) and get a measurable speedup.

### Checkpoint
- [ ] Explain the roofline model and place prefill and decode on it.
- [ ] Why do CUDA Graphs help decode much more than prefill?
- [ ] What's the difference between what Nsight Systems and Nsight Compute tell you?

---

## Phase 4: Model-Level Optimization (Weeks 16–19)

Make the model itself cheaper to run.

### 4.1 Quantization (the highest-leverage skill in this phase)
- **Concepts:** scale, zero-point, symmetric vs asymmetric, per-tensor / per-channel / per-group (block) quantization, outliers
- **Weight-only quantization (W4A16, W8A16):** **GPTQ**, **AWQ**, HQQ — great for memory-bound decode
- **Weight + activation (W8A8):** **SmoothQuant**, INT8, **FP8 (E4M3/E5M2)** — uses faster tensor-core math; FP8 is now a production default on Hopper and newer
- **4-bit floating point:** **NVFP4**, **MXFP4** (microscaling formats), native on Blackwell
- **KV cache quantization:** FP8 or INT8 KV cache — doubles the number of concurrent users
- **Formats/tools:** GGUF (llama.cpp), **llm-compressor** (vLLM project), **NVIDIA TensorRT Model Optimizer (ModelOpt)**, AutoAWQ / GPTQModel, bitsandbytes
- **Evaluate quality:** perplexity, plus task evals (MMLU, GSM8K, HumanEval, your own domain evals) using **lm-evaluation-harness**. *Never ship a quantized model without evals.*

### 4.2 Attention optimization
- **FlashAttention 1/2/3** (and newer versions): tiling + online softmax so the full attention matrix never sits in HBM
- **PagedAttention** (vLLM): KV cache stored in fixed-size blocks like OS virtual memory → near-zero fragmentation
- **FlashDecoding / split-KV:** parallelize decode attention across the sequence dimension for long contexts
- **MLA** kernels (FlashMLA), sliding-window, sparse attention

### 4.3 Speculative decoding
- **Idea:** a cheap "draft" proposes several tokens; the big model verifies them all in one forward pass. Output distribution is mathematically unchanged.
- **Variants:** draft model, **n-gram / prompt lookup**, **Medusa** (extra heads), **EAGLE / EAGLE-2 / EAGLE-3**, **MTP** (multi-token prediction heads built into the model, e.g., DeepSeek-V3)
- **Key metric:** acceptance rate. Speculation helps most at **low batch size** (memory-bound) and can hurt at high batch size.

### 4.4 Compilation & graph optimization
- **`torch.compile`** (Inductor, generates Triton kernels), CUDA graphs mode
- **TensorRT** / TensorRT-LLM engine building
- **ONNX** / ONNX Runtime (still common for smaller and non-LLM models)
- Operator fusion, constant folding, kernel autotuning
- Other compilers: XLA (TPUs/JAX), Apache TVM, MLIR-based stacks, Mojo/MAX (Modular)

### 4.5 Other techniques
- **Distillation** — train a small model to mimic a big one (often the biggest cost win of all)
- **Pruning / sparsity** — 2:4 structured sparsity on NVIDIA tensor cores
- **LoRA serving** — many fine-tuned adapters on one base model (multi-LoRA batching: S-LoRA, Punica)
- **Prompt/context compression**, shorter system prompts (seriously: fewer tokens is the cheapest optimization)

### Resources
- Papers: *LLM.int8()*, *SmoothQuant*, *GPTQ*, *AWQ*, *FlashAttention 1/2/3*, *Fast Inference from Transformers via Speculative Decoding* (Leviathan et al.), *Medusa*, *EAGLE*
- Maarten Grootendorst, *A Visual Guide to Quantization* (newsletter)
- vLLM `llm-compressor` docs and examples
- NVIDIA TensorRT Model Optimizer docs
- Tri Dao's blog posts on FlashAttention

### Hands-on Labs
1. **Quantization bake-off:** take an 8B model and produce BF16, FP8, AWQ-INT4, and GGUF Q4_K_M versions. For each, measure memory, TTFT, TPOT, throughput, and accuracy (lm-eval-harness on 2–3 tasks). Publish the table.
2. **Implement int8 per-channel weight quantization** from scratch in PyTorch, plus a dequant-matmul Triton kernel.
3. **Speculative decoding:** enable EAGLE or n-gram speculation in vLLM/SGLang. Measure speedup at concurrency 1, 8, and 64. Explain why it shrinks.
4. **`torch.compile` your Phase 1 model** and profile the difference.

### Checkpoint
- [ ] When would you choose W4A16 over W8A8 FP8, and vice versa?
- [ ] Why does speculative decoding preserve the output distribution exactly?
- [ ] What problem does FlashAttention solve, and why is it an I/O problem rather than a FLOP problem?

---

## Phase 5: Serving Systems & Inference Engines (Weeks 20–23)

How a single server handles thousands of concurrent users.

### 5.1 Batching
- **Static batching** — wait for N requests, run them together (bad: requests finish at different times)
- **Dynamic batching** — batch within a time window (fine for fixed-size models like classifiers)
- **Continuous (in-flight / iteration-level) batching** — add and remove requests *every decode step* (from the **Orca** paper). The default in every modern LLM engine.
- **Chunked prefill** — split long prompts into chunks and mix them with decode steps so long prompts don't stall everyone's token stream (Sarathi-Serve)

### 5.2 Memory management
- **PagedAttention** and block tables
- **Prefix caching:** reuse KV cache for shared prefixes (system prompts, multi-turn chats, few-shot examples, agent loops). vLLM uses hash-based automatic prefix caching; SGLang uses **RadixAttention** (a radix tree of prefixes).
- **Preemption & swapping:** what happens when KV cache runs out (recompute vs swap to CPU)
- **KV cache offloading / tiering:** GPU → CPU RAM → SSD → remote (LMCache, Mooncake)

### 5.3 Scheduling
- FCFS, priority, fairness, SLO-aware scheduling
- Admission control, max batch tokens, max sequences
- The scheduler loop: schedule → prepare inputs → forward → sample → detokenize → stream

### 5.4 The major engines (know at least two deeply)
| Engine | Strengths | Notes |
|---|---|---|
| **vLLM** | Largest ecosystem, day-zero support for most new open models, multi-hardware (NVIDIA, AMD, TPU, others) | The default choice; a must-know. Backed commercially by Inferact. |
| **SGLang** | RadixAttention prefix reuse, structured output, strong on multi-turn and agentic workloads, large-scale MoE deployments | Very popular at AI startups |
| **TensorRT-LLM** | Often the highest raw performance on NVIDIA; FP8/FP4 first-class | Steeper learning curve; NVIDIA only |
| **NVIDIA Dynamo** | Distributed serving framework on top of engines: disaggregation, KV-aware routing | Datacenter scale |
| **llama.cpp / Ollama** | CPU, Apple silicon, consumer GPUs, GGUF | Edge and local inference |
| **TGI** (Hugging Face) | HF ecosystem integration | Now can act as a front-end to other backends |
| **LMDeploy, MLC-LLM, MAX (Modular), MLX (Apple)** | Niche strengths | Good to recognize |
| **Triton Inference Server** | Multi-framework model serving (non-LLM too) | Common in enterprise |

Practitioners generally pick the engine per deployment rather than standardizing on one: vLLM for broad coverage, SGLang for prefix-heavy workloads, TensorRT-LLM when peak NVIDIA throughput justifies the build effort.

### 5.5 Engine configuration knobs you'll tune daily
`max_num_seqs`, `max_num_batched_tokens`, `gpu_memory_utilization`, `max_model_len`, tensor parallel size, KV cache dtype, prefix caching on/off, chunked prefill size, speculative config, CUDA graph capture sizes, quantization method.

### Resources
- Papers: **Orca** (continuous batching), **vLLM / PagedAttention** (Kwon et al., SOSP 2023), **SGLang** (Zheng et al.), **Sarathi-Serve**
- vLLM docs + the vLLM blog (architecture posts on the V1 engine)
- SGLang docs and LMSYS blog
- **Read the source:** vLLM's scheduler and KV cache manager; SGLang's radix cache; **nano-vllm** (a minimal readable vLLM reimplementation, great for learning)

### Hands-on Labs
1. **Build a mini inference server from scratch** (this is your flagship portfolio project):
   - FastAPI + asyncio, OpenAI-compatible `/v1/chat/completions` with SSE streaming
   - Continuous batching loop with a request queue
   - Paged KV cache with a block allocator
   - Simple prefix cache
   - Benchmark it against vLLM and explain the gap honestly
2. **Engine shoot-out:** serve the same model on vLLM, SGLang, and (if possible) TensorRT-LLM. Benchmark three workloads: short chat, long-context RAG (8K in/256 out), and multi-turn with shared prefix. Publish the results.
3. **Tuning exercise:** given a target of "p99 TTFT < 500 ms, TPOT < 40 ms," find the max throughput configuration for one GPU.
4. **Contribute** a small fix, doc improvement, or benchmark to vLLM or SGLang (good-first-issue labels).

### Checkpoint
- [ ] Walk through what happens inside vLLM from HTTP request to streamed token.
- [ ] Why does continuous batching improve throughput so dramatically over static batching?
- [ ] When would SGLang's radix cache beat vLLM's prefix caching?

---

## Phase 6: Distributed & Multi-GPU Inference (Weeks 24–26)

Large models (70B+, big MoEs) don't fit on one GPU, and large-scale serving needs many GPUs working together.

### 6.1 Parallelism strategies
| Strategy | Splits | Communication | Use when |
|---|---|---|---|
| **Data Parallel (DP)** | Replicate the whole model | None between replicas | Model fits on one GPU/node; scale throughput |
| **Tensor Parallel (TP)** | Each matmul across GPUs | All-reduce every layer (needs NVLink) | Within a node; reduces latency |
| **Pipeline Parallel (PP)** | Layers across GPUs | Point-to-point activations | Across nodes; huge models |
| **Expert Parallel (EP)** | MoE experts across GPUs | All-to-all token dispatch/combine | Large MoE models (DeepSeek, Qwen-MoE, etc.) |
| **Context/Sequence Parallel (CP/SP)** | Long sequences across GPUs | Ring attention-style | Very long contexts |

Common pattern: **TP within a node (NVLink) + PP or EP across nodes**, and **attention DP + MoE EP** for big MoE models.

### 6.2 Communication
- Collectives: all-reduce, all-gather, reduce-scatter, all-to-all; their bandwidth cost
- **NCCL**, NVLink/NVSwitch, InfiniBand, RDMA, GPUDirect
- MoE communication libraries (e.g., DeepEP) and overlapping communication with compute

### 6.3 Disaggregated serving
- **Prefill/decode (P/D) disaggregation:** run prefill and decode on separate GPU pools because they have different bottlenecks; transfer KV cache between them (**DistServe**, **Splitwise**, **Mooncake**)
- KV transfer libraries (e.g., NIXL), KV-cache-aware routing
- Frameworks: **NVIDIA Dynamo**, **llm-d** (Kubernetes-native distributed vLLM), SGLang's P/D mode
- **Wide-EP:** very large expert-parallel deployments across many nodes for MoE models

### 6.4 Rack-scale systems
- GB200/GB300 **NVL72**: 72 GPUs in one NVLink domain — changes which parallelism strategies make sense
- TPU pods, AMD multi-node setups

### Resources
- Hugging Face, *The Ultra-Scale Playbook* (training-focused but parallelism chapters apply)
- Megatron-LM paper (tensor parallelism)
- DistServe, Splitwise, and Mooncake papers
- DeepSeek-V3 technical report (inference deployment sections)
- NVIDIA Dynamo docs; llm-d docs; vLLM & SGLang large-scale deployment blog posts

### Hands-on Labs
1. **Implement tensor parallelism** for one MLP block across 2 GPUs using `torch.distributed` and verify outputs match single-GPU.
2. **Serve a 70B model** with TP=4 or TP=8 on rented GPUs. Compare TP=4 vs TP=8 on latency and cost-per-token.
3. **Serve an MoE model** (e.g., a Mixtral- or Qwen-MoE-class model) and compare TP vs EP configurations.
4. **(Stretch)** Set up P/D disaggregation with vLLM or SGLang on two GPUs and measure the effect on TTFT/TPOT under mixed load.

### Checkpoint
- [ ] Why is TP usually limited to a single node?
- [ ] What's the main communication pattern in EP, and why is it harder than TP's all-reduce?
- [ ] When is P/D disaggregation worth its complexity?

---

## Phase 7: Production Infrastructure, Reliability & Cost (Weeks 27–30)

This is where most real inference jobs at startups spend their time.

### 7.1 Containers & orchestration
- **Docker:** CUDA base images, multi-stage builds, image size, model weight loading strategies
- **Kubernetes:** Deployments, Services, HPA, node pools, taints/tolerations, **NVIDIA GPU Operator**, device plugins
- **Model-serving on K8s:** KServe, llm-d, Ray Serve, AIBrix, NVIDIA Dynamo, Kubernetes Gateway API Inference Extension
- **Infrastructure as code:** Terraform, Helm
- Cloud GPU options: AWS (EC2 P5/P6, SageMaker), GCP (A3/A4, GKE, TPUs), Azure (ND series), neoclouds (CoreWeave, Lambda, Nebius, Crusoe, etc.)

### 7.2 Cold starts & model loading
- Weight loading time (tens of GB per model!), safetensors, lazy loading, streaming loaders (e.g., Run:ai Model Streamer), local NVMe caches, pre-pulled images
- Engine startup costs (CUDA graph capture, compilation, warmup)
- Scale-to-zero vs warm pools trade-off

### 7.3 Autoscaling & routing
- Scale on the right signal: **queue depth, KV cache utilization, pending tokens** — not CPU %
- Load balancing for LLMs: round robin is bad; use **least-outstanding-tokens**, **prefix-cache-aware routing**, session affinity
- Multi-model routing, model cascades (small model first, escalate to big model)
- Gateways: rate limiting, auth, quotas, fallback across providers (LiteLLM, Envoy AI Gateway, custom)

### 7.4 Observability
- **Prometheus + Grafana:** TTFT, TPOT, queue time, running/waiting requests, KV cache usage, GPU utilization, tokens/sec, error rates
- **DCGM exporter** for GPU health (temperature, ECC errors, XID errors)
- Tracing with OpenTelemetry; structured logs; sampling request/response for quality monitoring
- **SLOs & error budgets**, alerting on p99 instead of averages

### 7.5 Load testing & capacity planning
- Tools: vLLM benchmark scripts, **genai-perf**, **guidellm**, LLMPerf, Locust/k6
- **Realistic traffic:** real input/output length distributions, bursty (Poisson) arrivals, prefix sharing patterns
- Capacity planning formula: required GPUs = peak tokens/sec ÷ (tokens/sec per GPU at your SLO) × headroom

### 7.6 Reliability
- GPU failures and bad nodes (they happen a lot at scale), health checks, graceful draining
- Request timeouts, retries with idempotency, cancellation (stop generating when the client disconnects!)
- Rolling deployments, canaries, shadow traffic, A/B tests for model versions
- **Numerical correctness regressions:** a new kernel or quantization can silently degrade quality — automate eval checks in CI

### 7.7 Cost engineering
- $/1M tokens, GPU utilization, reserved vs on-demand vs spot capacity
- Picking hardware per workload: H100 vs H200 vs B200 vs MI300X/MI355X vs L40S vs TPU vs Trainium/Inferentia
- Build-vs-buy: self-host vs inference providers (Together, Fireworks, Baseten, Groq, Cerebras, etc.) vs frontier APIs
- Batch/offline inference (much cheaper than real-time), caching identical requests

### 7.8 Security
- Multi-tenant isolation, prompt and output logging policies (PII), secrets management
- Model weight protection, supply-chain safety (only load `safetensors`, never untrusted pickles)

### Resources
- Kubernetes official docs + *Kubernetes Up & Running*
- Google SRE book (free) — chapters on SLOs, monitoring, load balancing
- vLLM production-stack, llm-d, KServe, and NVIDIA Dynamo docs
- Baseten, Modal, Anyscale, Fireworks, Together engineering blogs

### Hands-on Labs
1. **Deploy vLLM on Kubernetes** (a cloud GPU cluster or k3s on one GPU box) with Helm, Prometheus, and a Grafana dashboard showing TTFT, TPOT, KV usage, and queue depth.
2. **Autoscaling:** configure scaling on queue depth (e.g., KEDA), run a bursty load test, and graph scaling behavior and cold start time.
3. **Cost report:** for one model + SLO, compute $/1M tokens on 3 GPU types and compare with 2 hosted API providers. Write a one-page recommendation memo.
4. **Chaos test:** kill a pod mid-stream; make sure clients get a clean error and the router recovers.

### Checkpoint
- [ ] Why is GPU utilization % from `nvidia-smi` a misleading autoscaling signal?
- [ ] Design the routing layer for 20 replicas of a chat model with long shared system prompts.
- [ ] Your p99 TTFT doubled after a deploy but p50 is unchanged. How do you debug it?

---

## Phase 8: Beyond Text LLMs (Weeks 31–32)

Startups serve many model types. Know the differences.

| Model type | What's different for inference |
|---|---|
| **Embedding / reranker models** | Encoder-only, no decode loop; throughput-oriented; dynamic batching by token count; often served with Text Embeddings Inference, Triton, or vLLM's pooling mode |
| **Vision-language models (VLMs)** | Image encoder (ViT) prefill cost, image-token counts, encoder caching, separate encoder scheduling |
| **Speech-to-text (Whisper-like)** | Encoder-decoder, streaming audio chunks, real-time factor |
| **Text-to-speech / voice agents** | Ultra-low latency streaming, time-to-first-audio; often an end-to-end pipeline (ASR → LLM → TTS) |
| **Diffusion (image/video)** | Compute-bound, many denoising steps; step distillation, caching (e.g., TeaCache/DeepCache), FP8, sequence parallel for video; vLLM Omni and SGLang Diffusion now extend those engines here |
| **Reasoning models** | Very long outputs (thousands of thinking tokens) → decode-dominated; KV cache pressure; speculative decoding is valuable |
| **Agents / tool use** | Many sequential calls with shared prefixes → prefix caching and low TTFT matter most |
| **Edge / on-device** | llama.cpp, MLX, ExecuTorch, ONNX Runtime Mobile, Core ML; heavy quantization; power limits |
| **RL rollouts** | Inference inside training loops (very high-throughput generation, weight syncs) — a growing niche at AI labs |

### Hands-on Labs
1. Serve an embedding model and optimize for max embeddings/sec.
2. Serve a VLM and measure how image resolution affects TTFT.
3. Run a 4-bit model on a laptop with llama.cpp or MLX and profile tokens/sec vs memory bandwidth.

---

## Phase 9: The Research Frontier (Ongoing)

Stay current; this field moves in months. Areas active as of late 2026:

- **Disaggregation everywhere:** prefill/decode split, attention/FFN split, KV cache as a distributed storage tier
- **Low-precision:** FP4 training and inference, MX formats, better quantization-aware methods
- **Long context:** KV cache compression and eviction (H2O, SnapKV, StreamingLLM-style), sparse attention, memory tiering
- **Speculative decoding** advances and models trained with built-in multi-token prediction
- **Hybrid architectures:** attention + SSM/linear attention models and their kernels
- **Large-scale MoE serving:** expert load balancing, wide EP, expert offloading
- **Non-NVIDIA hardware:** AMD ROCm maturity, TPUs, Trainium, wafer-scale and SRAM-based chips (Cerebras, Groq), Apple silicon
- **Compilers & DSLs:** CuTe DSL, Triton evolutions, TileLang, Mojo; automated kernel generation with AI
- **Deterministic inference** and batch-invariant kernels (reproducibility for RL and evals)

### How to keep up
- Read the **vLLM, SGLang, PyTorch, and NVIDIA developer blogs**
- Follow papers at **MLSys, OSDI, SOSP, NSDI, ASPLOS, NeurIPS, ICML**
- Join the **GPU MODE** Discord and the vLLM/SGLang Slack workspaces
- Read **release notes** of vLLM/SGLang/TensorRT-LLM every month — they're a free changelog of the state of the art
- Newsletters/books: Baseten's *Inference Engineering*, SemiAnalysis (hardware economics), Chip Huyen's blog

---

## Phase 10: Becoming Job-Ready (Weeks 33–36)

### 10.1 Portfolio (what gets you interviews)
Build **3–5 public projects** with clear READMEs, graphs, and honest write-ups:

1. **Mini inference engine** (Phase 5) — continuous batching + paged KV cache + OpenAI API + benchmarks vs vLLM ⭐ flagship
2. **Quantization study** (Phase 4) — quality vs speed vs memory table across formats
3. **Custom kernel** (Phase 3) — a Triton or CUDA kernel with roofline analysis and speedup numbers
4. **Production deployment** (Phase 7) — Helm chart + dashboards + load test + cost analysis
5. **Open-source contribution** — even small merged PRs to vLLM, SGLang, llama.cpp, FlashInfer, or TensorRT-LLM carry a lot of weight

Write a **blog post per project**. Hiring managers in this field read them.

### 10.2 Interview preparation

**A. Coding**
- Standard LeetCode-medium-level Python
- Practical: implement top-p sampling, a KV cache, an LRU/prefix cache, a token-bucket rate limiter, a batching scheduler, an async streaming server
- PyTorch: implement attention, GQA, RoPE, or a transformer block from memory
- GPU roles: write a CUDA/Triton kernel (softmax, reduction, matmul) and discuss its optimization

**B. Back-of-the-envelope estimation (very common)**
- "How much memory does serving Llama-70B in FP8 with 32 users at 8K context take?"
- "What's the max tokens/sec for batch-1 decode of a 70B model on 8×H100 with TP=8?"
- "How many GPUs do we need for 1B tokens/day at p99 TPOT < 50 ms?"
- "What does it cost per million tokens?"

**C. System design**
- Design an LLM inference platform serving 10 models to 1M daily users
- Design a multi-tenant LoRA serving system
- Design routing for a fleet with prefix caching
- Design a batch inference pipeline for 10B tokens/day at minimum cost
- Design a low-latency voice agent pipeline

Structure answers as: requirements & SLOs → traffic estimation → memory/compute math → model & hardware choice → engine & parallelism → batching/caching → routing & autoscaling → observability → failure modes → cost.

**D. Deep-dive / debugging questions**
- "Throughput dropped 30% after upgrading vLLM. Walk me through your investigation."
- "Quantized model passes evals but users report worse quality. What do you check?"
- "GPU utilization is 100% but throughput is low. Why?"
- Explain FlashAttention, PagedAttention, continuous batching, speculative decoding, and TP/EP to a whiteboard.

**E. Behavioral**
- Tell stories about measuring, finding a bottleneck, fixing it, and quantifying the win. Numbers matter in every answer.

### 10.3 Where to find jobs
- AI labs (inference teams), inference platforms/providers, GPU clouds, model-serving startups, hardware companies (NVIDIA, AMD, and AI chip startups), and any AI product startup big enough to self-host models
- Communities: GPU MODE Discord, vLLM/SGLang Slack, X/Twitter and LinkedIn ML-systems circles, Hacker News "Who's Hiring"
- Being a visible contributor to inference open source is often the fastest path in

### 10.4 Job-ready self-assessment
You're ready when you can, without notes:
- [ ] Derive KV cache size, weight memory, and batch-1 decode speed for any model on any GPU
- [ ] Explain prefill vs decode on a roofline diagram
- [ ] Deploy, configure, benchmark, and tune vLLM **and** SGLang
- [ ] Quantize a model to FP8 and INT4 and evaluate the quality impact properly
- [ ] Write and profile a Triton kernel
- [ ] Choose TP/PP/EP/DP for a given model and cluster and justify it
- [ ] Deploy an autoscaled, observable LLM service on Kubernetes
- [ ] Produce a cost-per-million-tokens analysis and a hardware recommendation
- [ ] Explain continuous batching, PagedAttention, prefix caching, chunked prefill, speculative decoding, and P/D disaggregation

---

## Cheat Sheet: Formulas & Numbers to Memorize

### Formulas
```
Weight memory (bytes)           = params × bytes_per_param
KV cache per token (bytes)      = 2 × n_layers × n_kv_heads × head_dim × bytes_per_elem
KV cache total                  = KV_per_token × Σ(tokens across all active sequences)
Forward FLOPs per token         ≈ 2 × active_params   (+ attention: ~4 × n_layers × d_model × context_len)
Prefill FLOPs                   ≈ 2 × params × prompt_tokens
Batch-1 decode ceiling (tok/s)  ≈ memory_bandwidth / bytes_of_weights_read_per_step
Arithmetic intensity (decode)   ≈ batch_size  (for 16-bit weights; ~2× batch for 8-bit)
GPU ridge point                 = peak_FLOPs / peak_bandwidth
Little's Law                    : concurrency = request_rate × latency
E2E latency                     = TTFT + TPOT × (output_tokens − 1)
$ per 1M tokens                 = GPU_$per_hour × 1e6 / tokens_per_hour
Matmul FLOPs (M×K @ K×N)        = 2 × M × K × N
```

### Bytes per parameter
| Dtype | Bytes |
|---|---|
| FP32 | 4 |
| BF16 / FP16 | 2 |
| FP8 / INT8 | 1 |
| INT4 / FP4 | 0.5 (+ small overhead for scales) |

### Approximate GPU specs (check vendor datasheets for exact values)
| GPU | HBM | Bandwidth | Dense BF16 | Notes |
|---|---|---|---|---|
| A100 80GB | 80 GB | ~2.0 TB/s | ~312 TFLOPS | No FP8 |
| H100 SXM | 80 GB | ~3.35 TB/s | ~989 TFLOPS | FP8 ~2× BF16 |
| H200 | 141 GB | ~4.8 TB/s | Same compute as H100 | More memory and bandwidth |
| B200 | ~180–192 GB | ~8 TB/s | ~2.2–2.5 PFLOPS | FP4 support |
| MI300X | 192 GB | ~5.3 TB/s | ~1.3 PFLOPS | AMD, ROCm |
| L40S | 48 GB | ~0.86 TB/s | ~362 TFLOPS | PCIe, no NVLink, cheaper |

### Latency "feel" numbers
- TPOT ≤ ~50 ms reads as fluent streaming text; voice agents usually need total response latency well under one second
- NVLink (per GPU, Hopper): ~900 GB/s; PCIe Gen5 x16: ~64 GB/s per direction; InfiniBand NDR: ~50 GB/s per port

---

## Master Resource List

### Books
- **Inference Engineering** — Philip Kiely (Baseten, 2026; free online) ⭐ start here for the practitioner's view
- **How to Scale Your Model** — Google DeepMind (free online)
- **The Ultra-Scale Playbook** — Hugging Face (free online)
- **Machine Learning Engineering** — Stas Bekman (free, GitHub)
- **Programming Massively Parallel Processors** — Hwu, Kirk, El Hajj
- **Build a Large Language Model (From Scratch)** — Sebastian Raschka
- **AI Engineering** — Chip Huyen (includes inference optimization chapters)
- **Site Reliability Engineering** — Google (free online)

### Courses & videos
- Karpathy — *Neural Networks: Zero to Hero*
- **GPU MODE** lecture series (YouTube)
- Stanford **CS336** (Language Modeling from Scratch) — systems lectures
- CMU **Deep Learning Systems** (dlsyscourse.org)
- MIT **6.5940 TinyML and Efficient Deep Learning** (Song Han) — quantization, pruning, efficient inference
- NVIDIA DLI courses on CUDA and TensorRT-LLM

### Essential papers (read roughly in this order)
1. Attention Is All You Need (2017)
2. Megatron-LM (2019) — tensor parallelism
3. FlashAttention (2022), FlashAttention-2 (2023), FlashAttention-3 (2024)
4. Orca (OSDI 2022) — continuous batching
5. LLM.int8() (2022), SmoothQuant (2022), GPTQ (2022), AWQ (2023)
6. Fast Inference from Transformers via Speculative Decoding (2022)
7. Efficient Memory Management for LLM Serving with PagedAttention — vLLM (SOSP 2023)
8. GQA (2023); DeepSeek-V2 (MLA, 2024)
9. Medusa (2024); EAGLE / EAGLE-2 / EAGLE-3
10. SGLang (2024)
11. Sarathi-Serve (OSDI 2024) — chunked prefill
12. DistServe (OSDI 2024), Splitwise (ISCA 2024), Mooncake (2024) — disaggregation
13. DeepSeek-V3 Technical Report (2024) — MoE, MTP, FP8, large-scale deployment

### Blogs & write-ups
- Kipply — *Transformer Inference Arithmetic*
- Horace He — *Making Deep Learning Go Brrrr From First Principles*
- Lilian Weng — *Large Transformer Model Inference Optimization*
- Simon Boehm — *How to Optimize a CUDA Matmul Kernel*
- vLLM blog, LMSYS/SGLang blog, PyTorch blog, NVIDIA Technical Blog
- Baseten, Modal, Fireworks, Together, Anyscale engineering blogs
- Thinking Machines Lab — *Defeating Nondeterminism in LLM Inference*

### Code to read
- **nanoGPT / nanochat** (Karpathy) — model basics
- **nano-vllm** — minimal vLLM clone, best for learning engine internals
- **gpt-fast** (PyTorch) — simple, fast inference in ~1,000 lines
- **vLLM**, **SGLang** — production engines
- **FlashInfer**, **FlashAttention**, **llama.cpp** (`ggml`) — kernels
- **Triton tutorials** — kernel programming

### Tools to have installed and practiced
`vLLM` · `SGLang` · `TensorRT-LLM` · `llama.cpp` · `PyTorch` · `Triton` · `CUDA toolkit` · `Nsight Systems/Compute` · `lm-evaluation-harness` · `llm-compressor` · `ModelOpt` · `guidellm` / `genai-perf` · `Docker` · `Kubernetes` + `Helm` · `Prometheus` + `Grafana` · `Ray`

---

## Suggested 36-Week Schedule (summary)

| Weeks | Phase | Main deliverable |
|---|---|---|
| 1–3 | 0. Prerequisites | Async SSE streaming server |
| 4–7 | 1. Transformers | Llama implementation from scratch matching HF logits |
| 8–10 | 2. Inference fundamentals | KV cache + KV calculator + first vLLM benchmark |
| 11–15 | 3. GPU & performance | CUDA/Triton kernels + roofline write-up |
| 16–19 | 4. Model optimization | Quantization bake-off report |
| 20–23 | 5. Serving engines | **Mini inference engine** + engine shoot-out |
| 24–26 | 6. Distributed | 70B TP deployment + MoE EP experiment |
| 27–30 | 7. Production | K8s deployment with autoscaling, dashboards, cost memo |
| 31–32 | 8. Other modalities | Embedding / VLM / edge experiments |
| 33–36 | 10. Job prep | Portfolio polish, blog posts, mock interviews, OSS PRs |
| Ongoing | 9. Frontier | Monthly paper + release-note reading |

---

## Glossary

- **TTFT** — Time to first token
- **TPOT / ITL** — Time per output token / inter-token latency
- **Goodput** — Throughput counting only requests that meet the SLO
- **Prefill** — Processing the input prompt; compute-bound
- **Decode** — Generating tokens one by one; memory-bound
- **KV cache** — Stored keys/values of past tokens, reused at each decode step
- **PagedAttention** — Storing the KV cache in fixed-size blocks to avoid fragmentation
- **Prefix caching / RadixAttention** — Reusing the KV cache across requests with the same prefix
- **Continuous batching** — Adding and removing requests at every decode iteration
- **Chunked prefill** — Splitting long prompts into pieces interleaved with decode
- **Speculative decoding** — Drafting several tokens cheaply and verifying them in one pass
- **TP / PP / EP / DP / CP** — Tensor / pipeline / expert / data / context parallelism
- **P/D disaggregation** — Running prefill and decode on separate hardware pools
- **MoE** — Mixture of Experts; only some parameters are active per token
- **GQA / MQA / MLA** — Attention variants that shrink the KV cache
- **Roofline** — Model relating arithmetic intensity to achievable performance
- **Arithmetic intensity** — FLOPs per byte of memory traffic
- **CUDA Graphs** — Recorded kernel-launch sequences replayed with low overhead
- **FP8 / NVFP4 / MXFP4** — Low-precision floating point formats for fast inference
- **AWQ / GPTQ** — Popular 4-bit weight-only quantization methods
- **SLO** — Service level objective (e.g., p99 TTFT < 1 s)

---

*Final advice:* the people who get hired in inference are the ones who can say "I measured X, found the bottleneck was Y, changed Z, and got a 2.3× improvement — here's the graph." Build that habit from week one.
