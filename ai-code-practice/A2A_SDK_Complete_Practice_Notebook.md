# A2A SDK Complete Practice Notebook

Copy each Python block into its own Jupyter cell and run them **in order, top to bottom**. Written for **a2a-sdk 1.4 (A2A protocol 1.0)** on Python 3.12 (December 2026).

**How to read the blocks**

| Block | Where it goes |
|---|---|
| `bash` | Your terminal |
| `python` | A notebook cell |

After a kernel restart, run cells 0.5 and 0.6 first. After that you can jump to any part; the few parts that need another cell say so at the top.

> **Most tutorials online show version 0.3, which looks very different** (`A2AStarletteApplication`, `TextPart`, `TaskState.completed`). That code does not run on 1.x. There is an old-to-new table at the end.

## Contents

A2A is about how agents **talk**, not how they think, so only Part 21 needs an AI model. Everything else uses plain Python agents: free, instant and the same result every time.

| Part | Topic | Part | Topic |
|---|---|---|---|
| 0 | Setup with uv | 13 | Signed agent cards |
| 1 | Your first agent, end to end | 14 | Client interceptors |
| 2 | The data model | 15 | Extensions |
| 3 | Agent cards and discovery | 16 | Plugins |
| 4 | Writing agents: the executor | 17 | Errors |
| 5 | The client | 18 | Saving tasks in a database |
| 6 | Streaming and artifacts | 19 | Tracing with OpenTelemetry |
| 7 | Multi-turn conversations | 20 | Talking to old 0.3 agents |
| 8 | Long tasks: polling and cancelling | 21 | Real AI agents: LangChain and LangGraph |
| 9 | Files and structured data | 22 | Many agents working together |
| 10 | Push notifications | 23 | Testing |
| 11 | Transports: JSON-RPC, REST, gRPC | 24 | Going to production |
| 12 | Security | 25 | Capstone: event planning desk |

After those: old-to-new map, troubleshooting, a practice plan and a cheat sheet.

## The big picture

**A2A (Agent2Agent)** is an open protocol that lets agents built by different teams, in different frameworks and languages, work together over the network.

```text
 CLIENT                                      SERVER (the remote agent)
   |  1. GET /.well-known/agent-card.json      |
   |------------------------------------------>|   "Who are you, what can you do?"
   |<------------------ AgentCard -------------|
   |  2. SendMessage("Plan my trip")           |
   |------------------------------------------>|   AgentExecutor runs
   |<------- Task: SUBMITTED ------------------|
   |<------- status: WORKING ------------------|   updates are streamed
   |<------- artifact: the plan ---------------|
   |<------- status: COMPLETED ----------------|
```

| Word | Meaning |
|---|---|
| **Agent card** | A JSON file describing the agent: name, skills, address, security |
| **Message** | One turn of conversation, from the user or the agent |
| **Part** | A piece of content: text, data, file bytes or a link |
| **Task** | A unit of work with an id and a status |
| **Artifact** | A result the task produced |
| **Context** | A conversation. It can hold several tasks |

**A2A or MCP?** MCP connects an agent to *tools*: call a function, get a result. A2A connects an agent to *another agent*, which can take its time, ask questions back and send progress. Many systems use both.

---

# Part 0: Setup with uv

## 0.1 Install uv

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 0.2 Create the project

```bash
uv init a2a-practice --python 3.12
cd a2a-practice
```

## 0.3 Install the dependencies

**Required for everyone (Parts 0 to 20 and 22 to 25):**

```bash
uv add "a2a-sdk[http-server,fastapi,grpc,sqlite,signing,encryption,telemetry,db-cli]>=1.4,<2" "uvicorn[standard]" httpx python-dotenv
uv add --dev jupyterlab ipykernel
```

**Only for Part 21 (real AI agents):** add LangChain, LangGraph and one provider.

```bash
uv add "langchain>=1.7,<2" "langgraph>=1.3,<2"
```

| Provider | Install | Needs |
|---|---|---|
| OpenAI | `uv add langchain-openai` | `OPENAI_API_KEY` |
| Google Gemini | `uv add langchain-google-genai` | `GOOGLE_API_KEY` |
| Anthropic | `uv add langchain-anthropic` | `ANTHROPIC_API_KEY` |
| Groq | `uv add langchain-groq` | `GROQ_API_KEY` |
| Ollama (local, no key) | `uv add langchain-ollama` | The Ollama app, then `ollama pull qwen3:8b` |

Put the key in a file called `.env` in the project folder, for example `OPENAI_API_KEY=your-key`. Never commit it to git.

**What each package is for:**

| Package | Used in |
|---|---|
| `a2a-sdk` | Everything: types, client, server logic |
| extra `http-server` | Web routes, built on Starlette (all parts) |
| extra `fastapi` | FastAPI with `/docs` (11.5) |
| extra `grpc` | The gRPC transport (11.4) |
| extra `sqlite` | Saving tasks to a file (Part 18). Use `postgresql` or `mysql` in production |
| extra `signing` | Signed cards (Part 13), and JWT tokens (Part 12) |
| extra `encryption` | Encrypted webhook settings (18.4) |
| extra `telemetry` | OpenTelemetry tracing (Part 19) |
| extra `db-cli` | The `a2a-db` migration command (18.6) |
| `uvicorn` | The web server that runs your agents |
| `httpx` | HTTP calls |
| `python-dotenv` | Loading keys from `.env` |
| `jupyterlab`, `ipykernel` | The notebook itself |

`uv add "a2a-sdk[all]"` installs every extra, including the Postgres and MySQL drivers.

## 0.4 Start Jupyter

```bash
uv run jupyter lab
```

In VS Code instead: open the folder, create a `.ipynb` file and choose the `.venv` interpreter as the kernel.

## 0.5 Imports (run this first, every time)

```python
import os
os.environ["OTEL_INSTRUMENTATION_A2A_SDK_ENABLED"] = "false"      # turn off the old built-in tracing (see Part 19)

import asyncio, json, logging, random, socket, time, uuid
from contextlib import asynccontextmanager, contextmanager
from importlib.metadata import version

import httpx, uvicorn
from google.protobuf.json_format import MessageToDict, ParseDict
from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import JSONResponse, Response
from starlette.routing import Route

from a2a.client import A2ACardResolver, ClientCallContext, ClientConfig, create_client
from a2a.helpers import *                       # new_text_message, get_message_text, display_agent_card, ...
from a2a.server.agent_execution import AgentExecutor, RequestContext
from a2a.server.events import EventQueue
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.routes import create_agent_card_routes, create_jsonrpc_routes, create_rest_routes
from a2a.server.tasks import InMemoryTaskStore, TaskUpdater
from a2a.types import *                         # AgentCard, Message, Part, Task, TaskState, errors, ...
from a2a.utils.errors import A2AError
from a2a.utils.constants import AGENT_CARD_WELL_KNOWN_PATH, INTERRUPTED_TASK_STATES, TERMINAL_TASK_STATES

logging.getLogger("a2a").setLevel(logging.CRITICAL)      # hide server logs; use logging.INFO when debugging
print("a2a-sdk", version("a2a-sdk"))
```

## 0.6 Helpers (run this too)

You will build all of this by hand in Parts 1 and 4. The helpers only save typing in later parts.

```python
# ---------- run servers inside the notebook ----------
class NotebookServer(uvicorn.Server):
    @contextmanager
    def capture_signals(self):                   # leave Jupyter's stop button alone
        yield

_running = {}

async def stop(port):
    if port in _running:
        server, job = _running.pop(port)
        server.should_exit = True
        await job

async def serve(app, port):
    """Start an app in the background. Calling it again on the same port replaces the old one."""
    await stop(port)
    with socket.socket() as s:
        if s.connect_ex(("127.0.0.1", port)) == 0:
            raise RuntimeError(f"Port {port} is used by another program. Change the number in this cell.")
    server = NotebookServer(uvicorn.Config(app, host="127.0.0.1", port=port, log_level="error", timeout_graceful_shutdown=1))
    _running[port] = (server, asyncio.create_task(server.serve()))
    while not server.started:
        await asyncio.sleep(0.02)
    return f"http://127.0.0.1:{port}"

# ---------- build agents quickly ----------
def make_card(name, port, description="A practice agent", skills=None, **capabilities):
    capabilities.setdefault("streaming", True)
    return AgentCard(
        name=name, description=description, version="1.0.0",
        supported_interfaces=[AgentInterface(url=f"http://127.0.0.1:{port}/", protocol_binding="JSONRPC", protocol_version="1.0")],
        capabilities=AgentCapabilities(**capabilities),
        default_input_modes=["text/plain"], default_output_modes=["text/plain"],
        skills=skills or [AgentSkill(id="main", name=name, description=description, tags=["practice"])],
    )

def make_app(executor, card, task_store=None, **handler_options):
    handler = DefaultRequestHandler(executor, task_store or InMemoryTaskStore(), card, **handler_options)
    return Starlette(routes=create_agent_card_routes(card) + create_jsonrpc_routes(handler, "/"))

class TaskAgent(AgentExecutor):
    """Creates the task, then calls run(). Subclasses only write run()."""
    async def execute(self, context, event_queue):
        if context.current_task is None:                         # first message of this task
            await event_queue.enqueue_event(new_task_from_user_message(context.message))
        await self.run(context, TaskUpdater(event_queue, context.task_id, context.context_id))

    async def cancel(self, context, event_queue):
        await TaskUpdater(event_queue, context.task_id, context.context_id).cancel()

    async def run(self, context, updater):
        raise NotImplementedError

def agent_says(updater, text):
    return updater.new_agent_message([Part(text=text)])

# ---------- talk to agents quickly ----------
def state_name(state):
    return TaskState.Name(state).removeprefix("TASK_STATE_")

def describe(parts):
    out = []
    for p in parts:
        kind = p.WhichOneof("content")
        out.append(p.text if kind == "text" else f"<{kind}: {MessageToDict(p.data) if kind == 'data' else p.url or p.filename or len(p.raw)}>")
    return " ".join(out)

def show(event):
    """Print one StreamResponse on one line."""
    kind = event.WhichOneof("payload")
    if kind == "message":
        print("  message  |", describe(event.message.parts))
    elif kind == "artifact_update":
        print("  artifact |", event.artifact_update.artifact.name or "-", "|", describe(event.artifact_update.artifact.parts))
    else:
        status = getattr(event, kind).status
        print(f"  {'task' if kind == 'task' else 'status':8s} | {state_name(status.state)}", "| " + describe(status.message.parts) if status.HasField("message") else "")

def request(text, task_id=None, context_id=None, metadata=None, **configuration):
    """Build a SendMessageRequest from plain text (or from a ready-made Message)."""
    message = text if isinstance(text, Message) else new_text_message(text, task_id=task_id, context_id=context_id, role=Role.ROLE_USER)
    return SendMessageRequest(message=message, metadata=metadata, configuration=SendMessageConfiguration(**configuration))

async def ask(client, text, task_id=None, context_id=None, quiet=False, context=None, **options):
    """Send a message, print every event, and return the final Task (or Message)."""
    last_message, found_id = None, task_id
    async for event in client.send_message(request(text, task_id, context_id, **options), context=context):
        if not quiet:
            show(event)
        if event.HasField("message"):
            last_message = event.message
        elif event.HasField("task"):
            found_id = event.task.id
    return last_message or await client.get_task(GetTaskRequest(id=found_id), context=context)

print("ready")
```

**Two notebook rules.** Always use `await` and async code: a blocking call such as `time.sleep` or `httpx.get` also freezes your servers, because they share the notebook's event loop. And each example uses its own port, from 9001 up.

---

# Part 1: Your First Agent, End to End

## 1.1 The agent card: who am I?

```python
card = AgentCard(
    name="Greeter",
    description="Says hello in several languages",
    version="1.0.0",
    supported_interfaces=[
        AgentInterface(url="http://127.0.0.1:9001/", protocol_binding="JSONRPC", protocol_version="1.0"),
    ],
    capabilities=AgentCapabilities(streaming=True),
    default_input_modes=["text/plain"],
    default_output_modes=["text/plain"],
    skills=[
        AgentSkill(id="greet", name="Greet", description="Greets a person by name",
                   tags=["greeting"], examples=["Asha", "Ravi in French"]),
    ],
)
display_agent_card(card)
```

## 1.2 The executor: what do I do?

This is the only part that holds your logic.

```python
class GreeterExecutor(AgentExecutor):
    async def execute(self, context: RequestContext, event_queue: EventQueue) -> None:
        name = context.get_user_input()                       # all text parts of the message
        word = "Bonjour" if "french" in name.lower() else "Hello"
        await event_queue.enqueue_event(
            new_text_message(f"{word}, {name.split()[0]}!", context_id=context.context_id)
        )

    async def cancel(self, context: RequestContext, event_queue: EventQueue) -> None:
        raise UnsupportedOperationError("Greeting is too fast to cancel")
```

## 1.3 The server: put it on the network

```python
handler = DefaultRequestHandler(
    agent_executor=GreeterExecutor(),
    task_store=InMemoryTaskStore(),
    agent_card=card,
)
app = Starlette(routes=[
    *create_agent_card_routes(card),             # GET  /.well-known/agent-card.json
    *create_jsonrpc_routes(handler, "/"),        # POST /
])
url = await serve(app, 9001)
print("running at", url)
```

In a normal `.py` file the last lines would be `uvicorn.run(app, port=9001)`.

## 1.4 The client: talk to it

```python
client = await create_client("http://127.0.0.1:9001")          # downloads the card, picks a transport

message = new_text_message("Asha in French", role=Role.ROLE_USER)
async for event in client.send_message(SendMessageRequest(message=message)):
    print(event.WhichOneof("payload"), "->", get_message_text(event.message))

await client.close()
```

`async with await create_client(url) as client:` closes it for you. In this notebook we leave clients open to keep cells short.

The four pieces you just wrote: **card → executor → server → client**. The rest of this guide goes deeper into each.

**Practice:** add a German greeting, and a second skill to the card.

---

# Part 2: The Data Model

All types are **Protocol Buffer** messages. They look like normal Python objects, with a few habits to learn.

## 2.1 Parts: the content

A part holds exactly one of `text`, `data`, `raw` or `url`.

```python
parts = [
    new_text_part("Hello"),
    new_text_part("# Title", media_type="text/markdown"),
    new_data_part({"city": "Pune", "days": 3}),                                   # any JSON
    new_raw_part(b"\x89PNG...", media_type="image/png", filename="photo.png"),     # small files
    new_url_part("https://example.com/report.pdf", media_type="application/pdf"),  # large files
]
for p in parts:
    print(f"{p.WhichOneof('content'):5s} | {p.media_type or '-'}")

print(get_text_parts(parts))
print(get_data_parts(parts))          # note: 3 comes back as 3.0
```

Numbers in a data part are always stored as decimals. Convert with `int(...)` when you need a whole number.

## 2.2 Messages: one turn

```python
m = new_text_message("Book a table", role=Role.ROLE_USER)
print(m)
print("text:", get_message_text(m))

mixed = new_message([new_text_part("See this"), new_data_part({"guests": 4})], role=Role.ROLE_USER)
print("parts:", len(mixed.parts))
```

The `new_..._message` helpers default to `ROLE_AGENT`. Set `role=Role.ROLE_USER` when you are the client.

## 2.3 Tasks: a unit of work

```python
task = new_task_from_user_message(m)
print("id:     ", task.id)
print("context:", task.context_id)
print("state:  ", TaskState.Name(task.status.state))
print("history:", [get_message_text(x) for x in task.history])
```

## 2.4 The task life cycle

```text
SUBMITTED -> WORKING -> COMPLETED
                     -> FAILED
                     -> CANCELED
          -> REJECTED                          (the agent refuses the job)
             WORKING <-> INPUT_REQUIRED        (the agent has a question)
             WORKING <-> AUTH_REQUIRED         (the user must log in somewhere)
```

```python
print("final:  ", sorted(state_name(s) for s in TERMINAL_TASK_STATES))
print("waiting:", sorted(state_name(s) for s in INTERRUPTED_TASK_STATES))
```

A finished task never starts again. To continue, send a new message in the same **context**, which creates a new task.

## 2.5 Artifacts: the results

```python
report = new_text_artifact("report.md", "# Sales\nUp 10%", media_type="text/markdown", description="Monthly report")
table = new_data_artifact("numbers", {"jan": 10, "feb": 11})
print(report.name, "->", get_artifact_text(report))
print(table.name, "->", get_data_parts(table.parts))
```

Use a **message** to talk ("Done, here is your report") and an **artifact** for the result itself.

## 2.6 Protobuf habits

```python
t = Task(id="1")

# 1. Nothing is None. A missing text field is "", a missing number is 0.
print(repr(t.context_id))

# 2. HasField tells you if an object field was set.
print(t.HasField("status"), t.status.HasField("message"))

# 3. Assign simple fields directly, copy object fields with CopyFrom, add to lists with append/extend.
t.context_id = "c1"
t.status.CopyFrom(TaskStatus(state=TaskState.TASK_STATE_WORKING))
t.history.append(m)
print(state_name(t.status.state), len(t.history))

# 4. Misspelled fields fail at once.
try:
    t.stats = 1
except AttributeError as e:
    print("AttributeError:", str(e)[:70])

# 5. metadata behaves like a dictionary.
t.metadata.update({"priority": "high"})
print(t.metadata["priority"])
```

## 2.7 JSON in and out

```python
as_dict = MessageToDict(t)                    # snake_case fields become camelCase JSON
print(json.dumps(as_dict, indent=2)[:300])

again = ParseDict(as_dict, Task())
print("same after a round trip:", again == t)
```

**Practice:** write `task_to_markdown(task)` that prints the state, the conversation and every artifact.

---

# Part 3: Agent Cards and Discovery

## 3.1 A fuller card

```python
weather_card = make_card("Weather", 9002, "Forecasts for Indian cities", skills=[
    AgentSkill(id="forecast", name="Forecast", description="Weather for a city and day",
               tags=["weather", "forecast"], examples=["Rain in Mumbai tomorrow?"]),
    AgentSkill(id="chart", name="Chart", description="Temperature chart as an image",
               tags=["weather", "image"], output_modes=["image/png"]),        # overrides the card default
])
weather_card.provider.CopyFrom(AgentProvider(organization="Practice Ltd", url="https://example.com"))
weather_card.documentation_url = "https://example.com/docs"

print(json.dumps(MessageToDict(weather_card), indent=2)[:700])
```

Write descriptions and examples with care: other agents, often driven by an AI model, choose who to call by reading them.

## 3.2 Serve and discover

```python
class Echo(AgentExecutor):
    async def execute(self, context, event_queue):
        await event_queue.enqueue_event(new_text_message("echo: " + context.get_user_input(), context_id=context.context_id))
    async def cancel(self, context, event_queue):
        raise UnsupportedOperationError()

url = await serve(make_app(Echo(), weather_card), 9002)

async with httpx.AsyncClient() as http:
    found = await A2ACardResolver(http, url).get_agent_card()
print(found.name, "->", [s.id for s in found.skills])
print("well-known path:", AGENT_CARD_WELL_KNOWN_PATH)
```

## 3.3 When discovery fails

```python
from a2a.client import AgentCardResolutionError

async with httpx.AsyncClient() as http:
    try:
        await A2ACardResolver(http, url, agent_card_path="/wrong.json").get_agent_card()
    except AgentCardResolutionError as e:
        print("status:", e.status_code, "|", str(e)[:70])
```

## 3.4 Skip the download

If you already have a card (from a file or a catalogue), pass it directly.

```python
saved = json.dumps(MessageToDict(weather_card))                   # keep this in a file or database
client = await create_client(ParseDict(json.loads(saved), AgentCard()))
await ask(client, "hello");
```

## 3.5 Change the card per request, and cache it

`card_modifier` receives a copy, so your original stays the same.

```python
async def add_banner(card: AgentCard) -> AgentCard:
    card.description += " (maintenance on Sunday)"
    return card

app = Starlette(routes=create_agent_card_routes(weather_card, card_modifier=add_banner, cache_control="public, max-age=3600"))
url = await serve(app, 9003)

async with httpx.AsyncClient() as http:
    first = await http.get(url + AGENT_CARD_WELL_KNOWN_PATH)
    print(first.json()["description"], "|", first.headers["cache-control"])
    second = await http.get(url + AGENT_CARD_WELL_KNOWN_PATH, headers={"If-None-Match": first.headers["etag"]})
    print("second request:", second.status_code, "(not modified, nothing downloaded)")
```

A public card should hold only public information. For private details see the extended card in 12.6.

**Practice:** write `find_agents(urls, tag)` that downloads several cards and returns the agents that have a skill with that tag.

---

# Part 4: Writing Agents, the Executor

An executor reads a `RequestContext` and puts events in an `EventQueue`. There are two styles:

| Style | You send | Use for |
|---|---|---|
| **Message only** | Exactly one `Message` | Quick answers |
| **Task** | One `Task` first, then status and artifact updates | Everything else |

## 4.1 The task style, by hand

```python
class CounterExecutor(AgentExecutor):
    async def execute(self, context, event_queue):
        # 1. The Task must come first
        if context.current_task is None:
            await event_queue.enqueue_event(new_task_from_user_message(context.message))

        # 2. TaskUpdater builds the update events for you
        updater = TaskUpdater(event_queue, context.task_id, context.context_id)
        await updater.start_work(updater.new_agent_message([Part(text="counting...")]))

        text = context.get_user_input()
        await updater.add_artifact([new_data_part({"words": len(text.split()), "letters": len(text)})], name="counts")

        # 3. Finish
        await updater.complete(updater.new_agent_message([Part(text="done")]))

    async def cancel(self, context, event_queue):
        await TaskUpdater(event_queue, context.task_id, context.context_id).cancel()

url = await serve(make_app(CounterExecutor(), make_card("Counter", 9004)), 9004)
client = await create_client(url)
task = await ask(client, "the quick brown fox")
print("artifacts:", [a.name for a in task.artifacts])
```

`TaskAgent` in 0.6 is steps 1 and `cancel` packaged, so from here you only write `run`.

## 4.2 Everything TaskUpdater can do

| Method | State |
|---|---|
| `submit()`, `start_work()` | SUBMITTED, WORKING |
| `complete()`, `failed()`, `cancel()`, `reject()` | The four final states |
| `requires_input()`, `requires_auth()` | Waiting (Parts 7 and 12) |
| `update_status(state, message, metadata=...)` | Any state, with extra data |
| `add_artifact(parts, name=..., append=..., last_chunk=...)` | Sends a result (Part 6) |
| `new_agent_message(parts)` | Only builds a message, sends nothing |

## 4.3 What is in the RequestContext

```python
seen = {}

class Inspector(TaskAgent):
    async def run(self, context, updater):
        seen.update(
            text=context.get_user_input(),
            task_id=context.task_id[:8], context_id=context.context_id[:8],
            is_new_task=context.current_task is None,
            metadata=context.metadata,
            user=context.call_context.user.user_name or "(anonymous)",
            history_length=context.configuration.history_length,
            headers=sorted(context.call_context.state["headers"])[:3],
        )
        await updater.complete()

url = await serve(make_app(Inspector(), make_card("Inspector", 9005)), 9005)
await ask(await create_client(url), "hi", metadata={"source": "notebook"}, history_length=5)
print(json.dumps(seen, indent=2))
```

## 4.4 Fail, reject, or crash

```python
class Moody(TaskAgent):
    async def run(self, context, updater):
        text = context.get_user_input()
        if text == "reject":
            await updater.reject(agent_says(updater, "I only do weather."))
        elif text == "fail":
            await updater.failed(agent_says(updater, "The weather service is down. Try again later."))
        elif text == "crash":
            raise ValueError("password for db is hunter2")          # a bug
        else:
            await updater.complete()

url = await serve(make_app(Moody(), make_card("Moody", 9006)), 9006)
client = await create_client(url)
for text in ("reject", "fail", "crash"):
    print(text)
    try:
        await ask(client, text)
    except A2AError as e:
        print("  raised   |", type(e).__name__, "|", e)
```

**Look at the last line: the text of your exception is sent to the caller.** Catch errors in your executor and send a safe message instead:

```python
class SafeAgent(TaskAgent):
    """Like TaskAgent, but never leaks an exception."""
    async def execute(self, context, event_queue):
        try:
            await super().execute(context, event_queue)
        except (A2AError, asyncio.CancelledError):
            raise                                                    # these are meant for the caller
        except Exception:
            logging.getLogger("my-agent").debug("task %s crashed", context.task_id, exc_info=True)
            updater = TaskUpdater(event_queue, context.task_id, context.context_id)
            await updater.failed(agent_says(updater, "Something went wrong on our side."))

class SafeMoody(Moody, SafeAgent):
    pass

url = await serve(make_app(SafeMoody(), make_card("SafeMoody", 9006)), 9006)
await ask(await create_client(url), "crash");
```

## 4.5 Broken event orders

The SDK checks the order of your events and raises `InvalidAgentResponseError`.

```python
class Rulebreaker(AgentExecutor):
    async def execute(self, context, event_queue):
        updater = TaskUpdater(event_queue, context.task_id, context.context_id)
        case = context.get_user_input()
        if case == "update before task":
            await updater.start_work()
        elif case == "message inside a task":
            await event_queue.enqueue_event(new_task_from_user_message(context.message))
            await event_queue.enqueue_event(new_text_message("hello"))
        elif case == "no events at all":
            pass
        elif case == "forgot to finish":
            await event_queue.enqueue_event(new_task_from_user_message(context.message))
            await updater.start_work()
    async def cancel(self, context, event_queue): ...

url = await serve(make_app(Rulebreaker(), make_card("Rulebreaker", 9007)), 9007)
client = await create_client(url)
for case in ("update before task", "message inside a task", "no events at all", "forgot to finish"):
    try:
        t = await ask(client, case, quiet=True)
        print(f"{case:22s} -> no error, but the task stays {state_name(t.status.state)} forever")
    except A2AError as e:
        print(f"{case:22s} -> {type(e).__name__}: {e}")
```

**Practice:** write a `Calculator` agent that returns the result as a data artifact and rejects anything that is not a sum.

---

# Part 5: The Client

One agent for this whole part:

```python
class Steps(TaskAgent):
    async def run(self, context, updater):
        for i in range(3):
            await updater.start_work(agent_says(updater, f"step {i + 1} of 3"))
            await asyncio.sleep(0.1)
        await updater.add_artifact([Part(text="result of " + context.get_user_input())], name="result")
        await updater.complete()

steps_url = await serve(make_app(Steps(), make_card("Steps", 9010)), 9010)
```

## 5.1 Reading the event stream

`send_message` always gives you `StreamResponse` objects holding **one** of four things.

```python
client = await create_client(steps_url)

async for event in client.send_message(request("tea")):
    match event.WhichOneof("payload"):
        case "message":         print("MESSAGE ", get_message_text(event.message))
        case "task":            print("TASK    ", state_name(event.task.status.state))
        case "status_update":   print("STATUS  ", state_name(event.status_update.status.state), get_message_text(event.status_update.status.message))
        case "artifact_update": print("ARTIFACT", get_artifact_text(event.artifact_update.artifact))
```

`get_stream_response_text(event)` returns just the text, whichever kind it is.

## 5.2 Streaming or one final answer

```python
print("streaming=True")
await ask(await create_client(steps_url), "tea")

print("streaming=False: waits, then returns the finished task")
await ask(await create_client(steps_url, client_config=ClientConfig(streaming=False)), "tea");
```

The code that reads the events is the same. If the agent's card says it cannot stream, the client switches to a single answer by itself.

## 5.3 ClientConfig

| Option | Meaning |
|---|---|
| `streaming` | Use streaming if the agent supports it (default `True`) |
| `polling` | Return at once and let you poll (Part 8) |
| `httpx_client` | Your own HTTP client: timeouts, proxies, headers |
| `supported_protocol_bindings` | Transports you accept, in order (Part 11) |
| `use_client_preference` | Use your order instead of the agent's |
| `accepted_output_modes` | Media types you can handle (9.4) |
| `push_notification_config` | A webhook for every request (Part 10) |

## 5.4 Look up tasks

```python
client = await create_client(steps_url)
task = await ask(client, "coffee", quiet=True)

again = await client.get_task(GetTaskRequest(id=task.id))
print(state_name(again.status.state), "| history:", len(again.history), "| artifacts:", len(again.artifacts))

short = await client.get_task(GetTaskRequest(id=task.id, history_length=1))
print("last message only:", len(short.history))
```

## 5.5 List tasks: filter and page

```python
for word in ("a", "b", "c"):
    await ask(client, word, quiet=True)

page = await client.list_tasks(ListTasksRequest(status=TaskState.TASK_STATE_COMPLETED, page_size=2, include_artifacts=True))
print("on this page:", len(page.tasks), "of", page.total_size)

token, count = "", 0
while True:
    page = await client.list_tasks(ListTasksRequest(page_size=2, page_token=token))
    count += len(page.tasks)
    token = page.next_page_token
    if not token:
        break
print("seen in all pages:", count)

only = await client.list_tasks(ListTasksRequest(context_id=task.context_id))
print("in one conversation:", len(only.tasks))
```

Artifacts are left out unless you set `include_artifacts=True`. A page holds at most 100 tasks.

## 5.6 Timeouts

httpx gives up after 5 seconds without data by default. That is short for an AI agent.

```python
from a2a.client import A2AClientTimeoutError

class Sleepy(TaskAgent):
    async def run(self, context, updater):
        await asyncio.sleep(1)
        await updater.complete()

url = await serve(make_app(Sleepy(), make_card("Sleepy", 9011)), 9011)

# for one call
client = await create_client(url, client_config=ClientConfig(streaming=False))
try:
    await ask(client, "hi", context=ClientCallContext(timeout=0.2))
except A2AClientTimeoutError as e:
    print("timed out:", e)

# for every call
http = httpx.AsyncClient(timeout=httpx.Timeout(60, connect=5))
patient = await create_client(url, client_config=ClientConfig(streaming=False, httpx_client=http))
await ask(patient, "hi");
```

A client you pass in yourself is shared, so close it yourself with `await http.aclose()`.

**Practice:** write `ask_text(url, text)` that returns only the final text, whether the agent answers with a message or with artifacts.

---
# Part 6: Streaming and Artifacts

## 6.1 Send a result in pieces

Keep the same `artifact_id`. The first piece has `append=False`, the rest `append=True`, and the last one sets `last_chunk=True`.

```python
class Storyteller(TaskAgent):
    async def run(self, context, updater):
        words = f"Once upon a time there was a {context.get_user_input()} who loved the rain.".split()
        artifact_id = str(uuid.uuid4())
        for i, word in enumerate(words):
            await updater.add_artifact(
                [Part(text=word + " ")], artifact_id=artifact_id, name="story",
                append=i > 0, last_chunk=i == len(words) - 1,
            )
            await asyncio.sleep(0.05)
        await updater.complete()

story_url = await serve(make_app(Storyteller(), make_card("Storyteller", 9012)), 9012)
client = await create_client(story_url)

async for event in client.send_message(request("tiger")):
    if event.HasField("artifact_update"):
        print(get_artifact_text(event.artifact_update.artifact), end="", flush=True)      # live typing effect
```

## 6.2 Put the pieces together

The server stores the joined artifact, so `get_task` returns all of it.

```python
task = await ask(client, "cat", quiet=True)
print("artifacts:", len(task.artifacts), "| parts:", len(task.artifacts[0].parts))
print(get_artifact_text(task.artifacts[0], delimiter=""))
```

If you must build it yourself while streaming:

```python
def collect(artifacts: dict, update: TaskArtifactUpdateEvent) -> None:
    new = update.artifact
    if update.append and new.artifact_id in artifacts:
        artifacts[new.artifact_id].parts.extend(new.parts)
    else:
        artifacts[new.artifact_id] = new

store = {}
async for event in client.send_message(request("fox")):
    if event.HasField("artifact_update"):
        collect(store, event.artifact_update)
print([get_artifact_text(a, "") for a in store.values()])
```

## 6.3 Lost the connection? Subscribe again

The agent keeps working when a client disconnects. `subscribe` first sends the task as it is now, then the live updates.

```python
task_id = None
async for event in client.send_message(request("elephant")):
    if event.HasField("task"):
        task_id = event.task.id
    if event.HasField("artifact_update"):
        break                                              # the connection drops after the first word
print("disconnected")
await asyncio.sleep(0.2)

kinds = []
async for event in client.subscribe(SubscribeToTaskRequest(id=task_id)):
    kinds.append(event.WhichOneof("payload"))
print("first event:", kinds[0], "| then", len(kinds) - 1, "live events")

final = await client.get_task(GetTaskRequest(id=task_id))
print(get_artifact_text(final.artifacts[0], ""))           # nothing was lost
```

A finished task cannot be subscribed to. Use `get_task` for that:

```python
try:
    async for event in client.subscribe(SubscribeToTaskRequest(id=task_id)):
        pass
except UnsupportedOperationError as e:
    print("refused:", str(e)[-40:])
```

## 6.4 What to send as what

| Send | As |
|---|---|
| "Searching flights..." | `start_work(message)` |
| The actual result | An artifact |
| "Done, I found 3 flights" | `complete(message)` |
| Machine-readable progress | `metadata` on `update_status` |

```python
class Progress(TaskAgent):
    async def run(self, context, updater):
        for pct in (30, 60, 100):
            await updater.update_status(TaskState.TASK_STATE_WORKING, metadata={"percent": pct})
        await updater.complete()

client = await create_client(await serve(make_app(Progress(), make_card("Progress", 9013)), 9013))
async for event in client.send_message(request("go")):
    if event.HasField("status_update") and "percent" in event.status_update.metadata:
        print(f"{event.status_update.metadata['percent']:.0f}%", end=" ")
```

**Practice:** stream two artifacts at the same time (a summary and a table) and collect both correctly.

---

# Part 7: Multi-Turn Conversations

| Id | Groups | Send it when |
|---|---|---|
| `context_id` | A whole conversation | Starting a **new** task in the same conversation |
| `task_id` | One unit of work | Answering a question the agent asked in that task |

## 7.1 Remember a conversation with context_id

A2A carries the id. **Your agent** does the remembering.

```python
class Notebook(AgentExecutor):
    def __init__(self):
        self.notes = {}

    async def execute(self, context, event_queue):
        owner = (context.call_context.user.user_name, context.context_id)       # never the context id alone, see below
        notes = self.notes.setdefault(owner, [])
        notes.append(context.get_user_input())
        await event_queue.enqueue_event(new_text_message(f"{len(notes)} note(s): {', '.join(notes)}", context_id=context.context_id))

    async def cancel(self, context, event_queue):
        raise UnsupportedOperationError()

client = await create_client(await serve(make_app(Notebook(), make_card("Notebook", 9014)), 9014))

first = await ask(client, "buy milk")
await ask(client, "call Ravi", context_id=first.context_id)        # same conversation
await ask(client, "something else");                               # no id: a new conversation
```

The client chooses the `context_id`, so someone could send another person's id. Combine it with the logged-in user whenever you store something (Part 12).

## 7.2 Ask the user a question: input-required

```python
class TableBooker(TaskAgent):
    async def run(self, context, updater):
        history = context.current_task.history if context.current_task else []
        answers = [get_message_text(m) for m in history if m.role == Role.ROLE_USER] + [context.get_user_input()]

        questions = ["For how many people?", "At what time?"]
        if len(answers) <= len(questions):
            await updater.requires_input(agent_says(updater, questions[len(answers) - 1]))
            return                                                  # give control back to the client

        await updater.add_artifact([new_data_part({"place": answers[0], "guests": answers[1], "time": answers[2]})], name="booking")
        await updater.complete(agent_says(updater, f"Booked {answers[0]} for {answers[1]} at {answers[2]}."))

booker_url = await serve(make_app(TableBooker(), make_card("TableBooker", 9015)), 9015)
client = await create_client(booker_url)

task = await ask(client, "Cafe Goa")
for answer in ("4", "7 pm"):
    print("YOU:", answer)
    task = await ask(client, answer, task_id=task.id, context_id=task.context_id)
```

`execute` runs again for every answer. `context.current_task` holds the earlier turns, and `context.get_user_input()` the new one.

## 7.3 A general chat loop

This works with any A2A agent.

```python
async def converse(client, first_message, get_answer):
    """Keep answering until the agent stops asking. get_answer(question) returns text."""
    result = await ask(client, first_message, quiet=True)
    while isinstance(result, Task) and result.status.state == TaskState.TASK_STATE_INPUT_REQUIRED:
        question = get_message_text(result.status.message)
        answer = get_answer(question)                               # use input(question) for a real chat
        print(f"AGENT: {question}  YOU: {answer}")
        result = await ask(client, answer, task_id=result.id, context_id=result.context_id, quiet=True)
    return result

replies = {"For how many people?": "2", "At what time?": "noon"}
done = await converse(client, "Blue Bowl", replies.get)
print("AGENT:", get_message_text(done.status.message))
```

## 7.4 Mistakes the server catches

```python
attempts = {
    "answer a finished task": dict(task_id=done.id, context_id=done.context_id),
    "unknown task id":        dict(task_id="does-not-exist"),
}
waiting = await ask(client, "Cafe Goa", quiet=True)
attempts["wrong context for the task"] = dict(task_id=waiting.id, context_id="another-context")

for what, ids in attempts.items():
    try:
        await ask(client, "hello", quiet=True, **ids)
    except A2AError as e:
        print(f"{what:28s} -> {type(e).__name__}")
```

## 7.5 Refer to earlier tasks

"Make it shorter" needs the earlier result. The client names the task in `reference_task_ids`, and the server loads it.

```python
from a2a.server.agent_execution import SimpleRequestContextBuilder

class Drafter(TaskAgent):
    async def run(self, context, updater):
        if context.related_tasks:
            old = get_artifact_text(context.related_tasks[0].artifacts[0])
            text = " ".join(old.split()[:4]) + "..."
        else:
            text = f"A long and careful draft about {context.get_user_input()} with many words."
        await updater.add_artifact([Part(text=text)], name="draft")
        await updater.complete()

tasks = InMemoryTaskStore()
builder = SimpleRequestContextBuilder(should_populate_referred_tasks=True, task_store=tasks)
app = make_app(Drafter(), make_card("Drafter", 9016), task_store=tasks, request_context_builder=builder)
client = await create_client(await serve(app, 9016))

old = await ask(client, "solar power")
followup = new_text_message("make it shorter", context_id=old.context_id, role=Role.ROLE_USER)
followup.reference_task_ids.append(old.id)
new = await ask(client, followup)
print("same conversation:", new.context_id == old.context_id, "| new task:", new.id != old.id)
```

**Practice:** let `TableBooker` accept "cancel" as an answer at any question, and let it repeat the question when the guest count is not a number.

---

# Part 8: Long Tasks, Polling and Cancelling

```python
class LongJob(TaskAgent):
    def __init__(self):
        self.log = []

    async def run(self, context, updater):
        try:
            for i in range(20):
                await updater.start_work(agent_says(updater, f"{(i + 1) * 5}%"))
                await asyncio.sleep(0.1)
            await updater.complete()
        except asyncio.CancelledError:
            self.log.append("clean up temporary files")            # release resources here
            raise                                                  # always raise it again

job = LongJob()
job_url = await serve(make_app(job, make_card("LongJob", 9017)), 9017)
```

## 8.1 Start now, check later

`return_immediately=True` returns as soon as the task exists. The work continues in the background.

```python
client = await create_client(job_url, client_config=ClientConfig(streaming=False))
task = await ask(client, "go", return_immediately=True)

while task.status.state not in TERMINAL_TASK_STATES | INTERRUPTED_TASK_STATES:
    await asyncio.sleep(0.6)
    task = await client.get_task(GetTaskRequest(id=task.id))
    print("  poll:", state_name(task.status.state), get_message_text(task.status.message))
```

`ClientConfig(polling=True)` sets this for every request.

## 8.2 Wait with growing pauses

```python
async def wait_for(client, task_id, timeout=30, first_pause=0.1, max_pause=5):
    pause, deadline = first_pause, time.monotonic() + timeout
    while True:
        task = await client.get_task(GetTaskRequest(id=task_id))
        if task.status.state in TERMINAL_TASK_STATES | INTERRUPTED_TASK_STATES:
            return task
        if time.monotonic() > deadline:
            raise TimeoutError(f"task {task_id} is still {state_name(task.status.state)}")
        await asyncio.sleep(pause)
        pause = min(pause * 2, max_pause)

task = await ask(client, "go", quiet=True, return_immediately=True)
print(state_name((await wait_for(client, task.id)).status.state))
```

## 8.3 Cancel

The SDK stops `execute` with `CancelledError` and calls your `cancel()`.

```python
task = await ask(client, "go", quiet=True, return_immediately=True)
await asyncio.sleep(0.3)

cancelled = await client.cancel_task(CancelTaskRequest(id=task.id))
print("state:", state_name(cancelled.status.state))
print("log:  ", job.log)

try:
    await client.cancel_task(CancelTaskRequest(id=task.id))
except TaskNotCancelableError as e:
    print("second time:", e)
```

## 8.4 Which way to wait?

| Way | Good for |
|---|---|
| Streaming | A user is watching; seconds to minutes |
| Polling | Simple scripts and batch jobs |
| Push notifications (Part 10) | Hours or days; no open connection |

## 8.5 Refuse to cancel

```python
class Rocket(LongJob):
    async def cancel(self, context, event_queue):
        raise TaskNotCancelableError("The rocket has already launched")

client = await create_client(await serve(make_app(Rocket(), make_card("Rocket", 9018)), 9018), client_config=ClientConfig(streaming=False))
task = await ask(client, "launch", quiet=True, return_immediately=True)
try:
    await client.cancel_task(CancelTaskRequest(id=task.id))
except TaskNotCancelableError as e:
    print("refused:", e)
```

**Practice:** run five long jobs at once with `asyncio.gather`, cancel the second one, and print the final states.

---

# Part 9: Files and Structured Data

## 9.1 Data in, data out

```python
class InvoiceAgent(TaskAgent):
    async def run(self, context, updater):
        rows = get_data_parts(context.message.parts)
        if not rows:
            await updater.reject(agent_says(updater, "Please send the items as a data part."))
            return
        total = sum(item["price"] * item["qty"] for item in rows[0]["items"])
        await updater.add_artifact([new_data_part({"total": total, "currency": "INR"}, media_type="application/json")], name="invoice")
        await updater.complete()

client = await create_client(await serve(make_app(InvoiceAgent(), make_card("Invoice", 9019)), 9019))
order = new_data_message({"items": [{"price": 50, "qty": 2}, {"price": 30, "qty": 1}]}, role=Role.ROLE_USER)
task = await ask(client, order)
print(get_data_parts(task.artifacts[0].parts)[0]["total"])
```

## 9.2 Validate incoming data

Treat data from another agent like any untrusted input.

```python
from pydantic import BaseModel, Field, ValidationError

class Item(BaseModel):
    price: float = Field(gt=0)
    qty: int = Field(gt=0)

class Order(BaseModel):
    items: list[Item] = Field(min_length=1, max_length=100)

for payload in ({"items": [{"price": 50, "qty": 2.0}]}, {"items": [{"price": -1, "qty": 1}]}):
    try:
        print("ok:", Order.model_validate(payload))
    except ValidationError as e:
        print("rejected:", e.errors()[0]["loc"], e.errors()[0]["msg"])
```

## 9.3 Files

```python
class FileInfo(TaskAgent):
    async def run(self, context, updater):
        for part in context.message.parts:
            if part.HasField("raw"):
                await updater.add_artifact(
                    [new_raw_part(part.raw.upper(), media_type=part.media_type, filename="upper_" + part.filename)], name="converted")
            elif part.HasField("url"):
                await updater.start_work(agent_says(updater, f"received a link to {part.filename}"))
        await updater.complete()

client = await create_client(await serve(make_app(FileInfo(), make_card("FileInfo", 9020)), 9020))
upload = new_message([
    new_text_part("Convert this file"),
    new_raw_part(b"hello world", media_type="text/plain", filename="notes.txt"),
    new_url_part("https://example.com/big.csv", media_type="text/csv", filename="big.csv"),
], role=Role.ROLE_USER)

task = await ask(client, upload)
result = task.artifacts[0].parts[0]
print(result.filename, result.raw)
```

You pass plain `bytes`; the SDK does the base64 work. Use a URL for anything bigger than about a megabyte.

If your agent downloads a URL it was given, check it first. A caller could point it at your internal network (see 10.4).

## 9.4 Check media types

The card says what the agent accepts. With `validate_input_modes=True` the SDK enforces it.

```python
app = make_app(FileInfo(), make_card("TextOnly", 9021), validate_input_modes=True)       # the card says text/plain only
client = await create_client(await serve(app, 9021))
try:
    await ask(client, new_raw_message(b"...", media_type="image/png", role=Role.ROLE_USER))
except ContentTypeNotSupportedError as e:
    print(e)
```

The client can say what **it** can handle. The agent must read that itself:

```python
class Flexible(TaskAgent):
    async def run(self, context, updater):
        if "application/json" in context.configuration.accepted_output_modes:
            part = new_data_part({"temp": 31}, media_type="application/json")
        else:
            part = Part(text="It is 31 degrees")
        await updater.add_artifact([part], name="weather")
        await updater.complete()

url = await serve(make_app(Flexible(), make_card("Flexible", 9022)), 9022)
await ask(await create_client(url), "weather")
await ask(await create_client(url, client_config=ClientConfig(accepted_output_modes=["application/json"])), "weather");
```

**Practice:** build a CSV agent: it takes a CSV file and returns the column names as data and a summary as Markdown.

---

# Part 10: Push Notifications

The agent calls **your** web address when something changes. No open connection is needed.

## 10.1 A receiver

```python
received = []

async def webhook(req: Request) -> Response:
    if req.headers.get("x-a2a-notification-token") != "my-secret":       # is it really from our agent?
        return Response(status_code=401)
    event = ParseDict(await req.json(), StreamResponse())                # the same type as in streaming
    received.append(event)
    return Response(status_code=200)

hook_url = await serve(Starlette(routes=[Route("/hook", webhook, methods=["POST"])]), 9023) + "/hook"
print(hook_url)
```

## 10.2 An agent that can push

It needs three things: a config store, a sender, and `push_notifications=True` on the card.

```python
from a2a.server.tasks import BasePushNotificationSender, InMemoryPushNotificationConfigStore

def push_app(executor, card, **options):
    configs = InMemoryPushNotificationConfigStore()
    sender = BasePushNotificationSender(httpx.AsyncClient(timeout=10), configs)
    return make_app(executor, card, push_config_store=configs, push_sender=sender, **options)

class Baker(TaskAgent):
    async def run(self, context, updater):
        await updater.start_work(agent_says(updater, "baking"))
        await asyncio.sleep(0.5)
        await updater.add_artifact([Part(text="one cake")], name="cake")
        await updater.complete()

push_url = await serve(push_app(Baker(), make_card("Baker", 9024, push_notifications=True)), 9024)
```

## 10.3 Ask to be called back

```python
client = await create_client(push_url, client_config=ClientConfig(streaming=False))
hook = TaskPushNotificationConfig(url=hook_url, token="my-secret")

task = await ask(client, "bake", return_immediately=True, task_push_notification_config=hook)
print("client is free to do other things")

await asyncio.sleep(1)
print("the webhook received:")
for event in received:
    show(event)
```

Delivery is best effort: a failed call is logged and **not** repeated. Use `get_task` as a backup for anything important. The same event could also arrive when you already know the result, so write receivers that can handle repeats.

## 10.4 Screen the addresses

A caller could give `http://169.254.169.254/` or an address on your internal network, and your server would call it. The SDK has a check, but **it is off by default**.

```python
from a2a.utils.push_url_validator import validate_push_notification_url

for u in ("http://127.0.0.1:9023/hook", "http://169.254.169.254/latest", "ftp://example.com/x"):
    print(u, "->", "allowed" if await validate_push_notification_url(u) else "blocked")

safe_url = await serve(push_app(Baker(), make_card("SafeBaker", 9025, push_notifications=True),
                                push_url_validator=validate_push_notification_url), 9025)
try:
    await ask(await create_client(safe_url), "bake", task_push_notification_config=hook)
except InvalidParamsError as e:
    print("refused:", e)
```

In production pass the validator to **both** the handler and `BasePushNotificationSender`, because an address can change between the two moments.

## 10.5 Manage configs on a running task

```python
task = await ask(client, "bake", quiet=True, return_immediately=True)

made = await client.create_task_push_notification_config(TaskPushNotificationConfig(task_id=task.id, url=hook_url, token="my-secret"))
print("created:", made.id == task.id or made.id)

got = await client.get_task_push_notification_config(GetTaskPushNotificationConfigRequest(task_id=task.id, id=made.id))
print("url:", got.url)

listed = await client.list_task_push_notification_configs(ListTaskPushNotificationConfigsRequest(task_id=task.id))
print("count:", len(listed.configs))

await client.delete_task_push_notification_config(DeleteTaskPushNotificationConfigRequest(task_id=task.id, id=made.id))
listed = await client.list_task_push_notification_configs(ListTaskPushNotificationConfigsRequest(task_id=task.id))
print("after delete:", len(listed.configs))
```

To make the agent log in to your webhook, add `authentication=AuthenticationInfo(scheme="Bearer", credentials="...")`.

**Practice:** write a receiver that waits for the final state of a task: `await wait_for_push(task_id)`, using an `asyncio.Event`.

---

# Part 11: Transports, JSON-RPC, REST and gRPC

The same agent can speak three languages. Your executor does not change.

| Binding | Good for |
|---|---|
| `JSONRPC` | The default. Works everywhere |
| `HTTP+JSON` | Classic REST; easy with curl and API gateways |
| `GRPC` | Fast, typed, service to service |

## 11.1 What JSON-RPC looks like on the wire

```python
class Simple(TaskAgent):
    async def run(self, context, updater):
        await updater.add_artifact([Part(text="you said " + context.get_user_input())], name="answer")
        await updater.complete()

raw_url = await serve(make_app(Simple(), make_card("Raw", 9030)), 9030)

body = {"jsonrpc": "2.0", "id": 1, "method": "SendMessage",
        "params": {"message": {"messageId": "m1", "role": "ROLE_USER", "parts": [{"text": "hello"}]}}}

async with httpx.AsyncClient() as http:
    r = await http.post(raw_url + "/", json=body, headers={"A2A-Version": "1.0"})
    print(json.dumps(r.json(), indent=2)[:400])

    r = await http.post(raw_url + "/", json=body)                      # no version header
    print("\nwithout the header:", r.json()["error"]["message"])
```

**A missing `A2A-Version` header means version 0.3.** This is the usual surprise when testing with curl.

## 11.2 Streaming on the wire

Server-Sent Events: plain text lines starting with `data:`.

```python
async with httpx.AsyncClient() as http:
    async with http.stream("POST", raw_url + "/", json=body | {"method": "SendStreamingMessage"}, headers={"A2A-Version": "1.0"}) as r:
        print(r.headers["content-type"])
        async for line in r.aiter_lines():
            if line.startswith("data:"):
                print(list(json.loads(line[5:])["result"]))
```

## 11.3 REST

One app can serve both. Each binding gets its own entry on the card.

```python
both_card = make_card("Both", 9031)
both_card.supported_interfaces.append(
    AgentInterface(url="http://127.0.0.1:9031/rest", protocol_binding="HTTP+JSON", protocol_version="1.0"))

handler = DefaultRequestHandler(Simple(), InMemoryTaskStore(), both_card)       # shared by both transports
app = Starlette(routes=[
    *create_agent_card_routes(both_card),
    *create_jsonrpc_routes(handler, "/"),
    *create_rest_routes(handler, path_prefix="/rest"),
])
both_url = await serve(app, 9031)

rest = await create_client(both_url, client_config=ClientConfig(supported_protocol_bindings=["HTTP+JSON"]))
task = await ask(rest, "hello over REST")

async with httpx.AsyncClient() as http:                                         # the raw REST calls
    v = {"A2A-Version": "1.0"}
    print((await http.get(f"{both_url}/rest/tasks/{task.id}", headers=v)).json()["status"]["state"])
    print((await http.get(f"{both_url}/rest/tasks?pageSize=5", headers=v)).json()["totalSize"], "task(s)")
    r = await http.get(f"{both_url}/rest/tasks/nope", headers=v)
    print(r.status_code, r.json()["error"]["message"])
```

| Operation | JSON-RPC method | REST |
|---|---|---|
| Send | `SendMessage` | `POST /message:send` |
| Send, streaming | `SendStreamingMessage` | `POST /message:stream` |
| Get a task | `GetTask` | `GET /tasks/{id}` |
| List tasks | `ListTasks` | `GET /tasks` |
| Cancel | `CancelTask` | `POST /tasks/{id}:cancel` |
| Subscribe | `SubscribeToTask` | `POST /tasks/{id}:subscribe` |
| Extended card | `GetExtendedAgentCard` | `GET /extendedAgentCard` |

## 11.4 gRPC

```python
import grpc
from a2a.server.request_handlers import GrpcHandler
from a2a.types.a2a_pb2_grpc import add_A2AServiceServicer_to_server

grpc_card = make_card("Grpc", 9032)
del grpc_card.supported_interfaces[:]
grpc_card.supported_interfaces.append(AgentInterface(url="127.0.0.1:9033", protocol_binding="GRPC", protocol_version="1.0"))

if "grpc_server" in globals():
    await grpc_server.stop(0)                                    # makes this cell safe to run again
grpc_server = grpc.aio.server()
add_A2AServiceServicer_to_server(GrpcHandler(DefaultRequestHandler(Simple(), InMemoryTaskStore(), grpc_card)), grpc_server)
grpc_server.add_insecure_port("127.0.0.1:9033")                  # use add_secure_port in production
await grpc_server.start()

grpc_client = await create_client(grpc_card, client_config=ClientConfig(
    supported_protocol_bindings=["GRPC"],
    grpc_channel_factory=grpc.aio.insecure_channel,
))
await ask(grpc_client, "hello over gRPC");
```

A gRPC server has no web page for its card, so the client needs the card from somewhere else, for example a normal web address.

## 11.5 FastAPI, with documentation pages

```python
from fastapi import FastAPI
from a2a.server.routes import add_a2a_routes_to_fastapi

api = FastAPI(title="My agent")

@api.get("/health")
async def health():
    return {"ok": True}                                          # mix in your own routes

add_a2a_routes_to_fastapi(
    api,
    agent_card_routes=create_agent_card_routes(both_card),
    jsonrpc_routes=create_jsonrpc_routes(handler, "/"),
    rest_routes=create_rest_routes(handler, path_prefix="/rest"),
)
api_url = await serve(api, 9034)
print("open in your browser:", api_url + "/docs")

async with httpx.AsyncClient() as http:
    print((await http.get(api_url + "/health")).json(), "|", len((await http.get(api_url + "/openapi.json")).json()["paths"]), "documented paths")
```

## 11.6 Who chooses the transport?

By default the **agent's** order on the card wins. `use_client_preference=True` makes yours win.

```python
for prefer in (False, True):
    c = await create_client(both_url, client_config=ClientConfig(
        supported_protocol_bindings=["HTTP+JSON", "JSONRPC"], use_client_preference=prefer))
    print("client preference:", prefer, "->", c._interface.protocol_binding)       # _interface is private; only for this demo

try:
    await create_client(both_url, client_config=ClientConfig(supported_protocol_bindings=["GRPC"], grpc_channel_factory=grpc.aio.insecure_channel))
except ValueError as e:
    print("nothing in common:", e)
```

## 11.7 Tenants: one server, many customers

Set `tenant` on an interface and the client adds it to every request.

```python
class WhichTenant(AgentExecutor):
    async def execute(self, context, event_queue):
        await event_queue.enqueue_event(new_text_message(f"tenant = {context.tenant or '(none)'}", context_id=context.context_id))
    async def cancel(self, context, event_queue): ...

tenant_card = make_card("Tenants", 9035)
tenant_card.supported_interfaces[0].tenant = "acme"
await ask(await create_client(await serve(make_app(WhichTenant(), tenant_card), 9035)), "hi");
```

The tenant is **chosen by the client**, so it is a label, not proof of who is calling. Never use it alone for access control.

**Practice:** measure 100 calls over JSON-RPC, REST and gRPC and compare the average time.

---

# Part 12: Security

A2A does not invent its own login. The card **declares** what is needed, and normal web security **enforces** it.

## 12.1 Declare it on the card

```python
def secure_card(name, port, **capabilities):
    card = make_card(name, port, **capabilities)
    card.security_schemes["bearer"].CopyFrom(SecurityScheme(
        http_auth_security_scheme=HTTPAuthSecurityScheme(scheme="Bearer", bearer_format="JWT")))
    card.security_requirements.append(SecurityRequirement(schemes={"bearer": StringList(list=[])}))
    return card

print(json.dumps({k: v for k, v in MessageToDict(secure_card("x", 1)).items() if "ecurity" in k}, indent=2))
```

| Scheme | Field on `SecurityScheme` |
|---|---|
| Bearer or Basic | `http_auth_security_scheme` |
| API key | `api_key_security_scheme` (`location="header"`, `name="X-API-Key"`) |
| OAuth 2 | `oauth2_security_scheme` |
| OpenID Connect | `open_id_connect_security_scheme` |
| Client certificates | `mtls_security_scheme` |

## 12.2 Enforce it on the server

The card is only information. **Without this step anyone can call your agent.**

```python
import jwt
from starlette.authentication import AuthCredentials, AuthenticationBackend, AuthenticationError, SimpleUser
from starlette.middleware import Middleware
from starlette.middleware.authentication import AuthenticationMiddleware

SECRET = "a-demo-secret-that-is-at-least-32-bytes-long"            # in real use: your identity provider's public key

def make_token(user, scopes="", minutes=60):
    return jwt.encode({"sub": user, "scope": scopes, "aud": "practice-agents", "exp": time.time() + minutes * 60}, SECRET, algorithm="HS256")

class JwtBackend(AuthenticationBackend):
    async def authenticate(self, conn):
        header = conn.headers.get("Authorization", "")
        if not header.startswith("Bearer "):
            return None                                             # anonymous
        try:
            claims = jwt.decode(header[7:], SECRET, algorithms=["HS256"], audience="practice-agents")
        except jwt.PyJWTError:
            raise AuthenticationError("invalid token")
        return AuthCredentials(claims["scope"].split()), SimpleUser(claims["sub"])

class RequireLogin:
    """Everything except the public card needs a user."""
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] == "http" and scope["path"] != AGENT_CARD_WELL_KNOWN_PATH and not scope["user"].is_authenticated:
            response = JSONResponse({"error": "login required"}, 401, headers={"WWW-Authenticate": "Bearer"})
            return await response(scope, receive, send)
        await self.app(scope, receive, send)

def secure(app):
    """Add login to any A2A app."""
    app.add_middleware(RequireLogin)
    app.add_middleware(AuthenticationMiddleware, backend=JwtBackend(),            # added last, runs first
                       on_error=lambda conn, exc: JSONResponse({"error": str(exc)}, 401))
    return app

class WhoAmI(TaskAgent):
    async def run(self, context, updater):
        user = context.call_context.user.user_name
        scopes = context.call_context.state["auth"].scopes
        await updater.complete(agent_says(updater, f"you are {user}, scopes: {scopes}"))

secure_url = await serve(secure(make_app(WhoAmI(), secure_card("WhoAmI", 9036))), 9036)
try:
    await ask(await create_client(secure_url), "hi")
except A2AError as e:
    print(str(e)[:60])
```

## 12.3 Log in from the client

`AuthInterceptor` reads the card, finds the right scheme and adds the header.

```python
from a2a.client import AuthInterceptor, CredentialService

class TokenFor(CredentialService):
    def __init__(self, token):
        self.token = token
    async def get_credentials(self, security_scheme_name, context):
        return self.token                                          # a real service would refresh expired tokens

async def login(url, user, scopes="", **config):
    return await create_client(url, client_config=ClientConfig(**config), interceptors=[AuthInterceptor(TokenFor(make_token(user, scopes)))])

await ask(await login(secure_url, "asha", "read write"), "hi")
await ask(await login(secure_url, "ravi"), "hi");
```

For many users in one program there is a ready-made `InMemoryContextCredentialStore`. It picks the token from `ClientCallContext(state={"sessionId": ...})`.

## 12.4 Users cannot see each other's tasks

The task store separates tasks by user automatically, **once you have real users**. Without a login everyone is the same anonymous user and shares everything.

```python
asha, ravi = await login(secure_url, "asha"), await login(secure_url, "ravi")
private = await ask(asha, "my secret plan", quiet=True)

print("asha sees:", len((await asha.list_tasks(ListTasksRequest(context_id=private.context_id))).tasks))
print("ravi sees:", len((await ravi.list_tasks(ListTasksRequest(context_id=private.context_id))).tasks))
try:
    await ravi.get_task(GetTaskRequest(id=private.id))
except TaskNotFoundError as e:
    print("ravi gets:", e)
```

## 12.5 Check permissions in the executor

```python
class Payments(TaskAgent):
    async def run(self, context, updater):
        if "pay" not in context.call_context.state["auth"].scopes:
            await updater.reject(agent_says(updater, "You need the 'pay' permission."))
            return
        await updater.complete(agent_says(updater, "Paid."))

pay_url = await serve(secure(make_app(Payments(), secure_card("Payments", 9037))), 9037)
await ask(await login(pay_url, "asha", "read"), "pay 100")
await ask(await login(pay_url, "asha", "read pay"), "pay 100");
```

## 12.6 The extended card: details only for logged-in users

```python
public = secure_card("Shop", 9038, extended_agent_card=True)
private_card = AgentCard(); private_card.CopyFrom(public)
private_card.skills.append(AgentSkill(id="refund", name="Refund", description="Refund an order", tags=["staff"]))

async def per_user(card, context):
    card.description += f" (for {context.user.user_name})"
    return card

app = secure(make_app(WhoAmI(), public, extended_agent_card=private_card, extended_card_modifier=per_user))
shop = await login(await serve(app, 9038), "asha")

full = await shop.get_extended_agent_card(GetExtendedAgentCardRequest())
print("public: ", [s.id for s in public.skills])
print("private:", [s.id for s in full.skills], "|", full.description)
```

## 12.7 Auth-required: log in to a third service in the middle of a task

The agent needs access to, say, the user's calendar. It pauses, the user approves on another page, and the agent carries on.

```python
class CalendarAgent(TaskAgent):
    def __init__(self):
        self.waiting = {}                                           # task id -> event

    async def run(self, context, updater):
        self.waiting[context.task_id] = approved = asyncio.Event()
        link = f"http://127.0.0.1:9039/approve/{context.task_id}"
        await updater.requires_auth(updater.new_agent_message([Part(text="Please allow calendar access"), Part(url=link)]))
        await asyncio.wait_for(approved.wait(), timeout=300)        # stay here; do not return
        await updater.start_work()
        await updater.complete(agent_says(updater, "You have 2 meetings today."))

calendar = CalendarAgent()

async def approve(req):                                             # the page the user opens
    calendar.waiting[req.path_params["task_id"]].set()
    return Response("Thank you, you can close this page")

app = make_app(calendar, make_card("Calendar", 9039))
app.routes.append(Route("/approve/{task_id}", approve))
client = await create_client(await serve(app, 9039), client_config=ClientConfig(streaming=False))

task = await ask(client, "What is on today?")
link = get_url_parts(task.status.message.parts)[0]
async with httpx.AsyncClient() as http:
    print("  user     |", (await http.get(link)).text)
while task.status.state not in TERMINAL_TASK_STATES:
    await asyncio.sleep(0.05)
    task = await client.get_task(GetTaskRequest(id=task.id))
print("  agent    |", get_message_text(task.status.message))
```

The secret goes straight from the user to the third service. It never travels in an A2A message.

## 12.8 Security checklist

| Risk | Do this |
|---|---|
| Anyone can call the agent | Enforce login (12.2) and use HTTPS |
| Leaked error details | Catch exceptions (4.4) |
| Reading another user's conversation | Key all memory by user **and** context (7.1) |
| Webhook used to reach your network | URL validator (10.4) |
| Fake agent card | HTTPS and signed cards (Part 13) |
| Instructions hidden in another agent's answer | Treat answers as data; ask a person before risky actions |
| Too much power | Check permissions in code, not in the prompt (12.5) |

**Practice:** replace the JWT with an API key in the `X-API-Key` header, on the card, the server and the client.

---

# Part 13: Signed Agent Cards

A signature proves the card came from the right owner and was not changed.

```python
import jwt
from cryptography.hazmat.primitives.asymmetric import ec
from a2a.utils.signing import InvalidSignaturesError, NoSignatureError, create_agent_card_signer, create_signature_verifier

private_key = ec.generate_private_key(ec.SECP256R1())               # the owner keeps this secret
public_keys = {"key-2026": private_key.public_key()}                # everyone may know this

sign = create_agent_card_signer(private_key, {"kid": "key-2026", "alg": "ES256", "typ": "JOSE", "jku": None})
signed = sign(make_card("Trusted", 9040))
print("signatures:", len(signed.signatures))
```

```python
def find_key(kid, jku):
    if kid not in public_keys:                                      # never download a key from an unknown address
        raise jwt.InvalidKeyError(f"unknown key {kid}")
    return public_keys[kid]

verify = create_signature_verifier(find_key, algorithms=["ES256"])

class Hi(TaskAgent):
    async def run(self, context, updater):
        await updater.complete(agent_says(updater, "hi"))

url = await serve(make_app(Hi(), signed), 9040)
await ask(await create_client(url, signature_verifier=verify), "hello")       # checked before the client is made

forged = AgentCard(); forged.CopyFrom(signed)
forged.supported_interfaces[0].url = "http://evil.example.com/"
for bad, label in ((forged, "changed card"), (make_card("Unsigned", 9040), "unsigned card")):
    try:
        verify(bad)
    except (InvalidSignaturesError, NoSignatureError) as e:
        print(f"{label}: {type(e).__name__}")
```

Sign the card **last**. Any later change, including one by a `card_modifier`, breaks the signature.

**Practice:** sign one card with two keys, as you would while replacing an old key, and check that either key is enough.

---
# Part 14: Client Interceptors

Code that runs before and after every client call. Good for logging, headers, caching.

```python
from a2a.client import ClientCallInterceptor

class Hello(TaskAgent):
    async def run(self, context, updater):
        trace_id = context.call_context.state["headers"].get("x-trace-id", "none")
        await updater.complete(agent_says(updater, f"hello, trace={trace_id}"))

hello_url = await serve(make_app(Hello(), make_card("Hello", 9041)), 9041)
```

## 14.1 Logging and timing

```python
class LogCalls(ClientCallInterceptor):
    async def before(self, args):
        args.context = args.context or ClientCallContext()
        args.context.state["started"] = time.perf_counter()
        print(f"  -> {args.method}")

    async def after(self, args):
        ms = (time.perf_counter() - args.context.state["started"]) * 1000
        print(f"  <- {args.method} {ms:.0f} ms")

client = await create_client(hello_url, interceptors=[LogCalls()])
await ask(client, "hi", quiet=True);
```

For a streaming call `after` runs once **per event**.

## 14.2 Add headers

HTTP headers travel in `service_parameters`.

```python
class AddTraceId(ClientCallInterceptor):
    async def before(self, args):
        args.context = args.context or ClientCallContext()
        args.context.service_parameters = {**(args.context.service_parameters or {}), "X-Trace-Id": "abc-123"}
    async def after(self, args): ...

await ask(await create_client(hello_url, interceptors=[AddTraceId()]), "hi")

# or for one call only
await ask(await create_client(hello_url), "hi", context=ClientCallContext(service_parameters={"X-Trace-Id": "one-off"}));
```

## 14.3 Answer without calling the server

Setting `early_return` skips the network.

```python
class CacheTasks(ClientCallInterceptor):
    """Finished tasks never change, so they can be cached."""
    def __init__(self):
        self.cache, self.hits = {}, 0

    async def before(self, args):
        if args.method == "get_task" and args.input.id in self.cache:
            self.hits += 1
            args.early_return = self.cache[args.input.id]

    async def after(self, args):
        if args.method == "get_task" and args.result.status.state in TERMINAL_TASK_STATES:
            self.cache[args.result.id] = args.result

cache = CacheTasks()
client = await create_client(hello_url, interceptors=[cache])
task = await ask(client, "hi", quiet=True)
for _ in range(3):
    await client.get_task(GetTaskRequest(id=task.id))
print("answered from the cache:", cache.hits)
```

(A real cache must also consider `history_length` and the user.)

**Practice:** write an interceptor that refuses to call more than 10 times per minute.

---

# Part 15: Extensions

An extension adds something the protocol does not have. It is named by a URI, offered on the card, and requested by the client.

```python
from a2a.client.service_parameters import ServiceParametersFactory, with_a2a_extensions

TIMING = "https://example.com/extensions/timing/v1"

class Timed(TaskAgent):
    async def run(self, context, updater):
        start = time.perf_counter()
        await asyncio.sleep(0.05)
        message = agent_says(updater, "done")
        if TIMING in context.requested_extensions:                    # only when asked
            message.metadata.update({f"{TIMING}/ms": round((time.perf_counter() - start) * 1000)})
            message.extensions.append(TIMING)
        await updater.complete(message)

ext_card = make_card("Timed", 9042, extensions=[AgentExtension(uri=TIMING, description="Adds timing information")])
client = await create_client(await serve(make_app(Timed(), ext_card), 9042))

use_timing = ClientCallContext(service_parameters=ServiceParametersFactory.create([with_a2a_extensions([TIMING])]))
plain = await ask(client, "go", quiet=True)
timed = await ask(client, "go", quiet=True, context=use_timing)
print("without:", dict(plain.status.message.metadata))
print("with:   ", dict(timed.status.message.metadata))
```

A **required** extension means clients that do not know it are refused. The check must be switched on:

```python
strict_card = make_card("Strict", 9043, extensions=[AgentExtension(uri=TIMING, required=True)])
client = await create_client(await serve(make_app(Timed(), strict_card, validate_required_extensions=True), 9043))
try:
    await ask(client, "go")
except ExtensionSupportRequiredError as e:
    print("refused:", e)
await ask(client, "go", context=use_timing);
```

Put the extension's data in `metadata`, using its URI as the key prefix. Never change the meaning of standard fields.

**Practice:** design a "language" extension that lets the client ask for answers in Hindi.

---

# Part 16: Plugins

Plugins are hooks on the **server** (and client) for logging, metrics and rules, without touching your executor.

| Class | Hooks |
|---|---|
| `ServerPlugin` | Before and after each request |
| `ExecutionPlugin` | Around your executor |
| `TaskObserverPlugin` | After each saved task change |
| `PushPlugin` | Around each webhook call |
| `ClientPlugin` | Before and after each client call |

```python
from a2a import plugins

log = []

class Audit(plugins.TaskObserverPlugin):
    name = "audit"
    async def on_task_event(self, info):
        before = state_name(info.from_state) if info.from_state is not None else "(new)"
        if info.from_state != info.to_state:
            log.append(f"{before} -> {state_name(info.to_state)}")

class Timer(plugins.ExecutionPlugin):
    name = "timer"
    async def before_execution(self, request_context):
        self.start = time.perf_counter()                       # fine for a demo; key by task id for parallel tasks
    async def after_execution(self, request_context, error):
        log.append(f"executor ran {(time.perf_counter() - self.start) * 1000:.0f} ms, error={error}")

class NoSecrets(plugins.ServerPlugin):
    name = "no-secrets"
    async def before_handler_run(self, request):
        if request.method.startswith("send_message") and "password" in get_message_text(request.payload.message).lower():
            raise InvalidParamsError("Please do not send passwords")      # raising rejects the request

class Work(TaskAgent):
    async def run(self, context, updater):
        await updater.start_work()
        await asyncio.sleep(0.05)
        await updater.complete()

app = make_app(Work(), make_card("Plugged", 9044), plugins=plugins.sequential(Audit(), Timer(), NoSecrets()))
client = await create_client(await serve(app, 9044))

await ask(client, "hello", quiet=True)
print(*log, sep="\n")
try:
    await ask(client, "my password is 1234")
except InvalidParamsError as e:
    print("rejected:", e)
```

`plugins.set_global(...)` registers plugins for every handler and client created **afterwards**. Clients have no `plugins=` option in `create_client`, so this is how you add a `ClientPlugin`:

```python
calls = []

class CountCalls(plugins.ClientPlugin):
    async def before_client_request(self, request):
        calls.append(request.method)

plugins.set_global(plugins.sequential(CountCalls()))
counted = await create_client("http://127.0.0.1:9044")
plugins.set_global(plugins.sequential())                       # reset, so later cells are not affected

await ask(counted, "hello", quiet=True)
print(calls)
```

**Interceptor or plugin?** An interceptor belongs to one client. Plugins also cover the server and can be shared by a whole program.

**Practice:** write a plugin that allows each user five requests per minute.

---

# Part 17: Errors

All errors inherit from `A2AError` and look the same on every transport.

| Error | JSON-RPC code | REST status | When |
|---|---|---|---|
| `TaskNotFoundError` | -32001 | 404 | Unknown task, or not yours |
| `TaskNotCancelableError` | -32002 | 400 | Already finished |
| `PushNotificationNotSupportedError` | -32003 | 400 | The card does not offer it |
| `UnsupportedOperationError` | -32004 | 400 | Feature missing, or task finished |
| `ContentTypeNotSupportedError` | -32005 | 400 | Wrong media type |
| `InvalidAgentResponseError` | -32006 | 500 | The executor broke the event rules |
| `ExtendedAgentCardNotConfiguredError` | -32007 | 400 | No extended card |
| `ExtensionSupportRequiredError` | -32008 | 400 | A required extension was not requested |
| `VersionNotSupportedError` | -32009 | 400 | Wrong `A2A-Version` |
| `InvalidParamsError` | -32602 | 400 | Bad input |
| `InternalError` | -32603 | 500 | Anything else |

The client adds `A2AClientError` (network, HTTP errors), `A2AClientTimeoutError` and `AgentCardResolutionError`.

```python
from a2a.client import A2AClientError
from a2a.utils.errors import A2A_ERROR_MAPPING, JSON_RPC_ERROR_CODE_MAP

print(JSON_RPC_ERROR_CODE_MAP[TaskNotFoundError], A2A_ERROR_MAPPING[TaskNotFoundError].http_code)

class Picky(TaskAgent):
    async def run(self, context, updater):
        raise InvalidParamsError("City is missing", data={"field": "city"})       # safe to show to the caller

picky = await create_client(await serve(make_app(Picky(), make_card("Picky", 9045)), 9045))

async def try_it(label, call):
    try:
        await call
        print(f"{label:16s} ok")
    except A2AClientError as e:
        print(f"{label:16s} network: {type(e).__name__}")
    except A2AError as e:
        print(f"{label:16s} agent said: {type(e).__name__}: {e.message}")

await try_it("bad input", ask(picky, "hi", quiet=True))
await try_it("unknown task", picky.get_task(GetTaskRequest(id="nope")))
await try_it("server is gone", create_client("http://127.0.0.1:9999"))
```

## 17.1 Retry safely

Retry only network problems, and only when repeating is harmless.

```python
async def with_retry(make_call, attempts=3, pause=0.1):
    for attempt in range(1, attempts + 1):
        try:
            return await make_call()
        except A2AClientError as e:                                  # not A2AError: the agent's answer will not change
            if attempt == attempts:
                raise
            print(f"attempt {attempt} failed ({type(e).__name__}), waiting {pause:.1f}s")
            await asyncio.sleep(pause + random.random() * 0.05)
            pause *= 2

try:
    await with_retry(lambda: create_client("http://127.0.0.1:9999"))
except A2AClientError:
    print("gave up")
```

Sending a message twice creates **two tasks**, because the SDK does not remove duplicates. Before you repeat a send that timed out, look for the task with `list_tasks`, or have the agent remember `message_id`.

**Practice:** make an agent that remembers `message_id` and returns the first result when the same message arrives again.

---

# Part 18: Saving Tasks in a Database

`InMemoryTaskStore` forgets everything on restart.

## 18.1 SQLite

```python
from sqlalchemy.ext.asyncio import create_async_engine
from a2a.server.tasks import DatabaseTaskStore

DB = "sqlite+aiosqlite:///tasks.db"

class Saver(TaskAgent):
    async def run(self, context, updater):
        await updater.add_artifact([Part(text="saved: " + context.get_user_input())], name="note")
        await updater.complete()

db_url = await serve(make_app(Saver(), make_card("Saver", 9046), task_store=DatabaseTaskStore(create_async_engine(DB))), 9046)
task = await ask(await create_client(db_url), "remember me")
```

## 18.2 It survives a restart

```python
await stop(9046)
db_url = await serve(make_app(Saver(), make_card("Saver", 9046), task_store=DatabaseTaskStore(create_async_engine(DB))), 9046)

client = await create_client(db_url)
old = await client.get_task(GetTaskRequest(id=task.id))
print(get_artifact_text(old.artifacts[0]))
print("tasks in the file:", (await client.list_tasks(ListTasksRequest())).total_size)
```

For Postgres: `uv add "a2a-sdk[postgresql]"` and `postgresql+asyncpg://user:password@host/db`. For MySQL use the `mysql` extra and `mysql+aiomysql://`.

Saved tasks are data, not running work. A task that was WORKING when the server crashed stays WORKING. Decide at startup what to do with those, for example mark them as failed.

## 18.3 Your own store

Implement four methods. Here we wrap the built-in one to add a rule.

```python
from a2a.server.tasks import TaskStore

class ForgetfulStore(TaskStore):
    """Keeps only the newest `limit` tasks."""
    def __init__(self, limit):
        self.inner, self.limit, self.order = InMemoryTaskStore(), limit, []

    async def save(self, task, context):
        if task.id not in self.order:
            self.order.append(task.id)
        await self.inner.save(task, context)
        while len(self.order) > self.limit:
            await self.inner.delete(self.order.pop(0), context)

    async def get(self, task_id, context):   return await self.inner.get(task_id, context)
    async def list(self, params, context):   return await self.inner.list(params, context)
    async def delete(self, task_id, context): await self.inner.delete(task_id, context)

client = await create_client(await serve(make_app(Saver(), make_card("Forgetful", 9047), task_store=ForgetfulStore(2)), 9047))
for i in range(4):
    await ask(client, f"note {i}", quiet=True)
page = await client.list_tasks(ListTasksRequest(include_artifacts=True))
print([get_artifact_text(t.artifacts[0]) for t in page.tasks])
```

(This demo has one user. With several users, keep one list per user.)

## 18.4 Save webhook settings, encrypted

They contain tokens, so encrypt them.

```python
from cryptography.fernet import Fernet
from a2a.server.tasks import DatabasePushNotificationConfigStore

key = Fernet.generate_key()                                    # keep one fixed key in a secret store
engine = create_async_engine("sqlite+aiosqlite:///push.db")
configs = DatabasePushNotificationConfigStore(engine, encryption_key=key)

from a2a.server.context import ServerCallContext
await configs.set_info("task-1", TaskPushNotificationConfig(url="https://example.com/hook", token="top-secret"), ServerCallContext())
print("through the store:", (await configs.get_info("task-1", ServerCallContext()))[0].token)

import sqlite3
row = sqlite3.connect("push.db").execute("SELECT * FROM push_notification_configs").fetchone()
print("visible in the file:", "top-secret" in str(row))
```

Pass it as `push_config_store=` like the in-memory one in 10.2.

## 18.5 Several copies of your server

Behind a load balancer, one copy may run the task while the client asks another. Cluster mode shares tasks **and** live events through the database.

```python
from a2a.server.cluster import DatabaseTaskEventStream, VersionedDatabaseTaskStore

CLUSTER_DB = "sqlite+aiosqlite:///cluster.db"

class Slow(TaskAgent):
    async def run(self, context, updater):
        for i in range(8):
            await updater.start_work(agent_says(updater, f"step {i + 1}"))
            await asyncio.sleep(0.25)
        await updater.complete()

async def replica(port):
    engine = create_async_engine(CLUSTER_DB)
    store, events = VersionedDatabaseTaskStore(engine), DatabaseTaskEventStream(engine)
    await store.initialize()
    await events.initialize()
    return await serve(make_app(Slow(), make_card("Cluster", port), task_store=store, event_stream=events), port)

a = await create_client(await replica(9048), client_config=ClientConfig(streaming=False))
b = await create_client(await replica(9049))

task = await ask(a, "go", quiet=True, return_immediately=True)
print("started on A, watching on B:")
async for event in b.subscribe(SubscribeToTaskRequest(id=task.id)):
    show(event)
```

SQLite is only for this demo. Use Postgres for a real cluster.

## 18.6 After an SDK upgrade

New versions may need new columns. The `a2a-db` command updates your tables. Make a backup first.

```bash
uv run a2a-db --database-url "sqlite+aiosqlite:///tasks.db"
```

**Practice:** on startup, find all tasks that are still WORKING and mark them as FAILED with a friendly message.

---

# Part 19: Tracing with OpenTelemetry

A trace shows one request as it travels through several agents.

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from a2a import plugins
from a2a.plugins.otel import OpenTelemetryPlugin

spans = InMemorySpanExporter()                                 # in production: an OTLP exporter to Jaeger, Grafana, ...
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(spans))
tracing = plugins.sequential(OpenTelemetryPlugin(tracer_provider=provider))

class Traced(TaskAgent):
    async def run(self, context, updater):
        await updater.complete()

url = await serve(make_app(Traced(), make_card("Traced", 9050), plugins=tracing), 9050)

plugins.set_global(tracing)                                    # for the client
client = await create_client(url)
plugins.set_global(plugins.sequential())

await ask(client, "hi", quiet=True)
await asyncio.sleep(0.1)
for s in spans.get_finished_spans():
    print(f"{s.kind.name:7s} {s.name:22s} trace={s.context.trace_id % 10**6:06d}  {dict(list(s.attributes.items())[:2])}")
```

The client and server spans share a trace number: the plugin passes it along in the headers. The plugin is marked experimental. It replaces older built-in tracing, which we switched off in 0.5 to avoid a warning.

**Practice:** let one traced agent call another and check that all spans share one trace.

---

# Part 20: Talking to Old 0.3 Agents

Version 1.0 changed the wire format. The SDK can speak both.

## 20.1 A server for old and new clients

List a second interface and turn on compatibility.

```python
class Compat(TaskAgent):
    async def run(self, context, updater):
        await updater.complete(agent_says(updater, "hello " + context.get_user_input()))

compat_card = make_card("Compat", 9051)
compat_card.supported_interfaces.append(
    AgentInterface(url="http://127.0.0.1:9051/", protocol_binding="JSONRPC", protocol_version="0.3"))

handler = DefaultRequestHandler(Compat(), InMemoryTaskStore(), compat_card)
app = Starlette(routes=create_agent_card_routes(compat_card) + create_jsonrpc_routes(handler, "/", enable_v0_3_compat=True))
compat_url = await serve(app, 9051)

old_style = {"jsonrpc": "2.0", "id": 1, "method": "message/send", "params": {"message": {
    "kind": "message", "messageId": "m1", "role": "user", "parts": [{"kind": "text", "text": "old client"}]}}}
async with httpx.AsyncClient() as http:
    result = (await http.post(compat_url + "/", json=old_style)).json()["result"]
print("old client gets:", result["kind"], result["status"]["state"], result["status"]["message"]["parts"])

print("new client gets:")
await ask(await create_client(compat_url), "new client");
```

## 20.2 A client for old agents

Nothing to do. The client reads the version on the card and translates.

```python
old_agent_card = make_card("OldAgent", 9051)
old_agent_card.supported_interfaces[0].protocol_version = "0.3"
await ask(await create_client(old_agent_card), "from a 1.0 client using the 0.3 protocol");
```

**Practice:** compare the JSON of one task in both versions and list the differences.

---
# Part 21: Real AI Agents, LangChain and LangGraph

*Needs the extra packages and an API key from 0.3.* A2A does not care what is inside an agent. The executor is the adapter.

## 21.1 Choose a model

Change only `PROVIDER`.

```python
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model

load_dotenv()
PROVIDER = "openai"   # openai | google | anthropic | groq | ollama

MODEL, KEY = {
    "openai":    ("openai:gpt-6-luna",                  "OPENAI_API_KEY"),
    "google":    ("google_genai:gemini-3.5-flash-lite", "GOOGLE_API_KEY"),
    "anthropic": ("anthropic:claude-haiku-5-5",         "ANTHROPIC_API_KEY"),
    "groq":      ("groq:openai/gpt-oss-20b",            "GROQ_API_KEY"),
    "ollama":    ("ollama:qwen3:8b",                    None),
}[PROVIDER]
if KEY and not os.getenv(KEY):
    raise RuntimeError(f"{KEY} is not set. Add it to .env, then restart the kernel.")

llm = init_chat_model(MODEL)
print((await llm.ainvoke("Reply with exactly: setup works")).text)
```

## 21.2 A LangChain agent as an A2A agent

Tokens become artifact pieces, tool calls become status updates, and the A2A context becomes the memory thread.

```python
from langchain.agents import create_agent
from langchain.messages import AIMessageChunk, ToolMessage as ToolResult
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver

class LangChainExecutor(TaskAgent):
    def __init__(self, agent):
        self.agent = agent

    async def run(self, context, updater):
        user = context.call_context.user.user_name or "anonymous"
        config = {"configurable": {"thread_id": f"{user}:{context.context_id}"}}       # user first: see 7.1
        question = {"messages": [{"role": "user", "content": context.get_user_input()}]}
        artifact_id, started = str(uuid.uuid4()), False

        await updater.start_work()
        try:
            async for chunk in self.agent.astream(question, config, stream_mode="messages", version="v2"):
                token, _ = chunk["data"]
                if isinstance(token, ToolResult):
                    await updater.start_work(agent_says(updater, f"used {token.name}"))
                elif isinstance(token, AIMessageChunk) and token.text:
                    await updater.add_artifact([Part(text=token.text)], artifact_id=artifact_id, name="answer", append=started)
                    started = True
        except Exception:
            await updater.failed(agent_says(updater, "The assistant is not available right now."))
        else:
            await updater.complete()

@tool
def exchange_rate(currency: str) -> str:
    """Get the exchange rate from a currency to Indian rupees."""
    return f"1 {currency} = {({'USD': 88.0, 'EUR': 95.5}).get(currency.upper(), 1.0)} INR"

money_agent = create_agent(llm, tools=[exchange_rate], checkpointer=InMemorySaver(),
                           system_prompt="You convert currencies using exchange_rate. Answer in one sentence.")
money_card = make_card("Currency", 9060, "Converts currencies to Indian rupees", skills=[
    AgentSkill(id="convert", name="Convert", description="Convert an amount to rupees", tags=["currency", "money"], examples=["20 USD in rupees"])])

money_url = await serve(make_app(LangChainExecutor(money_agent), money_card), 9060)
client = await create_client(money_url, client_config=ClientConfig(httpx_client=httpx.AsyncClient(timeout=60)))   # models can be slow, see 5.6

async for event in client.send_message(request("How much is 20 USD in rupees?")):
    if event.HasField("artifact_update"):
        print(get_artifact_text(event.artifact_update.artifact), end="", flush=True)
    elif event.HasField("task"):
        conversation = event.task.context_id
print()

task = await ask(client, "And 50?", context_id=conversation, quiet=True)               # it remembers the currency
print(get_artifact_text(task.artifacts[0], ""))
```

## 21.3 A LangGraph interrupt becomes input-required

This one needs no model. A graph that pauses with `interrupt()` fits A2A exactly.

```python
from langgraph.graph import START, StateGraph
from langgraph.types import Command, interrupt
from typing_extensions import TypedDict

class Expense(TypedDict):
    amount: int
    result: str

def review(state: Expense):
    if state["amount"] > 1000:
        answer = interrupt(f"Approve {state['amount']} rupees? (yes/no)")
        if answer.strip().lower() != "yes":
            return {"result": "declined"}
    return {"result": f"paid {state['amount']}"}

graph = StateGraph(Expense).add_node(review).add_edge(START, "review").compile(checkpointer=InMemorySaver())

class LangGraphExecutor(TaskAgent):
    async def run(self, context, updater):
        config = {"configurable": {"thread_id": context.task_id}}              # one graph run per A2A task
        if context.current_task is None:
            payload = {"amount": int(context.get_user_input())}
        else:
            payload = Command(resume=context.get_user_input())                 # the user's answer
        out = await graph.ainvoke(payload, config, version="v2")
        if out.interrupts:
            await updater.requires_input(agent_says(updater, out.interrupts[0].value))
        else:
            await updater.complete(agent_says(updater, out.value["result"]))

client = await create_client(await serve(make_app(LangGraphExecutor(), make_card("Expenses", 9061)), 9061))
await ask(client, "200")
task = await ask(client, "5000")
await ask(client, "yes", task_id=task.id);
```

## 21.4 Remote A2A agents as tools

A model reads the cards and decides whom to call. It does not know the agents are remote.

```python
async def as_tool(url):
    """Turn any A2A agent into a LangChain tool."""
    async with httpx.AsyncClient() as http:
        card = await A2ACardResolver(http, url).get_agent_card()
    remote = await create_client(card, client_config=ClientConfig(httpx_client=httpx.AsyncClient(timeout=60)))
    skills = "; ".join(f"{s.name}: {s.description}" for s in card.skills)

    @tool(f"ask_{card.name.lower().replace(' ', '_')}", description=f"{card.description}. Skills: {skills}")
    async def call(question: str) -> str:
        try:
            result = await ask(remote, question, quiet=True)
        except A2AError as e:
            return f"The agent could not help: {e}"
        if isinstance(result, Message):
            return get_message_text(result)
        texts = [get_artifact_text(a, "") for a in result.artifacts] or [get_message_text(result.status.message)]
        return "\n".join(texts)
    return call

class City(TaskAgent):
    async def run(self, context, updater):
        await updater.add_artifact([Part(text="Mumbai: 31 degrees, light rain")], name="weather")
        await updater.complete()

city_url = await serve(make_app(City(), make_card("Weather", 9062, "Reports the weather in Indian cities")), 9062)

remote_tools = [await as_tool(money_url), await as_tool(city_url)]
print([t.name for t in remote_tools])

concierge = create_agent(llm, tools=remote_tools, system_prompt="Use the tools to answer. Be brief.")
out = await concierge.ainvoke({"messages": [{"role": "user", "content": "What is the weather in Mumbai, and how much is 20 USD in rupees?"}]})
for m in out["messages"]:
    for call in getattr(m, "tool_calls", None) or []:
        print("[calls]", call["name"], call["args"])
print(out["messages"][-1].text)
```

Card texts go into your model's prompt. Only connect to agents you trust, and prefer signed cards.

**Practice:** wrap one of the agents from your LangChain or LangGraph notebook with `LangChainExecutor`.

---

# Part 22: Many Agents Working Together

Three small specialists:

```python
class Specialist(TaskAgent):
    def __init__(self, reply, seconds=0.3):
        self.reply, self.seconds = reply, seconds
    async def run(self, context, updater):
        await updater.start_work()
        await asyncio.sleep(self.seconds)
        await updater.add_artifact([Part(text=self.reply.format(context.get_user_input()))], name="answer")
        await updater.complete()

def specialist_card(name, port, tag):
    return make_card(name, port, f"Knows about {tag}", skills=[AgentSkill(id=tag, name=tag, description=f"Answers {tag} questions", tags=[tag])])

urls = [
    await serve(make_app(Specialist("Flight to {}: 5,400 INR"), specialist_card("Flights", 9063, "flight")), 9063),
    await serve(make_app(Specialist("Hotel in {}: 3,000 INR a night"), specialist_card("Hotels", 9064, "hotel")), 9064),
    await serve(make_app(Specialist("{}: sunny, 29 degrees"), specialist_card("Weather", 9065, "weather")), 9065),
]
```

## 22.1 A registry: find agents by skill

```python
class Registry:
    def __init__(self):
        self.agents = {}                                              # name -> (card, client)

    async def add(self, url):
        async with httpx.AsyncClient() as http:
            card = await A2ACardResolver(http, url).get_agent_card()
        self.agents[card.name] = (card, await create_client(card))

    def find(self, tag):
        return [name for name, (card, _) in self.agents.items() if any(tag in s.tags for s in card.skills)]

    async def text(self, name, question, **ids):
        result = await ask(self.agents[name][1], question, quiet=True, **ids)
        return get_message_text(result) if isinstance(result, Message) else "\n".join(get_artifact_text(a) for a in result.artifacts)

registry = Registry()
results = await asyncio.gather(*(registry.add(u) for u in urls + ["http://127.0.0.1:9998"]), return_exceptions=True)
print("online:", list(registry.agents), "| failed:", sum(isinstance(r, Exception) for r in results))
print("who knows hotels?", registry.find("hotel"))
```

## 22.2 In parallel, or one after another

```python
start = time.perf_counter()
answers = await asyncio.gather(*(registry.text(name, "Goa") for name in registry.agents))
print(*answers, sep="\n")
print(f"{time.perf_counter() - start:.1f}s for {0.3 * len(answers):.1f}s of work")
```

```python
weather = await registry.text("Weather", "Goa")                       # the second step needs the first answer
if "sunny" in weather:
    print(await registry.text("Hotels", "Goa beach"))
```

## 22.3 An agent that calls other agents

To its callers it looks like one agent. If a specialist fails, the rest still work.

```python
class TripPlanner(TaskAgent):
    def __init__(self, registry):
        self.registry = registry

    async def run(self, context, updater):
        city = context.get_user_input()
        failed = []

        async def one(name):
            try:
                text = await asyncio.wait_for(self.registry.text(name, city), timeout=5)
                await updater.add_artifact([Part(text=text)], name=name)          # each result as soon as it is ready
            except (A2AError, TimeoutError):
                failed.append(name)

        await updater.start_work(agent_says(updater, f"asking {len(self.registry.agents)} agents"))
        await asyncio.gather(*(one(n) for n in self.registry.agents))
        await updater.complete(agent_says(updater, "all done" if not failed else f"done, but no answer from: {', '.join(failed)}"))

planner = await create_client(await serve(make_app(TripPlanner(registry), make_card("TripPlanner", 9066)), 9066))
await ask(planner, "Goa")

await stop(9064)                                                      # the hotel agent goes down
print("--- hotels are offline ---")
await ask(planner, "Goa");
```

## 22.4 Design advice

| Advice | Why |
|---|---|
| One clear skill per agent | Easier to choose and to test |
| Set a timeout on every remote call | One slow agent must not stop everything |
| Limit how deep agents may call each other | Two agents can call each other forever |
| Pass the caller's identity on, with fewer rights | A coordinator should not lend out its own power |
| Pass questions up to the user | Part 25 shows how |

A simple way to limit depth is a counter in the request metadata:

```python
MAX_DEPTH = 3

class Hop(TaskAgent):
    """Two of these call each other in a circle."""
    def __init__(self, next_url):
        self.next_url = next_url
    async def run(self, context, updater):
        depth = int(context.metadata.get("depth", 0))
        if depth >= MAX_DEPTH:
            await updater.reject(agent_says(updater, f"stopped at depth {depth}"))
            return
        result = await ask(await create_client(self.next_url), "next", quiet=True, metadata={"depth": depth + 1})
        await updater.complete(agent_says(updater, f"{depth} > {get_message_text(result.status.message)}"))

await serve(make_app(Hop("http://127.0.0.1:9068"), make_card("Hop1", 9067)), 9067)
await serve(make_app(Hop("http://127.0.0.1:9067"), make_card("Hop2", 9068)), 9068)
task = await ask(await create_client("http://127.0.0.1:9067"), "start", quiet=True)
print(get_message_text(task.status.message))
```

**Practice:** add a "cheapest" agent that receives the other answers as a data part and picks the best offer.

---

# Part 23: Testing

## 23.1 Test the executor alone (no server)

Give it a queue that only records.

```python
from a2a.server.context import ServerCallContext

class RecordingQueue(EventQueue):
    def __init__(self):
        self.events = []
    async def enqueue_event(self, event):
        self.events.append(event)

async def run_executor(executor, text, task=None):
    message = new_text_message(text, role=Role.ROLE_USER, task_id=task.id if task else None, context_id=task.context_id if task else None)
    context = RequestContext(ServerCallContext(), SendMessageRequest(message=message), task=task)
    queue = RecordingQueue()
    await executor.execute(context, queue)
    return queue.events

class Upper(TaskAgent):
    async def run(self, context, updater):
        await updater.add_artifact([Part(text=context.get_user_input().upper())], name="upper")
        await updater.complete()

events = await run_executor(Upper(), "hello")
assert [type(e).__name__ for e in events] == ["Task", "TaskArtifactUpdateEvent", "TaskStatusUpdateEvent"]
assert get_artifact_text(events[1].artifact) == "HELLO"
assert events[-1].status.state == TaskState.TASK_STATE_COMPLETED
print("executor test passed")
```

## 23.2 Test everything, without opening a port

httpx can call the app directly in memory.

```python
@asynccontextmanager
async def test_client(app, card):
    async with httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://test") as http:
        yield await create_client(card, client_config=ClientConfig(httpx_client=http))

card = make_card("Upper", 1)
async with test_client(make_app(Upper(), card), card) as client:
    task = await ask(client, "in memory", quiet=True)
    assert get_artifact_text(task.artifacts[0]) == "IN MEMORY"
    try:
        await client.get_task(GetTaskRequest(id="nope"))
        raise AssertionError("should have failed")
    except TaskNotFoundError:
        pass
print("end-to-end test passed")
```

(In-memory calls deliver a stream all at once, so test timing with a real server.)

## 23.3 Test any agent against its own card

Useful for agents written by others.

```python
async def check_agent(url):
    async with httpx.AsyncClient() as http:
        card = await A2ACardResolver(http, url).get_agent_card()
    problems = []
    if not card.skills: problems.append("no skills")
    for s in card.skills:
        if len(s.description) < 10: problems.append(f"skill {s.id}: description is too short")
        if not s.examples:          problems.append(f"skill {s.id}: no examples")
    if not card.security_requirements: problems.append("no login required")
    if card.capabilities.streaming:
        kinds = [e.WhichOneof("payload") async for e in (await create_client(card)).send_message(request("ping"))]
        if kinds[0] not in ("task", "message"): problems.append("the first event must be a task or a message")
    return problems or ["looks good"]

url = await serve(make_app(Upper(), make_card("Upper", 9069)), 9069)
print(*await check_agent(url), sep="\n")
```

In a project, put tests in `tests/`, add `uv add --dev pytest pytest-asyncio`, and run `uv run pytest`.

**Practice:** test both turns of `TableBooker` from Part 7 with `run_executor`.

---

# Part 24: Going to Production

## 24.1 A complete server file

```python
from pathlib import Path

Path("server.py").write_text('''
import logging, os
from contextlib import asynccontextmanager

import uvicorn
from sqlalchemy.ext.asyncio import create_async_engine
from starlette.applications import Starlette
from starlette.responses import JSONResponse
from starlette.routing import Route

from a2a.helpers import new_task_from_user_message
from a2a.server.agent_execution import AgentExecutor
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.routes import create_agent_card_routes, create_jsonrpc_routes
from a2a.server.tasks import DatabaseTaskStore, TaskUpdater
from a2a.types import AgentCapabilities, AgentCard, AgentInterface, AgentSkill, Part

PORT = int(os.getenv("PORT", "9070"))
PUBLIC_URL = os.getenv("PUBLIC_URL", f"http://127.0.0.1:{PORT}/")        # what clients use, not what you bind to
DATABASE_URL = os.getenv("DATABASE_URL", "sqlite+aiosqlite:///production.db")
log = logging.getLogger("reverser")

card = AgentCard(
    name="Reverser", description="Reverses text", version="1.0.0",
    supported_interfaces=[AgentInterface(url=PUBLIC_URL, protocol_binding="JSONRPC", protocol_version="1.0")],
    capabilities=AgentCapabilities(streaming=True),
    default_input_modes=["text/plain"], default_output_modes=["text/plain"],
    skills=[AgentSkill(id="reverse", name="Reverse", description="Reverses any text", tags=["text"], examples=["hello"])],
)


class Reverser(AgentExecutor):
    async def execute(self, context, event_queue):
        if context.current_task is None:
            await event_queue.enqueue_event(new_task_from_user_message(context.message))
        updater = TaskUpdater(event_queue, context.task_id, context.context_id)
        try:
            await updater.add_artifact([Part(text=context.get_user_input()[::-1])], name="result")
            await updater.complete()
        except Exception:
            log.exception("task %s failed", context.task_id)
            await updater.failed(updater.new_agent_message([Part(text="Internal problem, please try again.")]))

    async def cancel(self, context, event_queue):
        await TaskUpdater(event_queue, context.task_id, context.context_id).cancel()


engine = create_async_engine(DATABASE_URL)
handler = DefaultRequestHandler(
    Reverser(), DatabaseTaskStore(engine), card,
    interrupted_task_timeout=3600,          # free memory held by tasks that wait for an answer
    validate_input_modes=True,
)


@asynccontextmanager
async def lifespan(app):
    yield
    await handler.aclose()                  # stop running tasks cleanly
    await engine.dispose()


async def health(request):
    return JSONResponse({"ok": True})


app = Starlette(
    routes=[Route("/health", health), *create_agent_card_routes(card, cache_control="public, max-age=300"), *create_jsonrpc_routes(handler, "/")],
    lifespan=lifespan,
)

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    uvicorn.run(app, host=os.getenv("HOST", "127.0.0.1"), port=PORT)
''', encoding="utf-8")
print("written")
```

## 24.2 Run it as a separate program

In a terminal it is `uv run python server.py`. Here we start it from the notebook to try it:

```python
import sys

process = await asyncio.create_subprocess_exec(sys.executable, "server.py", stdout=asyncio.subprocess.DEVNULL, stderr=asyncio.subprocess.DEVNULL)
try:
    async with httpx.AsyncClient() as http:
        for _ in range(100):                                          # wait until it answers
            try:
                print((await http.get("http://127.0.0.1:9070/health")).json())
                break
            except httpx.TransportError:
                await asyncio.sleep(0.2)
    await ask(await create_client("http://127.0.0.1:9070"), "a separate process")
finally:
    process.terminate()
    await process.wait()
```

On Windows, Jupyter may not allow subprocesses (`NotImplementedError`). Use a terminal instead.

## 24.3 Checklist

| Area | Do |
|---|---|
| Address | `PUBLIC_URL` on the card is the address clients can reach |
| HTTPS | Terminate TLS at your proxy or load balancer |
| Streaming | Turn off response buffering in the proxy, and raise its idle timeout |
| Login | Enforce it in middleware (Part 12) |
| Webhooks | Use the URL validator (10.4) |
| Storage | Postgres, and cluster mode for more than one copy (18.5) |
| Shutdown | Call `handler.aclose()` |
| Limits | Request size, requests per user, longest task time |
| Watching | Traces (Part 19) and logs with task ids |
| Upgrades | Pin the version, read the release notes, run `a2a-db` |

**Practice:** add the login from Part 12 to `server.py`.

---

# Part 25: Capstone, Event Planning Desk

A coordinator plans a party with two private specialists. It shows discovery, login passed along, a specialist's question **passed up** to the user, approval, structured data, streaming, a database and a webhook. *Needs 0.5, 0.6, and the cells of 10.1, 10.2, 12.1, 12.2 and 12.3.*

```text
 user  <-->  Desk (9080)  --->  Venue agent    (9081)  may ask "How many guests?"
                          --->  Catering agent (9082)  takes and returns data
```

## 25.1 The specialists

```python
class Venue(TaskAgent):
    async def run(self, context, updater):
        if context.current_task is None:
            await updater.requires_input(agent_says(updater, "How many guests?"))
            return
        answer = context.get_user_input().strip()
        if not answer.isdigit() or not 1 <= int(answer) <= 500:
            await updater.requires_input(agent_says(updater, "Please give a number from 1 to 500. How many guests?"))
            return
        guests = int(answer)
        await updater.add_artifact([new_data_part({"hall": "Garden Hall", "guests": guests, "price": 5000 + 100 * guests})], name="venue")
        await updater.complete()

class Catering(TaskAgent):
    async def run(self, context, updater):
        order = get_data_parts(context.message.parts)[0]
        await updater.start_work(agent_says(updater, "choosing a menu"))
        await asyncio.sleep(0.2)
        await updater.add_artifact([new_data_part({"menu": "South Indian buffet", "price": 350 * order["guests"]})], name="catering")
        await updater.complete()

async def start_specialist(executor, name, port, tag):
    card = secure_card(name, port)
    card.skills[0].tags.append(tag)
    return await serve(secure(make_app(executor, card)), port)

specialist_urls = [
    await start_specialist(Venue(), "Venue", 9081, "venue"),
    await start_specialist(Catering(), "Catering", 9082, "catering"),
]
```

## 25.2 The coordinator

```python
class Desk(TaskAgent):
    def __init__(self, urls):
        self.urls = urls
        self.plans = {}                                               # task id -> progress (use a database in production)

    async def connect(self, tag, user):
        """Find a specialist by skill and act for this user, with a short-lived token."""
        async with httpx.AsyncClient() as http:
            for url in self.urls:
                card = await A2ACardResolver(http, url).get_agent_card()
                if any(tag in s.tags for s in card.skills):
                    return await create_client(card, interceptors=[AuthInterceptor(TokenFor(make_token(user, minutes=1)))])
        raise UnsupportedOperationError(f"No {tag} agent is available")

    async def run(self, context, updater):
        user = context.call_context.user.user_name
        plan = self.plans.setdefault(context.task_id, {"stage": "venue", "event": context.get_user_input(), "remote": {}})

        if plan["stage"] == "venue":
            await updater.start_work(agent_says(updater, "talking to the venue"))
            venue = await self.connect("venue", user)
            result = await ask(venue, context.get_user_input(), quiet=True, **plan["remote"])
            if result.status.state == TaskState.TASK_STATE_INPUT_REQUIRED:
                plan["remote"] = {"task_id": result.id, "context_id": result.context_id}       # continue here next time
                await updater.requires_input(agent_says(updater, get_message_text(result.status.message)))
                return
            plan["venue"] = get_data_parts(result.artifacts[0].parts)[0]

            await updater.start_work(agent_says(updater, "talking to the caterer"))
            catering = await self.connect("catering", user)
            result = await ask(catering, new_data_message({"guests": plan["venue"]["guests"]}, role=Role.ROLE_USER), quiet=True)
            plan["catering"] = get_data_parts(result.artifacts[0].parts)[0]

            plan["total"] = int(plan["venue"]["price"] + plan["catering"]["price"])
            if plan["total"] > 20000:
                plan["stage"] = "approval"
                await updater.requires_input(agent_says(updater, f"The total is {plan['total']:,} INR. Approve? (yes/no)"))
                return
        elif context.get_user_input().strip().lower() != "yes":
            del self.plans[context.task_id]
            await updater.reject(agent_says(updater, "Nothing was booked."))
            return

        summary = f"{plan['event']}\n- {plan['venue']['hall']} for {plan['venue']['guests']:.0f} guests\n- {plan['catering']['menu']}\n- Total: {plan['total']:,} INR"
        await updater.add_artifact([Part(text=summary), new_data_part({"total": plan["total"]})], name="event-plan")
        del self.plans[context.task_id]
        await updater.complete(agent_says(updater, "Your event is booked."))
```

## 25.3 Start the desk

```python
from sqlalchemy.ext.asyncio import create_async_engine
from a2a.server.tasks import DatabaseTaskStore

desk_card = secure_card("EventDesk", 9080, push_notifications=True)
desk_card.skills[0].examples.append("Birthday party in Pune")
desk = Desk(specialist_urls)
desk_url = await serve(secure(push_app(desk, desk_card, task_store=DatabaseTaskStore(create_async_engine("sqlite+aiosqlite:///desk.db")))), 9080)
```

## 25.4 Use it

```python
async def plan(user, event, answers, **options):
    print(f"\n=== {user}: {event}")
    client = await login(desk_url, user)
    task = await ask(client, event, **options)
    for answer in answers:
        print("  YOU      |", answer)
        task = await ask(client, answer, task_id=task.id, context_id=task.context_id)
    return task

small = await plan("asha", "Team lunch", ["20"])                                  # 14,000: no approval needed
big = await plan("asha", "Birthday party", ["lots", "50", "yes"])                 # a bad answer, then approval
stopped = await plan("ravi", "Wedding", ["200", "no"])
print("\n" + get_artifact_text(big.artifacts[0]))
```

```python
assert state_name(small.status.state) == "COMPLETED" and get_data_parts(small.artifacts[0].parts)[0]["total"] == 14000
assert state_name(big.status.state) == "COMPLETED" and get_data_parts(big.artifacts[0].parts)[0]["total"] == 27500
assert state_name(stopped.status.state) == "REJECTED"

ravi = await login(desk_url, "ravi")
assert (await ravi.list_tasks(ListTasksRequest(context_id=big.context_id))).total_size == 0       # ravi cannot see asha's plan

received.clear()
hook = TaskPushNotificationConfig(url=hook_url, token="my-secret")
await plan("asha", "Dinner", ["10"], task_push_notification_config=hook)
await asyncio.sleep(0.3)
print("the webhook saw:", [state_name(e.status_update.status.state) for e in received if e.HasField("status_update")])
print("all checks passed")
```

**Extend it:** let a model write the summary (Part 21), run both specialists in parallel, trace the whole request (Part 19), and save `self.plans` in a database so a restart loses nothing.

When you are finished, stop every server:

```python
for port in list(_running):
    await stop(port)
print("all stopped")
```

---

# Old API (0.3) to New API (1.x)

| You see | Use now |
|---|---|
| `A2AStarletteApplication(...)`, `A2AFastAPIApplication(...)` | `Starlette(routes=create_agent_card_routes(...) + create_jsonrpc_routes(...))` |
| `DefaultRequestHandler(agent_executor, task_store)` | The same, plus `agent_card` |
| `A2AClient(httpx_client, card)` | `await create_client(url_or_card)` |
| `ClientFactory(config).create(card)` | Still works; `create_client` is shorter |
| `Part(root=TextPart(text="hi"))`, `part.root.text` | `Part(text="hi")`, `part.text` |
| `FilePart(file=FileWithBytes(...))`, `FileWithUri` | `Part(raw=...)`, `Part(url=...)` |
| `DataPart(data={...})` | `new_data_part({...})` |
| `mime_type`, `name` on files | `media_type`, `filename` |
| `TaskState.completed`, `Role.user` | `TaskState.TASK_STATE_COMPLETED`, `Role.ROLE_USER` |
| `AgentCard(url=...)` | `AgentCard(supported_interfaces=[AgentInterface(...)])` |
| `supports_authenticated_extended_card` | `capabilities.extended_agent_card` |
| `blocking=False` | `return_immediately=True` |
| `TaskStatusUpdateEvent(final=True)` | No `final`; the state says it |
| `new_agent_text_message` | `new_text_message` from `a2a.helpers` |
| `new_task(message)` | `new_task_from_user_message(message)` |
| `event.model_dump()` | `MessageToDict(event)` |
| Reading `(task, update)` tuples from `send_message` | `event.HasField("task")`, `"status_update"`, ... |
| `message/send`, `tasks/get` on the wire | `SendMessage`, `GetTask` |
| `/.well-known/agent.json` | `/.well-known/agent-card.json` |

# Troubleshooting

| Problem | Fix |
|---|---|
| `ImportError` for a class from a tutorial | The tutorial is for 0.3. See the table above |
| `ModuleNotFoundError: starlette` or `sqlalchemy` | An extra is missing. Repeat the `uv add` from 0.3 |
| The cell never finishes | A blocking call froze the servers. Use `await` versions |
| `A2A version '0.3' is not supported` | Add the header `A2A-Version: 1.0`, or turn on compatibility (20.1) |
| `Agent should enqueue Task before ...` | Send the `Task` first (4.1) |
| `Received Message object in task mode` | In a task, put text in a status update |
| The task stays WORKING | The executor returned without `complete()` or another final state |
| `Task ... is in terminal state` | Start a new task with the same `context_id` |
| `no compatible transports found` | Client and card share no binding (11.6) |
| The client times out | Raise the httpx timeout (5.6), stream, or poll |
| The client calls the wrong address | It uses the `url` on the **card**. Correct that |
| `Port ... is used by another program` | Change the port in `serve(...)` **and** `make_card(...)` |
| Numbers come back as `3.0` | Normal for data parts. Use `int(...)` |
| `AttributeError` when setting a field | Use `CopyFrom`, `append` or `extend` (2.6) |
| Calls to 127.0.0.1 fail on a company network | Set `NO_PROXY=127.0.0.1,localhost` before starting Jupyter |
| `NameError` | An earlier cell has not run. Use Run All Above |

# Practice Plan

| Session | Parts | You can now |
|---|---|---|
| 1 | 0 to 3 | Build an agent, publish its card and call it |
| 2 | 4 to 6 | Write correct executors and stream results |
| 3 | 7 to 9 | Hold conversations, run long jobs, handle files |
| 4 | 10 to 12 | Use webhooks and all transports, and secure an agent |
| 5 | 13 to 17 | Sign cards, extend the protocol, handle errors |
| 6 | 18 to 20 | Save, trace and support old clients |
| 7 | 21 to 23 | Connect AI agents, combine them, test them |
| 8 | 24 and 25 | Prepare for production and finish the capstone |

For each part: run the cells, change one thing and predict the result first, then do the practice task without looking back.

# Cheat Sheet

```python
# Card         AgentCard(name, description, version, supported_interfaces=[AgentInterface(...)], capabilities, skills=[AgentSkill(...)])
# Executor     class X(AgentExecutor): async def execute(self, context, event_queue); async def cancel(...)
# Quick reply  await event_queue.enqueue_event(new_text_message("hi", context_id=context.context_id))
# Task start   await event_queue.enqueue_event(new_task_from_user_message(context.message))
# Task update  u = TaskUpdater(event_queue, context.task_id, context.context_id)
#              u.start_work()  u.add_artifact([Part(text="...")], name="x")  u.complete()  u.failed()  u.requires_input(msg)
# Server       handler = DefaultRequestHandler(X(), InMemoryTaskStore(), card)
#              app = Starlette(routes=create_agent_card_routes(card) + create_jsonrpc_routes(handler, "/"))
# Client       client = await create_client("http://...")
# Send         async for e in client.send_message(SendMessageRequest(message=new_text_message("hi", role=Role.ROLE_USER)))
# Read event   e.WhichOneof("payload")  ->  message | task | status_update | artifact_update
# Continue     same context_id = same conversation;   same task_id = answer to a question
# Tasks        client.get_task  list_tasks  cancel_task  subscribe
# Background   SendMessageConfiguration(return_immediately=True)
# Webhook      push_config_store + push_sender on the server; TaskPushNotificationConfig(url, token) from the client
# Login        AuthenticationMiddleware on the server; AuthInterceptor(credential_service) on the client
# Database     DatabaseTaskStore(create_async_engine("sqlite+aiosqlite:///tasks.db"))
```

**Official docs:** https://a2a-protocol.org and https://github.com/a2aproject/a2a-python
