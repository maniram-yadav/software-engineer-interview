# The Complete LlamaIndex Course: From Zero to Production

A hands-on, code-first course covering every major LlamaIndex concept: data loading, chunking, ingestion pipelines, embeddings, indexes, storage, retrievers, reranking, query and chat engines, prompts, structured outputs, tools, agents, memory, multi-agent systems, Workflows, agentic RAG, multimodal and graph RAG, evaluation, observability and deployment — plus four end-to-end projects.

> **Version note:** written for the LlamaIndex 0.14.x line (`llama-index-core`) with the standalone `llama-index-workflows` engine and the `llama-cloud` SDK for LlamaParse (late 2026). APIs evolve quickly — if something fails, check the changelog linked in [Resources](#34-resources).
>
> **Conventions:** snippets build on each other — `documents` is a list of loaded `Document`s, `index` is a `VectorStoreIndex`, `llm` is any LLM (e.g. `OpenAI(model="gpt-4.1-mini")`). Snippets that use `await`, or call `.run()` on an agent or workflow, must run in a notebook or inside `async def main()` + `asyncio.run(main())`.

---

## Table of Contents


**[Part I — Foundations](#part-i--foundations)**

- [1. Introduction to LlamaIndex](#1-introduction-to-llamaindex)
  - [1.1 What LlamaIndex Is](#11-what-llamaindex-is)
  - [1.2 The Mental Model](#12-the-mental-model)
  - [1.3 The Package Ecosystem](#13-the-package-ecosystem)
- [2. Installation and Environment Setup](#2-installation-and-environment-setup)
  - [2.1 Installing Packages](#21-installing-packages)
  - [2.2 API Keys](#22-api-keys)
  - [2.3 Async in Scripts vs Notebooks](#23-async-in-scripts-vs-notebooks)
  - [2.4 Your First RAG App in 5 Lines](#24-your-first-rag-app-in-5-lines)
- [3. Global Settings and Model Configuration](#3-global-settings-and-model-configuration)
  - [3.1 The Settings Object](#31-the-settings-object)
  - [3.2 Using Different LLM Providers](#32-using-different-llm-providers)
  - [3.3 Fully Local Setup (Ollama + HuggingFace)](#33-fully-local-setup-ollama--huggingface)
- [4. Working with LLMs Directly](#4-working-with-llms-directly)
  - [4.1 Complete vs Chat](#41-complete-vs-chat)
  - [4.2 Streaming and Async](#42-streaming-and-async)
  - [4.3 Multimodal Messages (Images, PDFs, Audio)](#43-multimodal-messages-images-pdfs-audio)
  - [4.4 Tool Calling with a Raw LLM](#44-tool-calling-with-a-raw-llm)

**[Part II — Data Ingestion](#part-ii--data-ingestion)**

- [5. Loading Data](#5-loading-data)
  - [5.1 SimpleDirectoryReader](#51-simpledirectoryreader)
  - [5.2 LlamaHub Connectors](#52-llamahub-connectors)
  - [5.3 Parsing Complex Documents with LlamaParse](#53-parsing-complex-documents-with-llamaparse)
  - [5.4 Creating Documents Manually](#54-creating-documents-manually)
- [6. Documents, Nodes and Metadata](#6-documents-nodes-and-metadata)
  - [6.1 Document vs Node](#61-document-vs-node)
  - [6.2 Controlling What the LLM and Embedder See](#62-controlling-what-the-llm-and-embedder-see)
- [7. Chunking with Node Parsers](#7-chunking-with-node-parsers)
  - [7.1 Text Splitters](#71-text-splitters)
  - [7.2 Semantic Chunking](#72-semantic-chunking)
  - [7.3 Structure-Aware Parsers](#73-structure-aware-parsers)
  - [7.4 Sentence Window Parsing](#74-sentence-window-parsing)
  - [7.5 Hierarchical Parsing](#75-hierarchical-parsing)
- [8. The Ingestion Pipeline](#8-the-ingestion-pipeline)
  - [8.1 Transformations](#81-transformations)
  - [8.2 Metadata Extractors](#82-metadata-extractors)
  - [8.3 Custom Transformations](#83-custom-transformations)
  - [8.4 Caching, Deduplication and Incremental Updates](#84-caching-deduplication-and-incremental-updates)
  - [8.5 Parallel and Async Ingestion](#85-parallel-and-async-ingestion)
- [9. Embeddings](#9-embeddings)
  - [9.1 Embedding Models](#91-embedding-models)
  - [9.2 Custom Embeddings](#92-custom-embeddings)

**[Part III — Indexing and Storage](#part-iii--indexing-and-storage)**

- [10. Index Types](#10-index-types)
  - [10.1 VectorStoreIndex](#101-vectorstoreindex)
  - [10.2 SummaryIndex](#102-summaryindex)
  - [10.3 DocumentSummaryIndex](#103-documentsummaryindex)
  - [10.4 Keyword and Tree Indexes](#104-keyword-and-tree-indexes)
  - [10.5 PropertyGraphIndex](#105-propertygraphindex)
  - [10.6 Composing Indexes](#106-composing-indexes)
- [11. Storage and Persistence](#11-storage-and-persistence)
  - [11.1 StorageContext Explained](#111-storagecontext-explained)
  - [11.2 Persisting to Disk and Reloading](#112-persisting-to-disk-and-reloading)
  - [11.3 External Vector Databases](#113-external-vector-databases)
  - [11.4 Remote Document and Index Stores](#114-remote-document-and-index-stores)

**[Part IV — Querying](#part-iv--querying)**

- [12. Retrievers](#12-retrievers)
  - [12.1 Basic Vector Retrieval](#121-basic-vector-retrieval)
  - [12.2 Metadata Filtering](#122-metadata-filtering)
  - [12.3 Auto-Retrieval (LLM-Inferred Filters)](#123-auto-retrieval-llm-inferred-filters)
  - [12.4 Hybrid Search with BM25 and Query Fusion](#124-hybrid-search-with-bm25-and-query-fusion)
  - [12.5 Recursive Retrieval and Small-to-Big](#125-recursive-retrieval-and-small-to-big)
  - [12.6 Auto-Merging Retriever](#126-auto-merging-retriever)
  - [12.7 Router Retriever](#127-router-retriever)
  - [12.8 Building a Custom Retriever](#128-building-a-custom-retriever)
- [13. Node Postprocessors and Reranking](#13-node-postprocessors-and-reranking)
  - [13.1 Built-in Postprocessors](#131-built-in-postprocessors)
  - [13.2 Rerankers](#132-rerankers)
  - [13.3 Custom Postprocessors](#133-custom-postprocessors)
- [14. Response Synthesis](#14-response-synthesis)
  - [14.1 Response Modes](#141-response-modes)
  - [14.2 Using a Synthesizer Directly](#142-using-a-synthesizer-directly)
- [15. Query Engines](#15-query-engines)
  - [15.1 Building and Configuring Query Engines](#151-building-and-configuring-query-engines)
  - [15.2 Streaming Responses](#152-streaming-responses)
  - [15.3 Router Query Engine](#153-router-query-engine)
  - [15.4 Sub-Question Query Engine](#154-sub-question-query-engine)
  - [15.5 Query Transformations and HyDE](#155-query-transformations-and-hyde)
  - [15.6 Citation Query Engine](#156-citation-query-engine)
  - [15.7 Text-to-SQL](#157-text-to-sql)
  - [15.8 Custom Query Engines](#158-custom-query-engines)
- [16. Chat Engines](#16-chat-engines)
  - [16.1 Chat Modes](#161-chat-modes)
  - [16.2 Streaming Chat and Memory](#162-streaming-chat-and-memory)
- [17. Prompts and Prompt Engineering](#17-prompts-and-prompt-engineering)
  - [17.1 Prompt Templates](#171-prompt-templates)
  - [17.2 Inspecting and Customizing Module Prompts](#172-inspecting-and-customizing-module-prompts)
  - [17.3 Advanced Prompt Techniques](#173-advanced-prompt-techniques)
- [18. Structured Outputs](#18-structured-outputs)
  - [18.1 Structured LLMs](#181-structured-llms)
  - [18.2 structured_predict](#182-structured_predict)
  - [18.3 Structured Query Engine Output](#183-structured-query-engine-output)
  - [18.4 Pydantic Programs](#184-pydantic-programs)

**[Part V — Agents](#part-v--agents)**

- [19. Tools](#19-tools)
  - [19.1 FunctionTool](#191-functiontool)
  - [19.2 QueryEngineTool — RAG as a Tool](#192-queryenginetool--rag-as-a-tool)
  - [19.3 Tool Specs from LlamaHub](#193-tool-specs-from-llamahub)
  - [19.4 MCP Tools](#194-mcp-tools)
- [20. Agents](#20-agents)
  - [20.1 FunctionAgent](#201-functionagent)
  - [20.2 ReActAgent and CodeActAgent](#202-reactagent-and-codeactagent)
  - [20.3 Agentic RAG Example](#203-agentic-rag-example)
  - [20.4 Streaming Agent Events](#204-streaming-agent-events)
  - [20.5 Context, State and Multi-Turn Conversations](#205-context-state-and-multi-turn-conversations)
  - [20.6 Human-in-the-Loop Tools](#206-human-in-the-loop-tools)
  - [20.7 Structured Agent Output](#207-structured-agent-output)
- [21. Memory](#21-memory)
  - [21.1 The Memory Class](#211-the-memory-class)
  - [21.2 Long-Term Memory Blocks](#212-long-term-memory-blocks)
  - [21.3 Persistent Memory](#213-persistent-memory)
- [22. Multi-Agent Systems](#22-multi-agent-systems)
  - [22.1 AgentWorkflow with Handoffs](#221-agentworkflow-with-handoffs)
  - [22.2 Orchestrator Pattern (Agents as Tools)](#222-orchestrator-pattern-agents-as-tools)
  - [22.3 Choosing a Multi-Agent Pattern](#223-choosing-a-multi-agent-pattern)

**[Part VI — Workflows](#part-vi--workflows)**

- [23. Workflows](#23-workflows)
  - [23.1 Core Concepts](#231-core-concepts)
  - [23.2 Your First Workflow](#232-your-first-workflow)
  - [23.3 Branching and Loops](#233-branching-and-loops)
  - [23.4 Managing State with Context](#234-managing-state-with-context)
  - [23.5 Streaming Events](#235-streaming-events)
  - [23.6 Concurrency and Fan-Out/Fan-In](#236-concurrency-and-fan-outfan-in)
  - [23.7 Human-in-the-Loop in Workflows](#237-human-in-the-loop-in-workflows)
  - [23.8 Retries, Timeouts and Error Handling](#238-retries-timeouts-and-error-handling)
  - [23.9 Composing and Visualizing Workflows](#239-composing-and-visualizing-workflows)
- [24. Agentic RAG Patterns with Workflows](#24-agentic-rag-patterns-with-workflows)
  - [24.1 RAG Workflow from Scratch](#241-rag-workflow-from-scratch)
  - [24.2 Corrective RAG (Self-Grading Loop)](#242-corrective-rag-self-grading-loop)
  - [24.3 Reflection for Reliable Structured Extraction](#243-reflection-for-reliable-structured-extraction)

**[Part VII — Advanced Topics](#part-vii--advanced-topics)**

- [25. Multimodal RAG](#25-multimodal-rag)
  - [25.1 Images in Documents](#251-images-in-documents)
  - [25.2 Multimodal Vector Index](#252-multimodal-vector-index)
- [26. Knowledge Graphs with PropertyGraphIndex](#26-knowledge-graphs-with-propertygraphindex)
  - [26.1 Building a Property Graph](#261-building-a-property-graph)
  - [26.2 Extractors](#262-extractors)
  - [26.3 Graph Retrieval](#263-graph-retrieval)

**[Part VIII — Quality and Operations](#part-viii--quality-and-operations)**

- [27. Evaluation](#27-evaluation)
  - [27.1 Response Evaluation](#271-response-evaluation)
  - [27.2 Retrieval Evaluation](#272-retrieval-evaluation)
  - [27.3 Batch Evaluation and Datasets](#273-batch-evaluation-and-datasets)
- [28. Observability and Debugging](#28-observability-and-debugging)
  - [28.1 Debug Logging](#281-debug-logging)
  - [28.2 Tracing with OpenTelemetry and Phoenix](#282-tracing-with-opentelemetry-and-phoenix)
  - [28.3 Custom Instrumentation and Token Counting](#283-custom-instrumentation-and-token-counting)
- [29. Production and Deployment](#29-production-and-deployment)
  - [29.1 Serving with FastAPI](#291-serving-with-fastapi)
  - [29.2 Deploying Workflows as Services](#292-deploying-workflows-as-services)
  - [29.3 Performance and Cost Checklist](#293-performance-and-cost-checklist)
  - [29.4 Security Checklist](#294-security-checklist)

**[Part IX — Hands-On Projects](#part-ix--hands-on-projects)**

- [30. End-to-End Projects](#30-end-to-end-projects)
  - [30.1 Project 1: Chat with Your PDFs (with Citations)](#301-project-1-chat-with-your-pdfs-with-citations)
  - [30.2 Project 2: Research Assistant Agent](#302-project-2-research-assistant-agent)
  - [30.3 Project 3: SQL + Documents Hybrid Agent](#303-project-3-sql--documents-hybrid-agent)
  - [30.4 Project 4: Document Extraction Pipeline](#304-project-4-document-extraction-pipeline)

**[Part X — Reference](#part-x--reference)**

- [31. Cheat Sheet](#31-cheat-sheet)
  - [31.1 Common Imports](#311-common-imports)
  - [31.2 Which Component Should I Use](#312-which-component-should-i-use)
  - [31.3 Key Default Values](#313-key-default-values)
- [32. Troubleshooting and FAQ](#32-troubleshooting-and-faq)
- [33. Learning Path and Exercises](#33-learning-path-and-exercises)
- [34. Resources](#34-resources)

---

## Part I — Foundations

## 1. Introduction to LlamaIndex

### 1.1 What LlamaIndex Is

LlamaIndex is an open-source **data framework for building LLM applications over your own data**. It gives you building blocks to:

- **Load** data from files, APIs, databases and SaaS apps (hundreds of connectors on LlamaHub).
- **Transform** it into chunks ("nodes") with metadata and embeddings.
- **Index and store** it in vector stores, graph stores and document stores.
- **Retrieve** the right context for a question (vector, keyword, hybrid, graph, auto-merging…).
- **Synthesize** grounded answers with an LLM (query engines, chat engines).
- **Act** with agents that call tools — including your query engines — and coordinate as multi-agent systems.
- **Orchestrate** everything with **Workflows**: an event-driven, async-first, step-based execution model.

Typical apps: document Q&A, chat-with-your-PDFs, enterprise search, research agents, report generation, structured data extraction, text-to-SQL, knowledge-graph RAG.

### 1.2 The Mental Model

```
            ┌────────────── INGESTION (offline) ──────────────┐
 Sources →  Readers → Documents → Transformations → Nodes → Index/Storage
 (PDF, web,            (text +     (split, extract     (chunks +   (vector store,
  DB, APIs)             metadata)   metadata, embed)    embeddings)  docstore, graph)
            └─────────────────────────────────────────────────┘

            ┌──────────────── QUERYING (online) ───────────────┐
 Question → Retriever → Node Postprocessors → Response Synthesizer → Answer
            (top-k)     (rerank, filter)      (LLM + prompt)        (+ sources)
            └──────────────────────────────────────────────────┘

            ┌──────────────── AGENTS & WORKFLOWS ──────────────┐
 User → Agent (LLM + tools + memory) → tools = functions, query engines, MCP, other agents
        Workflow = steps that receive/emit Events, share Context state
            └──────────────────────────────────────────────────┘
```

| Concept | One-line definition |
|---|---|
| `Document` | A container for a source (text + metadata). |
| `Node` (`TextNode`) | A chunk of a Document; the atomic unit that gets embedded and retrieved. |
| `Index` | A data structure over nodes enabling retrieval (`VectorStoreIndex` is the workhorse). |
| `Retriever` | Given a query, returns relevant `NodeWithScore`s. |
| `Node Postprocessor` | Filters / reranks / transforms retrieved nodes. |
| `Response Synthesizer` | Turns query + nodes into an answer using an LLM. |
| `Query Engine` | Retriever + postprocessors + synthesizer: question in, answer out. |
| `Chat Engine` | Stateful, multi-turn version of a query engine. |
| `Tool` | A callable an agent can use (`FunctionTool`, `QueryEngineTool`, MCP tools…). |
| `Agent` | LLM-driven loop that picks tools to solve a task (`FunctionAgent`, `ReActAgent`, `CodeActAgent`). |
| `Workflow` | Event-driven orchestration of async steps; agents are built on it. |
| `Settings` | Global defaults (LLM, embedding model, chunk size…). |

### 1.3 The Package Ecosystem

LlamaIndex is split into a small core plus many integration packages:

| Package | What it contains |
|---|---|
| `llama-index-core` | Core abstractions: documents, nodes, indexes, retrievers, query engines, agents, memory, evaluation. |
| `llama-index` | Starter bundle: core + OpenAI LLM/embeddings + a few common readers. |
| `llama-index-workflows` | The standalone Workflows engine (imports as `workflows`); re-exported by `llama_index.core.workflow`. |
| `llama-index-llms-*` | LLM integrations (`-openai`, `-anthropic`, `-ollama`, `-google-genai`, `-bedrock-converse`, …). |
| `llama-index-embeddings-*` | Embedding integrations (`-openai`, `-huggingface`, `-ollama`, …). |
| `llama-index-vector-stores-*` | Vector DBs (`-chroma`, `-qdrant`, `-postgres`, `-pinecone`, `-weaviate`, `-milvus`, …). |
| `llama-index-readers-*` | Data connectors (`-web`, `-database`, `-github`, `-notion`, …). |
| `llama-index-tools-*` | Agent tool specs (`-mcp`, `-wikipedia`, `-tavily-research`, …). |
| `llama-cloud` | Python SDK for **LlamaParse** (hosted parsing, extraction, classification, indexing). |

> **Import rule of thumb:** core things come from `llama_index.core...`; integrations come from `llama_index.<type>.<provider>`, e.g. `from llama_index.llms.anthropic import Anthropic`.

---

## 2. Installation and Environment Setup

### 2.1 Installing Packages

```bash
# Python 3.10+ recommended (older versions have been dropped)
python -m venv .venv && source .venv/bin/activate

# Starter bundle (core + OpenAI)
pip install llama-index

# Or a minimal, explicit install
pip install llama-index-core llama-index-llms-openai llama-index-embeddings-openai

# Common extras used in this course
pip install llama-index-llms-anthropic llama-index-llms-ollama \
            llama-index-embeddings-huggingface \
            llama-index-vector-stores-chroma chromadb \
            llama-index-retrievers-bm25 \
            llama-index-postprocessor-cohere-rerank \
            llama-index-readers-web llama-index-readers-file \
            llama-index-tools-mcp llama-index-utils-workflow \
            "llama-cloud>=2.8"
```

### 2.2 API Keys

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export LLAMA_CLOUD_API_KEY="llx-..."     # LlamaParse
export COHERE_API_KEY="..."              # optional reranker
```

Or in Python (e.g. with `python-dotenv`):

```python
from dotenv import load_dotenv
load_dotenv()  # reads .env in the working directory
```

### 2.3 Async in Scripts vs Notebooks

Agents and workflows are **async**. In Jupyter you can `await` at top level. In a script, wrap code in `asyncio.run`:

```python
import asyncio

async def main():
    response = await agent.run("Hello!")
    print(response)

if __name__ == "__main__":
    asyncio.run(main())
```

> Throughout this course, snippets containing `await` assume either a notebook or an `async def main()` wrapper.

### 2.4 Your First RAG App in 5 Lines

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

documents = SimpleDirectoryReader("data").load_data()   # 1. load
index = VectorStoreIndex.from_documents(documents)      # 2. chunk + embed + index
query_engine = index.as_query_engine()                  # 3. build query engine
response = query_engine.query("What is this document about?")  # 4. ask
print(response)                                         # 5. answer (+ response.source_nodes)
```

Under the hood: files → `Document`s → `SentenceSplitter` chunks (default 1024 tokens, 200 overlap) → embeddings via `Settings.embed_model` → in-memory `SimpleVectorStore` → top-2 retrieval → `compact` synthesis via `Settings.llm`.

---

## 3. Global Settings and Model Configuration

### 3.1 The Settings Object

`Settings` is a lazily-initialized global singleton holding defaults used everywhere unless you override locally.

```python
from llama_index.core import Settings
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.core.node_parser import SentenceSplitter

Settings.llm = OpenAI(model="gpt-4.1-mini", temperature=0.1)
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")
Settings.node_parser = SentenceSplitter(chunk_size=512, chunk_overlap=50)
# or simply:
Settings.chunk_size = 512
Settings.chunk_overlap = 50

Settings.context_window = 128_000   # helps prompt packing
Settings.num_output = 1024          # reserved tokens for the answer
```

**Local override** (takes precedence over `Settings`):

```python
index = VectorStoreIndex.from_documents(docs, embed_model=my_embed_model)
query_engine = index.as_query_engine(llm=my_other_llm)
```

### 3.2 Using Different LLM Providers

```python
# Anthropic Claude
from llama_index.llms.anthropic import Anthropic
Settings.llm = Anthropic(model="claude-sonnet-4-5", max_tokens=2048)

# Google Gemini
from llama_index.llms.google_genai import GoogleGenAI
Settings.llm = GoogleGenAI(model="gemini-2.5-flash")

# AWS Bedrock
from llama_index.llms.bedrock_converse import BedrockConverse
Settings.llm = BedrockConverse(model="anthropic.claude-3-5-sonnet-20240620-v1:0", region_name="us-east-1")

# Any OpenAI-compatible server (vLLM, LM Studio, TGI, Together, Groq...)
from llama_index.llms.openai_like import OpenAILike
Settings.llm = OpenAILike(
    model="meta-llama/Llama-3.1-8B-Instruct",
    api_base="http://localhost:8000/v1",
    api_key="not-needed",
    is_chat_model=True,
    is_function_calling_model=True,
    context_window=32000,
)
```

> Model names change frequently — use whatever current model your provider offers. The LlamaIndex code stays the same.

### 3.3 Fully Local Setup (Ollama + HuggingFace)

```bash
pip install llama-index-llms-ollama llama-index-embeddings-huggingface
ollama pull llama3.1
```

```python
from llama_index.core import Settings
from llama_index.llms.ollama import Ollama
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

Settings.llm = Ollama(model="llama3.1", request_timeout=120.0, context_window=8000)
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")
```

No data leaves your machine — useful for private documents.

---

## 4. Working with LLMs Directly

### 4.1 Complete vs Chat

```python
from llama_index.llms.openai import OpenAI
from llama_index.core.llms import ChatMessage

llm = OpenAI(model="gpt-4.1-mini")

# Text completion
resp = llm.complete("Paul Graham is ")
print(resp.text)

# Chat
messages = [
    ChatMessage(role="system", content="You are a pirate with a colorful personality."),
    ChatMessage(role="user", content="What is your name?"),
]
resp = llm.chat(messages)
print(resp.message.content)
```

### 4.2 Streaming and Async

```python
# Streaming
for chunk in llm.stream_complete("Write a haiku about vectors."):
    print(chunk.delta, end="", flush=True)

for chunk in llm.stream_chat(messages):
    print(chunk.delta, end="", flush=True)

# Async
resp = await llm.acomplete("Hello")
resp = await llm.achat(messages)
async for chunk in await llm.astream_chat(messages):
    print(chunk.delta, end="")
```

### 4.3 Multimodal Messages (Images, PDFs, Audio)

```python
from llama_index.core.llms import ChatMessage, TextBlock, ImageBlock

msg = ChatMessage(
    role="user",
    blocks=[
        TextBlock(text="Describe this chart and list its key numbers."),
        ImageBlock(path="./chart.png"),           # or ImageBlock(url="https://...")
    ],
)
resp = llm.chat([msg])          # use a vision-capable model
print(resp.message.content)
```

### 4.4 Tool Calling with a Raw LLM

```python
from llama_index.core.tools import FunctionTool

def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return f"It is sunny and 22°C in {city}."

tool = FunctionTool.from_defaults(fn=get_weather)

resp = llm.chat_with_tools([tool], user_msg="What's the weather in Paris?")
tool_calls = llm.get_tool_calls_from_response(resp, error_on_no_tool_call=False)
for call in tool_calls:
    print(call.tool_name, call.tool_kwargs)
    print(tool.call(**call.tool_kwargs))
```

Usually you let an **Agent** run this loop for you (see [Module 20](#20-agents)).

---

## Part II — Data Ingestion

## 5. Loading Data

### 5.1 SimpleDirectoryReader

The built-in reader handles `.pdf`, `.docx`, `.pptx`, `.csv`, `.md`, `.txt`, `.epub`, `.ipynb`, images, audio and more.

```python
from llama_index.core import SimpleDirectoryReader

# A whole folder
docs = SimpleDirectoryReader("./data").load_data()

# Options
reader = SimpleDirectoryReader(
    input_dir="./data",
    recursive=True,                     # walk subfolders
    required_exts=[".pdf", ".md"],      # only these
    exclude=["*draft*"],                # glob excludes
    num_files_limit=100,
    filename_as_id=True,                # stable doc ids -> enables incremental updates
    file_metadata=lambda path: {"source": path, "team": "finance"},
)
docs = reader.load_data(num_workers=4)  # parallel loading

# Specific files
docs = SimpleDirectoryReader(input_files=["./a.pdf", "./b.docx"]).load_data()

# Lazy / streaming iteration for huge folders
for docs_batch in reader.iter_data():
    ...
```

**Custom file extractors** — plug in your own parser per extension:

```python
from llama_index.readers.file import PyMuPDFReader

reader = SimpleDirectoryReader(
    "./data",
    file_extractor={".pdf": PyMuPDFReader()},
)
```

### 5.2 LlamaHub Connectors

LlamaHub hosts hundreds of readers. Install the package, import, load:

```python
# Web pages
# pip install llama-index-readers-web
from llama_index.readers.web import SimpleWebPageReader
docs = SimpleWebPageReader(html_to_text=True).load_data(
    ["https://en.wikipedia.org/wiki/Retrieval-augmented_generation"]
)

# SQL database rows
# pip install llama-index-readers-database
from llama_index.readers.database import DatabaseReader
reader = DatabaseReader(uri="postgresql://user:pass@localhost:5432/mydb")
docs = reader.load_data(query="SELECT id, title, body FROM articles")

# GitHub repository
# pip install llama-index-readers-github
from llama_index.readers.github import GithubRepositoryReader, GithubClient
client = GithubClient(github_token="ghp_...")
docs = GithubRepositoryReader(
    github_client=client, owner="run-llama", repo="llama_index",
    filter_file_extensions=([".md"], GithubRepositoryReader.FilterType.INCLUDE),
).load_data(branch="main")
```

Other popular readers: Notion, Google Drive, Confluence, Slack, Discord, S3, Wikipedia, YouTube transcripts, Airtable, MongoDB.

### 5.3 Parsing Complex Documents with LlamaParse

For PDFs with tables, charts, multi-column layouts or scans, **LlamaParse** (hosted agentic OCR) produces much cleaner Markdown than basic PDF readers. It now uses the `llama-cloud` SDK (the older `llama-parse` / `llama-cloud-services` packages are deprecated).

```bash
pip install "llama-cloud>=2.8"
export LLAMA_CLOUD_API_KEY="llx-..."
```

```python
from llama_cloud import LlamaCloud
from llama_index.core import Document, VectorStoreIndex

client = LlamaCloud()   # reads LLAMA_CLOUD_API_KEY

file = client.files.create(file="./annual_report.pdf", purpose="parse")
result = client.parsing.parse(
    file_id=file.id,
    tier="agentic",       # higher tiers = better quality on hard docs
    version="latest",     # pin a dated version in production for reproducibility
    expand=["markdown"],
)

# One LlamaIndex Document per page, keeping the page number as metadata
documents = [
    Document(text=page.markdown, metadata={"file_name": "annual_report.pdf", "page": i + 1})
    for i, page in enumerate(result.markdown.pages)
]
index = VectorStoreIndex.from_documents(documents)
```

> Check the LlamaParse docs for current tiers, page selection and pricing; the platform also offers **Extract** (schema-based extraction), **Classify**, **Split** and a hosted **Index**.

### 5.4 Creating Documents Manually

```python
from llama_index.core import Document

doc = Document(
    text="LlamaIndex is a data framework for LLM applications.",
    metadata={"source": "manual", "author": "me", "year": 2026},
    id_="doc-001",
)
```

---

## 6. Documents, Nodes and Metadata

### 6.1 Document vs Node

- **Document** = a whole source (file, page, row).
- **Node** (`TextNode`) = a chunk of a Document. Nodes inherit the Document's metadata and keep **relationships** (source, previous, next, parent, child).

```python
from llama_index.core.schema import TextNode, NodeRelationship, RelatedNodeInfo

node1 = TextNode(text="Chunk one...", id_="n1", metadata={"section": "intro"})
node2 = TextNode(text="Chunk two...", id_="n2")
node1.relationships[NodeRelationship.NEXT] = RelatedNodeInfo(node_id=node2.node_id)
node2.relationships[NodeRelationship.PREVIOUS] = RelatedNodeInfo(node_id=node1.node_id)

# You can build an index straight from nodes
from llama_index.core import VectorStoreIndex
index = VectorStoreIndex([node1, node2])
```

### 6.2 Controlling What the LLM and Embedder See

Metadata is prepended to the node text by default — both for embedding and for the LLM. Control this per key:

```python
doc = Document(
    text="Revenue grew 12% year over year...",
    metadata={"file_name": "q3.pdf", "internal_id": "abc-123", "category": "finance"},
    excluded_embed_metadata_keys=["internal_id"],         # not embedded
    excluded_llm_metadata_keys=["internal_id", "file_name"],  # not shown to LLM
    metadata_separator="\n",
    metadata_template="{key}: {value}",
    text_template="Metadata:\n{metadata_str}\n-----\nContent:\n{content}",
)

from llama_index.core.schema import MetadataMode
print(doc.get_content(metadata_mode=MetadataMode.EMBED))
print(doc.get_content(metadata_mode=MetadataMode.LLM))
```

**Why metadata matters:** better retrieval (titles/keywords embedded with text), **metadata filtering** at query time, and **citations** (file name, page) in answers.

---

## 7. Chunking with Node Parsers

### 7.1 Text Splitters

```python
from llama_index.core.node_parser import SentenceSplitter, TokenTextSplitter

# Default and usually best starting point: respects sentence boundaries
splitter = SentenceSplitter(chunk_size=512, chunk_overlap=64)
nodes = splitter.get_nodes_from_documents(documents)

# Strict token windows
splitter = TokenTextSplitter(chunk_size=256, chunk_overlap=20, separator=" ")
```

**Choosing chunk size:** smaller chunks (128–512) → precise retrieval, less context; larger (1024+) → more context, noisier embeddings. Tune with evaluation ([Module 27](#27-evaluation)).

### 7.2 Semantic Chunking

Splits where the embedding similarity between adjacent sentences drops — chunks follow topic boundaries.

```python
from llama_index.core.node_parser import SemanticSplitterNodeParser
from llama_index.embeddings.openai import OpenAIEmbedding

splitter = SemanticSplitterNodeParser(
    buffer_size=1,
    breakpoint_percentile_threshold=95,
    embed_model=OpenAIEmbedding(),
)
nodes = splitter.get_nodes_from_documents(documents)
```

### 7.3 Structure-Aware Parsers

```python
from llama_index.core.node_parser import (
    MarkdownNodeParser, HTMLNodeParser, JSONNodeParser, CodeSplitter,
)

md_nodes   = MarkdownNodeParser().get_nodes_from_documents(md_docs)    # splits by headers, keeps header path in metadata
html_nodes = HTMLNodeParser(tags=["p", "h1", "h2", "li"]).get_nodes_from_documents(html_docs)
code_nodes = CodeSplitter(language="python", chunk_lines=40, chunk_lines_overlap=10,
                          max_chars=1500).get_nodes_from_documents(code_docs)   # needs tree-sitter
```

### 7.4 Sentence Window Parsing

Embed **single sentences** for precise matching, but give the LLM the **surrounding window**.

```python
from llama_index.core.node_parser import SentenceWindowNodeParser
from llama_index.core.postprocessor import MetadataReplacementPostProcessor
from llama_index.core import VectorStoreIndex

parser = SentenceWindowNodeParser.from_defaults(
    window_size=3,                                  # 3 sentences on each side
    window_metadata_key="window",
    original_text_metadata_key="original_sentence",
)
nodes = parser.get_nodes_from_documents(documents)
index = VectorStoreIndex(nodes)

query_engine = index.as_query_engine(
    similarity_top_k=5,
    node_postprocessors=[MetadataReplacementPostProcessor(target_metadata_key="window")],
)
```

### 7.5 Hierarchical Parsing

Creates parent/child chunks at multiple sizes — used by the Auto-Merging Retriever ([12.6](#126-auto-merging-retriever)).

```python
from llama_index.core.node_parser import HierarchicalNodeParser, get_leaf_nodes, get_root_nodes

parser = HierarchicalNodeParser.from_defaults(chunk_sizes=[2048, 512, 128])
all_nodes = parser.get_nodes_from_documents(documents)
leaf_nodes = get_leaf_nodes(all_nodes)    # 128-token chunks (these get embedded)
root_nodes = get_root_nodes(all_nodes)    # 2048-token chunks
```

---

## 8. The Ingestion Pipeline

### 8.1 Transformations

An `IngestionPipeline` applies a list of **transformations** (node parsers, metadata extractors, embedding models, or your own) to documents.

```python
from llama_index.core.ingestion import IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.extractors import TitleExtractor
from llama_index.embeddings.openai import OpenAIEmbedding

pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=512, chunk_overlap=50),
        TitleExtractor(nodes=5),
        OpenAIEmbedding(model="text-embedding-3-small"),   # embed last
    ]
)
nodes = pipeline.run(documents=documents, show_progress=True)
```

### 8.2 Metadata Extractors

LLM-powered extractors enrich each node, improving retrieval and filtering.

```python
from llama_index.core.extractors import (
    TitleExtractor,            # document title inferred from first nodes
    QuestionsAnsweredExtractor,  # "questions this chunk can answer"
    SummaryExtractor,          # summaries of self / prev / next
    KeywordExtractor,          # keywords
)

transformations = [
    SentenceSplitter(chunk_size=512),
    TitleExtractor(nodes=5),
    QuestionsAnsweredExtractor(questions=3),
    SummaryExtractor(summaries=["prev", "self"]),
    KeywordExtractor(keywords=10),
]
```

**Pydantic-based custom extraction**:

```python
from pydantic import BaseModel, Field
from llama_index.core.extractors import PydanticProgramExtractor
from llama_index.core.program import LLMTextCompletionProgram

class NodeMetadata(BaseModel):
    """Metadata for a chunk of a financial report."""
    companies: list[str] = Field(description="Company names mentioned")
    fiscal_year: int | None = Field(default=None, description="Fiscal year discussed")

program = LLMTextCompletionProgram.from_defaults(
    output_cls=NodeMetadata,
    prompt_template_str="Extract metadata from this text:\n{input}",
)
extractor = PydanticProgramExtractor(program=program, input_key="input", show_progress=True)
```

### 8.3 Custom Transformations

```python
import re
from llama_index.core.schema import TransformComponent

class TextCleaner(TransformComponent):
    """Remove boilerplate and collapse whitespace."""
    def __call__(self, nodes, **kwargs):
        for node in nodes:
            text = re.sub(r"Page \d+ of \d+", "", node.text)
            node.text = re.sub(r"\s+", " ", text).strip()
        return nodes

pipeline = IngestionPipeline(transformations=[SentenceSplitter(), TextCleaner(), OpenAIEmbedding()])
```

### 8.4 Caching, Deduplication and Incremental Updates

```python
import chromadb
from llama_index.core.ingestion import IngestionPipeline, IngestionCache, DocstoreStrategy
from llama_index.core.storage.docstore import SimpleDocumentStore
from llama_index.vector_stores.chroma import ChromaVectorStore

chroma = chromadb.PersistentClient(path="./chroma_db")
vector_store = ChromaVectorStore(chroma_collection=chroma.get_or_create_collection("docs"))

pipeline = IngestionPipeline(
    transformations=[SentenceSplitter(chunk_size=512), OpenAIEmbedding()],
    docstore=SimpleDocumentStore(),          # tracks doc hashes -> skip unchanged docs
    docstore_strategy=DocstoreStrategy.UPSERTS,
    vector_store=vector_store,               # nodes written straight into the vector DB
    cache=IngestionCache(),                  # caches (node, transformation) results
)

docs = SimpleDirectoryReader("./data", filename_as_id=True).load_data()
pipeline.run(documents=docs)                 # first run: everything processed
pipeline.persist("./pipeline_storage")

# Later run: only new/changed files are re-processed
pipeline.load("./pipeline_storage")
pipeline.run(documents=SimpleDirectoryReader("./data", filename_as_id=True).load_data())

# Build an index over the vector store
from llama_index.core import VectorStoreIndex
index = VectorStoreIndex.from_vector_store(vector_store)
```

> Stable document IDs (`filename_as_id=True` or your own `id_`) are what make dedup and upserts work.

### 8.5 Parallel and Async Ingestion

```python
nodes = pipeline.run(documents=docs, num_workers=4)   # multiprocessing
nodes = await pipeline.arun(documents=docs)           # async (concurrent LLM/embedding calls)
```

---

## 9. Embeddings

### 9.1 Embedding Models

```python
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

embed = OpenAIEmbedding(model="text-embedding-3-large", dimensions=1024, embed_batch_size=64)
embed = HuggingFaceEmbedding(model_name="BAAI/bge-base-en-v1.5", device="cuda")

vec = embed.get_text_embedding("Hello world")
qvec = embed.get_query_embedding("greeting")
print(len(vec))
```

Other integrations: Cohere, Voyage, Jina, Gemini, Bedrock, Ollama, FastEmbed, Azure OpenAI.

### 9.2 Custom Embeddings

```python
from llama_index.core.embeddings import BaseEmbedding
from sentence_transformers import SentenceTransformer

class MyEmbedding(BaseEmbedding):
    _model: SentenceTransformer = None

    def __init__(self, model_name: str = "all-MiniLM-L6-v2", **kwargs):
        super().__init__(**kwargs)
        self._model = SentenceTransformer(model_name)

    def _get_query_embedding(self, query: str) -> list[float]:
        return self._model.encode(query).tolist()

    def _get_text_embedding(self, text: str) -> list[float]:
        return self._model.encode(text).tolist()

    async def _aget_query_embedding(self, query: str) -> list[float]:
        return self._get_query_embedding(query)
```

> **Golden rule:** the same embedding model must be used at ingestion and at query time. Changing it means re-embedding everything.


## Part III — Indexing and Storage

## 10. Index Types

### 10.1 VectorStoreIndex

The most used index: embeds every node and retrieves by semantic similarity.

```python
from llama_index.core import VectorStoreIndex

index = VectorStoreIndex.from_documents(documents, show_progress=True)
index = VectorStoreIndex(nodes)                       # from pre-built nodes
index = VectorStoreIndex.from_vector_store(vector_store)  # over an existing DB

# CRUD
index.insert(Document(text="new info", id_="doc-42"))
index.insert_nodes([node])
index.delete_ref_doc("doc-42", delete_from_docstore=True)
index.update_ref_doc(Document(text="updated", id_="doc-7"))
refreshed = index.refresh_ref_docs(new_docs)   # inserts new / updates changed docs, returns bool list
```

### 10.2 SummaryIndex

Stores nodes as a list; at query time it sends **all** nodes (or LLM/embedding-filtered ones) to the synthesizer. Ideal for "summarize this whole document".

```python
from llama_index.core import SummaryIndex

summary_index = SummaryIndex.from_documents(documents)
qe = summary_index.as_query_engine(response_mode="tree_summarize")
print(qe.query("Give me a one-paragraph summary."))
```

### 10.3 DocumentSummaryIndex

Generates a summary per document; retrieves **whole documents** whose summary matches the query, then answers from their chunks.

```python
from llama_index.core import DocumentSummaryIndex, get_response_synthesizer
from llama_index.core.node_parser import SentenceSplitter

doc_summary_index = DocumentSummaryIndex.from_documents(
    documents,
    transformations=[SentenceSplitter(chunk_size=1024)],
    response_synthesizer=get_response_synthesizer(response_mode="tree_summarize", use_async=True),
    show_progress=True,
)
print(doc_summary_index.get_document_summary(documents[0].doc_id))
qe = doc_summary_index.as_query_engine(response_mode="tree_summarize")
```

### 10.4 Keyword and Tree Indexes

```python
from llama_index.core import KeywordTableIndex, SimpleKeywordTableIndex, TreeIndex

kw_index = SimpleKeywordTableIndex.from_documents(documents)   # regex keywords, no LLM
kw_index = KeywordTableIndex.from_documents(documents)         # LLM-extracted keywords
tree_index = TreeIndex.from_documents(documents)               # hierarchical summaries
```

These are niche today; vector + BM25 hybrid ([12.4](#124-hybrid-search-with-bm25-and-query-fusion)) usually wins.

### 10.5 PropertyGraphIndex

Builds a **knowledge graph** (entities, relations, plus the source chunks) and retrieves via graph traversal and/or vectors. Covered in depth in [Module 26](#26-knowledge-graphs-with-propertygraphindex).

```python
from llama_index.core import PropertyGraphIndex

pg_index = PropertyGraphIndex.from_documents(documents, show_progress=True)
print(pg_index.as_query_engine(include_text=True).query("How is X related to Y?"))
```

### 10.6 Composing Indexes

Different questions need different indexes. Build several and route between them ([15.3](#153-router-query-engine)):

```python
vector_qe  = VectorStoreIndex.from_documents(docs).as_query_engine()
summary_qe = SummaryIndex.from_documents(docs).as_query_engine(response_mode="tree_summarize")
```

---

## 11. Storage and Persistence

### 11.1 StorageContext Explained

A `StorageContext` bundles four stores:

| Store | Holds | Default |
|---|---|---|
| **Vector store** | embeddings (+ often text & metadata) | `SimpleVectorStore` (in-memory) |
| **Document store** | nodes / documents | `SimpleDocumentStore` |
| **Index store** | index metadata (which nodes belong to which index) | `SimpleIndexStore` |
| **Graph store / property graph store** | graph data | `SimplePropertyGraphStore` |

### 11.2 Persisting to Disk and Reloading

```python
from llama_index.core import StorageContext, load_index_from_storage, VectorStoreIndex
import os

PERSIST_DIR = "./storage"

if not os.path.exists(PERSIST_DIR):
    index = VectorStoreIndex.from_documents(documents)
    index.storage_context.persist(persist_dir=PERSIST_DIR)
else:
    storage_context = StorageContext.from_defaults(persist_dir=PERSIST_DIR)
    index = load_index_from_storage(storage_context)
```

Multiple indexes in one directory — give each an `index_id`:

```python
index.set_index_id("vector_index")
index.storage_context.persist("./storage")
index = load_index_from_storage(storage_context, index_id="vector_index")
```

### 11.3 External Vector Databases

**Chroma (local, persistent):**

```python
import chromadb
from llama_index.vector_stores.chroma import ChromaVectorStore
from llama_index.core import StorageContext, VectorStoreIndex

db = chromadb.PersistentClient(path="./chroma_db")
collection = db.get_or_create_collection("my_docs")
vector_store = ChromaVectorStore(chroma_collection=collection)
storage_context = StorageContext.from_defaults(vector_store=vector_store)

index = VectorStoreIndex.from_documents(documents, storage_context=storage_context)
# Later (no re-embedding):
index = VectorStoreIndex.from_vector_store(vector_store)
```

**Qdrant:**

```python
# pip install llama-index-vector-stores-qdrant qdrant-client
import qdrant_client
from llama_index.vector_stores.qdrant import QdrantVectorStore

client = qdrant_client.QdrantClient(url="http://localhost:6333")
aclient = qdrant_client.AsyncQdrantClient(url="http://localhost:6333")
vector_store = QdrantVectorStore(
    collection_name="docs", client=client, aclient=aclient,
    enable_hybrid=True,                 # dense + sparse in one store
    fastembed_sparse_model="Qdrant/bm25",
)
```

**Postgres + pgvector:**

```python
# pip install llama-index-vector-stores-postgres
from llama_index.vector_stores.postgres import PGVectorStore

vector_store = PGVectorStore.from_params(
    database="vectordb", host="localhost", port="5432",
    user="postgres", password="password",
    table_name="llamaindex_docs",
    embed_dim=1536,                     # must match your embedding model
    hnsw_kwargs={"hnsw_m": 16, "hnsw_ef_construction": 64, "hnsw_dist_method": "vector_cosine_ops"},
)
```

Others: Pinecone, Weaviate, Milvus, Elasticsearch/OpenSearch, MongoDB Atlas, Redis, LanceDB, Azure AI Search, FAISS.

### 11.4 Remote Document and Index Stores

For production, keep docstore + index store in a shared DB too:

```python
# pip install llama-index-storage-docstore-redis llama-index-storage-index-store-redis
from llama_index.storage.docstore.redis import RedisDocumentStore
from llama_index.storage.index_store.redis import RedisIndexStore

storage_context = StorageContext.from_defaults(
    docstore=RedisDocumentStore.from_host_and_port("localhost", 6379, namespace="app"),
    index_store=RedisIndexStore.from_host_and_port("localhost", 6379, namespace="app"),
    vector_store=vector_store,
)
```

MongoDB, Postgres, Firestore and DynamoDB variants exist too.

---

## Part IV — Querying

## 12. Retrievers

### 12.1 Basic Vector Retrieval

```python
retriever = index.as_retriever(similarity_top_k=5)
nodes = retriever.retrieve("What are the risks mentioned?")

for n in nodes:
    print(f"{n.score:.3f}", n.node.metadata.get("file_name"), n.node.get_content()[:120])
```

Vector-store query modes (if supported by the store): `"default"`, `"mmr"` (diversity), `"hybrid"`, `"sparse"`:

```python
retriever = index.as_retriever(vector_store_query_mode="mmr", similarity_top_k=5,
                               vector_store_kwargs={"mmr_threshold": 0.5})
```

### 12.2 Metadata Filtering

```python
from llama_index.core.vector_stores import (
    MetadataFilters, MetadataFilter, FilterOperator, FilterCondition,
)

filters = MetadataFilters(
    filters=[
        MetadataFilter(key="category", value="finance"),
        MetadataFilter(key="year", value=2024, operator=FilterOperator.GTE),
        MetadataFilter(key="region", value=["EU", "US"], operator=FilterOperator.IN),
    ],
    condition=FilterCondition.AND,
)
retriever = index.as_retriever(similarity_top_k=5, filters=filters)
query_engine = index.as_query_engine(filters=filters)
```

Operators include `EQ, NE, GT, GTE, LT, LTE, IN, NIN, CONTAINS, TEXT_MATCH, IS_EMPTY` (support varies by vector store). Filters are the standard way to implement **multi-tenancy** (`MetadataFilter(key="tenant_id", value=user.tenant)`).

### 12.3 Auto-Retrieval (LLM-Inferred Filters)

The LLM reads the question and generates both the semantic query and metadata filters.

```python
from llama_index.core.retrievers import VectorIndexAutoRetriever
from llama_index.core.vector_stores import VectorStoreInfo, MetadataInfo

vector_store_info = VectorStoreInfo(
    content_info="Biographies of celebrities",
    metadata_info=[
        MetadataInfo(name="category", type="str", description="Sports, Entertainment, Business, or Music"),
        MetadataInfo(name="country", type="str", description="Country of origin"),
    ],
)
retriever = VectorIndexAutoRetriever(index, vector_store_info=vector_store_info, similarity_top_k=3)
nodes = retriever.retrieve("Tell me about two famous musicians from the United States")
# -> query "famous musicians", filters category == "Music" AND country == "United States"
```

### 12.4 Hybrid Search with BM25 and Query Fusion

Combine **keyword** (BM25: exact terms, IDs, acronyms) with **semantic** search.

```python
# pip install llama-index-retrievers-bm25
from llama_index.retrievers.bm25 import BM25Retriever
from llama_index.core.retrievers import QueryFusionRetriever
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core import VectorStoreIndex

nodes = SentenceSplitter(chunk_size=512).get_nodes_from_documents(documents)
index = VectorStoreIndex(nodes)

vector_retriever = index.as_retriever(similarity_top_k=5)
bm25_retriever = BM25Retriever.from_defaults(nodes=nodes, similarity_top_k=5, language="english")

hybrid = QueryFusionRetriever(
    [vector_retriever, bm25_retriever],
    similarity_top_k=5,
    num_queries=4,               # 1 = no query rewriting; >1 = LLM generates query variants
    mode="reciprocal_rerank",    # or "relative_score", "dist_based_score", "simple"
    use_async=True,
)
nodes = hybrid.retrieve("What did the CEO say about Q3 margins?")

from llama_index.core.query_engine import RetrieverQueryEngine
query_engine = RetrieverQueryEngine.from_args(hybrid)
```

### 12.5 Recursive Retrieval and Small-to-Big

Index small "reference" nodes (summaries, sub-chunks, table descriptions) that point to bigger nodes.

```python
from llama_index.core.retrievers import RecursiveRetriever
from llama_index.core.schema import IndexNode
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core import VectorStoreIndex

base_nodes = SentenceSplitter(chunk_size=1024).get_nodes_from_documents(documents)
for i, n in enumerate(base_nodes):
    n.id_ = f"node-{i}"

sub_nodes = []
for base in base_nodes:
    for size in [128, 256]:
        for sub in SentenceSplitter(chunk_size=size, chunk_overlap=20).get_nodes_from_documents([base]):
            sub_nodes.append(IndexNode.from_text_node(sub, base.node_id))
    sub_nodes.append(IndexNode.from_text_node(base, base.node_id))

all_nodes_dict = {n.node_id: n for n in base_nodes}
vector_retriever = VectorStoreIndex(sub_nodes).as_retriever(similarity_top_k=2)

retriever = RecursiveRetriever(
    "vector",
    retriever_dict={"vector": vector_retriever},
    node_dict=all_nodes_dict,
    verbose=True,
)
```

### 12.6 Auto-Merging Retriever

Retrieves small leaf chunks; if enough siblings of a parent are retrieved, merges them up into the parent chunk.

```python
from llama_index.core.node_parser import HierarchicalNodeParser, get_leaf_nodes
from llama_index.core.retrievers import AutoMergingRetriever
from llama_index.core import StorageContext, VectorStoreIndex
from llama_index.core.query_engine import RetrieverQueryEngine

nodes = HierarchicalNodeParser.from_defaults(chunk_sizes=[2048, 512, 128]).get_nodes_from_documents(documents)
leaf_nodes = get_leaf_nodes(nodes)

storage_context = StorageContext.from_defaults()
storage_context.docstore.add_documents(nodes)          # ALL levels go in the docstore

base_index = VectorStoreIndex(leaf_nodes, storage_context=storage_context)  # only leaves embedded
retriever = AutoMergingRetriever(
    base_index.as_retriever(similarity_top_k=12),
    storage_context,
    simple_ratio_thresh=0.5,  # merge when >50% of a parent's children are retrieved
    verbose=True,
)
query_engine = RetrieverQueryEngine.from_args(retriever)
```

### 12.7 Router Retriever

```python
from llama_index.core.retrievers import RouterRetriever
from llama_index.core.selectors import LLMSingleSelector
from llama_index.core.tools import RetrieverTool

router = RouterRetriever(
    selector=LLMSingleSelector.from_defaults(),
    retriever_tools=[
        RetrieverTool.from_defaults(retriever=hr_index.as_retriever(),
                                    description="HR policies: leave, benefits, hiring"),
        RetrieverTool.from_defaults(retriever=it_index.as_retriever(),
                                    description="IT docs: VPN, laptops, accounts"),
    ],
)
```

### 12.8 Building a Custom Retriever

```python
from llama_index.core.retrievers import BaseRetriever
from llama_index.core.schema import NodeWithScore, QueryBundle

class HybridAndRetriever(BaseRetriever):
    """Return only nodes found by BOTH vector and keyword retrievers."""

    def __init__(self, vector_retriever, keyword_retriever):
        self._vector = vector_retriever
        self._keyword = keyword_retriever
        super().__init__()

    def _retrieve(self, query_bundle: QueryBundle) -> list[NodeWithScore]:
        v = {n.node.node_id: n for n in self._vector.retrieve(query_bundle)}
        k = {n.node.node_id for n in self._keyword.retrieve(query_bundle)}
        return [v[i] for i in v.keys() & k]
```

---

## 13. Node Postprocessors and Reranking

Postprocessors run **after retrieval, before synthesis**. Classic pattern: retrieve wide (top 10–20), rerank, keep the best 3–5.

### 13.1 Built-in Postprocessors

```python
from llama_index.core.postprocessor import (
    SimilarityPostprocessor,      # drop nodes below a score
    KeywordNodePostprocessor,     # require / exclude keywords
    LongContextReorder,           # put best nodes at start & end ("lost in the middle")
    PrevNextNodePostprocessor,    # pull in neighboring chunks
    FixedRecencyPostprocessor,    # prefer newest by a date metadata key
)

query_engine = index.as_query_engine(
    similarity_top_k=10,
    node_postprocessors=[
        SimilarityPostprocessor(similarity_cutoff=0.6),
        KeywordNodePostprocessor(required_keywords=["revenue"], exclude_keywords=["draft"]),
        LongContextReorder(),
    ],
)
```

### 13.2 Rerankers

```python
# Cross-encoder (local)
from llama_index.core.postprocessor import SentenceTransformerRerank
rerank = SentenceTransformerRerank(model="cross-encoder/ms-marco-MiniLM-L-6-v2", top_n=3)

# Cohere (hosted)
from llama_index.postprocessor.cohere_rerank import CohereRerank
rerank = CohereRerank(top_n=3, model="rerank-english-v3.0")

# LLM as reranker
from llama_index.core.postprocessor import LLMRerank
rerank = LLMRerank(top_n=3, choice_batch_size=5)

query_engine = index.as_query_engine(similarity_top_k=15, node_postprocessors=[rerank])
```

### 13.3 Custom Postprocessors

```python
from llama_index.core.postprocessor.types import BaseNodePostprocessor
from llama_index.core.schema import NodeWithScore, QueryBundle

class DedupBySourcePostprocessor(BaseNodePostprocessor):
    """Keep at most `max_per_source` chunks per file."""
    max_per_source: int = 2

    def _postprocess_nodes(self, nodes: list[NodeWithScore], query_bundle: QueryBundle | None = None):
        counts, kept = {}, []
        for n in nodes:
            src = n.node.metadata.get("file_name", "unknown")
            if counts.get(src, 0) < self.max_per_source:
                kept.append(n)
                counts[src] = counts.get(src, 0) + 1
        return kept
```

---

## 14. Response Synthesis

### 14.1 Response Modes

| Mode | How it works | Use when |
|---|---|---|
| `compact` (default) | Stuffs as many chunks per LLM call as fit, then refines | General purpose |
| `refine` | One LLM call per chunk, iteratively refining the answer | Detailed answers, many chunks |
| `tree_summarize` | Summarizes chunks recursively bottom-up | Summaries |
| `simple_summarize` | Truncates all chunks into one prompt | Quick & cheap |
| `accumulate` | Answers per chunk separately, concatenates | Per-source answers |
| `compact_accumulate` | Like accumulate but compacts first | Same, fewer calls |
| `no_text` | Retrieves only, no LLM call | Debug retrieval |

```python
query_engine = index.as_query_engine(response_mode="tree_summarize")
```

### 14.2 Using a Synthesizer Directly

```python
from llama_index.core import get_response_synthesizer
from llama_index.core.schema import NodeWithScore, TextNode

synth = get_response_synthesizer(response_mode="compact", streaming=False, use_async=False)
response = synth.synthesize(
    "What is the capital of France?",
    nodes=[NodeWithScore(node=TextNode(text="Paris is the capital of France."), score=1.0)],
)
print(response)

# Or just raw text chunks
response = synth.get_response("Summarize", text_chunks=["chunk 1...", "chunk 2..."])
```

---

## 15. Query Engines

### 15.1 Building and Configuring Query Engines

High-level:

```python
query_engine = index.as_query_engine(
    similarity_top_k=5,
    response_mode="compact",
    node_postprocessors=[rerank],
    filters=filters,
    llm=Settings.llm,
)
response = query_engine.query("What is LlamaIndex?")

print(response.response)                    # answer text
for sn in response.source_nodes:            # provenance
    print(sn.score, sn.node.metadata, sn.node.get_content()[:100])
print(response.metadata)
```

Low-level (full control):

```python
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core import get_response_synthesizer

query_engine = RetrieverQueryEngine(
    retriever=index.as_retriever(similarity_top_k=10),
    response_synthesizer=get_response_synthesizer(response_mode="refine"),
    node_postprocessors=[rerank],
)
```

### 15.2 Streaming Responses

```python
query_engine = index.as_query_engine(streaming=True)
streaming_response = query_engine.query("Explain the main argument.")
streaming_response.print_response_stream()
# or
for token in streaming_response.response_gen:
    print(token, end="")

# async
query_engine = index.as_query_engine(streaming=True, use_async=True)
resp = await query_engine.aquery("...")
async for token in resp.async_response_gen():
    print(token, end="")
```

### 15.3 Router Query Engine

Let an LLM pick the right engine for each question:

```python
from llama_index.core.query_engine import RouterQueryEngine
from llama_index.core.selectors import LLMSingleSelector, PydanticMultiSelector
from llama_index.core.tools import QueryEngineTool

vector_tool = QueryEngineTool.from_defaults(
    query_engine=vector_index.as_query_engine(),
    name="vector_search",
    description="Useful for specific factual questions about the essay.",
)
summary_tool = QueryEngineTool.from_defaults(
    query_engine=summary_index.as_query_engine(response_mode="tree_summarize"),
    name="summarizer",
    description="Useful for summarization questions about the whole essay.",
)

router = RouterQueryEngine(
    selector=LLMSingleSelector.from_defaults(),     # PydanticMultiSelector to pick several
    query_engine_tools=[vector_tool, summary_tool],
    verbose=True,
)
router.query("Summarize the essay")          # -> summarizer
router.query("What did the author do in 1995?")  # -> vector_search
```

### 15.4 Sub-Question Query Engine

Decomposes a complex question into sub-questions, each sent to the right engine, then combines:

```python
from llama_index.core.query_engine import SubQuestionQueryEngine
from llama_index.core.tools import QueryEngineTool

tools = [
    QueryEngineTool.from_defaults(uber_index.as_query_engine(), name="uber_10k",
                                  description="Uber 2021 annual report (10-K)"),
    QueryEngineTool.from_defaults(lyft_index.as_query_engine(), name="lyft_10k",
                                  description="Lyft 2021 annual report (10-K)"),
]
engine = SubQuestionQueryEngine.from_defaults(query_engine_tools=tools, use_async=True, verbose=True)
print(engine.query("Compare revenue growth of Uber and Lyft in 2021"))
```

### 15.5 Query Transformations and HyDE

**HyDE** (Hypothetical Document Embeddings): the LLM writes a hypothetical answer, which is embedded for retrieval.

```python
from llama_index.core.indices.query.query_transform import HyDEQueryTransform
from llama_index.core.query_engine import TransformQueryEngine

hyde = HyDEQueryTransform(include_original=True)
hyde_engine = TransformQueryEngine(index.as_query_engine(), query_transform=hyde)
print(hyde_engine.query("What did Paul Graham do after going to RISD?"))
```

Also available: `DecomposeQueryTransform` (multi-step), `StepDecomposeQueryTransform` with `MultiStepQueryEngine`.

### 15.6 Citation Query Engine

Answers with inline `[1]`, `[2]` citations mapped to source chunks.

```python
from llama_index.core.query_engine import CitationQueryEngine

citation_engine = CitationQueryEngine.from_args(index, similarity_top_k=3, citation_chunk_size=512)
response = citation_engine.query("What did the author work on before college?")
print(response)
for i, sn in enumerate(response.source_nodes, start=1):
    print(f"[{i}]", sn.node.get_content()[:150])
```

### 15.7 Text-to-SQL

```python
from sqlalchemy import create_engine
from llama_index.core import SQLDatabase
from llama_index.core.query_engine import NLSQLTableQueryEngine

engine = create_engine("sqlite:///sales.db")
sql_database = SQLDatabase(engine, include_tables=["orders", "customers"])

sql_qe = NLSQLTableQueryEngine(
    sql_database=sql_database,
    tables=["orders", "customers"],
    synthesize_response=True,     # False -> return raw rows
)
resp = sql_qe.query("Which 3 customers spent the most in 2025?")
print(resp)
print(resp.metadata["sql_query"])
```

For many tables, use `SQLTableRetrieverQueryEngine` with an `ObjectIndex` of `SQLTableSchema`s so only relevant table schemas are put in the prompt.

> **Security:** run text-to-SQL against a **read-only** database user. LLM-generated SQL must never have write permissions.

### 15.8 Custom Query Engines

```python
from llama_index.core.query_engine import CustomQueryEngine
from llama_index.core.retrievers import BaseRetriever
from llama_index.core.llms import LLM
from llama_index.core import PromptTemplate

qa_prompt = PromptTemplate(
    "Context:\n---------------------\n{context_str}\n---------------------\n"
    "Answer using ONLY the context. If unknown, say 'I don't know'.\n"
    "Question: {query_str}\nAnswer: "
)

class StrictRAGQueryEngine(CustomQueryEngine):
    retriever: BaseRetriever
    llm: LLM
    qa_prompt: PromptTemplate = qa_prompt

    def custom_query(self, query_str: str) -> str:
        nodes = self.retriever.retrieve(query_str)
        context = "\n\n".join(n.node.get_content() for n in nodes)
        return str(self.llm.complete(self.qa_prompt.format(context_str=context, query_str=query_str)))

engine = StrictRAGQueryEngine(retriever=index.as_retriever(), llm=Settings.llm)
```

---

## 16. Chat Engines

### 16.1 Chat Modes

| `chat_mode` | Behavior |
|---|---|
| `condense_plus_context` | Condenses history + new message into a standalone query, retrieves, answers with context + history. **Best default.** |
| `context` | Retrieves using the raw user message each turn, injects into system prompt. |
| `condense_question` | Rewrites into standalone question, then runs the query engine. |
| `simple` | Plain chat with the LLM, no retrieval. |

```python
chat_engine = index.as_chat_engine(
    chat_mode="condense_plus_context",
    system_prompt="You are a helpful assistant for ACME's internal documentation. Cite file names.",
    similarity_top_k=4,
    verbose=True,
)
print(chat_engine.chat("What is our vacation policy?"))
print(chat_engine.chat("And how does it change after 5 years?"))   # follow-up uses history
chat_engine.reset()
```

### 16.2 Streaming Chat and Memory

```python
from llama_index.core.memory import ChatMemoryBuffer

memory = ChatMemoryBuffer.from_defaults(token_limit=4000)
chat_engine = index.as_chat_engine(chat_mode="condense_plus_context", memory=memory)

streaming = chat_engine.stream_chat("Tell me about the onboarding process")
for token in streaming.response_gen:
    print(token, end="")

chat_engine.chat_repl()   # interactive terminal loop
```

> For **agents**, prefer the newer `Memory` class ([Module 21](#21-memory)). Chat engines still accept `ChatMemoryBuffer`.

---

## 17. Prompts and Prompt Engineering

### 17.1 Prompt Templates

```python
from llama_index.core import PromptTemplate, ChatPromptTemplate
from llama_index.core.llms import ChatMessage

qa_tmpl = PromptTemplate(
    "We have provided context information below.\n"
    "---------------------\n{context_str}\n---------------------\n"
    "Given this information, answer in bullet points: {query_str}\n"
)
print(qa_tmpl.format(context_str="...", query_str="..."))

chat_tmpl = ChatPromptTemplate(message_templates=[
    ChatMessage(role="system", content="You are an expert {domain} analyst."),
    ChatMessage(role="user", content="{question}"),
])
messages = chat_tmpl.format_messages(domain="finance", question="What is EBITDA?")

# Partial formatting
partial = qa_tmpl.partial_format(context_str="fixed context")
```

### 17.2 Inspecting and Customizing Module Prompts

Every module exposes `get_prompts()` / `update_prompts()`:

```python
query_engine = index.as_query_engine(response_mode="compact")
for key, prompt in query_engine.get_prompts().items():
    print(key)            # e.g. 'response_synthesizer:text_qa_template', '...:refine_template'
    print(prompt.get_template()[:200], "\n")

new_qa = PromptTemplate(
    "Context:\n{context_str}\n"
    "Answer like Shakespeare would. Question: {query_str}\nAnswer: "
)
query_engine.update_prompts({"response_synthesizer:text_qa_template": new_qa})

# Or pass at construction
query_engine = index.as_query_engine(text_qa_template=new_qa, refine_template=my_refine)
```

### 17.3 Advanced Prompt Techniques

**Dynamic few-shot via function mappings:**

```python
def few_shot_examples_fn(**kwargs):
    query = kwargs["query_str"]
    examples = example_retriever.retrieve(query)        # retrieve similar solved examples
    return "\n\n".join(n.node.get_content() for n in examples)

prompt = PromptTemplate(
    "Examples:\n{few_shot_examples}\n\nContext:\n{context_str}\n\nQuestion: {query_str}\nAnswer:",
    function_mappings={"few_shot_examples": few_shot_examples_fn},
)
```

**Variable mappings** (reuse a template with different variable names):

```python
prompt = PromptTemplate(
    "Ctx: {my_context}\nQ: {my_query}\nA:",
    template_var_mappings={"context_str": "my_context", "query_str": "my_query"},
)
```

---

## 18. Structured Outputs

### 18.1 Structured LLMs

```python
from pydantic import BaseModel, Field
from llama_index.llms.openai import OpenAI

class LineItem(BaseModel):
    description: str
    amount: float

class Invoice(BaseModel):
    """Data extracted from an invoice."""
    invoice_id: str
    vendor: str
    total: float = Field(description="Grand total including tax")
    items: list[LineItem]

llm = OpenAI(model="gpt-4.1-mini")
sllm = llm.as_structured_llm(Invoice)

resp = sllm.complete(invoice_text)
invoice: Invoice = resp.raw          # validated Pydantic object
print(invoice.total, invoice.items)
```

### 18.2 structured_predict

```python
from llama_index.core.prompts import PromptTemplate

prompt = PromptTemplate("Extract the invoice from this text:\n{text}")
invoice = llm.structured_predict(Invoice, prompt, text=invoice_text)

# streaming partial objects
for partial in llm.stream_structured_predict(Invoice, prompt, text=invoice_text):
    print(partial)

# async
invoice = await llm.astructured_predict(Invoice, prompt, text=invoice_text)
```

Works with any function-calling LLM (tool-calling under the hood) and falls back to text parsing otherwise.

### 18.3 Structured Query Engine Output

```python
class Biography(BaseModel):
    name: str
    best_known_for: list[str]
    extra_info: str

qe = index.as_query_engine(output_cls=Biography, response_mode="compact")
resp = qe.query("Who is Paul Graham?")
bio: Biography = resp.response      # a Biography instance
```

### 18.4 Pydantic Programs

```python
from llama_index.core.program import LLMTextCompletionProgram, FunctionCallingProgram

program = FunctionCallingProgram.from_defaults(
    output_cls=Invoice,
    prompt_template_str="Extract the invoice from:\n{text}",
    llm=llm,
)
invoice = program(text=invoice_text)
```


## Part V — Agents

## 19. Tools

### 19.1 FunctionTool

Any Python function (sync or async) becomes a tool. The **name, docstring and type hints** become the schema the LLM sees — write them carefully.

```python
from typing import Annotated
from llama_index.core.tools import FunctionTool

def multiply(a: float, b: float) -> float:
    """Multiply two numbers and return the product."""
    return a * b

async def search_orders(
    customer_id: Annotated[str, "The customer's ID, e.g. 'C-1042'"],
    status: Annotated[str, "One of: open, shipped, cancelled"] = "open",
) -> list[dict]:
    """Look up a customer's orders filtered by status."""
    return [{"order_id": "O-1", "status": status}]

multiply_tool = FunctionTool.from_defaults(fn=multiply)
orders_tool = FunctionTool.from_defaults(async_fn=search_orders)

# Override name/description
tool = FunctionTool.from_defaults(fn=multiply, name="calc_multiply",
                                  description="Multiplies a and b. Use for any multiplication.")

# return_direct: agent returns the tool output as the final answer (skips another LLM turn)
lookup = FunctionTool.from_defaults(fn=multiply, return_direct=True)
```

> With agents you can usually pass **plain functions** directly (`tools=[multiply]`); they are wrapped automatically.

### 19.2 QueryEngineTool — RAG as a Tool

```python
from llama_index.core.tools import QueryEngineTool

policy_tool = QueryEngineTool.from_defaults(
    query_engine=policy_index.as_query_engine(similarity_top_k=4),
    name="company_policies",
    description="Answers questions about HR and travel policies. Input: a full natural-language question.",
)
```

This is the heart of **agentic RAG**: the agent decides when and how to query your data, possibly several times.

### 19.3 Tool Specs from LlamaHub

Packaged tool collections:

```python
# pip install llama-index-tools-wikipedia
from llama_index.tools.wikipedia import WikipediaToolSpec
wiki_tools = WikipediaToolSpec().to_tool_list()

# pip install llama-index-tools-tavily-research
from llama_index.tools.tavily_research import TavilyToolSpec
web_tools = TavilyToolSpec(api_key="tvly-...").to_tool_list()
```

Also: Gmail, Google Calendar, Slack, Notion, Code Interpreter, Yahoo Finance, Arxiv, DuckDuckGo, and more.

**Write your own spec:**

```python
from llama_index.core.tools.tool_spec.base import BaseToolSpec

class CRMToolSpec(BaseToolSpec):
    spec_functions = ["get_customer", "create_ticket"]

    def __init__(self, api_client):
        self.api = api_client

    def get_customer(self, customer_id: str) -> dict:
        """Fetch a customer record by ID."""
        return self.api.get(customer_id)

    def create_ticket(self, customer_id: str, summary: str) -> str:
        """Open a support ticket for a customer. Returns the ticket ID."""
        return self.api.create_ticket(customer_id, summary)

crm_tools = CRMToolSpec(api_client).to_tool_list()
```

### 19.4 MCP Tools

Use any **Model Context Protocol** server's tools in LlamaIndex agents:

```python
# pip install llama-index-tools-mcp
from llama_index.tools.mcp import BasicMCPClient, McpToolSpec

# Remote server (SSE / streamable HTTP) or local command (stdio)
client = BasicMCPClient("http://127.0.0.1:8000/sse")
# client = BasicMCPClient("npx", args=["-y", "@modelcontextprotocol/server-filesystem", "./sandbox"])

mcp_spec = McpToolSpec(client=client, allowed_tools=["read_file", "list_directory"])
tools = await mcp_spec.to_tool_list_async()

agent = FunctionAgent(tools=tools, llm=llm, system_prompt="You manage files in the sandbox.")
```

You can also **expose** a LlamaIndex workflow as an MCP server (`workflow_as_mcp` in the same package).

---

## 20. Agents

### 20.1 FunctionAgent

Uses the LLM's native tool calling. Default choice for OpenAI, Anthropic, Gemini, Mistral, etc.

```python
import asyncio
from llama_index.core.agent.workflow import FunctionAgent
from llama_index.llms.openai import OpenAI

def multiply(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b

def add(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b

agent = FunctionAgent(
    name="calculator",
    description="Does arithmetic",
    tools=[multiply, add],
    llm=OpenAI(model="gpt-4.1-mini"),
    system_prompt="You are a careful calculator. Always use tools for arithmetic.",
)

async def main():
    response = await agent.run(user_msg="What is (12.5 * 4) + 7?")
    print(str(response))
    print(response.tool_calls)        # list of ToolCallResult

asyncio.run(main())
```

### 20.2 ReActAgent and CodeActAgent

**ReActAgent** — prompt-based Thought → Action → Observation loop; works with LLMs **without** native tool calling (many local models).

```python
from llama_index.core.agent.workflow import ReActAgent
from llama_index.llms.ollama import Ollama

agent = ReActAgent(tools=[multiply, add], llm=Ollama(model="llama3.1", request_timeout=120))
response = await agent.run(user_msg="What is 20 + (2 * 4)?")
```

**CodeActAgent** — the LLM writes Python code that calls your functions; you supply the executor (sandbox it!).

```python
from llama_index.core.agent.workflow import CodeActAgent

agent = CodeActAgent(
    code_execute_fn=my_sandboxed_executor,   # async fn(code: str) -> dict with output
    tools=[multiply, add],
    llm=llm,
)
```

### 20.3 Agentic RAG Example

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader
from llama_index.core.agent.workflow import FunctionAgent
from llama_index.core.tools import QueryEngineTool

uber_qe = VectorStoreIndex.from_documents(
    SimpleDirectoryReader(input_files=["./uber_2021.pdf"]).load_data()
).as_query_engine(similarity_top_k=3)
lyft_qe = VectorStoreIndex.from_documents(
    SimpleDirectoryReader(input_files=["./lyft_2021.pdf"]).load_data()
).as_query_engine(similarity_top_k=3)

tools = [
    QueryEngineTool.from_defaults(uber_qe, name="uber_10k", description="Uber 2021 financials"),
    QueryEngineTool.from_defaults(lyft_qe, name="lyft_10k", description="Lyft 2021 financials"),
]

agent = FunctionAgent(
    tools=tools,
    llm=llm,
    system_prompt="You are a financial analyst. Use the tools to ground every number you state.",
)
response = await agent.run("Compare Uber's and Lyft's revenue growth and main risks in 2021.")
print(response)
```

### 20.4 Streaming Agent Events

```python
from llama_index.core.agent.workflow import AgentInput, AgentOutput, AgentStream, ToolCall, ToolCallResult

handler = agent.run(user_msg="Compare Uber and Lyft revenue.")

async for event in handler.stream_events():
    if isinstance(event, AgentStream):
        print(event.delta, end="", flush=True)          # tokens as they arrive
    elif isinstance(event, ToolCall):
        print(f"\n🔧 Calling {event.tool_name}({event.tool_kwargs})")
    elif isinstance(event, ToolCallResult):
        print(f"\n✅ {event.tool_name} -> {str(event.tool_output)[:200]}")

response = await handler   # final result
```

### 20.5 Context, State and Multi-Turn Conversations

Agents are **stateless between runs** unless you pass a `Context`:

```python
from llama_index.core.workflow import Context

ctx = Context(agent)
await agent.run(user_msg="Hi, my name is Logan.", ctx=ctx)
resp = await agent.run(user_msg="What's my name?", ctx=ctx)   # -> "Logan"
```

**Persist the context** (e.g. across HTTP requests / restarts):

```python
from llama_index.core.workflow import JsonSerializer

ctx_dict = ctx.to_dict(serializer=JsonSerializer())   # store in DB/Redis
restored_ctx = Context.from_dict(agent, ctx_dict, serializer=JsonSerializer())
await agent.run(user_msg="Do you still remember my name?", ctx=restored_ctx)
```

**Tools that read/write shared state** — add a `ctx: Context` parameter (hidden from the LLM):

```python
from llama_index.core.workflow import Context

async def remember_preference(ctx: Context, key: str, value: str) -> str:
    """Save a user preference for later."""
    async with ctx.store.edit_state() as state:
        state.setdefault("prefs", {})[key] = value
    return f"Saved {key}={value}"

async def get_preferences(ctx: Context) -> str:
    """Return all saved user preferences."""
    state = await ctx.store.get_state()
    return str(state.get("prefs", {}))

agent = FunctionAgent(tools=[remember_preference, get_preferences], llm=llm)
```

### 20.6 Human-in-the-Loop Tools

A tool can pause and wait for a human answer:

```python
from llama_index.core.workflow import Context, InputRequiredEvent, HumanResponseEvent

async def dangerous_task(ctx: Context, target: str) -> str:
    """Deletes data for the given target. Requires human confirmation."""
    ctx.write_event_to_stream(
        InputRequiredEvent(prefix=f"Really delete {target}? (yes/no) ", user_name="admin")
    )
    reply = await ctx.wait_for_event(HumanResponseEvent, requirements={"user_name": "admin"})
    if reply.response.strip().lower() == "yes":
        return f"Deleted {target}."
    return "Cancelled by user."

agent = FunctionAgent(tools=[dangerous_task], llm=llm)
handler = agent.run(user_msg="Delete the staging database.")

async for ev in handler.stream_events():
    if isinstance(ev, InputRequiredEvent):
        answer = input(ev.prefix)                       # or collect from your UI / API
        handler.ctx.send_event(HumanResponseEvent(response=answer, user_name=ev.user_name))

print(await handler)
```

### 20.7 Structured Agent Output

```python
from pydantic import BaseModel

class TripPlan(BaseModel):
    destination: str
    days: int
    highlights: list[str]

agent = FunctionAgent(tools=[search_web], llm=llm, output_cls=TripPlan)
result = await agent.run("Plan a 3-day trip to Lisbon.")
plan: TripPlan = result.get_pydantic_model(TripPlan)   # or result.structured_response (dict)
```

---

## 21. Memory

### 21.1 The Memory Class

`Memory` combines **short-term** chat history (FIFO, token-limited) with optional **long-term** memory blocks. Messages that overflow short-term memory are flushed into the long-term blocks.

```python
from llama_index.core.memory import Memory
from llama_index.core.agent.workflow import FunctionAgent

memory = Memory.from_defaults(
    session_id="user-123",
    token_limit=40_000,             # total budget for short + long term
    chat_history_token_ratio=0.7,   # share reserved for recent chat
    token_flush_size=3_000,         # how much to flush to long-term at a time
)

agent = FunctionAgent(tools=tools, llm=llm)
await agent.run("My favorite color is teal.", memory=memory)
resp = await agent.run("What's my favorite color?", memory=memory)
```

Manual use:

```python
from llama_index.core.llms import ChatMessage

memory.put_messages([
    ChatMessage(role="user", content="Hello"),
    ChatMessage(role="assistant", content="Hi! How can I help?"),
])
history = memory.get()          # list[ChatMessage] ready to send to an LLM
all_msgs = memory.get_all()
memory.reset()
```

### 21.2 Long-Term Memory Blocks

```python
from llama_index.core.memory import (
    Memory, StaticMemoryBlock, FactExtractionMemoryBlock, VectorMemoryBlock,
)
from llama_index.embeddings.openai import OpenAIEmbedding

blocks = [
    StaticMemoryBlock(                      # always-present info
        name="core_info",
        static_content="User: Priya, data engineer at ACME, prefers concise answers.",
        priority=0,                         # 0 = never truncated
    ),
    FactExtractionMemoryBlock(              # LLM extracts durable facts from old messages
        name="extracted_info",
        llm=llm,
        max_facts=50,
        priority=1,
    ),
    VectorMemoryBlock(                      # semantic recall of old message batches
        name="vector_memory",
        vector_store=vector_store,          # any vector store, e.g. Chroma/Qdrant
        embed_model=OpenAIEmbedding(),
        priority=2,
        retrieval_context_window=5,
    ),
]

memory = Memory.from_defaults(
    session_id="user-123",
    token_limit=40_000,
    memory_blocks=blocks,
    insert_method="system",   # inject long-term memory into the system message ("user" also possible)
)
```

Higher `priority` numbers are truncated first when over the budget.

### 21.3 Persistent Memory

By default memory is in-process (SQLite in-memory). Point it at a real database to survive restarts:

```python
memory = Memory.from_defaults(
    session_id="user-123",
    token_limit=40_000,
    async_database_uri="postgresql+asyncpg://user:pass@localhost:5432/memory",
    table_name="agent_memory",
)
```

---

## 22. Multi-Agent Systems

### 22.1 AgentWorkflow with Handoffs

Agents hand control to each other; they share state via the context.

```python
from llama_index.core.agent.workflow import AgentWorkflow, FunctionAgent
from llama_index.core.workflow import Context

async def record_notes(ctx: Context, notes: str, notes_title: str) -> str:
    """Record research notes under a title."""
    async with ctx.store.edit_state() as ctx_state:
        ctx_state["state"]["research_notes"][notes_title] = notes
    return "Notes recorded."

async def write_report(ctx: Context, report_content: str) -> str:
    """Write a markdown report."""
    async with ctx.store.edit_state() as ctx_state:
        ctx_state["state"]["report_content"] = report_content
    return "Report written."

async def review_report(ctx: Context, review: str) -> str:
    """Review the report and provide feedback."""
    async with ctx.store.edit_state() as ctx_state:
        ctx_state["state"]["review"] = review
    return "Report reviewed."

research_agent = FunctionAgent(
    name="ResearchAgent",
    description="Searches the web and records notes on a topic.",
    system_prompt="Research the topic, record notes, then hand off to WriteAgent.",
    tools=[search_web, record_notes],
    llm=llm,
    can_handoff_to=["WriteAgent"],
)
write_agent = FunctionAgent(
    name="WriteAgent",
    description="Writes a markdown report from research notes.",
    system_prompt="Write a report using the notes in state, then hand off to ReviewAgent.",
    tools=[write_report],
    llm=llm,
    can_handoff_to=["ReviewAgent", "ResearchAgent"],
)
review_agent = FunctionAgent(
    name="ReviewAgent",
    description="Reviews a report and gives feedback.",
    system_prompt="Review the report. Approve it or hand back to WriteAgent with changes.",
    tools=[review_report],
    llm=llm,
    can_handoff_to=["WriteAgent"],
)

workflow = AgentWorkflow(
    agents=[research_agent, write_agent, review_agent],
    root_agent="ResearchAgent",
    initial_state={"research_notes": {}, "report_content": "Not written yet.", "review": ""},
)

handler = workflow.run(user_msg="Write a report on the history of the web.")
async for ev in handler.stream_events():
    if isinstance(ev, AgentOutput) and ev.response.content:
        print(f"[{ev.current_agent_name}] {ev.response.content[:200]}")
await handler

state = await handler.ctx.store.get("state")
print(state["report_content"])
```

### 22.2 Orchestrator Pattern (Agents as Tools)

A top-level agent calls sub-agents like tools — more control than free-form handoffs.

```python
from llama_index.core.workflow import Context

async def call_research_agent(ctx: Context, prompt: str) -> str:
    """Delegate a research task. Returns research notes."""
    result = await research_agent.run(user_msg=prompt)
    async with ctx.store.edit_state() as state:
        state["state"].setdefault("notes", []).append(str(result))
    return str(result)

async def call_write_agent(ctx: Context, instructions: str) -> str:
    """Delegate report writing using all gathered notes."""
    state = await ctx.store.get("state")
    notes = "\n\n".join(state.get("notes", []))
    result = await write_agent.run(user_msg=f"Notes:\n{notes}\n\nInstructions: {instructions}")
    return str(result)

orchestrator = FunctionAgent(
    system_prompt="Plan the work. Use call_research_agent first, then call_write_agent.",
    tools=[call_research_agent, call_write_agent],
    llm=llm,
    initial_state={"notes": []},
)
```

### 22.3 Choosing a Multi-Agent Pattern

| Pattern | Control | Best for |
|---|---|---|
| `AgentWorkflow` handoffs | Agents decide | Customer-service style routing, quick prototypes |
| Orchestrator (agents as tools) | Central agent decides | Research / report pipelines |
| Custom Workflow (Module 23) | **You** decide in code | Production systems needing deterministic flow, retries, parallelism |

---

## Part VI — Workflows

## 23. Workflows

### 23.1 Core Concepts

A **Workflow** is a set of `@step` methods. Each step **accepts** one or more event types and **returns** events. Execution starts with `StartEvent` and ends when a step returns `StopEvent`. The type annotations define the graph and are validated before running.

```python
# with llama-index installed:
from llama_index.core.workflow import Workflow, step, Event, StartEvent, StopEvent, Context
# standalone package (pip install llama-index-workflows) — same API:
# from workflows import Workflow, step, Context
# from workflows.events import Event, StartEvent, StopEvent
```

### 23.2 Your First Workflow

```python
import asyncio
from llama_index.core.workflow import Workflow, step, Event, StartEvent, StopEvent
from llama_index.llms.openai import OpenAI

class JokeEvent(Event):
    joke: str

class JokeFlow(Workflow):
    llm = OpenAI(model="gpt-4.1-mini")

    @step
    async def generate_joke(self, ev: StartEvent) -> JokeEvent:
        topic = ev.topic                              # kwargs passed to run() land on StartEvent
        resp = await self.llm.acomplete(f"Write a short joke about {topic}.")
        return JokeEvent(joke=str(resp))

    @step
    async def critique_joke(self, ev: JokeEvent) -> StopEvent:
        resp = await self.llm.acomplete(f"Critique this joke in 2 sentences:\n{ev.joke}")
        return StopEvent(result={"joke": ev.joke, "critique": str(resp)})

async def main():
    w = JokeFlow(timeout=60, verbose=True)
    result = await w.run(topic="pirates")
    print(result)

asyncio.run(main())
```

**Custom Start/Stop events** give typed inputs/outputs:

```python
class MyStart(StartEvent):
    topic: str
    tone: str = "silly"

class MyStop(StopEvent):
    joke: str

class TypedFlow(Workflow):
    @step
    async def go(self, ev: MyStart) -> MyStop:
        return MyStop(joke=f"A {ev.tone} joke about {ev.topic}")

result = await TypedFlow().run(start_event=MyStart(topic="cats"))
```

### 23.3 Branching and Loops

A step can return different event types; returning an event that an earlier step accepts creates a loop.

```python
import random
from llama_index.core.workflow import Workflow, step, Event, StartEvent, StopEvent

class FailedEvent(Event):
    error: str

class QueryEvent(Event):
    query: str

class LoopingFlow(Workflow):
    @step
    async def answer(self, ev: StartEvent | FailedEvent) -> FailedEvent | QueryEvent:
        if random.random() < 0.5:
            return FailedEvent(error="Bad luck, retrying")
        return QueryEvent(query="All good")

    @step
    async def finish(self, ev: QueryEvent) -> StopEvent:
        return StopEvent(result=ev.query)
```

### 23.4 Managing State with Context

```python
from llama_index.core.workflow import Context

class CounterFlow(Workflow):
    @step
    async def count(self, ctx: Context, ev: StartEvent) -> StopEvent:
        n = await ctx.store.get("runs", default=0)
        await ctx.store.set("runs", n + 1)
        return StopEvent(result=n + 1)

w = CounterFlow()
ctx = Context(w)
await w.run(ctx=ctx)   # 1
await w.run(ctx=ctx)   # 2 - state carried over by reusing the context
```

**Typed state** with Pydantic (validated, IDE-friendly):

```python
from pydantic import BaseModel, Field

class RunState(BaseModel):
    num_runs: int = 0
    history: list[str] = Field(default_factory=list)

class TypedStateFlow(Workflow):
    @step
    async def start(self, ctx: Context[RunState], ev: StartEvent) -> StopEvent:
        async with ctx.store.edit_state() as state:      # atomic read-modify-write
            state.num_runs += 1
            state.history.append(ev.msg)
        return StopEvent(result=(await ctx.store.get_state()).num_runs)
```

### 23.5 Streaming Events

```python
class ProgressEvent(Event):
    msg: str

class StreamingFlow(Workflow):
    llm = OpenAI(model="gpt-4.1-mini")

    @step
    async def work(self, ctx: Context, ev: StartEvent) -> StopEvent:
        ctx.write_event_to_stream(ProgressEvent(msg="Starting generation..."))
        full = ""
        async for chunk in await self.llm.astream_complete(f"Write a poem about {ev.topic}"):
            full += chunk.delta
            ctx.write_event_to_stream(ProgressEvent(msg=chunk.delta))
        return StopEvent(result=full)

handler = StreamingFlow(timeout=120).run(topic="rivers")
async for ev in handler.stream_events():
    if isinstance(ev, ProgressEvent):
        print(ev.msg, end="", flush=True)
final = await handler
```

### 23.6 Concurrency and Fan-Out/Fan-In

```python
class ChunkEvent(Event):
    text: str

class SummaryEvent(Event):
    summary: str

class MapReduceFlow(Workflow):
    llm = OpenAI(model="gpt-4.1-mini")

    @step
    async def fan_out(self, ctx: Context, ev: StartEvent) -> ChunkEvent | None:
        chunks = ev.chunks
        await ctx.store.set("n", len(chunks))
        for c in chunks:
            ctx.send_event(ChunkEvent(text=c))     # emit many events
        return None

    @step(num_workers=4)                           # up to 4 run in parallel
    async def summarize(self, ev: ChunkEvent) -> SummaryEvent:
        resp = await self.llm.acomplete(f"Summarize in one sentence:\n{ev.text}")
        return SummaryEvent(summary=str(resp))

    @step
    async def fan_in(self, ctx: Context, ev: SummaryEvent) -> StopEvent | None:
        n = await ctx.store.get("n")
        results = ctx.collect_events(ev, [SummaryEvent] * n)   # buffer until all n arrive
        if results is None:
            return None
        combined = "\n".join(r.summary for r in results)
        resp = await self.llm.acomplete(f"Combine into one summary:\n{combined}")
        return StopEvent(result=str(resp))

result = await MapReduceFlow(timeout=300).run(chunks=["text A...", "text B...", "text C..."])
```

`collect_events` can also wait for **different** event types: `ctx.collect_events(ev, [EventA, EventB])`.

### 23.7 Human-in-the-Loop in Workflows

```python
from llama_index.core.workflow import InputRequiredEvent, HumanResponseEvent

class ApprovalFlow(Workflow):
    @step
    async def draft(self, ev: StartEvent) -> InputRequiredEvent:
        return InputRequiredEvent(prefix=f"Draft: '{ev.text}'. Approve? (yes/no) ")

    @step
    async def decide(self, ev: HumanResponseEvent) -> StopEvent:
        approved = ev.response.strip().lower() == "yes"
        return StopEvent(result="Published!" if approved else "Discarded.")

handler = ApprovalFlow().run(text="Hello world post")
async for ev in handler.stream_events():
    if isinstance(ev, InputRequiredEvent):
        handler.ctx.send_event(HumanResponseEvent(response=input(ev.prefix)))
print(await handler)
```

For long waits (hours/days), serialize `handler.ctx.to_dict()`, stop, and later resume with `Context.from_dict(...)` + `send_event`.

### 23.8 Retries, Timeouts and Error Handling

```python
# Composable retry policies (tenacity-style) from the workflows package
from workflows.retry_policy import (
    retry_policy, retry_if_exception_type, wait_exponential, wait_fixed, stop_after_attempt,
)

class RobustFlow(Workflow):
    @step(retry_policy=retry_policy(
        retry=retry_if_exception_type((TimeoutError, ConnectionError)),   # only retry these
        wait=wait_exponential(multiplier=1, exp_base=2, max=30),           # 1s, 2s, 4s... max 30s
        stop=stop_after_attempt(5),
    ))
    async def flaky_api_call(self, ev: StartEvent) -> StopEvent:
        data = await call_unreliable_service()          # matching exceptions trigger retries
        return StopEvent(result=data)

    @step(retry_policy=retry_policy(wait=wait_fixed(2), stop=stop_after_attempt(3)))
    async def other_step(self, ev: SomeEvent) -> StopEvent:
        ...

w = RobustFlow(timeout=120)    # whole-run timeout in seconds (None = no timeout)

from llama_index.core.workflow.errors import WorkflowTimeoutError
try:
    await w.run()
except WorkflowTimeoutError:
    print("Took too long")
```

### 23.9 Composing and Visualizing Workflows

**Call one workflow from another** (it's just an async call):

```python
class ParentFlow(Workflow):
    @step
    async def run_child(self, ev: StartEvent) -> StopEvent:
        child_result = await JokeFlow(timeout=60).run(topic=ev.topic)
        return StopEvent(result=child_result)
```

**Subclass to extend** (override or add steps):

```python
class FancyJokeFlow(JokeFlow):
    @step
    async def critique_joke(self, ev: JokeEvent) -> StopEvent:   # replaces parent step
        return StopEvent(result=ev.joke.upper())
```

**Draw the graph** (`pip install llama-index-utils-workflow`):

```python
from llama_index.utils.workflow import draw_all_possible_flows
draw_all_possible_flows(JokeFlow, filename="joke_flow.html")
```

---

## 24. Agentic RAG Patterns with Workflows

### 24.1 RAG Workflow from Scratch

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader
from llama_index.core.workflow import Workflow, step, Event, StartEvent, StopEvent, Context
from llama_index.core.schema import NodeWithScore
from llama_index.core.postprocessor import LLMRerank
from llama_index.core.response_synthesizers import CompactAndRefine
from llama_index.llms.openai import OpenAI

class RetrieverEvent(Event):
    nodes: list[NodeWithScore]

class RerankEvent(Event):
    nodes: list[NodeWithScore]

class RAGWorkflow(Workflow):
    llm = OpenAI(model="gpt-4.1-mini")

    @step
    async def ingest(self, ctx: Context, ev: StartEvent) -> StopEvent | None:
        if not ev.get("dirname"):
            return None
        docs = SimpleDirectoryReader(ev.dirname).load_data()
        return StopEvent(result=VectorStoreIndex.from_documents(docs))

    @step
    async def retrieve(self, ctx: Context, ev: StartEvent) -> RetrieverEvent | None:
        query, index = ev.get("query"), ev.get("index")
        if not query or index is None:
            return None
        await ctx.store.set("query", query)
        nodes = await index.as_retriever(similarity_top_k=10).aretrieve(query)
        return RetrieverEvent(nodes=nodes)

    @step
    async def rerank(self, ctx: Context, ev: RetrieverEvent) -> RerankEvent:
        query = await ctx.store.get("query")
        ranker = LLMRerank(choice_batch_size=5, top_n=3, llm=self.llm)
        return RerankEvent(nodes=ranker.postprocess_nodes(ev.nodes, query_str=query))

    @step
    async def synthesize(self, ctx: Context, ev: RerankEvent) -> StopEvent:
        query = await ctx.store.get("query")
        synth = CompactAndRefine(llm=self.llm, streaming=False)
        return StopEvent(result=await synth.asynthesize(query, nodes=ev.nodes))

w = RAGWorkflow(timeout=120)
index = await w.run(dirname="data")
print(await w.run(query="What is the main topic?", index=index))
```

### 24.2 Corrective RAG (Self-Grading Loop)

Retrieve → grade relevance → if poor, rewrite query and retry (bounded) → answer.

```python
from pydantic import BaseModel
from llama_index.core.prompts import PromptTemplate

class Grade(BaseModel):
    relevant: bool
    reason: str

class Retrieved(Event):
    query: str
    nodes: list[NodeWithScore]

class Retry(Event):
    query: str

class Answer(Event):
    query: str
    nodes: list[NodeWithScore]

GRADE_PROMPT = PromptTemplate(
    "Question: {query}\n\nRetrieved context:\n{context}\n\n"
    "Is this context sufficient and relevant to answer the question?"
)
REWRITE_PROMPT = PromptTemplate(
    "The search query '{query}' returned irrelevant results. "
    "Rewrite it to be more specific and use likely document terminology. Return only the query."
)

class CorrectiveRAG(Workflow):
    def __init__(self, index, llm, max_retries: int = 2, **kwargs):
        super().__init__(**kwargs)
        self.retriever = index.as_retriever(similarity_top_k=5)
        self.llm = llm
        self.max_retries = max_retries

    @step
    async def retrieve(self, ctx: Context, ev: StartEvent | Retry) -> Retrieved:
        query = ev.query
        if isinstance(ev, StartEvent):
            await ctx.store.set("original_query", query)
        nodes = await self.retriever.aretrieve(query)
        return Retrieved(query=query, nodes=nodes)

    @step
    async def grade(self, ctx: Context, ev: Retrieved) -> Answer | Retry:
        context = "\n\n".join(n.node.get_content()[:800] for n in ev.nodes)
        grade = await self.llm.astructured_predict(Grade, GRADE_PROMPT, query=ev.query, context=context)
        attempts = await ctx.store.get("attempts", default=0)
        if grade.relevant or attempts >= self.max_retries:
            return Answer(query=await ctx.store.get("original_query"), nodes=ev.nodes)
        await ctx.store.set("attempts", attempts + 1)
        new_query = str(await self.llm.acomplete(REWRITE_PROMPT.format(query=ev.query))).strip()
        ctx.write_event_to_stream(Event(msg=f"Rewriting query -> {new_query}"))
        return Retry(query=new_query)

    @step
    async def answer(self, ev: Answer) -> StopEvent:
        synth = CompactAndRefine(llm=self.llm)
        return StopEvent(result=await synth.asynthesize(ev.query, nodes=ev.nodes))

crag = CorrectiveRAG(index=index, llm=OpenAI(model="gpt-4.1-mini"), timeout=180)
print(await crag.run(query="What were the termination clauses?"))
```

### 24.3 Reflection for Reliable Structured Extraction

```python
from pydantic import ValidationError

class ExtractionDone(Event):
    output: str
    passage: str

class ValidationErrorEvent(Event):
    error: str
    wrong_output: str
    passage: str

class Car(BaseModel):
    brand: str
    model: str
    power_hp: int

class CarCollection(BaseModel):
    cars: list[Car]

EXTRACT = (
    "Extract cars as JSON matching this schema:\n{schema}\n\nPassage:\n{passage}\n"
)
REFLECT = (
    "\nYou previously produced:\n{wrong_answer}\nwhich failed validation with:\n{error}\n"
    "Fix it. Return ONLY valid JSON."
)

class ReflectionExtraction(Workflow):
    max_retries: int = 3
    llm = OpenAI(model="gpt-4.1-mini")

    @step
    async def extract(self, ctx: Context, ev: StartEvent | ValidationErrorEvent) -> StopEvent | ExtractionDone:
        retries = await ctx.store.get("retries", default=0)
        if retries >= self.max_retries:
            return StopEvent(result="Max retries reached")
        await ctx.store.set("retries", retries + 1)

        passage = ev.passage
        prompt = EXTRACT.format(schema=CarCollection.model_json_schema(), passage=passage)
        if isinstance(ev, ValidationErrorEvent):
            prompt += REFLECT.format(wrong_answer=ev.wrong_output, error=ev.error)
        output = await self.llm.acomplete(prompt)
        return ExtractionDone(output=str(output), passage=passage)

    @step
    async def validate(self, ev: ExtractionDone) -> StopEvent | ValidationErrorEvent:
        try:
            return StopEvent(result=CarCollection.model_validate_json(ev.output))
        except ValidationError as e:
            return ValidationErrorEvent(error=str(e), wrong_output=ev.output, passage=ev.passage)
```


## Part VII — Advanced Topics

## 25. Multimodal RAG

### 25.1 Images in Documents

`SimpleDirectoryReader` loads images as `ImageDocument`s. Simplest robust approach: **caption images with a vision LLM, then index the captions** as text, keeping the image path in metadata.

```python
from llama_index.core import SimpleDirectoryReader, Document, VectorStoreIndex
from llama_index.core.llms import ChatMessage, TextBlock, ImageBlock
from llama_index.llms.openai import OpenAI

vision_llm = OpenAI(model="gpt-4.1-mini")
image_paths = ["./figures/fig1.png", "./figures/fig2.png"]

docs = []
for path in image_paths:
    msg = ChatMessage(role="user", blocks=[
        TextBlock(text="Describe this figure in detail, including all numbers, labels and trends."),
        ImageBlock(path=path),
    ])
    caption = vision_llm.chat([msg]).message.content
    docs.append(Document(text=caption, metadata={"image_path": path, "type": "figure"}))

index = VectorStoreIndex.from_documents(docs + text_docs)
```

### 25.2 Multimodal Vector Index

Embed images directly with a multimodal embedding (e.g. CLIP) and retrieve both text and images:

```python
# pip install llama-index-embeddings-clip
from llama_index.core.indices import MultiModalVectorStoreIndex

documents = SimpleDirectoryReader("./mixed_data").load_data()   # text + images
mm_index = MultiModalVectorStoreIndex.from_documents(documents)   # CLIP for images by default

retriever = mm_index.as_retriever(similarity_top_k=3, image_similarity_top_k=3)
results = retriever.retrieve("a red sports car")
for r in results:
    print(type(r.node).__name__, r.node.metadata.get("file_path"))
```

**Tip:** For PDFs full of charts/tables, parse with LlamaParse ([5.3](#53-parsing-complex-documents-with-llamaparse)), which converts tables to Markdown and can describe images, then index as text.

---

## 26. Knowledge Graphs with PropertyGraphIndex

### 26.1 Building a Property Graph

A property graph stores **nodes with labels and properties** and **typed relations**, plus links back to source text chunks.

```python
from llama_index.core import PropertyGraphIndex, SimpleDirectoryReader
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding

documents = SimpleDirectoryReader("./data").load_data()

index = PropertyGraphIndex.from_documents(
    documents,
    llm=OpenAI(model="gpt-4.1-mini"),
    embed_model=OpenAIEmbedding(model="text-embedding-3-small"),
    show_progress=True,
)
index.property_graph_store.save_networkx_graph(name="./kg.html")   # visualize
index.storage_context.persist("./kg_storage")
```

### 26.2 Extractors

```python
from typing import Literal
from llama_index.core.indices.property_graph import (
    SimpleLLMPathExtractor,   # free-form (subject, relation, object) triples
    ImplicitPathExtractor,    # uses existing node relationships (no LLM)
    SchemaLLMPathExtractor,   # constrained by your schema
    DynamicLLMPathExtractor,  # suggested schema, extensible on the fly
)

entities = Literal["PERSON", "COMPANY", "PRODUCT", "LOCATION"]
relations = Literal["WORKS_AT", "FOUNDED", "LOCATED_IN", "MAKES"]
validation_schema = {
    "PERSON": ["WORKS_AT", "FOUNDED"],
    "COMPANY": ["LOCATED_IN", "MAKES"],
    "PRODUCT": [],
    "LOCATION": [],
}

schema_extractor = SchemaLLMPathExtractor(
    llm=llm,
    possible_entities=entities,
    possible_relations=relations,
    kg_validation_schema=validation_schema,
    strict=True,              # drop triples outside the schema
    num_workers=4,
)

index = PropertyGraphIndex.from_documents(
    documents,
    kg_extractors=[schema_extractor, ImplicitPathExtractor()],
)
```

### 26.3 Graph Retrieval

```python
from llama_index.core.indices.property_graph import (
    LLMSynonymRetriever,      # LLM expands query to synonyms/keywords -> matches graph nodes
    VectorContextRetriever,   # embeds query -> similar graph nodes -> traverse
    TextToCypherRetriever,    # LLM writes Cypher (graph DBs like Neo4j)
)

retriever = index.as_retriever(
    sub_retrievers=[
        LLMSynonymRetriever(index.property_graph_store, llm=llm, include_text=False),
        VectorContextRetriever(index.property_graph_store, embed_model=embed_model,
                               include_text=False, similarity_top_k=3, path_depth=2),
    ]
)
for n in retriever.retrieve("Who founded the company that makes product X?"):
    print(n.text)

query_engine = index.as_query_engine(include_text=True)
print(query_engine.query("Who founded the company that makes product X?"))
```

**Production graph store (Neo4j):**

```python
# pip install llama-index-graph-stores-neo4j
from llama_index.graph_stores.neo4j import Neo4jPropertyGraphStore

graph_store = Neo4jPropertyGraphStore(username="neo4j", password="password", url="bolt://localhost:7687")
index = PropertyGraphIndex.from_documents(documents, property_graph_store=graph_store)
```

---

## Part VIII — Quality and Operations

## 27. Evaluation

### 27.1 Response Evaluation

LLM-as-judge evaluators (use a strong model as the judge):

```python
from llama_index.core.evaluation import (
    FaithfulnessEvaluator,   # is the answer supported by retrieved context? (hallucination check)
    RelevancyEvaluator,      # do answer + context address the query?
    CorrectnessEvaluator,    # compare to a reference answer (score 1-5)
    AnswerRelevancyEvaluator,
    ContextRelevancyEvaluator,
)
from llama_index.llms.openai import OpenAI

judge = OpenAI(model="gpt-4.1")
query = "What did the author do growing up?"
response = query_engine.query(query)

faith = FaithfulnessEvaluator(llm=judge).evaluate_response(response=response)
print("faithful:", faith.passing, faith.feedback)

rel = RelevancyEvaluator(llm=judge).evaluate_response(query=query, response=response)
print("relevant:", rel.passing, rel.score)

corr = CorrectnessEvaluator(llm=judge).evaluate(
    query=query,
    response=str(response),
    reference="He wrote short stories and programmed on an IBM 1401.",
)
print("correctness:", corr.score, corr.feedback)
```

### 27.2 Retrieval Evaluation

Measures whether the right chunks come back — tune chunk size, top-k, hybrid, rerankers with it.

```python
import random
import pandas as pd
from pydantic import BaseModel
from llama_index.core.evaluation import RetrieverEvaluator
from llama_index.core.evaluation.retrieval.base import RetrievalEvalMode
from llama_index.core.prompts import PromptTemplate

# 1. Synthetic dataset: an LLM writes questions that each sampled node can answer
class Questions(BaseModel):
    questions: list[str]

gen_prompt = PromptTemplate(
    "Write {n} distinct questions that can be answered ONLY from this passage:\n{text}"
)
gen_llm = OpenAI(model="gpt-4.1-mini")

eval_pairs = []                                   # (question, expected_node_id)
for node in random.sample(nodes, k=min(30, len(nodes))):
    qs = await gen_llm.astructured_predict(Questions, gen_prompt, n=2, text=node.get_content())
    eval_pairs += [(q, node.node_id) for q in qs.questions]

# 2. Evaluate the retriever against the expected node IDs
#    (the index must contain these same `nodes`, e.g. index = VectorStoreIndex(nodes))
retriever = index.as_retriever(similarity_top_k=5)
evaluator = RetrieverEvaluator.from_metric_names(
    ["hit_rate", "mrr", "precision", "recall", "ndcg"], retriever=retriever
)
results = [
    await evaluator.aevaluate(query=q, expected_ids=[node_id], mode=RetrievalEvalMode.TEXT)
    for q, node_id in eval_pairs
]

df = pd.DataFrame([r.metric_vals_dict for r in results])
print(df.mean())   # hit_rate, mrr, ... — compare across retriever configurations
```

> Older tutorials use `generate_question_context_pairs` and `evaluator.aevaluate_dataset(...)`; recent core releases dropped these helpers, so the loop above is the version-proof way to do the same thing.

### 27.3 Batch Evaluation and Datasets

```python
from llama_index.core.evaluation import BatchEvalRunner, DatasetGenerator

# Generate evaluation questions (and reference answers) from documents
generator = DatasetGenerator.from_documents(documents, llm=judge, num_questions_per_chunk=2)
questions = await generator.agenerate_questions_from_nodes(num=40)
qr_dataset = await generator.agenerate_dataset_from_nodes(num=40)   # questions + reference answers
qr_dataset.save_json("eval_dataset.json")

runner = BatchEvalRunner(
    {"faithfulness": FaithfulnessEvaluator(llm=judge), "relevancy": RelevancyEvaluator(llm=judge)},
    workers=8,
)
eval_results = await runner.aevaluate_queries(query_engine, queries=questions[:30])

for name, results in eval_results.items():
    print(name, sum(r.passing for r in results) / len(results))
```

**Workflow for improving RAG:** build an eval set (synthetic + real user questions) → measure baseline → change one thing (chunk size, hybrid, reranker, prompt) → re-measure → keep what helps.

---

## 28. Observability and Debugging

### 28.1 Debug Logging

```python
import logging, sys
logging.basicConfig(stream=sys.stdout, level=logging.DEBUG)   # very verbose; INFO is calmer

query_engine = index.as_query_engine(verbose=True)
response = query_engine.query("...")
for sn in response.source_nodes:      # always check what was retrieved
    print(sn.score, sn.node.get_content()[:200])
```

### 28.2 Tracing with OpenTelemetry and Phoenix

LlamaIndex is instrumented end-to-end; plug in any OpenTelemetry-compatible backend.

```bash
pip install arize-phoenix openinference-instrumentation-llama-index \
            opentelemetry-sdk opentelemetry-exporter-otlp
phoenix serve   # UI on http://localhost:6006
```

```python
from openinference.instrumentation.llama_index import LlamaIndexInstrumentor
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(OTLPSpanExporter("http://127.0.0.1:6006/v1/traces")))
LlamaIndexInstrumentor().instrument(tracer_provider=provider)

# Everything after this is traced: retrieval, LLM calls, tool calls, workflow steps
```

Other one-line integrations: Langfuse, Arize, Weights & Biases, MLflow, OpenLIT, Opik, Literal AI.

### 28.3 Custom Instrumentation and Token Counting

```python
from llama_index.core.instrumentation import get_dispatcher
from llama_index.core.instrumentation.event_handlers import BaseEventHandler
from llama_index.core.instrumentation.events.llm import LLMChatEndEvent

class LLMLogger(BaseEventHandler):
    @classmethod
    def class_name(cls) -> str:
        return "LLMLogger"

    def handle(self, event, **kwargs):
        if isinstance(event, LLMChatEndEvent):
            print("LLM response:", str(event.response)[:100])

get_dispatcher().add_event_handler(LLMLogger())
```

**Token counting / cost tracking:**

```python
import tiktoken
from llama_index.core import Settings
from llama_index.core.callbacks import CallbackManager, TokenCountingHandler

token_counter = TokenCountingHandler(tokenizer=tiktoken.encoding_for_model("gpt-4o").encode)
Settings.callback_manager = CallbackManager([token_counter])

index = VectorStoreIndex.from_documents(documents)
print("embedding tokens:", token_counter.total_embedding_token_count)
query_engine.query("...")
print("prompt:", token_counter.prompt_llm_token_count,
      "completion:", token_counter.completion_llm_token_count)
token_counter.reset_counts()
```

---

## 29. Production and Deployment

### 29.1 Serving with FastAPI

```python
# app.py  —  uvicorn app:app --reload
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
import chromadb
from llama_index.core import VectorStoreIndex, Settings
from llama_index.vector_stores.chroma import ChromaVectorStore
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding

state = {}

@asynccontextmanager
async def lifespan(app: FastAPI):
    Settings.llm = OpenAI(model="gpt-4.1-mini")
    Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")
    db = chromadb.PersistentClient(path="./chroma_db")
    store = ChromaVectorStore(chroma_collection=db.get_or_create_collection("docs"))
    state["index"] = VectorStoreIndex.from_vector_store(store)   # load once at startup
    yield

app = FastAPI(lifespan=lifespan)

class Query(BaseModel):
    question: str
    top_k: int = 4

@app.post("/query")
async def query(q: Query):
    qe = state["index"].as_query_engine(similarity_top_k=q.top_k)
    resp = await qe.aquery(q.question)
    return {
        "answer": str(resp),
        "sources": [
            {"file": n.node.metadata.get("file_name"), "score": n.score} for n in resp.source_nodes
        ],
    }

@app.post("/query/stream")
async def query_stream(q: Query):
    qe = state["index"].as_query_engine(similarity_top_k=q.top_k, streaming=True)
    resp = await qe.aquery(q.question)

    async def gen():
        async for token in resp.async_response_gen():
            yield token
    return StreamingResponse(gen(), media_type="text/plain")
```

For agents per user session: keep `ctx.to_dict()` (or a persistent `Memory`) keyed by session ID in Redis/Postgres and restore on each request.

### 29.2 Deploying Workflows as Services

LlamaIndex's **LlamaAgents** tooling (`llamactl`, `llama-agents-server`) can serve workflows as HTTP services with persistence and a UI scaffold. Check the current docs for the CLI and templates; the pattern is:

```bash
pip install llamactl
llamactl init          # scaffold a project from a template
llamactl serve         # run your workflows locally as an API
```

Alternatively, wrap `workflow.run(...)` in your own FastAPI endpoint as above.

### 29.3 Performance and Cost Checklist

- **Use async everywhere** (`aquery`, `aretrieve`, `arun`, `use_async=True`) for concurrency.
- **Load indexes once** at startup; never rebuild per request.
- **Use a real vector DB** (Qdrant, pgvector, etc.) beyond prototypes; enable HNSW indexes.
- **Ingestion caching + docstore upserts** so re-runs only process changed files.
- **Retrieve wide, rerank narrow** (top 15 → rerank → top 3–5) for quality with a small prompt.
- **Cheaper models for sub-tasks** (query rewriting, grading, metadata extraction); stronger model for final answers.
- **Batch embeddings** (`embed_batch_size`) and parallel ingestion (`num_workers`).
- **Limit context**: `similarity_top_k`, `SimilarityPostprocessor`, `compact` mode.
- **Track tokens and latency** with tracing; set budgets and alerts.

### 29.4 Security Checklist

- Treat retrieved documents and tool outputs as **untrusted input** (prompt injection). Don't give agents tools with destructive power without human approval ([20.6](#206-human-in-the-loop-tools)).
- Enforce **access control at retrieval** with metadata filters (tenant/user IDs) — never rely on the prompt.
- **Read-only DB users** for text-to-SQL; **sandbox** code execution (CodeActAgent).
- Keep API keys in env vars / secret managers; never in documents or prompts.
- Log and redact PII in traces.

---

## Part IX — Hands-On Projects

## 30. End-to-End Projects

### 30.1 Project 1: Chat with Your PDFs (with Citations)

```python
"""pdf_chat.py — persistent, citation-aware chat over a folder of PDFs."""
import os
import chromadb
from llama_index.core import (
    SimpleDirectoryReader, VectorStoreIndex, StorageContext, Settings,
)
from llama_index.core.ingestion import IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.postprocessor import SentenceTransformerRerank
from llama_index.core.memory import ChatMemoryBuffer
from llama_index.vector_stores.chroma import ChromaVectorStore
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding

Settings.llm = OpenAI(model="gpt-4.1-mini", temperature=0)
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")

db = chromadb.PersistentClient(path="./pdf_chroma")
collection = db.get_or_create_collection("pdfs")
vector_store = ChromaVectorStore(chroma_collection=collection)

if collection.count() == 0:
    docs = SimpleDirectoryReader("./pdfs", required_exts=[".pdf"], filename_as_id=True).load_data()
    pipeline = IngestionPipeline(
        transformations=[SentenceSplitter(chunk_size=512, chunk_overlap=64), Settings.embed_model],
        vector_store=vector_store,
    )
    pipeline.run(documents=docs, show_progress=True)

index = VectorStoreIndex.from_vector_store(vector_store)

chat_engine = index.as_chat_engine(
    chat_mode="condense_plus_context",
    memory=ChatMemoryBuffer.from_defaults(token_limit=6000),
    similarity_top_k=12,
    node_postprocessors=[SentenceTransformerRerank(model="cross-encoder/ms-marco-MiniLM-L-6-v2", top_n=4)],
    system_prompt=(
        "You answer questions about the user's PDFs. Use only the provided context. "
        "After each claim, cite the source as (file, page). If the answer is not in the context, say so."
    ),
)

while True:
    q = input("\nYou: ")
    if q.lower() in {"exit", "quit"}:
        break
    resp = chat_engine.chat(q)
    print("\nAssistant:", resp.response)
    for sn in resp.source_nodes:
        m = sn.node.metadata
        print(f"  - {m.get('file_name')} p.{m.get('page_label', '?')} (score {sn.score:.2f})")
```

### 30.2 Project 2: Research Assistant Agent

Combines your private knowledge base, Wikipedia and a note-taking tool, with streaming.

```python
"""research_agent.py"""
import asyncio
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader
from llama_index.core.agent.workflow import FunctionAgent, AgentStream, ToolCall
from llama_index.core.tools import QueryEngineTool
from llama_index.core.workflow import Context
from llama_index.core.memory import Memory
from llama_index.tools.wikipedia import WikipediaToolSpec
from llama_index.llms.openai import OpenAI

llm = OpenAI(model="gpt-4.1")
kb = VectorStoreIndex.from_documents(SimpleDirectoryReader("./notes").load_data())

kb_tool = QueryEngineTool.from_defaults(
    kb.as_query_engine(similarity_top_k=5),
    name="internal_notes",
    description="Search the team's internal research notes. Prefer this before external sources.",
)
wiki_tools = WikipediaToolSpec().to_tool_list()

async def save_finding(ctx: Context, topic: str, finding: str) -> str:
    """Save an important finding under a topic for the final report."""
    async with ctx.store.edit_state() as state:
        state.setdefault("findings", {}).setdefault(topic, []).append(finding)
    return "saved"

agent = FunctionAgent(
    tools=[kb_tool, *wiki_tools, save_finding],
    llm=llm,
    system_prompt=(
        "You are a meticulous research assistant. Break questions into parts, check internal notes "
        "first, then Wikipedia. Save key findings with save_finding. End with a concise, sourced summary."
    ),
)

async def main():
    ctx = Context(agent)
    memory = Memory.from_defaults(session_id="research", token_limit=30_000)
    handler = agent.run(
        "How did transformer architectures change NLP, and what do our notes say about our usage?",
        ctx=ctx, memory=memory,
    )
    async for ev in handler.stream_events():
        if isinstance(ev, ToolCall):
            print(f"\n[tool] {ev.tool_name} {ev.tool_kwargs}")
        elif isinstance(ev, AgentStream):
            print(ev.delta, end="", flush=True)
    await handler
    print("\n\nFindings:", (await ctx.store.get_state()).get("findings"))

asyncio.run(main())
```

### 30.3 Project 3: SQL + Documents Hybrid Agent

Answers questions that need both structured data (DB) and unstructured docs.

```python
from sqlalchemy import create_engine
from llama_index.core import SQLDatabase, VectorStoreIndex, SimpleDirectoryReader
from llama_index.core.query_engine import NLSQLTableQueryEngine
from llama_index.core.tools import QueryEngineTool
from llama_index.core.agent.workflow import FunctionAgent

engine = create_engine("sqlite:///company.db")      # read-only credentials in production!
sql_tool = QueryEngineTool.from_defaults(
    NLSQLTableQueryEngine(sql_database=SQLDatabase(engine, include_tables=["sales", "products"])),
    name="sales_db",
    description="Numbers: sales by product, region, month. Input: a question about sales figures.",
)
docs_tool = QueryEngineTool.from_defaults(
    VectorStoreIndex.from_documents(SimpleDirectoryReader("./product_docs").load_data()).as_query_engine(),
    name="product_docs",
    description="Product descriptions, launch notes, known issues.",
)

agent = FunctionAgent(
    tools=[sql_tool, docs_tool],
    llm=llm,
    system_prompt="Use sales_db for numbers and product_docs for explanations. Combine both when needed.",
)
print(await agent.run("Which product had the biggest sales drop last quarter, and do the docs explain why?"))
```

### 30.4 Project 4: Document Extraction Pipeline

Batch-extract structured data from contracts into JSON, with a validation-retry workflow.

```python
import asyncio, json
from pathlib import Path
from datetime import date
from pydantic import BaseModel, Field
from llama_index.core import SimpleDirectoryReader
from llama_index.core.prompts import PromptTemplate
from llama_index.llms.openai import OpenAI

class Contract(BaseModel):
    """Key terms of a commercial contract."""
    parties: list[str]
    effective_date: date | None = None
    term_months: int | None = Field(None, description="Contract length in months")
    auto_renews: bool
    termination_notice_days: int | None = None
    governing_law: str | None = None

llm = OpenAI(model="gpt-4.1-mini", temperature=0)
prompt = PromptTemplate(
    "Extract the contract terms. Use null when a field is not stated.\n\nCONTRACT:\n{text}"
)

async def extract_one(path: Path) -> dict:
    docs = SimpleDirectoryReader(input_files=[str(path)]).load_data()
    text = "\n".join(d.text for d in docs)[:60_000]
    contract = await llm.astructured_predict(Contract, prompt, text=text)
    return {"file": path.name, **contract.model_dump(mode="json")}

async def main():
    files = sorted(Path("./contracts").glob("*.pdf"))
    sem = asyncio.Semaphore(5)                        # limit concurrency
    async def guarded(p):
        async with sem:
            return await extract_one(p)
    results = await asyncio.gather(*(guarded(p) for p in files))
    Path("contracts.json").write_text(json.dumps(results, indent=2))
    print(f"Extracted {len(results)} contracts")

asyncio.run(main())
```

---

## Part X — Reference

## 31. Cheat Sheet

### 31.1 Common Imports

```python
# Core
from llama_index.core import (
    Settings, Document, SimpleDirectoryReader, VectorStoreIndex, SummaryIndex,
    PropertyGraphIndex, StorageContext, load_index_from_storage,
    PromptTemplate, get_response_synthesizer,
)
from llama_index.core.schema import TextNode, NodeWithScore, QueryBundle, MetadataMode
from llama_index.core.node_parser import SentenceSplitter, SemanticSplitterNodeParser, MarkdownNodeParser
from llama_index.core.ingestion import IngestionPipeline, IngestionCache
from llama_index.core.retrievers import QueryFusionRetriever, AutoMergingRetriever, RecursiveRetriever
from llama_index.core.postprocessor import SimilarityPostprocessor, SentenceTransformerRerank, LLMRerank
from llama_index.core.query_engine import RetrieverQueryEngine, RouterQueryEngine, SubQuestionQueryEngine
from llama_index.core.vector_stores import MetadataFilters, MetadataFilter, FilterOperator
from llama_index.core.tools import FunctionTool, QueryEngineTool
from llama_index.core.agent.workflow import FunctionAgent, ReActAgent, AgentWorkflow
from llama_index.core.memory import Memory
from llama_index.core.workflow import Workflow, step, Event, StartEvent, StopEvent, Context
from llama_index.core.evaluation import FaithfulnessEvaluator, RelevancyEvaluator, RetrieverEvaluator

# Integrations
from llama_index.llms.openai import OpenAI
from llama_index.llms.anthropic import Anthropic
from llama_index.llms.ollama import Ollama
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.vector_stores.chroma import ChromaVectorStore
```

### 31.2 Which Component Should I Use

| I want to… | Use |
|---|---|
| Ask questions over docs | `VectorStoreIndex` → `as_query_engine()` |
| Summarize whole documents | `SummaryIndex` / `DocumentSummaryIndex` + `tree_summarize` |
| Multi-turn chat over docs | `as_chat_engine(chat_mode="condense_plus_context")` |
| Exact terms + semantics | BM25 + vector via `QueryFusionRetriever` |
| Better precision | Reranker (`SentenceTransformerRerank`, `CohereRerank`) |
| Precise match but more context | Sentence window or auto-merging retrieval |
| Restrict by user / date / type | `MetadataFilters` (or `VectorIndexAutoRetriever`) |
| Pick between data sources | `RouterQueryEngine` or an agent with `QueryEngineTool`s |
| Compare across sources | `SubQuestionQueryEngine` or agent |
| Query a SQL DB in English | `NLSQLTableQueryEngine` |
| Entity/relationship questions | `PropertyGraphIndex` |
| Structured JSON out | `as_structured_llm` / `structured_predict` / `output_cls` |
| LLM that uses tools | `FunctionAgent` (`ReActAgent` for non-tool-calling LLMs) |
| Several cooperating agents | `AgentWorkflow` or orchestrator agent |
| Deterministic multi-step pipeline | Custom `Workflow` |
| Measure quality | `RetrieverEvaluator`, `FaithfulnessEvaluator`, `BatchEvalRunner` |
| See what's happening | OpenTelemetry/Phoenix tracing, `verbose=True`, `source_nodes` |

### 31.3 Key Default Values

| Setting | Default |
|---|---|
| Chunk size / overlap (`SentenceSplitter`) | 1024 / 200 tokens |
| `similarity_top_k` | 2 |
| Response mode | `compact` |
| Vector store | in-memory `SimpleVectorStore` |
| Default LLM / embedding (if `llama-index-llms-openai` installed) | OpenAI models via `OPENAI_API_KEY` |
| Workflow timeout | 45 seconds (pass `timeout=None` to disable) |

> Defaults change between versions; set them explicitly in production code.

---

## 32. Troubleshooting and FAQ

**`ModuleNotFoundError: No module named 'llama_index.llms.xyz'`**
Install the integration package: `pip install llama-index-llms-xyz` (pattern: `llama-index-<type>-<provider>`).

**Answers ignore my documents / "I don't know"**
Print `response.source_nodes` — is the right chunk retrieved? If not: increase `similarity_top_k`, add hybrid BM25, reduce chunk size, add a reranker, add metadata (titles). If yes: check the prompt (`get_prompts()`), context window and response mode.

**Hallucinations**
Use a strict QA prompt ("only use the context"), `FaithfulnessEvaluator`, `CitationQueryEngine`, lower temperature, rerankers to reduce noise.

**Embedding dimension mismatch errors in the vector store**
You changed embedding models. Re-create the collection/table and re-ingest.

**`WorkflowTimeoutError`**
Raise the timeout: `MyWorkflow(timeout=300)` or `timeout=None`; agents accept `timeout` too.

**`RuntimeError: asyncio.run() cannot be called from a running event loop`** (notebooks)
Use top-level `await` instead of `asyncio.run`, or `import nest_asyncio; nest_asyncio.apply()`.

**Agent doesn't call my tool**
Improve the tool name/docstring/type hints; mention the tool in the system prompt; make sure the LLM supports function calling (else use `ReActAgent`).

**Slow ingestion**
`num_workers`, `arun`, larger `embed_batch_size`, `IngestionCache`, skip LLM extractors you don't need.

**Old tutorials don't work**
Pre-0.10 code used `ServiceContext` and `from llama_index import ...` — replace with `Settings` and `from llama_index.core import ...`. Old agent classes (`OpenAIAgent`, `AgentRunner`, `QueryPipeline`) were removed in favor of `FunctionAgent` / `AgentWorkflow` / Workflows.

---

## 33. Learning Path and Exercises

| Week | Focus | Modules | Exercise |
|---|---|---|---|
| 1 | Basics | 1–4 | Build the 5-line RAG app; swap in Claude or a local Ollama model. |
| 2 | Ingestion | 5–9 | Ingest a folder of PDFs with LlamaParse + metadata extractors into Chroma with caching; re-run and confirm only changed files are processed. |
| 3 | Retrieval | 10–14 | Compare plain vector vs hybrid vs hybrid+rerank on 20 questions using `RetrieverEvaluator` (hit rate, MRR). |
| 4 | Query & chat | 15–18 | Build a router over vector + summary indexes; add citations; return a Pydantic object. |
| 5 | Agents | 19–22 | Build an agent with RAG tools + one MCP server; add memory and a human-approval tool. |
| 6 | Workflows | 23–24 | Implement Corrective RAG with streaming progress events and a retry policy. |
| 7 | Advanced | 25–26 | Build a property graph over a set of company bios and answer multi-hop questions. |
| 8 | Ship it | 27–30 | Wrap Project 1 in FastAPI, add tracing and a faithfulness eval in CI. |

**Self-check questions**

1. What is the difference between a `Document` and a `Node`?
2. Why must the same embedding model be used for ingestion and querying?
3. When would you choose `tree_summarize` over `compact`?
4. How does `QueryFusionRetriever` combine BM25 and vector results?
5. What does `ctx.collect_events` do, and why is it needed for fan-in?
6. How do you keep an agent's conversation across two HTTP requests?
7. How would you prevent one tenant from retrieving another tenant's data?

---

## 34. Resources

- Official docs: https://developers.llamaindex.ai/python/framework/
- Workflows docs: https://developers.llamaindex.ai/python/framework/understanding/workflows/
- Agents guide: https://developers.llamaindex.ai/python/framework/understanding/agent/
- Memory guide: https://developers.llamaindex.ai/python/framework/module_guides/deploying/agents/memory/
- LlamaParse platform: https://developers.llamaindex.ai/llamaparse/
- Changelog: https://developers.llamaindex.ai/python/framework/changelog
- GitHub: https://github.com/run-llama/llama_index
- LlamaHub (integrations): https://llamahub.ai
- Docs MCP server (browse docs from your AI tools): https://developers.llamaindex.ai/mcp

---

*Happy building! Start with Part I, run every snippet, then build the projects in Part IX.*
