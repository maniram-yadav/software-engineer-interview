# FastAPI Complete Practice Notebook

Copy each Python block into its own Jupyter cell and run them **in order, top to bottom**. Written for **FastAPI 0.168 / Pydantic 2.14** on Python 3.12 (December 2026).

**How to read the blocks**

| Block | Where it goes |
|---|---|
| `bash` | Your terminal |
| `python` | A notebook cell |
| `python` starting with `# OPTIONAL` | A notebook cell that needs something extra, such as an API key. Skip it freely; nothing later depends on it |

After a kernel restart, run cells 0.5 and 0.6 first. After that you can jump to any part. Inside a part, run the cells in order.

**No API key, database server or Docker is needed.**

## Contents

| Part | Topic | Part | Topic |
|---|---|---|---|
| 0 | Setup with uv | 15 | WebSockets |
| 1 | Your first API | 16 | Startup, shutdown and shared resources |
| 2 | Path parameters | 17 | Settings |
| 3 | Query parameters | 18 | Databases |
| 4 | Request body | 19 | Security |
| 5 | Pydantic models in depth | 20 | Bigger apps: routers and versions |
| 6 | Headers and cookies | 21 | The documentation page |
| 7 | Forms and files | 22 | HTML pages and frontends |
| 8 | Responses | 23 | Testing |
| 9 | Errors | 24 | Limits and performance |
| 10 | Dependencies | 25 | Logging and monitoring |
| 11 | `async def` or `def`? | 26 | Serving AI models |
| 12 | Middleware | 27 | Going to production |
| 13 | Background tasks | 28 | Capstone: a team task API |
| 14 | Streaming | | |

After those: old-to-new map, troubleshooting, a practice plan and a cheat sheet.

## The big picture

```text
request -> middleware -> router -> dependencies -> validation -> your function -> response model -> middleware -> response
```

| Piece | Job |
|---|---|
| **FastAPI** | Routing, validation, documentation, dependency injection |
| **Pydantic** | Checks and converts data, using type hints |
| **Starlette** | The web toolkit underneath: requests, responses, WebSockets |
| **Uvicorn** | The server program that runs your app |

The one big idea: **you write normal Python type hints, and FastAPI uses them to read, check, convert and document your data.**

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
uv init fastapi-practice --python 3.12
cd fastapi-practice
```

FastAPI now needs Python 3.11 or newer.

## 0.3 Install the dependencies

```bash
uv add "fastapi[standard]" sqlmodel "sqlalchemy[asyncio]" aiosqlite pyjwt "pwdlib[argon2]" itsdangerous websockets
uv add --dev jupyterlab ipykernel pytest
```

| Package | Used in |
|---|---|
| `fastapi[standard]` | Everything. It also installs `uvicorn`, `pydantic`, `httpx2`, `jinja2`, `python-multipart`, `email-validator`, `pydantic-settings`, OpenTelemetry and the `fastapi` command |
| `sqlmodel` | SQL databases (Part 18) |
| `sqlalchemy[asyncio]`, `aiosqlite` | The async database example (18.6) |
| `pyjwt` | Login tokens (Part 19) |
| `pwdlib[argon2]` | Password hashing (Part 19) |
| `itsdangerous` | Signed session cookies (12.5) |
| `websockets` | A WebSocket client (15.4) |
| `jupyterlab`, `ipykernel` | The notebook itself |
| `pytest` | Testing (Part 23) |

**Optional, only for 26.3 (a real AI model):**

```bash
uv add langchain langchain-openai        # or langchain-google-genai, langchain-anthropic, langchain-groq, langchain-ollama
```

## 0.4 Start Jupyter

```bash
uv run jupyter lab
```

In VS Code instead: open the folder, create a `.ipynb` file and choose the `.venv` interpreter as the kernel.

## 0.5 Imports (run this first, every time)

```python
import asyncio, hashlib, hmac, json, os, secrets, socket, subprocess, sys, threading, time, uuid
from collections.abc import AsyncIterable, AsyncIterator, Iterable
from contextlib import asynccontextmanager, contextmanager
from datetime import date, datetime, timedelta, timezone
from enum import Enum
from importlib.metadata import version
from pathlib import Path as FilePath            # FastAPI also has something called Path
from typing import Annotated, Any, Literal
from urllib.parse import urlencode

import httpx2, uvicorn
from fastapi import (
    APIRouter, BackgroundTasks, Body, Cookie, Depends, FastAPI, File, Form, Header, HTTPException, Path, Query,
    Request, Response, Security, UploadFile, WebSocket, WebSocketDisconnect, WebSocketException, status,
)
from fastapi.responses import FileResponse, HTMLResponse, JSONResponse, PlainTextResponse, RedirectResponse, StreamingResponse
from fastapi.testclient import TestClient
from pydantic import AfterValidator, BaseModel, BeforeValidator, ConfigDict, EmailStr, Field, HttpUrl, computed_field, field_validator, model_validator

for p in ("fastapi", "pydantic", "starlette", "uvicorn"):
    print(f"{p:10s}{version(p)}")
```

## 0.6 Helpers (run this too)

```python
def call(client, method, url, **options):
    """Send one request and print the status and the body."""
    r = client.request(method, url, **options)
    try:
        body = json.dumps(r.json(), ensure_ascii=False)
    except ValueError:
        body = r.text
    print(f"{method} {url} -> {r.status_code}  {body[:400]}")
    return r

def problems(response):
    """Print validation errors in a short form."""
    for e in response.json()["detail"]:
        print("   ", ".".join(str(x) for x in e["loc"]), "|", e["msg"])

_servers = {}

def stop(port):
    if port in _servers:
        server, worker = _servers.pop(port)
        server.should_exit = True
        worker.join(5)

def serve(app, port):
    """Run an app in the background. Calling it again on the same port replaces the old one."""
    stop(port)
    with socket.socket() as s:
        if s.connect_ex(("127.0.0.1", port)) == 0:
            raise RuntimeError(f"Port {port} is used by another program. Choose another number.")
    server = uvicorn.Server(uvicorn.Config(app, host="127.0.0.1", port=port, log_level="error", timeout_graceful_shutdown=1))
    worker = threading.Thread(target=server.run, daemon=True)
    worker.start()
    while not server.started:
        if not worker.is_alive():
            raise RuntimeError("The server could not start")
        time.sleep(0.02)
    _servers[port] = (server, worker)
    return f"http://127.0.0.1:{port}"

print("ready")
```

**Two ways to call your API in this guide.** `TestClient` calls the app directly in memory: fast, and used almost everywhere. `serve` starts a real server, so you can also open it in a browser.

---

# Part 1: Your First API

## 1.1 Hello

```python
app = FastAPI()

@app.get("/")                          # when someone sends GET /
def home():
    return {"message": "Hello"}        # a dict becomes JSON

client = TestClient(app)
call(client, "GET", "/");
```

`@app.get("/")` is called a *path operation*: a method (GET) plus a path (`/`).

## 1.2 Type hints do the work

```python
@app.get("/add")
def add(a: int, b: int = 10):
    return {"sum": a + b}

client = TestClient(app)
call(client, "GET", "/add?a=5")                  # "5" from the URL became the number 5
r = call(client, "GET", "/add?a=five")           # refused before your code runs
problems(r)
```

## 1.3 Open it in your browser

```python
url = serve(app, 8001)
print("Interactive docs:", url + "/docs")
print("Other docs:      ", url + "/redoc")
print("Raw description: ", url + "/openapi.json")
print(httpx2.get(url + "/add?a=1").json())
```

Open `/docs`, click an operation, then **Try it out**. You did not write any of that page.

In a normal project you put the code in `main.py` and run `uv run fastapi dev`, which reloads on every change.

## 1.4 The methods

| Method | Means | Safe to repeat? |
|---|---|---|
| GET | Read | Yes |
| POST | Create, or start an action | No |
| PUT | Replace completely | Yes |
| PATCH | Change some fields | Usually |
| DELETE | Remove | Yes |

```python
app = FastAPI()
notes: dict[int, str] = {}

@app.get("/notes")
def list_notes():
    return notes

@app.post("/notes", status_code=status.HTTP_201_CREATED)
def create_note(text: str):
    note_id = max(notes, default=0) + 1
    notes[note_id] = text
    return {"id": note_id, "text": text}

@app.put("/notes/{note_id}")
def replace_note(note_id: int, text: str):
    notes[note_id] = text
    return {"id": note_id, "text": text}

@app.delete("/notes/{note_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_note(note_id: int) -> None:
    notes.pop(note_id, None)

client = TestClient(app)
call(client, "POST", "/notes?text=buy milk")
call(client, "PUT", "/notes/1?text=buy tea")
call(client, "GET", "/notes")
call(client, "DELETE", "/notes/1")
call(client, "GET", "/notes");
```

**Practice:** add `GET /notes/{note_id}` that returns one note.

---

# Part 2: Path Parameters

## 2.1 Types and automatic conversion

```python
app = FastAPI()

@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id, "type": type(item_id).__name__}

@app.get("/days/{day}")
def read_day(day: date):
    return {"weekday": day.strftime("%A")}

@app.get("/orders/{order_id}")
def read_order(order_id: uuid.UUID):
    return {"version": order_id.version}

client = TestClient(app)
call(client, "GET", "/items/42")
problems(call(client, "GET", "/items/abc"))
call(client, "GET", "/days/2026-12-25")
call(client, "GET", f"/orders/{uuid.uuid4()}");
```

## 2.2 Order matters

The first matching path wins, so put fixed paths before variable ones.

```python
app = FastAPI()

@app.get("/users/me")                 # must come first
def me():
    return "the current user"

@app.get("/users/{name}")
def user(name: str):
    return f"user {name}"

client = TestClient(app)
call(client, "GET", "/users/me")
call(client, "GET", "/users/asha");
```

## 2.3 Only certain values

```python
class Size(str, Enum):
    small = "small"
    large = "large"

app = FastAPI()

@app.get("/shirts/{size}")
def shirt(size: Size):
    return {"size": size, "is_small": size is Size.small}

@app.get("/colours/{colour}")
def colour(colour: Literal["red", "blue"]):          # shorter, same effect
    return colour

client = TestClient(app)
call(client, "GET", "/shirts/small")
problems(call(client, "GET", "/shirts/huge"))
problems(call(client, "GET", "/colours/green"))
```

## 2.4 Rules with Path

```python
app = FastAPI()

@app.get("/rooms/{number}")
def room(number: Annotated[int, Path(title="Room number", ge=1, le=300)]):
    return number

@app.get("/codes/{code}")
def code(code: Annotated[str, Path(pattern=r"^[A-Z]{2}-\d{3}$")]):
    return code

client = TestClient(app)
problems(call(client, "GET", "/rooms/999"))
call(client, "GET", "/codes/IN-123")
problems(call(client, "GET", "/codes/wrong"))
```

`Annotated[type, extra information]` is the modern style. Older tutorials write `number: int = Path(..., ge=1)`.

## 2.5 A path that contains slashes

```python
app = FastAPI()

@app.get("/files/{file_path:path}")
def read_file(file_path: str):
    return {"file_path": file_path}

call(TestClient(app), "GET", "/files/docs/2026/report.pdf");
```

If you use such a value to open real files, check that the result stays inside your folder (see 8.6).

**Practice:** build `/convert/{amount}/{from_unit}/{to_unit}` for km and miles, where the amount must be positive.

---

# Part 3: Query Parameters

Function parameters that are not in the path come from the query string: `?skip=0&limit=10`.

## 3.1 Required, optional, default

```python
app = FastAPI()

@app.get("/search")
def search(
    q: str,                            # required
    limit: int = 10,                   # has a default
    category: str | None = None,       # optional
    in_stock: bool = True,             # accepts true, 1, yes, on
):
    return {"q": q, "limit": limit, "category": category, "in_stock": in_stock}

client = TestClient(app)
call(client, "GET", "/search?q=lamp")
call(client, "GET", "/search?q=lamp&limit=5&category=home&in_stock=no")
problems(call(client, "GET", "/search"))
```

## 3.2 Rules with Query

```python
app = FastAPI()

@app.get("/products")
def products(
    q: Annotated[str | None, Query(min_length=3, max_length=50, description="Search text")] = None,
    page: Annotated[int, Query(ge=1)] = 1,
    sort: Annotated[Literal["price", "name"], Query()] = "name",
    tags: Annotated[list[str], Query()] = [],                          # ?tags=a&tags=b
    item_query: Annotated[str | None, Query(alias="item-query")] = None,   # a name Python cannot use
    old: Annotated[str | None, Query(deprecated=True)] = None,         # marked in the docs
):
    return {"q": q, "page": page, "sort": sort, "tags": tags, "item_query": item_query}

client = TestClient(app)
call(client, "GET", "/products?tags=new&tags=sale&item-query=x")
problems(call(client, "GET", "/products?q=ab&page=0&sort=size"))
```

A plain `tags: list[str]` without `Query()` would be read from the request **body**.

## 3.3 Your own rule

```python
def must_be_isbn(value: str) -> str:
    if not value.startswith("isbn-"):
        raise ValueError("must start with 'isbn-'")
    return value

Isbn = Annotated[str, BeforeValidator(str.strip), AfterValidator(must_be_isbn)]      # reuse it anywhere

app = FastAPI()

@app.get("/books")
def books(id: Isbn):
    return id

client = TestClient(app)
call(client, "GET", "/books?id= isbn-123 ")
problems(call(client, "GET", "/books?id=abc"))
```

## 3.4 Group parameters in a model

```python
class Paging(BaseModel):
    limit: int = Field(10, ge=1, le=100)
    offset: int = Field(0, ge=0)

class Period(BaseModel):
    start: date
    end: date

app = FastAPI()

@app.get("/sales")
def sales(
    paging: Annotated[Paging, Query()],
    period: Annotated[Period | None, Query()] = None,          # give both dates, or none
    shop: str | None = None,
):
    return {"paging": paging, "period": period, "shop": shop}

client = TestClient(app)
call(client, "GET", "/sales?limit=5&shop=pune")
call(client, "GET", "/sales?start=2026-01-01&end=2026-12-31")
problems(call(client, "GET", "/sales?start=2026-01-01"))
```

## 3.5 Refuse unknown parameters

A typo such as `?limt=5` is normally ignored. `extra="forbid"` reports it.

```python
class StrictPaging(Paging):
    model_config = ConfigDict(extra="forbid")

app = FastAPI()

@app.get("/strict")
def strict(paging: Annotated[StrictPaging, Query()]):
    return paging

problems(call(TestClient(app), "GET", "/strict?limt=5"))
```

**Practice:** make `/hotels` with `city` (required), `stars` (a list of 1 to 5), and a `Price` model with `min_price` and `max_price`.

---

# Part 4: Request Body

## 4.1 A Pydantic model is the body

```python
class Item(BaseModel):
    name: str
    price: float
    description: str | None = None

app = FastAPI()

@app.post("/items")
def create_item(item: Item):
    return {"name": item.name.upper(), "with_tax": round(item.price * 1.18, 2)}

client = TestClient(app)
call(client, "POST", "/items", json={"name": "Lamp", "price": "100"})        # "100" is converted
problems(call(client, "POST", "/items", json={"name": "Lamp", "price": "cheap"}))
problems(call(client, "POST", "/items", json={}))
```

## 4.2 How FastAPI decides where a value comes from

| Your parameter | Read from |
|---|---|
| Its name is in the path | Path |
| A simple type (`int`, `str`, `bool`, `date`...) | Query |
| A Pydantic model, `dict` or `list` | Body |
| `Annotated[..., Query()/Header()/Cookie()/Form()/File()/Body()]` | Exactly that place |

```python
app = FastAPI()

@app.put("/shops/{shop_id}/items")
def all_three(shop_id: int, item: Item, notify: bool = False):
    return {"path": shop_id, "query": notify, "body": item}

call(TestClient(app), "PUT", "/shops/7/items?notify=true", json={"name": "Lamp", "price": 5});
```

## 4.3 Several body values

```python
class Buyer(BaseModel):
    name: str

app = FastAPI()

@app.post("/orders")
def order(item: Item, buyer: Buyer, urgent: Annotated[bool, Body()] = False):       # each gets its own key
    return {"item": item.name, "buyer": buyer.name, "urgent": urgent}

@app.post("/single")
def single(item: Annotated[Item, Body(embed=True)]):                                # force a key for one model
    return item.name

client = TestClient(app)
call(client, "POST", "/orders", json={"item": {"name": "Lamp", "price": 5}, "buyer": {"name": "Asha"}, "urgent": True})
call(client, "POST", "/single", json={"item": {"name": "Lamp", "price": 5}});
```

## 4.4 Nested models and lists

```python
class Image(BaseModel):
    url: HttpUrl
    alt: str = ""

class Product(BaseModel):
    name: str
    tags: set[str] = set()                  # duplicates disappear
    images: list[Image] = []
    sizes: dict[str, int] = {}

app = FastAPI()

@app.post("/products")
def create(product: Product):
    return product

@app.post("/bulk")
def bulk(ids: Annotated[list[int], Field(min_length=1, max_length=3), Body()]):      # the whole body is a list
    return sum(ids)

client = TestClient(app)
call(client, "POST", "/products", json={"name": "Shirt", "tags": ["new", "new"], "images": [{"url": "https://a.in/1.png"}], "sizes": {"M": 3}})
problems(call(client, "POST", "/products", json={"name": "Shirt", "images": [{"url": "not a url"}]}))
call(client, "POST", "/bulk", json=[1, 2, 3])
problems(call(client, "POST", "/bulk", json=[]))
```

## 4.5 Partial updates with PATCH

`exclude_unset=True` tells you what the client really sent.

```python
class ItemUpdate(BaseModel):
    name: str | None = None
    price: float | None = None
    description: str | None = None

db = {1: Item(name="Lamp", price=100, description="Desk lamp")}
app = FastAPI()

@app.patch("/items/{item_id}")
def update(item_id: int, change: ItemUpdate) -> Item:
    db[item_id] = db[item_id].model_copy(update=change.model_dump(exclude_unset=True))
    return db[item_id]

client = TestClient(app)
call(client, "PATCH", "/items/1", json={"price": 80})                # the rest stays
call(client, "PATCH", "/items/1", json={"description": None});       # null means: clear it
```

## 4.6 Content type matters

A JSON body must be sent with `Content-Type: application/json`. This also protects against some attacks from web pages.

```python
app = FastAPI()

@app.post("/items")
def create(item: Item):
    return item.name

client = TestClient(app)
text = '{"name": "Lamp", "price": 1}'
print("no header:  ", client.post("/items", content=text).status_code)
print("with header:", client.post("/items", content=text, headers={"Content-Type": "application/json"}).status_code)
```

## 4.7 The raw request

For webhooks you often need the exact bytes, for example to check a signature.

```python
app = FastAPI()
WEBHOOK_SECRET = b"shared-secret"

@app.post("/webhook")
async def webhook(request: Request, x_signature: Annotated[str, Header()]):
    raw = await request.body()
    expected = hmac.new(WEBHOOK_SECRET, raw, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, x_signature):
        raise HTTPException(401, "Bad signature")
    return {"event": json.loads(raw)["event"], "client": request.client.host}

payload = b'{"event": "paid"}'
good = hmac.new(WEBHOOK_SECRET, payload, hashlib.sha256).hexdigest()
client = TestClient(app)
call(client, "POST", "/webhook", content=payload, headers={"X-Signature": good})
call(client, "POST", "/webhook", content=payload, headers={"X-Signature": "fake"});
```

**Practice:** build a full in-memory CRUD API for `Book` with POST, GET (one and all), PUT, PATCH and DELETE.

---

# Part 5: Pydantic Models in Depth

Good models save you from writing checks by hand. These cells need no web server.

```python
from pydantic import ValidationError

def attempt(model, data):
    try:
        print("ok:", model.model_validate(data))
    except ValidationError as e:
        for err in e.errors():
            print("error:", ".".join(map(str, err["loc"])) or "(whole model)", "|", err["msg"])
```

## 5.1 Field rules

```python
from decimal import Decimal

class Account(BaseModel):
    username: str = Field(min_length=3, max_length=20, pattern=r"^[a-z0-9_]+$")
    age: int = Field(ge=18, lt=120)
    email: EmailStr
    website: HttpUrl | None = None
    balance: Decimal = Field(default=Decimal("0"), max_digits=10, decimal_places=2)
    created: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))

attempt(Account, {"username": "asha_1", "age": 30, "email": "asha@example.com"})
attempt(Account, {"username": "A!", "age": 5, "email": "nope", "balance": "1.234"})
```

Use `Decimal` for money, never `float`.

## 5.2 Your own checks

```python
class SignUp(BaseModel):
    username: str
    password: str
    password_again: str

    @field_validator("username")
    @classmethod
    def tidy(cls, v: str) -> str:
        v = v.strip().lower()
        if v in {"admin", "root"}:
            raise ValueError("this name is reserved")
        return v

    @model_validator(mode="after")                 # looks at the whole model
    def same_passwords(self):
        if self.password != self.password_again:
            raise ValueError("the passwords do not match")
        return self

attempt(SignUp, {"username": "  Asha ", "password": "x", "password_again": "x"})
attempt(SignUp, {"username": "Admin", "password": "x", "password_again": "x"})
attempt(SignUp, {"username": "ravi", "password": "x", "password_again": "y"})
```

Validators should only look at the data. Checks that need a database belong in a dependency (Part 10).

## 5.3 Calculated fields

```python
class Rectangle(BaseModel):
    width: float
    height: float

    @computed_field
    @property
    def area(self) -> float:
        return self.width * self.height

print(Rectangle(width=2, height=3).model_dump())
```

## 5.4 camelCase outside, snake_case inside

```python
from pydantic.alias_generators import to_camel

class ApiModel(BaseModel):
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

class Customer(ApiModel):
    first_name: str
    loyalty_points: int = 0

app = FastAPI()

@app.post("/customers")
def add_customer(customer: Customer) -> Customer:
    return customer

call(TestClient(app), "POST", "/customers", json={"firstName": "Asha"});
```

## 5.5 One of several shapes

A discriminator field picks the right model, which gives clear errors.

```python
class Card(BaseModel):
    kind: Literal["card"]
    number: str = Field(min_length=12)

class Upi(BaseModel):
    kind: Literal["upi"]
    upi_id: str

class Payment(BaseModel):
    amount: int
    method: Annotated[Card | Upi, Field(discriminator="kind")]

attempt(Payment, {"amount": 5, "method": {"kind": "upi", "upi_id": "asha@bank"}})
attempt(Payment, {"amount": 5, "method": {"kind": "card", "number": "1"}})
attempt(Payment, {"amount": 5, "method": {"kind": "cash"}})
```

## 5.6 Optional, nullable, required

```python
class Demo(BaseModel):
    required: int
    can_be_null: int | None              # the key is required, the value may be null
    optional: int | None = None          # may be left out

attempt(Demo, {"required": 1, "can_be_null": None})
attempt(Demo, {"required": 1})
```

## 5.7 Useful model methods and settings

```python
class Lamp(BaseModel):
    name: str
    price: float
    note: str | None = None

lamp = Lamp(name="Desk lamp", price=5)
print(lamp.model_dump(exclude_none=True))
print(lamp.model_dump_json())
print(lamp.model_copy(update={"price": 4}))
print(list(Lamp.model_json_schema()["properties"]))
```

| Setting in `ConfigDict` | Effect |
|---|---|
| `extra="forbid"` | Unknown fields are errors |
| `frozen=True` | Cannot be changed after creation |
| `str_strip_whitespace=True` | Trims every string |
| `strict=True` | No conversion: `"5"` is not an `int` |
| `from_attributes=True` | Build from objects such as database rows |
| `json_schema_extra={"examples": [...]}` | Examples for the docs |

**Practice:** model a flight booking: 1 to 9 passengers, return date after departure date, and a calculated `is_group` for more than 5.

---

# Part 6: Headers and Cookies

## 6.1 Read headers

Underscores become hyphens: `user_agent` reads `User-Agent`.

```python
app = FastAPI()

@app.get("/headers")
def headers(
    user_agent: Annotated[str | None, Header()] = None,
    x_request_id: Annotated[str | None, Header()] = None,
    x_tag: Annotated[list[str] | None, Header()] = None,
):
    return {"agent": user_agent, "id": x_request_id, "tags": x_tag}

call(TestClient(app), "GET", "/headers", headers=[("X-Request-ID", "42"), ("X-Tag", "a"), ("X-Tag", "b")]);
```

## 6.2 Read and write cookies

```python
app = FastAPI()

@app.post("/login")
def login(response: Response):
    response.set_cookie("session", "abc123", httponly=True, secure=True, samesite="lax", max_age=3600)
    return "logged in"

@app.get("/me")
def me(session: Annotated[str | None, Cookie()] = None):
    return {"session": session}

@app.post("/logout")
def logout(response: Response):
    response.delete_cookie("session")
    return "logged out"

client = TestClient(app, base_url="https://testserver")         # secure cookies need https
call(client, "GET", "/me")
print("Set-Cookie:", call(client, "POST", "/login").headers["set-cookie"])
call(client, "GET", "/me")                                       # the client kept the cookie
call(client, "POST", "/logout")
call(client, "GET", "/me");
```

`httponly` hides the cookie from JavaScript, `secure` sends it only over HTTPS, `samesite` limits other websites. Use all three for logins.

## 6.3 Write headers, and models for headers

```python
class CommonHeaders(BaseModel):
    x_app_version: str
    accept_language: str = "en"

app = FastAPI()

@app.get("/greet")
def greet(headers: Annotated[CommonHeaders, Header()], response: Response):
    response.headers["X-Served-By"] = "practice"
    return {"hi": "नमस्ते", "en": "Hello"}.get(headers.accept_language, "Hello")

client = TestClient(app)
r = call(client, "GET", "/greet", headers={"X-App-Version": "2", "Accept-Language": "hi"})
print(r.headers["x-served-by"])
problems(call(client, "GET", "/greet"))
```

**Practice:** count visits per browser with a cookie.

---

# Part 7: Forms and Files

HTML forms do not send JSON. `Form` and `File` read that format.

## 7.1 Form fields

```python
app = FastAPI()

@app.post("/login")
def login(username: Annotated[str, Form()], password: Annotated[str, Form()], remember: Annotated[bool, Form()] = False):
    return {"username": username, "remember": remember}

class Contact(BaseModel):
    name: str
    age: int

@app.post("/contact")
def contact(data: Annotated[Contact, Form()]):              # a model works too
    return data

client = TestClient(app)
call(client, "POST", "/login", data={"username": "asha", "password": "x", "remember": "on"})
call(client, "POST", "/contact", data={"name": "Ravi", "age": "31"});
```

Browsers do not send unticked checkboxes, so give them the default `False`.

## 7.2 Upload a file

```python
app = FastAPI()

@app.post("/upload")
async def upload(file: UploadFile):
    content = await file.read()
    return {"name": file.filename, "type": file.content_type, "size": len(content)}

@app.post("/small")
def small(data: Annotated[bytes, File()]):                  # everything in memory
    return len(data)

client = TestClient(app)
call(client, "POST", "/upload", files={"file": ("notes.txt", b"hello world", "text/plain")})
call(client, "POST", "/small", files={"data": b"12345"});
```

`UploadFile` keeps big files on disk, so prefer it.

## 7.3 Many files, mixed with fields

```python
app = FastAPI()

@app.post("/album")
async def album(title: Annotated[str, Form()], photos: list[UploadFile], cover: UploadFile | None = None):
    return {"title": title, "photos": [p.filename for p in photos], "cover": cover.filename if cover else None}

call(TestClient(app), "POST", "/album", data={"title": "Goa"},
     files=[("photos", ("1.jpg", b"x")), ("photos", ("2.jpg", b"y"))]);
```

A request is either a form **or** JSON, never both. To send structured data with a file, put JSON text in a form field.

## 7.4 Save uploads safely

```python
UPLOADS = FilePath("uploads"); UPLOADS.mkdir(exist_ok=True)
ALLOWED = {b"\x89PNG\r\n\x1a\n": ".png", b"%PDF-": ".pdf"}
MAX_BYTES = 1_000_000

app = FastAPI(max_body_size=2_000_000)                       # refuse huge requests early

@app.post("/documents", status_code=201)
def save(file: UploadFile):
    head = file.file.read(16)
    suffix = next((ext for magic, ext in ALLOWED.items() if head.startswith(magic)), None)
    if suffix is None:                                       # look at the content, not at the name
        raise HTTPException(415, "Only PNG and PDF files are allowed")
    file.file.seek(0)

    target = UPLOADS / f"{uuid.uuid4()}{suffix}"             # never use the client's file name as a path
    size = 0
    with target.open("wb") as out:
        while chunk := file.file.read(64 * 1024):            # piece by piece
            size += len(chunk)
            if size > MAX_BYTES:
                out.close(); target.unlink()
                raise HTTPException(413, "The file is too large")
            out.write(chunk)
    return {"stored_as": target.name, "size": size}

client = TestClient(app)
call(client, "POST", "/documents", files={"file": ("../../evil.png", b"\x89PNG\r\n\x1a\n" + b"0" * 100)})
call(client, "POST", "/documents", files={"file": ("fake.png", b"#!/bin/sh")})
call(client, "POST", "/documents", files={"file": ("big.pdf", b"%PDF-" + b"0" * 1_500_000)});
```

**Practice:** accept a CSV upload and return the column names and the number of rows.

---

# Part 8: Responses

## 8.1 The return type is a contract

FastAPI checks, filters, converts and documents what you return.

```python
class UserIn(BaseModel):
    username: str
    password: str

class UserOut(BaseModel):
    username: str

app = FastAPI()

@app.post("/users", response_model=UserOut)              # only these fields leave the server
def create_user(user: UserIn) -> Any:
    return user                                           # contains the password, but it is filtered out

@app.get("/broken")
def broken() -> UserOut:
    return {"name": "wrong key"}                          # your bug, not the client's

client = TestClient(app, raise_server_exceptions=False)
call(client, "POST", "/users", json={"username": "asha", "password": "secret"})
call(client, "GET", "/broken");
```

**Always use a separate output model for data that contains secrets.** A return annotation (`-> UserOut`) and `response_model=UserOut` do the same; use `response_model` when you return a different type.

## 8.2 Leave out empty fields

```python
class Profile(BaseModel):
    name: str
    bio: str | None = None
    city: str = "Pune"

app = FastAPI()

@app.get("/full")
def full() -> Profile:
    return Profile(name="Asha")

@app.get("/short", response_model_exclude_unset=True)
def short() -> Profile:
    return Profile(name="Asha")

@app.get("/no-nulls", response_model_exclude_none=True)
def no_nulls() -> Profile:
    return Profile(name="Asha")

client = TestClient(app)
for path in ("/full", "/short", "/no-nulls"):
    call(client, "GET", path)
```

## 8.3 Status codes

| Code | Use |
|---|---|
| 200 OK, 201 Created, 204 No Content | It worked |
| 202 Accepted | Started, not finished |
| 301, 302, 303, 307 | Look somewhere else |
| 400 Bad Request | The request makes no sense |
| 401 Unauthorized | Not logged in |
| 403 Forbidden | Logged in, not allowed |
| 404 Not Found, 409 Conflict | Missing, or clashes with existing data |
| 413, 415, 422 | Too large, wrong type, failed validation |
| 429 Too Many Requests | Slow down |
| 500, 502, 503, 504 | The server's fault |

```python
app = FastAPI()
stock = {"lamp": 1}

@app.put("/stock/{name}", status_code=200)
def put_stock(name: str, amount: int, response: Response):
    if name not in stock:
        response.status_code = status.HTTP_201_CREATED       # decide while running
    stock[name] = amount
    return stock

client = TestClient(app)
call(client, "PUT", "/stock/lamp?amount=5")
call(client, "PUT", "/stock/fan?amount=2");
```

## 8.4 Several possible answers

```python
class Car(BaseModel):
    type: Literal["car"] = "car"
    doors: int

class Bike(BaseModel):
    type: Literal["bike"] = "bike"
    gears: int

class Missing(BaseModel):
    detail: str

app = FastAPI()

@app.get("/vehicles/{n}", responses={404: {"model": Missing, "description": "No such vehicle"}})     # documented
def vehicle(n: int) -> Car | Bike:
    if n > 2:
        raise HTTPException(404, "No such vehicle")
    return Car(doors=4) if n == 1 else Bike(gears=21)

client = TestClient(app)
for n in (1, 2, 3):
    call(client, "GET", f"/vehicles/{n}")
print("documented codes:", list(app.openapi()["paths"]["/vehicles/{n}"]["get"]["responses"]))
```

## 8.5 HTML, text, redirects

```python
app = FastAPI()

@app.get("/page", response_class=HTMLResponse)
def page():
    return "<h1>Hello</h1>"

@app.get("/robots.txt", response_class=PlainTextResponse)
def robots():
    return "User-agent: *"

@app.get("/old")
def old() -> RedirectResponse:
    return RedirectResponse("/page", status_code=301)

client = TestClient(app)
print(call(client, "GET", "/page").headers["content-type"])
call(client, "GET", "/robots.txt")
r = call(client, "GET", "/old", follow_redirects=False)
print("go to:", r.headers["location"])
```

If you put user text into HTML by hand, an attacker can inject scripts. Use templates (Part 22), which escape it.

## 8.6 Send files

```python
SHARED = FilePath("shared").resolve(); SHARED.mkdir(exist_ok=True)
(SHARED / "report.txt").write_text("sales are up")

app = FastAPI()

@app.get("/download/{name:path}")
def download(name: str) -> FileResponse:
    path = (SHARED / name).resolve()
    if not path.is_relative_to(SHARED) or not path.is_file():      # blocks ../../etc/passwd
        raise HTTPException(404, "File not found")
    return FileResponse(path, filename=path.name)

client = TestClient(app)
print(call(client, "GET", "/download/report.txt").headers["content-disposition"])
call(client, "GET", "/download/%2e%2e/pyproject.toml");
```

## 8.7 Data that is not JSON yet

`jsonable_encoder` converts dates, sets, models and so on. You need it only when you build a response by hand.

```python
from fastapi.encoders import jsonable_encoder

value = {"when": datetime(2026, 12, 25), "id": uuid.UUID(int=1), "tags": {"a"}}
print(jsonable_encoder(value))
print(JSONResponse(jsonable_encoder(value), status_code=202, headers={"X-Note": "custom"}).status_code)
```

Older tutorials use `ORJSONResponse` for speed. It is deprecated: declare a return type instead, and Pydantic writes the JSON quickly.

**Practice:** make an endpoint that returns the same data as JSON or CSV, depending on `?format=`.

---

# Part 9: Errors

## 9.1 HTTPException

```python
app = FastAPI()
people = {"asha": 1}

@app.get("/people/{name}")
def person(name: str):
    if name not in people:
        raise HTTPException(status_code=404, detail=f"No person called {name}", headers={"X-Hint": "try asha"})
    return people[name]

client = TestClient(app)
r = call(client, "GET", "/people/ravi")
print(r.headers["x-hint"])
```

`detail` can also be a dict or a list.

## 9.2 Your own exceptions

Keep web details out of your business code. Raise a normal exception and translate it in one place.

```python
class NotEnoughMoney(Exception):
    def __init__(self, missing: int):
        self.missing = missing

def withdraw(balance: int, amount: int) -> int:         # knows nothing about HTTP
    if amount > balance:
        raise NotEnoughMoney(amount - balance)
    return balance - amount

app = FastAPI()

@app.exception_handler(NotEnoughMoney)
def not_enough_money(request: Request, exc: NotEnoughMoney):
    return JSONResponse({"error": "not_enough_money", "missing": exc.missing}, status_code=409)

@app.post("/withdraw/{amount}")
def take(amount: int):
    return {"balance": withdraw(100, amount)}

client = TestClient(app)
call(client, "POST", "/withdraw/30")
call(client, "POST", "/withdraw/130");
```

## 9.3 Change the validation error format

```python
from fastapi.exceptions import RequestValidationError

app = FastAPI()

@app.exception_handler(RequestValidationError)
def friendly(request: Request, exc: RequestValidationError):
    fields = {".".join(str(p) for p in e["loc"][1:]): e["msg"] for e in exc.errors()}
    return JSONResponse({"error": "invalid_input", "fields": fields}, status_code=422)

@app.get("/age")
def age(years: Annotated[int, Query(ge=0)]):
    return years

call(TestClient(app), "GET", "/age?years=-1");
```

## 9.4 Unexpected errors

The client sees only "Internal Server Error". You see the details in the log. Add a handler to give a consistent shape:

```python
app = FastAPI()

@app.exception_handler(Exception)
def anything_else(request: Request, exc: Exception):
    error_id = uuid.uuid4().hex[:8]                       # the user can report this number
    print(f"[server log] {error_id} {type(exc).__name__}: {exc}")
    return JSONResponse({"error": "internal", "id": error_id}, status_code=500)

@app.get("/crash")
def crash():
    return 1 / 0

call(TestClient(app, raise_server_exceptions=False), "GET", "/crash");
```

Never send `str(exc)` to the client. It can contain passwords, SQL or file paths.

**Practice:** return all errors in the standard "problem details" format (RFC 9457): `type`, `title`, `status`, `detail`, with content type `application/problem+json`.

---
# Part 10: Dependencies

A dependency is a function whose result FastAPI gives to your endpoint. This is the most powerful idea in FastAPI: use it for shared parameters, logins, database sessions and permissions.

## 10.1 The basics

```python
def paging(page: Annotated[int, Query(ge=1)] = 1, size: int = 10):
    return {"offset": (page - 1) * size, "limit": size}

PagingDep = Annotated[dict, Depends(paging)]            # give it a name once, reuse it everywhere

app = FastAPI()

@app.get("/items")
def items(p: PagingDep):
    return p

@app.get("/users")
def users(p: PagingDep):
    return p

client = TestClient(app)
call(client, "GET", "/items?page=3")
problems(call(client, "GET", "/users?page=0"))          # its parameters are validated and documented too
```

Write `Depends(paging)`, not `Depends(paging())`. FastAPI calls it for you.

## 10.2 Dependencies that need dependencies

```python
def get_token(authorization: Annotated[str | None, Header()] = None) -> str:
    if not authorization:
        raise HTTPException(401, "Log in first")
    return authorization

def get_user(token: Annotated[str, Depends(get_token)]) -> dict:
    return {"name": token.lower(), "admin": token == "ASHA"}

def get_admin(user: Annotated[dict, Depends(get_user)]) -> dict:
    if not user["admin"]:
        raise HTTPException(403, "Admins only")
    return user

app = FastAPI()

@app.get("/profile")
def profile(user: Annotated[dict, Depends(get_user)]):
    return user

@app.get("/admin")
def admin(user: Annotated[dict, Depends(get_admin)]):
    return f"welcome {user['name']}"

client = TestClient(app)
call(client, "GET", "/profile")
call(client, "GET", "/admin", headers={"Authorization": "RAVI"})
call(client, "GET", "/admin", headers={"Authorization": "ASHA"});
```

## 10.3 Called once per request

If several parts of one request need the same dependency, it runs once and the result is shared.

```python
runs = []

def expensive():
    runs.append(1)
    return len(runs)

def a(x: Annotated[int, Depends(expensive)]): return x
def b(x: Annotated[int, Depends(expensive)]): return x

app = FastAPI()

@app.get("/shared")
def shared(a: Annotated[int, Depends(a)], b: Annotated[int, Depends(b)]):
    return [a, b]

@app.get("/fresh")
def fresh(x: Annotated[int, Depends(expensive)], y: Annotated[int, Depends(expensive, use_cache=False)]):
    return [x, y]

client = TestClient(app)
call(client, "GET", "/shared")
call(client, "GET", "/fresh");
```

## 10.4 Run it without using the result

```python
def check_key(x_key: Annotated[str, Header()]):
    if x_key != "letmein":
        raise HTTPException(403, "Wrong key")

app = FastAPI(dependencies=[])                                   # here: for the whole app
router = APIRouter(prefix="/reports", dependencies=[Depends(check_key)])      # here: for a group

@router.get("/daily")
def daily():
    return "report"

@app.get("/open", dependencies=[])                               # here: for one endpoint
def open_():
    return "open"

app.include_router(router)
client = TestClient(app)
call(client, "GET", "/open")
call(client, "GET", "/reports/daily", headers={"X-Key": "no"})
call(client, "GET", "/reports/daily", headers={"X-Key": "letmein"});
```

## 10.5 Open and close: yield

Code before `yield` runs first, code after it cleans up, even when there was an error.

```python
log = []

def get_connection():
    log.append("open")
    try:
        yield "connection"
    except ValueError:
        log.append("roll back")
        raise                                             # always raise it again
    finally:
        log.append("close")

app = FastAPI()

@app.get("/ok")
def ok(c: Annotated[str, Depends(get_connection)]):
    log.append("work")
    return c

@app.get("/fails")
def fails(c: Annotated[str, Depends(get_connection)]):
    raise ValueError("oops")

client = TestClient(app, raise_server_exceptions=False)
client.get("/ok"); print(log); log.clear()
client.get("/fails"); print(log)
```

## 10.6 When does the cleanup run?

| `scope=` | Opened | Closed |
|---|---|---|
| `"request"` (default) | Before your function | After the response is **sent** |
| `"function"` | Before your function | Before the response is sent |
| `"lifespan"` | Once, when the app starts | When the app stops (Part 16) |

```python
def resource(name):
    def get():
        yield name
        log.append(f"closed {name}")
    return get

app = FastAPI()

@app.get("/stream")
def stream(a: Annotated[str, Depends(resource("early"), scope="function")], b: Annotated[str, Depends(resource("late"))]):
    def parts():
        log.append("sending")
        yield "data"
    return StreamingResponse(parts())

log.clear()
TestClient(app).get("/stream")
print(log)
```

Use `scope="function"` to free a database connection before a long download starts.

**A trap:** this works when you *return* a `StreamingResponse`, as above. If the endpoint itself uses `yield` (Part 14), both scopes stay open until the stream ends. In that case open and close the session by hand, as in 28.2.

## 10.7 Dependencies with settings

A class with `__call__`, or a function that returns a function.

```python
class RequireRole:
    def __init__(self, role: str):
        self.role = role

    def __call__(self, x_role: Annotated[str, Header()] = "guest"):
        if x_role != self.role:
            raise HTTPException(403, f"You need the role '{self.role}'")
        return x_role

app = FastAPI()

@app.delete("/everything", dependencies=[Depends(RequireRole("owner"))])
def delete_everything():
    return "gone"

client = TestClient(app)
call(client, "DELETE", "/everything")
call(client, "DELETE", "/everything", headers={"X-Role": "owner"});
```

## 10.8 Context managers

A context manager works directly, so the same code serves endpoints and scripts.

```python
@contextmanager
def session():
    print("  open session")
    yield "session"
    print("  close session")

app = FastAPI()

@app.get("/data")
def data(s: Annotated[str, Depends(session)]):
    return s

call(TestClient(app), "GET", "/data")
with session() as s:                                      # the same function in a script
    print("  used in a script:", s)
```

## 10.9 Limit how many run at once

Protects something small, such as a database pool or a GPU.

```python
busy, most = 0, 0

async def slot():
    global busy, most
    busy += 1; most = max(most, busy)
    try:
        yield
    finally:
        busy -= 1

SlotDep = Annotated[None, Depends(slot, max_concurrency=2)]      # reuse this alias to share the limit

app = FastAPI()

@app.get("/work")
async def work(_: SlotDep):
    await asyncio.sleep(0.05)
    return "done"

async with httpx2.AsyncClient(transport=httpx2.ASGITransport(app=app), base_url="http://test") as c:
    await asyncio.gather(*(c.get("/work") for _ in range(8)))
print("most at the same time:", most)
```

The limit is per worker process. Extra requests wait.

**Practice:** write a dependency `get_item_or_404` and use it in GET, PATCH and DELETE.

---

# Part 11: `async def` or `def`?

| Your code | Write |
|---|---|
| Calls a library with `await` | `async def` |
| Calls a normal blocking library (most databases, `requests`, files) | `def` |
| Heavy calculation | `def`, or better a separate worker |
| Not sure | `def` |

FastAPI runs `def` functions in a pool of threads, so they do not block others. **A blocking call inside `async def` freezes the whole server.** See it happen:

```python
app = FastAPI()

@app.get("/good-async")
async def good_async():
    await asyncio.sleep(0.3)

@app.get("/good-sync")
def good_sync():
    time.sleep(0.3)

@app.get("/bad")
async def bad():
    time.sleep(0.3)                                       # blocks everyone

url = serve(app, 8002)

async def five(path):
    async with httpx2.AsyncClient(timeout=30) as c:
        start = time.perf_counter()
        await asyncio.gather(*(c.get(url + path) for _ in range(5)))
        print(f"{path:12s} 5 requests at once: {time.perf_counter() - start:.1f}s")

for path in ("/good-async", "/good-sync", "/bad"):
    await five(path)
```

## 11.1 Both in one function

```python
from fastapi.concurrency import run_in_threadpool

def slow_library(x):
    time.sleep(0.1)
    return x * 2

app = FastAPI()

@app.get("/mixed")
async def mixed():
    a = await run_in_threadpool(slow_library, 21)         # a blocking call, made safe
    await asyncio.sleep(0.01)
    return a

call(TestClient(app), "GET", "/mixed");
```

## 11.2 Ask several services at the same time

```python
async def fetch(name, seconds):
    await asyncio.sleep(seconds)
    return name

app = FastAPI()

@app.get("/dashboard")
async def dashboard():
    async with asyncio.TaskGroup() as group:              # if one fails, the others are cancelled
        news = group.create_task(fetch("news", 0.2))
        weather = group.create_task(fetch("weather", 0.2))
    return [news.result(), weather.result()]

start = time.perf_counter()
call(TestClient(app), "GET", "/dashboard")
print(f"{time.perf_counter() - start:.1f}s instead of 0.4s")
```

**Practice:** add a time limit with `asyncio.timeout(0.1)` and return 504 when a service is too slow.

---

# Part 12: Middleware

Middleware wraps **every** request.

## 12.1 Your own

```python
app = FastAPI()

@app.middleware("http")
async def timing(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)                    # the rest of the app
    response.headers["X-Time-Ms"] = f"{(time.perf_counter() - start) * 1000:.1f}"
    return response

@app.get("/")
def home():
    return "hi"

print(call(TestClient(app), "GET", "/").headers["x-time-ms"], "ms")
```

## 12.2 The order: last added runs first

```python
app = FastAPI()
order = []

def layer(name):
    async def middleware(request, call_next):
        order.append(f"{name} in")
        response = await call_next(request)
        order.append(f"{name} out")
        return response
    return middleware

app.middleware("http")(layer("first added"))
app.middleware("http")(layer("second added"))

@app.get("/")
def home():
    order.append("endpoint")

TestClient(app).get("/")
print(order)
```

## 12.3 CORS: let a website on another address call your API

Browsers block this unless you allow it.

```python
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://shop.example.com"],            # exact addresses; "*" cannot be used with cookies
    allow_methods=["GET", "POST"],
    allow_headers=["Authorization", "Content-Type"],
    allow_credentials=True,
)

@app.get("/")
def home():
    return "hi"

client = TestClient(app)
for origin in ("https://shop.example.com", "https://evil.example.com"):
    r = client.get("/", headers={"Origin": origin})
    print(origin, "->", r.headers.get("access-control-allow-origin", "not allowed"))
```

CORS protects users in browsers. It does **not** stop scripts or curl, so it is not a login.

## 12.4 Other ready-made middleware

```python
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app = FastAPI()
app.add_middleware(GZipMiddleware, minimum_size=1000)                      # smaller responses
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["testserver"])    # refuse a wrong Host header

@app.get("/big")
def big():
    return "x" * 10_000

client = TestClient(app)
r = client.get("/big")
print(r.headers["content-encoding"], r.headers["content-length"], "bytes sent for", len(r.json()))
print(client.get("/big", headers={"Host": "evil.com"}).status_code)
```

`HTTPSRedirectMiddleware` sends http visitors to https.

## 12.5 Sessions

A signed cookie: the user can read it but not change it.

```python
from starlette.middleware.sessions import SessionMiddleware

app = FastAPI()
app.add_middleware(SessionMiddleware, secret_key=secrets.token_hex(32))     # keep one fixed key in real use

@app.get("/visits")
def visits(request: Request):
    request.session["count"] = request.session.get("count", 0) + 1
    return request.session["count"]

client = TestClient(app)
for _ in range(3):
    call(client, "GET", "/visits")
```

## 12.6 Pure ASGI middleware

A little more code, but faster, and it also sees WebSockets and streams.

```python
class SecurityHeaders:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)

        async def send_with_headers(message):
            if message["type"] == "http.response.start":
                message["headers"] += [(b"x-content-type-options", b"nosniff"), (b"x-frame-options", b"DENY")]
            await send(message)

        await self.app(scope, receive, send_with_headers)

app = FastAPI()
app.add_middleware(SecurityHeaders)

@app.get("/")
def home():
    return "hi"

print(dict(TestClient(app).get("/").headers))
```

**Middleware or dependency?** Middleware for things about every request (timing, headers). Dependencies for things about your endpoint (login, database), because they know the parameters, appear in the docs and are easy to replace in tests.

**Practice:** write middleware that gives every request an id and returns it in `X-Request-ID`.

---

# Part 13: Background Tasks

Answer now, finish small jobs afterwards.

```python
app = FastAPI()
outbox = []

def send_email(to: str, text: str):
    time.sleep(0.3)
    outbox.append((to, text))

@app.post("/register")
def register(email: str, tasks: BackgroundTasks):
    tasks.add_task(send_email, email, text="Welcome!")
    return "registered"

url = serve(app, 8003)
start = time.perf_counter()
print(httpx2.post(url + "/register?email=asha@example.com").json(), f"after {time.perf_counter() - start:.2f}s, outbox: {outbox}")
time.sleep(0.5)
print("later:", outbox)
```

## 13.1 A job the client can follow

```python
app = FastAPI()
jobs: dict[str, dict] = {}

def build_report(job_id: str):
    for pct in (25, 50, 75, 100):
        time.sleep(0.1)
        jobs[job_id]["progress"] = pct
    jobs[job_id].update(state="done", result="report.pdf")

@app.post("/reports", status_code=202)
def start_report(tasks: BackgroundTasks, response: Response):
    job_id = uuid.uuid4().hex
    jobs[job_id] = {"state": "running", "progress": 0}
    tasks.add_task(build_report, job_id)
    response.headers["Location"] = f"/reports/{job_id}"
    return {"job_id": job_id}

@app.get("/reports/{job_id}")
def report_status(job_id: str):
    if job_id not in jobs:
        raise HTTPException(404, "No such job")
    return jobs[job_id]

url = serve(app, 8003)
where = httpx2.post(url + "/reports").headers["location"]
while (state := httpx2.get(url + where).json())["state"] != "done":
    print(state)
    time.sleep(0.15)
print(state)
```

**Limits:** background tasks live in the server's memory. If it restarts, they are lost, and other workers cannot see them. For important or heavy work use a job queue such as Celery, ARQ or Dramatiq.

Do not use a database session from the request inside a background task. Pass the id and open a new session.

**Practice:** add `DELETE /reports/{job_id}` that asks a running job to stop.

---

# Part 14: Streaming

Send data piece by piece: large exports, live progress, AI answers.

## 14.1 JSON Lines: one object per line

Just `yield` and declare the type.

```python
class Row(BaseModel):
    id: int
    name: str

app = FastAPI()

@app.get("/export")
def export() -> Iterable[Row]:
    for i in range(3):
        yield Row(id=i, name=f"row {i}")

r = TestClient(app).get("/export")
print(r.headers["content-type"])
for line in r.iter_lines():
    print(json.loads(line))
```

## 14.2 Server-Sent Events: live updates for browsers

```python
from fastapi.sse import EventSourceResponse, ServerSentEvent

app = FastAPI()

@app.get("/progress", response_class=EventSourceResponse)
async def progress() -> AsyncIterable[ServerSentEvent]:
    for pct in (30, 60, 100):
        await asyncio.sleep(0.2)
        yield ServerSentEvent(data={"percent": pct}, event="progress", id=str(pct))
    yield ServerSentEvent(raw_data="finished", event="end")

url = serve(app, 8004)
start = time.perf_counter()
with httpx2.stream("GET", url + "/progress") as r:
    for line in r.iter_lines():
        if line:
            print(f"{time.perf_counter() - start:.1f}s  {line}")
```

In a web page: `new EventSource("/progress").addEventListener("progress", e => ...)`. The browser reconnects by itself and sends the last `id` in the `Last-Event-ID` header, so you can continue from there:

```python
app = FastAPI()
messages = ["one", "two", "three", "four"]

@app.get("/feed", response_class=EventSourceResponse)
async def feed(last_event_id: Annotated[int, Header()] = -1) -> AsyncIterable[ServerSentEvent]:
    for i, text in enumerate(messages):
        if i > last_event_id:
            yield ServerSentEvent(data=text, id=str(i))

print(TestClient(app).get("/feed", headers={"Last-Event-ID": "1"}).text)
```

## 14.3 Bytes and text

```python
app = FastAPI()

class TextStream(StreamingResponse):
    media_type = "text/plain"

@app.get("/poem", response_class=TextStream)                # short form: yield directly
def poem():
    yield "roses are red\n"
    yield "servers are blue\n"

def csv_rows():
    yield "id,square\n"
    for i in range(3):
        yield f"{i},{i * i}\n"

@app.get("/data.csv")                                       # long form: when you need extra headers
def data_csv() -> StreamingResponse:
    return StreamingResponse(csv_rows(), media_type="text/csv", headers={"Content-Disposition": 'attachment; filename="data.csv"'})

client = TestClient(app)
print(client.get("/poem").text)
r = client.get("/data.csv")
print(r.headers["content-type"], "|", r.headers["content-disposition"])
print(r.text)
```

With `yield`, your code starts after the headers are sent, so setting `response.headers` there has no effect.

## 14.4 Stop when the client leaves

When the client disconnects, the generator is cancelled at its next `await`. Clean up in `finally`.

```python
app = FastAPI()
events = []

@app.get("/endless", response_class=EventSourceResponse)
async def endless() -> AsyncIterable[int]:
    n = 0
    try:
        while True:
            n += 1
            yield n
            await asyncio.sleep(0.05)
    finally:
        events.append("cleaned up")

url = serve(app, 8004)
with httpx2.stream("GET", url + "/endless") as r:
    for i, line in enumerate(r.iter_lines()):
        if i > 3:
            break                                          # leave early
time.sleep(0.3)
print(events)
```

**An error in the middle cannot change the status code**, because 200 was already sent. Send an error event instead.

**Practice:** stream a countdown with SSE, and send an `error` event if the start number is above 10.

---

# Part 15: WebSockets

A connection where both sides can send at any time. Use it for chat and games. For one-way updates SSE is simpler.

## 15.1 Echo

```python
app = FastAPI()

@app.websocket("/echo")
async def echo(ws: WebSocket):
    await ws.accept()
    try:
        while True:
            text = await ws.receive_text()
            await ws.send_text(f"you said {text}")
    except WebSocketDisconnect:
        pass                                               # the client left: normal

with TestClient(app).websocket_connect("/echo") as ws:
    ws.send_text("hello")
    print(ws.receive_text())
```

## 15.2 Parameters, validation and login

```python
from pydantic import ValidationError

class Move(BaseModel):
    x: int = Field(ge=0, le=9)
    y: int = Field(ge=0, le=9)

async def player(token: Annotated[str | None, Query()] = None) -> str:
    if token != "secret":
        raise WebSocketException(code=status.WS_1008_POLICY_VIOLATION, reason="Log in first")
    return "asha"

app = FastAPI()

@app.websocket("/games/{game_id}")
async def game(ws: WebSocket, game_id: int, name: Annotated[str, Depends(player)]):
    await ws.accept()
    try:
        while True:
            try:
                move = Move.model_validate_json(await ws.receive_text())
                await ws.send_json({"game": game_id, "player": name, "move": move.model_dump()})
            except ValidationError as e:
                await ws.send_json({"error": e.errors()[0]["msg"]})
    except WebSocketDisconnect:
        pass

client = TestClient(app)
with client.websocket_connect("/games/7?token=secret") as ws:
    ws.send_json({"x": 1, "y": 2}); print(ws.receive_json())
    ws.send_json({"x": 99, "y": 2}); print(ws.receive_json())
try:
    with client.websocket_connect("/games/7"):
        pass
except WebSocketDisconnect as e:
    print("refused:", e.code, e.reason)
```

CORS does not cover WebSockets. In production also check `ws.headers["origin"]`. Tokens in a URL can end up in logs, so use short-lived ones or a cookie.

## 15.3 A chat room

```python
class Rooms:
    def __init__(self):
        self.rooms: dict[str, set[WebSocket]] = {}

    async def join(self, room, ws):
        await ws.accept()
        self.rooms.setdefault(room, set()).add(ws)

    def leave(self, room, ws):
        self.rooms.get(room, set()).discard(ws)

    async def send(self, room, text):
        for ws in list(self.rooms.get(room, ())):
            try:
                await ws.send_text(text)
            except (WebSocketDisconnect, RuntimeError):
                self.leave(room, ws)

rooms = Rooms()
app = FastAPI()

@app.websocket("/chat/{room}/{name}")
async def chat(ws: WebSocket, room: str, name: str):
    await rooms.join(room, ws)
    await rooms.send(room, f"* {name} joined")
    try:
        while True:
            await rooms.send(room, f"{name}: {await ws.receive_text()}")
    except WebSocketDisconnect:
        rooms.leave(room, ws)
        await rooms.send(room, f"* {name} left")

with TestClient(app) as client:
    with client.websocket_connect("/chat/tea/asha") as asha:
        print("asha sees:", asha.receive_text())
        with client.websocket_connect("/chat/tea/ravi") as ravi:
            print("asha sees:", asha.receive_text()); ravi.receive_text()
            ravi.send_text("hello!")
            print("asha sees:", asha.receive_text())
        print("asha sees:", asha.receive_text())
```

This keeps connections in one process. With several workers, pass messages between them through Redis.

## 15.4 A real client over the network

```python
import websockets

url = serve(app, 8005)
async with websockets.connect(url.replace("http", "ws") + "/chat/net/meera") as ws:
    print(await ws.recv())
    await ws.send("hi from the network")
    print(await ws.recv())
```

**Practice:** send every new member the last five messages of the room.

---

# Part 16: Startup, Shutdown and Shared Resources

Open expensive things once (an HTTP client, a pool, an AI model) and share them between requests.

## 16.1 Lifespan dependencies

```python
log = []

async def load_model():
    log.append("load the model")                           # once, when the app starts
    yield {"name": "tiny-model", "uses": 0}
    log.append("free the memory")                          # once, when it stops

ModelDep = Annotated[dict, Depends(load_model, scope="lifespan")]
app = FastAPI()

@app.get("/predict")
def predict(model: ModelDep):
    model["uses"] += 1
    return model

with TestClient(app) as client:                            # "with" runs startup and shutdown
    call(client, "GET", "/predict")
    call(client, "GET", "/predict")
print(log)
```

**In tests, `with TestClient(app)` is required** for startup code. Without `with`, it does not run.

## 16.2 Share one HTTP client

```python
weather_api = FastAPI()                                    # pretend this is someone else's service

@weather_api.get("/today")
def today(city: str):
    return {"city": city, "celsius": 31}

weather_url = serve(weather_api, 8006)

async def http_client():
    async with httpx2.AsyncClient(base_url=weather_url, timeout=5) as c:
        yield c

HttpDep = Annotated[httpx2.AsyncClient, Depends(http_client, scope="lifespan")]
app = FastAPI()

@app.get("/advice")
async def advice(city: str, http: HttpDep):
    try:
        r = await http.get("/today", params={"city": city})
        r.raise_for_status()
    except httpx2.HTTPError:
        raise HTTPException(502, "The weather service is not available")
    return "take water" if r.json()["celsius"] > 30 else "take a jacket"

with TestClient(app) as client:
    call(client, "GET", "/advice?city=Pune")
    stop(8006)
    call(client, "GET", "/advice?city=Pune")
```

Never open a new client for each request: reusing connections is much faster.

## 16.3 Startup work that no endpoint uses

```python
def warm_up():
    print("creating tables, filling caches...")

app = FastAPI(dependencies=[Depends(warm_up, scope="lifespan")])
with TestClient(app):
    print("running")
```

## 16.4 The lifespan function

You will see this form in most existing code, and libraries need it. It is still fully supported.

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.cache = {"ready": True}
    yield
    app.state.cache.clear()

app = FastAPI(lifespan=lifespan)

@app.get("/state")
def state(request: Request):
    return request.app.state.cache

with TestClient(app) as client:
    call(client, "GET", "/state")
```

`@app.on_event("startup")` is the oldest form and is deprecated.

**Practice:** share a counter that is loaded from a file at startup and saved at shutdown.

---

# Part 17: Settings

Never write passwords or addresses into code. Read them from environment variables.

```python
from functools import lru_cache
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

FilePath("practice.env").write_text("SHOP_APP_NAME=From the file\nSHOP_API_KEY=abc123\nSHOP_DB__HOST=db.local\n")

class DbSettings(BaseModel):
    host: str = "localhost"
    port: int = 5432

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file="practice.env", env_prefix="SHOP_", env_nested_delimiter="__")
    app_name: str = "Shop"
    debug: bool = False
    api_key: SecretStr                                     # required, and hidden when printed
    db: DbSettings = DbSettings()

@lru_cache                                                 # read the file only once
def get_settings() -> Settings:
    return Settings()

SettingsDep = Annotated[Settings, Depends(get_settings)]
app = FastAPI()

@app.get("/about")
def about(settings: SettingsDep):
    return {"name": settings.app_name, "debug": settings.debug, "db": settings.db.host}

call(TestClient(app), "GET", "/about")
print(get_settings().api_key, "->", get_settings().api_key.get_secret_value())

os.environ["SHOP_DEBUG"] = "true"                          # real environment variables win over the file
get_settings.cache_clear()
call(TestClient(app), "GET", "/about")
del os.environ["SHOP_DEBUG"]
```

Add your `.env` file to `.gitignore`. A missing `api_key` stops the app at once, which is better than failing later.

**Practice:** add an `environment` setting (`dev` or `prod`) and hide `/docs` in `prod`.

---
# Part 18: Databases

**SQLModel** combines SQLAlchemy (the database toolkit) and Pydantic. We use SQLite, which is just a file. For Postgres you change only the address.

## 18.1 Tables and models

One table model, plus separate models for input and output.

```python
from sqlalchemy import event
from sqlalchemy.orm import clear_mappers
from sqlmodel import Field as Column, Relationship, Session, SQLModel, col, create_engine, func, select

def fresh_models():
    """Lets you run a cell with table models again in a notebook. Not needed in normal files."""
    SQLModel.metadata.clear()
    clear_mappers()

fresh_models()

class TeamBase(SQLModel):
    name: str = Column(index=True, unique=True)

class Team(TeamBase, table=True):
    id: int | None = Column(default=None, primary_key=True)
    heroes: list["Hero"] = Relationship(back_populates="team")

class HeroBase(SQLModel):
    name: str = Column(min_length=2, index=True)
    age: int | None = Column(default=None, ge=0)
    team_id: int | None = Column(default=None, foreign_key="team.id")

class Hero(HeroBase, table=True):                          # the table
    id: int | None = Column(default=None, primary_key=True)
    secret_name: str
    team: Team | None = Relationship(back_populates="heroes")

class HeroCreate(HeroBase):                                # what clients send
    secret_name: str

class HeroPublic(HeroBase):                                # what clients see: no secret
    id: int

class HeroUpdate(SQLModel):                                # everything optional
    name: str | None = None
    age: int | None = None
    team_id: int | None = None

print("tables:", list(SQLModel.metadata.tables))
```

(`Column` is SQLModel's `Field`, renamed here so it does not replace Pydantic's `Field`. In your own files just import `Field` from `sqlmodel`.)

## 18.2 Engine and session

```python
def make_engine(url):
    engine = create_engine(url, connect_args={"check_same_thread": False} if url.startswith("sqlite") else {})
    if url.startswith("sqlite"):
        @event.listens_for(engine, "connect")
        def switch_on_foreign_keys(connection, _):
            connection.execute("PRAGMA foreign_keys=ON")   # SQLite ignores them otherwise
    return engine

engine = make_engine("sqlite:///heroes.db")
SQLModel.metadata.drop_all(engine)                         # start clean; never do this in a real app
SQLModel.metadata.create_all(engine)

def get_session():
    with Session(engine) as session:                       # one session per request
        yield session

SessionDep = Annotated[Session, Depends(get_session)]
```

## 18.3 CRUD

```python
from sqlalchemy.exc import IntegrityError

def hero_or_404(hero_id: int, session: SessionDep) -> Hero:
    hero = session.get(Hero, hero_id)
    if hero is None:
        raise HTTPException(404, "Hero not found")
    return hero

HeroDep = Annotated[Hero, Depends(hero_or_404)]
app = FastAPI()

@app.exception_handler(IntegrityError)
def conflict(request: Request, exc: IntegrityError):       # duplicate names, unknown teams
    return JSONResponse({"detail": "This conflicts with existing data"}, status_code=409)

@app.post("/teams", status_code=201)
def create_team(data: TeamBase, session: SessionDep) -> Team:
    team = Team.model_validate(data)
    session.add(team); session.commit(); session.refresh(team)
    return team

@app.post("/heroes", response_model=HeroPublic, status_code=201)
def create_hero(data: HeroCreate, session: SessionDep):
    hero = Hero.model_validate(data)
    session.add(hero)
    session.commit()
    session.refresh(hero)                                  # reads the new id
    return hero

@app.get("/heroes", response_model=list[HeroPublic])
def list_heroes(session: SessionDep, min_age: int | None = None, offset: int = 0, limit: Annotated[int, Query(le=100)] = 20):
    query = select(Hero).order_by(col(Hero.id)).offset(offset).limit(limit)
    if min_age is not None:
        query = query.where(col(Hero.age) >= min_age)
    return session.exec(query).all()

@app.get("/heroes/{hero_id}", response_model=HeroPublic)
def get_hero(hero: HeroDep):
    return hero

@app.patch("/heroes/{hero_id}", response_model=HeroPublic)
def update_hero(hero: HeroDep, data: HeroUpdate, session: SessionDep):
    hero.sqlmodel_update(data.model_dump(exclude_unset=True))
    session.add(hero); session.commit(); session.refresh(hero)
    return hero

@app.delete("/heroes/{hero_id}", status_code=204)
def delete_hero(hero: HeroDep, session: SessionDep) -> None:
    session.delete(hero); session.commit()

client = TestClient(app)
call(client, "POST", "/teams", json={"name": "Pune"})
call(client, "POST", "/heroes", json={"name": "Shakti", "age": 30, "secret_name": "Asha", "team_id": 1})
call(client, "POST", "/heroes", json={"name": "Vayu", "age": 20, "secret_name": "Ravi", "team_id": 1})
call(client, "GET", "/heroes?min_age=25")
call(client, "PATCH", "/heroes/2", json={"age": 21})
call(client, "DELETE", "/heroes/2")
call(client, "GET", "/heroes/2")
call(client, "POST", "/teams", json={"name": "Pune"})                                            # duplicate
call(client, "POST", "/heroes", json={"name": "Agni", "secret_name": "x", "team_id": 99});       # unknown team
```

## 18.4 Relationships

```python
class TeamWithHeroes(TeamBase):
    id: int
    heroes: list[HeroPublic] = []

@app.get("/teams/{team_id}", response_model=TeamWithHeroes)
def team(team_id: int, session: SessionDep):
    found = session.get(Team, team_id)
    if found is None:
        raise HTTPException(404, "Team not found")
    return found

@app.get("/stats")
def stats(session: SessionDep) -> dict[str, int]:
    rows = session.exec(select(Team.name, func.count(col(Hero.id))).join(Hero, isouter=True).group_by(Team.name))
    return dict(rows.all())

client = TestClient(app)
call(client, "GET", "/teams/1")
call(client, "GET", "/stats");
```

**The N+1 problem.** Reading `team.heroes` for 100 teams runs 101 queries. `selectinload` makes it 2:

```python
from sqlalchemy.orm import selectinload

queries = []
@event.listens_for(engine, "before_cursor_execute")
def count(conn, cursor, statement, *rest):
    queries.append(statement)

with Session(engine) as s:
    for i in range(5):
        s.add(Team(name=f"team {i}", heroes=[Hero(name=f"h{i}", secret_name="s")]))
    s.commit()

for label, query in (("lazy", select(Team)), ("selectinload", select(Team).options(selectinload(Team.heroes)))):
    with Session(engine) as s:
        queries.clear()
        total = sum(len(t.heroes) for t in s.exec(query))
        print(f"{label:13s}{total} heroes, {len(queries)} queries")
```

## 18.5 All or nothing

Changes are saved only at `commit()`. If anything fails before that, nothing is saved.

```python
def move_all(session: Session, from_team: int, to_team: int):
    for hero in session.exec(select(Hero).where(Hero.team_id == from_team)):
        hero.team_id = to_team
        session.add(hero)
    if session.get(Team, to_team) is None:                 # we notice the mistake late, after the changes
        raise ValueError("no such team")
    session.commit()

with Session(engine, autoflush=False) as s:                # autoflush=False: send nothing to the database early
    try:
        move_all(s, 1, 99)
    except ValueError as e:
        print("failed:", e)
with Session(engine) as s:
    print("still in team 1:", len(s.exec(select(Hero).where(Hero.team_id == 1)).all()))
```

**Always build queries with `select(...)`.** Never put user input into SQL text with f-strings: that allows SQL injection.

## 18.6 The async version

Worth it only when your database driver is async.

```python
from sqlalchemy.ext.asyncio import create_async_engine
from sqlmodel.ext.asyncio.session import AsyncSession

async def database():
    async_engine = create_async_engine("sqlite+aiosqlite:///heroes.db")       # Postgres: postgresql+asyncpg://...
    yield async_engine
    await async_engine.dispose()

EngineDep = Annotated[Any, Depends(database, scope="lifespan")]

async def async_session(async_engine: EngineDep):
    async with AsyncSession(async_engine, expire_on_commit=False) as session:
        yield session

async_app = FastAPI()

@async_app.get("/heroes", response_model=list[HeroPublic])
async def async_heroes(session: Annotated[AsyncSession, Depends(async_session)]):
    return (await session.exec(select(Hero).limit(2))).all()

with TestClient(async_app) as client:
    call(client, "GET", "/heroes")
```

Lazy loading (`team.heroes`) does not work with async sessions. Use `selectinload`.

## 18.7 Changing tables later

`create_all` never changes existing tables. In real projects use **Alembic**, which writes migration scripts:

```bash
uv add alembic
uv run alembic init migrations
uv run alembic revision --autogenerate -m "add hero age"
uv run alembic upgrade head
```

**Practice:** add a many-to-many relationship between `Hero` and `Mission` with a link table.

---

# Part 19: Security

Two questions: **who are you?** (authentication, 401) and **may you do this?** (authorization, 403).

## 19.1 API key: for programs

```python
from fastapi.security import APIKeyHeader, HTTPBasic, HTTPBasicCredentials, OAuth2PasswordBearer, OAuth2PasswordRequestForm, SecurityScopes

KEY_HASHES = {hashlib.sha256(b"key-for-asha").hexdigest(): "asha"}       # store hashes, not the keys

def client_name(key: Annotated[str, Security(APIKeyHeader(name="X-API-Key"))]) -> str:
    name = KEY_HASHES.get(hashlib.sha256(key.encode()).hexdigest())
    if name is None:
        raise HTTPException(401, "Invalid API key")
    return name

app = FastAPI()

@app.get("/data")
def data(name: Annotated[str, Depends(client_name)]):
    return f"data for {name}"

client = TestClient(app)
call(client, "GET", "/data")
call(client, "GET", "/data", headers={"X-API-Key": "wrong"})
call(client, "GET", "/data", headers={"X-API-Key": "key-for-asha"});
```

Using a class from `fastapi.security` also adds the **Authorize** button to `/docs`.

## 19.2 HTTP Basic: quick protection for internal pages

```python
def basic_user(c: Annotated[HTTPBasicCredentials, Depends(HTTPBasic())]) -> str:
    name_ok = secrets.compare_digest(c.username.encode(), b"admin")       # compare_digest takes the same time
    pass_ok = secrets.compare_digest(c.password.encode(), b"swordfish")   # for right and wrong guesses
    if not (name_ok and pass_ok):
        raise HTTPException(401, "Wrong name or password", headers={"WWW-Authenticate": "Basic"})
    return c.username

app = FastAPI()

@app.get("/internal")
def internal(user: Annotated[str, Depends(basic_user)]):
    return user

client = TestClient(app)
call(client, "GET", "/internal", auth=("admin", "guess"))
call(client, "GET", "/internal", auth=("admin", "swordfish"));
```

## 19.3 Store passwords correctly

Never store a password. Store a slow, salted hash.

```python
from pwdlib import PasswordHash

passwords = PasswordHash.recommended()                     # Argon2
h1, h2 = passwords.hash("tiger"), passwords.hash("tiger")
print(h1[:45], "...")
print("same password, different hashes:", h1 != h2)
print(passwords.verify("tiger", h1), passwords.verify("lion", h1))
```

## 19.4 Tokens: JWT

A signed text the client sends with each request. Anyone can **read** it; only you can **make** it.

```python
import jwt

SECRET_KEY = secrets.token_hex(32)                         # in real use: a fixed secret from your settings

def make_token(user: str, scopes: list[str], minutes: int = 30) -> str:
    now = datetime.now(timezone.utc)
    return jwt.encode({"sub": user, "scope": " ".join(scopes), "iat": now, "exp": now + timedelta(minutes=minutes)}, SECRET_KEY, algorithm="HS256")

token = make_token("asha", ["notes:read"])
print(jwt.decode(token, options={"verify_signature": False}))      # readable without the key: put no secrets inside
for label, bad in (("expired", make_token("asha", [], minutes=-1)), ("changed", token[:-4] + "AAAA")):
    try:
        jwt.decode(bad, SECRET_KEY, algorithms=["HS256"])
    except jwt.InvalidTokenError as e:
        print(f"{label}: {type(e).__name__}")
```

## 19.5 Complete login with scopes

```python
class User(BaseModel):
    username: str
    scopes: list[str]
    disabled: bool = False

class StoredUser(User):
    password_hash: str

USERS = {
    "asha": StoredUser(username="asha", scopes=["notes:read", "notes:write"], password_hash=passwords.hash("tiger")),
    "ravi": StoredUser(username="ravi", scopes=["notes:read"], password_hash=passwords.hash("lion")),
}
DUMMY_HASH = passwords.hash("nobody")
oauth2 = OAuth2PasswordBearer(tokenUrl="token", scopes={"notes:read": "Read notes", "notes:write": "Write notes"})

def current_user(needed: SecurityScopes, token: Annotated[str, Depends(oauth2)]) -> User:
    not_logged_in = HTTPException(401, "Could not check your login", headers={"WWW-Authenticate": "Bearer"})
    try:
        claims = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])       # always name the algorithms
    except jwt.InvalidTokenError:
        raise not_logged_in
    user = USERS.get(claims.get("sub"))
    if user is None or user.disabled:
        raise not_logged_in
    if not set(needed.scopes) <= set(claims["scope"].split()):
        raise HTTPException(403, f"You need: {needed.scope_str}")
    return User(**user.model_dump())

app = FastAPI()

@app.post("/token")
def log_in(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = USERS.get(form.username)
    correct = passwords.verify(form.password, user.password_hash if user else DUMMY_HASH)   # same time for unknown names
    if not user or not correct:
        raise HTTPException(401, "Wrong name or password", headers={"WWW-Authenticate": "Bearer"})
    granted = [s for s in user.scopes if not form.scopes or s in form.scopes]
    return {"access_token": make_token(user.username, granted), "token_type": "bearer"}

@app.get("/notes")
def read_notes(user: Annotated[User, Security(current_user, scopes=["notes:read"])]):
    return f"notes of {user.username}"

@app.post("/notes")
def write_note(user: Annotated[User, Security(current_user, scopes=["notes:write"])]):
    return f"saved by {user.username}"

client = TestClient(app)

def login(client, username, password, url="/token"):
    r = client.post(url, data={"username": username, "password": password})
    r.raise_for_status()
    return {"Authorization": f"Bearer {r.json()['access_token']}"}

call(client, "GET", "/notes")
call(client, "POST", "/token", data={"username": "asha", "password": "guess"})
asha, ravi = login(client, "asha", "tiger"), login(client, "ravi", "lion")
call(client, "GET", "/notes", headers=ravi)
call(client, "POST", "/notes", headers=ravi)
call(client, "POST", "/notes", headers=asha);
```

Run `serve(app, 8007)` and try the **Authorize** button in `/docs`.

## 19.6 Check who owns the data

The most common security hole in APIs: a logged-in user changes the id in the address and reads someone else's data.

```python
LETTERS = {1: ("asha", "secret plan"), 2: ("ravi", "shopping list")}

def own_letter(letter_id: int, user: Annotated[User, Security(current_user)]) -> str:
    owner, text = LETTERS.get(letter_id, (None, None))
    if owner != user.username:
        raise HTTPException(404, "Letter not found")       # 404, so nobody learns that it exists
    return text

@app.get("/letters/{letter_id}")
def letter(text: Annotated[str, Depends(own_letter)]):
    return text

client = TestClient(app)
call(client, "GET", "/letters/1", headers=asha)
call(client, "GET", "/letters/1", headers=ravi);
```

## 19.7 Checklist

| Risk | Do this |
|---|---|
| Stolen tokens | HTTPS only, short life, refresh tokens |
| Password guessing | Limit attempts (24.2) |
| Reading others' data | Check ownership in every query |
| Too many fields accepted or returned | Separate input and output models (8.1) |
| Cookies used by another site | `samesite`, plus a CSRF token |
| Leaked keys | Environment variables, never in code |
| Your server fetches a URL from a user | Allow only known hosts |

For "log in with Google" use a library such as Authlib, or a service such as Auth0 or Keycloak. Do not write your own.

**Practice:** add refresh tokens: a long-lived token that can only be used at `/refresh`.

---

# Part 20: Bigger Apps, Routers and Versions

## 20.1 APIRouter

```python
users_router = APIRouter(prefix="/users", tags=["users"])

@users_router.get("/")
def all_users():
    return ["asha"]

@users_router.get("/{name}")
def one_user(name: str):
    return name

shop_router = APIRouter(prefix="/shop", tags=["shop"])
shop_router.include_router(users_router)                   # routers can contain routers

app = FastAPI()
app.include_router(users_router)
app.include_router(shop_router)
print(list(app.openapi()["paths"]))
```

## 20.2 Versions

```python
v1, v2 = APIRouter(prefix="/v1"), APIRouter(prefix="/v2")

@v1.get("/price", deprecated=True)
def price_v1():
    return 100

@v2.get("/price")
def price_v2():
    return {"amount": 100, "currency": "INR"}

app = FastAPI()
app.include_router(v1); app.include_router(v2)
client = TestClient(app)
call(client, "GET", "/v1/price")
call(client, "GET", "/v2/price");
```

## 20.3 Mount a separate app

A mounted app has its own docs, middleware and error handlers.

```python
main, admin_app = FastAPI(title="Public"), FastAPI(title="Admin")

@admin_app.get("/users")
def admin_users():
    return ["everyone"]

main.mount("/admin", admin_app)
client = TestClient(main)
call(client, "GET", "/admin/users")
print("in the public docs:", list(main.openapi()["paths"]), "| admin docs:", client.get("/admin/docs").status_code)
```

## 20.4 A real project layout

```text
fastapi-practice/
├── pyproject.toml
├── shop/
│   ├── __init__.py
│   ├── main.py            creates the app, includes the routers
│   ├── settings.py        configuration
│   ├── dependencies.py    shared dependencies
│   ├── db.py              engine and session
│   └── items/
│       ├── __init__.py
│       ├── router.py      HTTP only
│       ├── schemas.py     Pydantic models
│       └── service.py     business logic, no HTTP
└── tests/
```

Let us write a small version and import it:

```python
files = {
    "shop/__init__.py": "",
    "shop/items/__init__.py": "",
    "shop/items/schemas.py": '''
from pydantic import BaseModel, Field


class Item(BaseModel):
    name: str
    price: int = Field(gt=0)
''',
    "shop/items/service.py": '''
from .schemas import Item


class NameTaken(Exception):
    pass


class ItemService:
    def __init__(self):
        self.items: dict[str, Item] = {}

    def add(self, item: Item) -> Item:
        if item.name in self.items:
            raise NameTaken(item.name)
        self.items[item.name] = item
        return item
''',
    "shop/dependencies.py": '''
from typing import Annotated

from fastapi import Depends

from .items.service import ItemService


def get_items():
    yield ItemService()


ItemsDep = Annotated[ItemService, Depends(get_items, scope="lifespan")]
''',
    "shop/items/router.py": '''
from fastapi import APIRouter

from ..dependencies import ItemsDep
from .schemas import Item

router = APIRouter(prefix="/items", tags=["items"])


@router.post("/", status_code=201)
def add_item(item: Item, items: ItemsDep) -> Item:
    return items.add(item)


@router.get("/")
def list_items(items: ItemsDep) -> list[Item]:
    return list(items.items.values())
''',
    "shop/main.py": '''
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

from .items.router import router as items_router
from .items.service import NameTaken

app = FastAPI(title="Shop")
app.include_router(items_router)


@app.exception_handler(NameTaken)
def name_taken(request: Request, exc: NameTaken):
    return JSONResponse({"detail": f"{exc} already exists"}, status_code=409)
''',
}
for name, text in files.items():
    path = FilePath(name)
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(text.lstrip(), encoding="utf-8")

if os.getcwd() not in sys.path:
    sys.path.insert(0, os.getcwd())
for name in [m for m in sys.modules if m == "shop" or m.startswith("shop.")]:
    del sys.modules[name]                                  # so that changes are read again
from shop.main import app as shop_app

with TestClient(shop_app) as client:
    call(client, "POST", "/items/", json={"name": "Lamp", "price": 5})
    call(client, "POST", "/items/", json={"name": "Lamp", "price": 9})
    call(client, "GET", "/items/")
```

Run it from the terminal with `uv run fastapi dev shop/main.py`.

**Practice:** add an `orders` package that uses `ItemsDep` to check that an item exists.

---

# Part 21: The Documentation Page

## 21.1 Describe your API

```python
app = FastAPI(
    title="Tea Shop", version="1.2.0", summary="Order tea online",
    description="## What you can do\n* Browse teas\n* **Order** them",
    contact={"name": "Support", "email": "help@example.com"},
    openapi_tags=[{"name": "teas", "description": "Everything about tea"}],
)

class Tea(BaseModel):
    model_config = ConfigDict(json_schema_extra={"examples": [{"name": "Assam", "grams": 100}]})
    name: str = Field(description="The name on the packet")
    grams: int = Field(examples=[100, 250])

@app.post("/teas", tags=["teas"], summary="Add a tea", response_description="The new tea")
def add_tea(tea: Annotated[Tea, Body(openapi_examples={
    "normal": {"summary": "A normal tea", "value": {"name": "Assam", "grams": 100}},
    "wrong": {"summary": "This one fails", "value": {"name": "Assam", "grams": "many"}},
})]) -> Tea:
    """
    Adds a tea to the shop.

    The docstring supports **Markdown**.
    """
    return tea

@app.get("/secret", include_in_schema=False)
def hidden():
    return "works, but is not in the docs"

print("look at", serve(app, 8008) + "/docs")
op = app.openapi()["paths"]["/teas"]["post"]
print(op["summary"], "|", op["tags"], "|", list(op["requestBody"]["content"]["application/json"]["examples"]))
```

## 21.2 Generate client code

Tools can write a typed client from `/openapi.json`. Short operation names make it nicer.

```python
app = FastAPI(generate_unique_id_function=lambda route: f"{route.tags[0]}-{route.name}" if route.tags else route.name)

@app.get("/teas", tags=["teas"])
def list_teas() -> list[str]:
    return ["Assam"]

print(app.openapi()["paths"]["/teas"]["get"]["operationId"])
FilePath("openapi.json").write_text(json.dumps(app.openapi(), indent=2));
```

```bash
npx @hey-api/openapi-ts -i openapi.json -o client      # TypeScript, needs Node.js
```

## 21.3 Webhooks: document what you will send

```python
app = FastAPI()

class OrderPaid(BaseModel):
    order_id: int

@app.webhooks.post("order-paid")
def order_paid(body: OrderPaid):
    """We call your address with this when an order is paid."""

print(list(app.openapi()["webhooks"]))
```

## 21.4 Hide or protect the docs

```python
in_production = True
app = FastAPI(openapi_url=None if in_production else "/openapi.json")      # no schema means no docs pages
print(TestClient(app).get("/docs").status_code)
```

**Practice:** serve `/docs` only to users who pass the HTTP Basic check from 19.2, using `get_swagger_ui_html` from `fastapi.openapi.docs`.

---

# Part 22: HTML Pages and Frontends

## 22.1 Templates and static files

```python
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates

FilePath("static").mkdir(exist_ok=True); FilePath("templates").mkdir(exist_ok=True)
FilePath("static/style.css").write_text("body { font-family: sans-serif }")
FilePath("templates/hello.html").write_text("""<html><head><link rel="stylesheet" href="{{ url_for('static', path='style.css') }}"></head>
<body><h1>Hello {{ name }}</h1>{% for t in teas %}<li>{{ t }}</li>{% endfor %}</body></html>""")

app = FastAPI()
app.mount("/static", StaticFiles(directory="static"), name="static")
templates = Jinja2Templates(directory="templates")

@app.get("/hello/{name}", response_class=HTMLResponse)
def hello(request: Request, name: str):
    return templates.TemplateResponse(request, "hello.html", {"name": name, "teas": ["Assam", "Nilgiri"]})

client = TestClient(app)
print(client.get("/hello/<script>").text)                  # dangerous text is escaped for you
print(client.get("/static/style.css").status_code)
```

## 22.2 A page with a form

```python
FilePath("templates/form.html").write_text("""<form method="post"><input name="tea"><button>Order</button></form><p>{{ message }}</p>""")

@app.get("/order", response_class=HTMLResponse)
def order_form(request: Request, done: str = ""):
    return templates.TemplateResponse(request, "form.html", {"message": f"Ordered {done}" if done else ""})

@app.post("/order")
def order_submit(tea: Annotated[str, Form()]) -> RedirectResponse:
    return RedirectResponse("/order?" + urlencode({"done": tea}), status_code=303)       # 303: reload will not order twice

print(TestClient(app).post("/order", data={"tea": "Assam & milk"}).text)
```

## 22.3 Serve a built frontend (React, Vue, ...)

```python
FilePath("dist/assets").mkdir(parents=True, exist_ok=True)
FilePath("dist/index.html").write_text("<div id='app'>my frontend</div>")
FilePath("dist/assets/app.js").write_text("console.log('hi')")

app = FastAPI()

@app.get("/api/teas")
def teas():
    return ["Assam"]

app.frontend("/", directory="dist", fallback="index.html")               # API routes always win

client = TestClient(app)
browser = {"Accept": "text/html"}
print(client.get("/api/teas").json())
print(client.get("/", headers=browser).text)
print(client.get("/orders/42", headers=browser).text, "<- the frontend's own router handles this")
print(client.get("/assets/missing.js").status_code)
```

**Practice:** build a page that shows the live progress from 14.2 with `EventSource`.

---

# Part 23: Testing

## 23.1 TestClient with asserts

```python
app = FastAPI()

def current_user_name() -> str:
    raise HTTPException(401, "Log in first")

UserName = Annotated[str, Depends(current_user_name)]

@app.get("/me")
def me(name: UserName):
    return {"name": name}

def test_needs_login():
    r = TestClient(app).get("/me")
    assert r.status_code == 401
    assert r.json() == {"detail": "Log in first"}

test_needs_login(); print("passed")
```

## 23.2 Replace dependencies

This is why dependencies are so useful: no fake login, database or payment service is needed.

```python
def test_me():
    app.dependency_overrides[current_user_name] = lambda: "asha"
    try:
        assert TestClient(app).get("/me").json() == {"name": "asha"}
    finally:
        app.dependency_overrides.clear()                   # always clean up

test_me(); print("passed")
```

## 23.3 Async tests

```python
async def test_async():
    app.dependency_overrides[current_user_name] = lambda: "ravi"
    try:
        async with httpx2.AsyncClient(transport=httpx2.ASGITransport(app=app), base_url="http://test") as c:
            assert (await c.get("/me")).json() == {"name": "ravi"}
    finally:
        app.dependency_overrides.clear()

await test_async(); print("passed")
```

`ASGITransport` does not run startup code. Use `with TestClient(app)` when you need it.

## 23.4 A real pytest file

```python
FilePath("tests").mkdir(exist_ok=True)
FilePath("tests/test_notes.py").write_text('''
from typing import Annotated

import pytest
from fastapi import Depends, FastAPI, HTTPException
from fastapi.testclient import TestClient
from sqlmodel import Field, Session, SQLModel, create_engine
from sqlmodel.pool import StaticPool


class Note(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    text: str


def get_session():
    raise RuntimeError("tests must never reach the real database")


SessionDep = Annotated[Session, Depends(get_session)]
app = FastAPI()


@app.post("/notes", status_code=201)
def add(note: Note, session: SessionDep) -> Note:
    if not note.text:
        raise HTTPException(400, "Empty note")
    session.add(note)
    session.commit()
    session.refresh(note)
    return note


@app.get("/notes/{note_id}")
def get(note_id: int, session: SessionDep) -> Note:
    if (note := session.get(Note, note_id)) is None:
        raise HTTPException(404)
    return note


@pytest.fixture
def client():
    engine = create_engine("sqlite://", connect_args={"check_same_thread": False}, poolclass=StaticPool)   # in memory
    SQLModel.metadata.create_all(engine)
    with Session(engine) as session:
        app.dependency_overrides[get_session] = lambda: session
        with TestClient(app) as c:
            yield c
    app.dependency_overrides.clear()


def test_add_and_read(client):
    note_id = client.post("/notes", json={"text": "hi"}).json()["id"]
    assert client.get(f"/notes/{note_id}").json()["text"] == "hi"


def test_every_test_starts_empty(client):
    assert client.get("/notes/1").status_code == 404


@pytest.mark.parametrize("body, status", [({"text": ""}, 400), ({"text": "ok"}, 201)])
def test_status(client, body, status):
    assert client.post("/notes", json=body).status_code == status
''', encoding="utf-8")

print(subprocess.run([sys.executable, "-m", "pytest", "-q", "--color=no", "tests/test_notes.py"], capture_output=True, text=True).stdout[-300:])
```

In the terminal: `uv run pytest`.

**Practice:** test the login from Part 19: wrong password, missing scope, expired token.

---

# Part 24: Limits and Performance

## 24.1 Size limits

There is **no** size limit by default. Set one.

```python
app = FastAPI(max_body_size=1_000)                         # bytes, for every endpoint

@app.post("/text")
def text(body: Annotated[str, Body()]):
    return len(body)

@app.post("/photo", max_body_size=10_000)                  # the most specific limit wins
def photo(file: UploadFile):
    return file.size

@app.post("/album", max_body_size=10_000, form_limits={"max_files": 2})
def album(files: list[UploadFile]):
    return len(files)

client = TestClient(app)
call(client, "POST", "/text", json="x" * 500)
call(client, "POST", "/text", json="x" * 5_000)
call(client, "POST", "/photo", files={"file": b"x" * 5_000})
call(client, "POST", "/album", files=[("files", b"1"), ("files", b"2"), ("files", b"3")]);
```

## 24.2 Rate limiting

```python
from collections import defaultdict, deque

class RateLimit:
    def __init__(self, times: int, seconds: float):
        self.times, self.seconds, self.seen = times, seconds, defaultdict(deque)

    def __call__(self, request: Request):
        now, calls = time.monotonic(), self.seen[request.client.host]     # better: the user id
        while calls and now - calls[0] > self.seconds:
            calls.popleft()
        if len(calls) >= self.times:
            wait = self.seconds - (now - calls[0])
            raise HTTPException(429, "Too many requests", headers={"Retry-After": str(int(wait) + 1)})
        calls.append(now)

app = FastAPI()

@app.get("/limited", dependencies=[Depends(RateLimit(times=3, seconds=1))])
def limited():
    return "ok"

client = TestClient(app)
print([client.get("/limited").status_code for _ in range(5)])
time.sleep(1.1)
print("later:", client.get("/limited").status_code)
```

This counts per worker process. With several workers, keep the counters in Redis.

## 24.3 Caching

```python
app = FastAPI()
counter = {"calculated": 0}
cache: dict[str, tuple[float, Any]] = {}

def cached(key: str, seconds: float, make):
    expires, value = cache.get(key, (0, None))
    if time.monotonic() >= expires:
        value = make()
        cache[key] = (time.monotonic() + seconds, value)
    return value

def slow_report():
    counter["calculated"] += 1
    return {"total": 42}

@app.get("/report")
def report(request: Request, response: Response):
    data = cached("report", 60, slow_report)
    etag = f'"{hashlib.md5(json.dumps(data).encode()).hexdigest()}"' 
    if request.headers.get("if-none-match") == etag:
        return Response(status_code=304)                   # the browser already has this version
    response.headers["ETag"] = etag
    response.headers["Cache-Control"] = "private, max-age=30"
    return data

client = TestClient(app)
r = call(client, "GET", "/report")
print("second:", client.get("/report", headers={"If-None-Match": r.headers["etag"]}).status_code, "| calculated:", counter["calculated"])
```

## 24.4 Cursor paging for long lists

`offset=100000` makes the database count 100,000 rows. A cursor starts right after the last item you saw.

```python
ROWS = list(range(1, 8))

class PageOut(BaseModel):
    items: list[int]
    next_cursor: int | None

app = FastAPI()

@app.get("/rows")
def rows(cursor: int = 0, limit: Annotated[int, Query(ge=1, le=100)] = 3) -> PageOut:
    found = [r for r in ROWS if r > cursor][: limit + 1]   # SQL: WHERE id > :cursor ORDER BY id LIMIT :limit + 1
    return PageOut(items=found[:limit], next_cursor=found[limit - 1] if len(found) > limit else None)

client, cursor = TestClient(app), 0
while cursor is not None:
    page = client.get("/rows", params={"cursor": cursor}).json()
    print(page)
    cursor = page["next_cursor"]
```

## 24.5 Time limits

```python
app = FastAPI()

@app.get("/slow")
async def slow():
    try:
        async with asyncio.timeout(0.1):
            await asyncio.sleep(5)
    except TimeoutError:
        raise HTTPException(504, "This took too long")

call(TestClient(app), "GET", "/slow");
```

| To go faster | Do |
|---|---|
| First | Measure (Part 25). It is usually the database |
| Database | Indexes, fewer queries (18.4), paging |
| JSON | Declare return types (8.1) |
| Waiting on other services | `async` and doing things at the same time (11.2) |
| Heavy calculation | A job queue, or more workers |

**Practice:** make the rate limiter return `X-RateLimit-Remaining`.

---

# Part 25: Logging and Monitoring

## 25.1 A request id in every log line

```python
import logging
from contextvars import ContextVar

request_id: ContextVar[str] = ContextVar("request_id", default="-")

class JsonLines(logging.Formatter):
    def format(self, record):
        return json.dumps({"level": record.levelname, "message": record.getMessage(), "request_id": request_id.get()})

logger = logging.getLogger("shop")
logger.handlers = [logging.StreamHandler(sys.stdout)]
logger.handlers[0].setFormatter(JsonLines())
logger.setLevel(logging.INFO)
logger.propagate = False

app = FastAPI()

@app.middleware("http")
async def add_request_id(request: Request, call_next):
    request_id.set(request.headers.get("x-request-id") or uuid.uuid4().hex[:8])
    start = time.perf_counter()
    response = await call_next(request)
    logger.info("%s %s %s %.0fms", request.method, request.url.path, response.status_code, (time.perf_counter() - start) * 1000)
    response.headers["X-Request-ID"] = request_id.get()
    return response

@app.get("/buy")
def buy():
    logger.info("order created")                           # the id is added by itself
    return "ok"

TestClient(app).get("/buy", headers={"X-Request-ID": "abc"});
```

Do not log passwords, tokens or full request bodies.

## 25.2 Traces with OpenTelemetry

FastAPI has this built in. You only decide where the data goes.

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter

spans = InMemorySpanExporter()                             # keeps the data in memory so we can look at it
provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(spans))

app = FastAPI(telemetry={"tracer_provider": provider, "exclude": lambda scope: scope["path"] == "/health"})

def slow_dependency():
    time.sleep(0.02)

@app.get("/health")
def health():
    return "ok"

@app.get("/orders/{order_id}", dependencies=[Depends(slow_dependency)])
def get_order(order_id: int):
    with trace.get_tracer("shop", tracer_provider=provider).start_as_current_span("load from database"):     # your own step
        time.sleep(0.03)
    return order_id

client = TestClient(app)
client.get("/health"); client.get("/orders/7")
for s in sorted(spans.get_finished_spans(), key=lambda s: s.start_time):
    print(f"{(s.end_time - s.start_time) / 1e6:6.1f} ms  {s.name}")
```

To send traces, metrics and logs to a monitoring service, no code is needed:

```bash
export FASTAPI_OTEL_AUTO_CONFIGURE=true
export OTEL_SERVICE_NAME=my-api
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

## 25.3 Health checks

```python
app = FastAPI()
database_ok = {"value": True}

@app.get("/live", include_in_schema=False)
def live():
    return "alive"                                         # is the process running? If not: restart it

@app.get("/ready", include_in_schema=False)
def ready():
    if not database_ok["value"]:                           # can it do its work? If not: send no traffic
        raise HTTPException(503, "The database is not available")
    return "ready"

client = TestClient(app)
call(client, "GET", "/ready"); database_ok["value"] = False; call(client, "GET", "/ready"); call(client, "GET", "/live");
```

**Practice:** log a warning for every request slower than 200 ms.

---

# Part 26: Serving AI Models

FastAPI is the usual way to put a model behind an API. We use a pretend model, so everything runs without a key.

## 26.1 A machine learning endpoint

```python
class Features(BaseModel):
    area: float = Field(gt=0, le=10_000)
    rooms: int = Field(ge=1, le=20)

class Prediction(BaseModel):
    price: float
    model_version: str

class HouseModel:
    version = "1.0"
    def predict(self, rows):
        time.sleep(0.02)                                   # heavy work
        return [r.area * 5000 + r.rooms * 100_000 for r in rows]

def load_house_model():
    yield HouseModel()                                     # loaded once, at startup

HouseDep = Annotated[HouseModel, Depends(load_house_model, scope="lifespan")]
app = FastAPI()

@app.post("/predict")
def predict(rows: Annotated[list[Features], Field(min_length=1, max_length=100), Body()], model: HouseDep) -> list[Prediction]:
    return [Prediction(price=p, model_version=model.version) for p in model.predict(rows)]       # def: runs in a thread

with TestClient(app) as client:
    call(client, "POST", "/predict", json=[{"area": 80, "rooms": 2}, {"area": 120, "rooms": 3}])
```

## 26.2 A chat endpoint that streams

```python
from fastapi.sse import EventSourceResponse, ServerSentEvent

class ChatMessage(BaseModel):
    role: Literal["user", "assistant"]
    content: str = Field(max_length=4000)

class ChatRequest(BaseModel):
    messages: list[ChatMessage] = Field(min_length=1, max_length=50)

async def pretend_llm(messages) -> AsyncIterator[str]:
    for word in f"You said: {messages[-1].content}. Nice!".split():
        await asyncio.sleep(0.05)
        yield word + " "

def get_llm():
    return pretend_llm

app = FastAPI(max_body_size=300_000)

@app.post("/chat", response_class=EventSourceResponse)
async def chat(body: ChatRequest, llm: Annotated[Any, Depends(get_llm)]) -> AsyncIterable[ServerSentEvent]:
    try:
        async with asyncio.timeout(60):
            async for piece in llm(body.messages):
                yield ServerSentEvent(data=piece, event="token")
        yield ServerSentEvent(data={"finished": True}, event="done")
    except Exception:                                      # too late for a 500: tell the client in the stream
        yield ServerSentEvent(data="The assistant is not available", event="error")

def read_chat(url, text):
    """A small client: prints tokens as they arrive."""
    with httpx2.stream("POST", url + "/chat", json={"messages": [{"role": "user", "content": text}]}, timeout=60) as r:
        kind = None
        for line in r.iter_lines():
            if line.startswith("event: "):
                kind = line[7:]
            elif line.startswith("data: ") and kind == "token":
                print(json.loads(line[6:]), end="", flush=True)
            elif line.startswith("data: "):
                print(f"\n[{kind}] {line[6:]}")

read_chat(serve(app, 8009), "hello")
```

It is a POST, so browsers read it with `fetch`, not with `EventSource`. Because the model is a dependency, tests can replace it, and so can the next cell.

## 26.3 With a real model

```python
# OPTIONAL: needs the packages from 0.3 and an API key in the environment, for example OPENAI_API_KEY
from dotenv import load_dotenv
from langchain.chat_models import init_chat_model

load_dotenv()

def real_llm():
    model = init_chat_model("openai:gpt-6-luna")           # or google_genai:..., anthropic:..., groq:..., ollama:...
    async def stream(messages):
        async for chunk in model.astream([m.model_dump() for m in messages]):
            if chunk.text:
                yield chunk.text
    return stream

app.dependency_overrides[get_llm] = real_llm               # in a real app, put this in get_llm
read_chat(serve(app, 8009), "Explain FastAPI in one sentence.")
app.dependency_overrides.clear()
```

## 26.4 What to add for real use

| Need | Where |
|---|---|
| Login and limits per user, because every call costs money | 19.5, 24.2 |
| Only a few heavy calls at once | `Depends(..., max_concurrency=...)` (10.9) |
| Stop paying when the user leaves | The generator is cancelled for you (14.4) |
| Jobs longer than a minute | Answer 202 and let the client ask later (13.1) |
| Agents | Your LangChain, LangGraph and A2A notebooks: call the agent inside `chat` |

**Practice:** save each conversation in the database and add `GET /chats/{id}`.

---

# Part 27: Going to Production

## 27.1 Run it

Tell the FastAPI command where your app is, in `pyproject.toml`:

```toml
[tool.fastapi]
entrypoint = "shop.main:app"
```

```bash
uv run fastapi dev                                # while developing: reloads, only on your computer
uv run fastapi run --port 8000 --workers 4        # production: open to the network
```

Start with one worker per CPU core. Workers share nothing, so memory such as counters, chat rooms and caches must move to Redis or a database.

## 27.2 Docker

```dockerfile
FROM python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project
COPY shop ./shop
RUN useradd app
USER app
ENV PATH="/app/.venv/bin:$PATH"
CMD ["fastapi", "run", "--port", "8000"]
```

In Kubernetes use one worker per container and more containers. In production pin the `uv` image to a version.

## 27.3 Behind a proxy

Nginx, Traefik or a cloud load balancer handles HTTPS and passes requests on.

```bash
uv run fastapi run --proxy-headers --forwarded-allow-ips="10.0.0.5"     # trust the real client address from this proxy only
uv run fastapi run --root-path /api/v1                                  # the proxy removes /api/v1 from the path
```

For streaming, also switch off response buffering in the proxy.

## 27.4 Checklist

| Area | Check |
|---|---|
| Secrets | From the environment, not in the code or the image |
| HTTPS | On, with secure cookies |
| Docs | Hidden or protected if the API is private (21.4) |
| Limits | Body size, rate, timeouts (Part 24) |
| CORS | Exact addresses (12.3) |
| Errors | No details to clients (9.4) |
| Database | Migrations (18.7), backups, pool size |
| Watching | Health checks, logs, traces (Part 25) |
| Versions | `uv.lock` is in git. FastAPI is still 0.x, so a new middle number may break things: read the release notes |
| Tests | Run on every change |

**Practice:** build the Docker image and call it from this notebook.

---

# Part 28: Capstone, a Team Task API

Login, database, ownership, paging, file upload, live updates, background work, error format and tests in one app. *Needs only 0.5 and 0.6.*

## 28.1 Models and database

```python
import jwt
from pwdlib import PasswordHash
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from fastapi.sse import EventSourceResponse, ServerSentEvent
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import clear_mappers
from sqlmodel import Field as Column, Session, SQLModel, col, create_engine, func, select

SQLModel.metadata.clear(); clear_mappers()                 # only so that you can run this cell again

class Member(SQLModel, table=True):
    id: int | None = Column(default=None, primary_key=True)
    name: str = Column(index=True, unique=True)
    password_hash: str

class Todo(SQLModel, table=True):
    id: int | None = Column(default=None, primary_key=True)
    owner_id: int = Column(foreign_key="member.id", index=True)
    title: str
    state: str = Column(default="open", index=True)
    due: date | None = None
    attachment: str | None = None

class MemberIn(BaseModel):
    name: str = Field(min_length=3, max_length=20, pattern=r"^[a-z0-9]+$")
    password: str = Field(min_length=8, max_length=100)

class TodoIn(BaseModel):
    model_config = ConfigDict(extra="forbid")              # clients cannot send owner_id
    title: str = Field(min_length=1, max_length=100)
    due: date | None = None

class TodoChange(BaseModel):
    model_config = ConfigDict(extra="forbid")
    title: str = Field(default="", min_length=1, max_length=100)
    due: date | None = None
    state: Literal["open", "done"] = "open"

class TodoOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    state: str
    due: date | None
    has_attachment: bool = False

class TodoPage(BaseModel):
    items: list[TodoOut]
    total: int
```

## 28.2 Dependencies

```python
JWT_KEY = secrets.token_hex(32)
hasher = PasswordHash.recommended()
NOBODY = hasher.hash("nobody-has-this-password")
FILES = FilePath("attachments"); FILES.mkdir(exist_ok=True)

def database():
    engine = create_engine("sqlite:///tasks.db", connect_args={"check_same_thread": False})
    SQLModel.metadata.drop_all(engine); SQLModel.metadata.create_all(engine)      # fresh for the demo
    yield engine
    engine.dispose()

EngineDep = Annotated[Any, Depends(database, scope="lifespan")]

def db_session(engine: EngineDep):
    with Session(engine) as session:
        yield session

class LiveUpdates:
    """Sends events to every open stream of a user. One process only."""
    def __init__(self):
        self.queues: dict[int, set[asyncio.Queue]] = {}
        self.loop = None

    def publish(self, user_id: int, message: dict):         # called from worker threads
        for q in list(self.queues.get(user_id, ())):
            self.loop.call_soon_threadsafe(q.put_nowait, message)

    @contextmanager
    def listen(self, user_id: int):
        q = asyncio.Queue()
        self.queues.setdefault(user_id, set()).add(q)
        try:
            yield q
        finally:
            self.queues[user_id].discard(q)

async def live_updates():
    updates = LiveUpdates()
    updates.loop = asyncio.get_running_loop()
    yield updates

Db = Annotated[Session, Depends(db_session)]
Live = Annotated[LiveUpdates, Depends(live_updates, scope="lifespan")]

Token = Annotated[str, Depends(OAuth2PasswordBearer(tokenUrl="token"))]

def current_member(token: Token, db: Db) -> Member:
    try:
        member = db.get(Member, int(jwt.decode(token, JWT_KEY, algorithms=["HS256"])["sub"]))
    except (jwt.InvalidTokenError, KeyError, ValueError):
        member = None
    if member is None:
        raise HTTPException(401, "Log in first", headers={"WWW-Authenticate": "Bearer"})
    return member

Me = Annotated[Member, Depends(current_member)]

def member_id_for_stream(token: Token, engine: EngineDep) -> int:
    """For endless streams: check the login, then give the database connection back at once (see 10.6)."""
    with Session(engine) as db:
        return current_member(token, db).id

def own_todo(todo_id: int, me: Me, db: Db) -> Todo:
    todo = db.get(Todo, todo_id)
    if todo is None or todo.owner_id != me.id:
        raise HTTPException(404, "Task not found")
    return todo

MyTodo = Annotated[Todo, Depends(own_todo)]

def show_todo(todo: Todo) -> TodoOut:
    out = TodoOut.model_validate(todo)
    out.has_attachment = todo.attachment is not None
    return out
```

## 28.3 The endpoints

```python
accounts = APIRouter(tags=["accounts"])
todos = APIRouter(prefix="/tasks", tags=["tasks"])
welcome_mails = []

@accounts.post("/members", status_code=201)
def register(data: MemberIn, db: Db, tasks: BackgroundTasks) -> dict[str, str]:
    db.add(Member(name=data.name, password_hash=hasher.hash(data.password)))
    try:
        db.commit()
    except IntegrityError:
        raise HTTPException(409, "This name is taken")
    tasks.add_task(welcome_mails.append, data.name)
    return {"name": data.name}

@accounts.post("/token")
def token(form: Annotated[OAuth2PasswordRequestForm, Depends()], db: Db):
    member = db.exec(select(Member).where(Member.name == form.username)).first()
    correct = hasher.verify(form.password, member.password_hash if member else NOBODY)
    if member is None or not correct:
        raise HTTPException(401, "Wrong name or password")
    expires = datetime.now(timezone.utc) + timedelta(minutes=30)
    return {"access_token": jwt.encode({"sub": str(member.id), "exp": expires}, JWT_KEY, algorithm="HS256"), "token_type": "bearer"}

@todos.post("", status_code=201)
def create(data: TodoIn, me: Me, db: Db, live: Live) -> TodoOut:
    todo = Todo(**data.model_dump(), owner_id=me.id)
    db.add(todo); db.commit(); db.refresh(todo)
    live.publish(todo.owner_id, {"event": "created", "id": todo.id})
    return show_todo(todo)

@todos.get("")
def search(me: Me, db: Db, state: Literal["open", "done"] | None = None, q: str | None = None,
           offset: Annotated[int, Query(ge=0)] = 0, limit: Annotated[int, Query(ge=1, le=100)] = 20) -> TodoPage:
    query = select(Todo).where(Todo.owner_id == me.id)
    if state:
        query = query.where(Todo.state == state)
    if q:
        query = query.where(col(Todo.title).icontains(q, autoescape=True))
    total = db.exec(select(func.count()).select_from(query.subquery())).one()
    rows = db.exec(query.order_by(col(Todo.id)).offset(offset).limit(limit)).all()
    return TodoPage(items=[show_todo(t) for t in rows], total=total)

@todos.get("/live", response_class=EventSourceResponse)
async def live_stream(member_id: Annotated[int, Depends(member_id_for_stream)], live: Live) -> AsyncIterable[ServerSentEvent]:
    with live.listen(member_id) as queue:
        yield ServerSentEvent(comment="connected")
        while True:
            message = await queue.get()
            yield ServerSentEvent(data=message, event=message["event"])

@todos.patch("/{todo_id}")
def change(todo: MyTodo, data: TodoChange, db: Db, live: Live) -> TodoOut:
    todo.sqlmodel_update(data.model_dump(exclude_unset=True))
    db.add(todo); db.commit(); db.refresh(todo)
    live.publish(todo.owner_id, {"event": "changed", "id": todo.id, "state": todo.state})
    return show_todo(todo)

@todos.delete("/{todo_id}", status_code=204)
def remove(todo: MyTodo, db: Db) -> None:
    if todo.attachment:
        (FILES / todo.attachment).unlink(missing_ok=True)
    db.delete(todo); db.commit()

@todos.put("/{todo_id}/attachment", max_body_size=200_000)
def attach(todo: MyTodo, file: UploadFile, db: Db) -> TodoOut:
    if not file.file.read(5) == b"%PDF-":
        raise HTTPException(415, "Only PDF files are allowed")
    file.file.seek(0)
    if todo.attachment:
        (FILES / todo.attachment).unlink(missing_ok=True)
    todo.attachment = f"{uuid.uuid4()}.pdf"
    (FILES / todo.attachment).write_bytes(file.file.read())
    db.add(todo); db.commit(); db.refresh(todo)
    return show_todo(todo)

@todos.get("/{todo_id}/attachment")
def download_attachment(todo: MyTodo) -> FileResponse:
    if todo.attachment is None:
        raise HTTPException(404, "No attachment")
    return FileResponse(FILES / todo.attachment, media_type="application/pdf", filename=f"task-{todo.id}.pdf")

task_app = FastAPI(title="Team Tasks", max_body_size=10_000)

@task_app.exception_handler(HTTPException)
def same_error_format(request: Request, exc: HTTPException):
    return JSONResponse({"error": {"status": exc.status_code, "message": exc.detail}}, exc.status_code, headers=exc.headers)

task_app.include_router(accounts)
task_app.include_router(todos)
print(sum(len(p) for p in task_app.openapi()["paths"].values()), "operations")
```

## 28.4 Test it

```python
def sign_in(client, name, password="correct-horse"):
    client.post("/members", json={"name": name, "password": password})
    r = client.post("/token", data={"username": name, "password": password})
    return {"Authorization": f"Bearer {r.json()['access_token']}"}

with TestClient(task_app) as c:
    asha, ravi = sign_in(c, "asha"), sign_in(c, "ravi")
    assert welcome_mails[-2:] == ["asha", "ravi"]
    assert c.post("/members", json={"name": "asha", "password": "long-enough"}).status_code == 409
    assert c.post("/token", data={"username": "asha", "password": "wrong"}).status_code == 401
    assert c.get("/tasks").json() == {"error": {"status": 401, "message": "Not authenticated"}}

    for title in ("Buy milk", "Write report", "Call the bank"):
        assert c.post("/tasks", json={"title": title}, headers=asha).status_code == 201
    assert c.post("/tasks", json={"title": "x", "owner_id": 2}, headers=asha).status_code == 422       # cannot fake the owner

    assert c.patch("/tasks/1", json={"state": "done"}, headers=asha).json()["title"] == "Buy milk"     # other fields stay
    page = c.get("/tasks?state=open&limit=1", headers=asha).json()
    assert page["total"] == 2 and len(page["items"]) == 1
    assert c.get("/tasks?q=REPORT", headers=asha).json()["items"][0]["id"] == 2

    assert c.get("/tasks", headers=ravi).json()["total"] == 0                                           # users are separate
    for method in ("PATCH", "DELETE"):
        assert c.request(method, "/tasks/1", headers=ravi, json={"state": "open"}).status_code == 404

    assert c.put("/tasks/2/attachment", files={"file": b"not a pdf"}, headers=asha).status_code == 415
    assert c.put("/tasks/2/attachment", files={"file": b"%PDF-" + b"0" * 300_000}, headers=asha).status_code == 413
    assert c.put("/tasks/2/attachment", files={"file": b"%PDF-1.7 hi"}, headers=asha).json()["has_attachment"]
    assert c.get("/tasks/2/attachment", headers=asha).content == b"%PDF-1.7 hi"
    assert c.delete("/tasks/2", headers=asha).status_code == 204
    assert c.get("/tasks/2/attachment", headers=asha).status_code == 404
print("all checks passed")
```

## 28.5 Watch live updates on a real server

```python
url = serve(task_app, 8010)
api = httpx2.Client(base_url=url, timeout=10)
me = sign_in(api, "meera")
seen, connected = [], threading.Event()

def listen():
    with httpx2.stream("GET", url + "/tasks/live", headers=me, timeout=10) as r:
        for line in r.iter_lines():
            if line.startswith(":"):
                connected.set()
            if line.startswith("data: "):
                seen.append(json.loads(line[6:]))
                if len(seen) == 2:
                    return

listener = threading.Thread(target=listen); listener.start()
connected.wait(5)
new = api.post("/tasks", json={"title": "Watch me"}, headers=me).json()
api.patch(f"/tasks/{new['id']}", json={"state": "done"}, headers=me)
listener.join(5)
print(seen)
print("try it yourself:", url + "/docs")
```

**Extend it:** teams that share tasks, refresh tokens, rate limits, Alembic, a frontend with `app.frontend`, and a chat endpoint that answers questions about your tasks.

When you are finished, stop every server:

```python
for port in list(_servers):
    stop(port)
print("all stopped")
```

---

# Old Style to New Style

Many tutorials online are out of date. Translate as you read:

| You see | Use now |
|---|---|
| `q: str = Query(None, min_length=3)` | `q: Annotated[str \| None, Query(min_length=3)] = None` |
| `user: User = Depends(get_user)` | `user: Annotated[User, Depends(get_user)]` |
| `Query(..., regex="...")` | `Query(pattern="...")`, no `...` needed |
| `Optional[str]`, `List[int]` | `str \| None`, `list[int]` |
| `item.dict()`, `.json()`, `parse_obj()` | `model_dump()`, `model_dump_json()`, `model_validate()` |
| `@validator`, `@root_validator` | `@field_validator`, `@model_validator` |
| `class Config: orm_mode = True` | `model_config = ConfigDict(from_attributes=True)` |
| `from pydantic import BaseSettings` | `from pydantic_settings import BaseSettings` |
| `@app.on_event("startup")` | `Depends(..., scope="lifespan")` or `lifespan=` |
| `ORJSONResponse`, `UJSONResponse` | A return type |
| `sse-starlette` | `fastapi.sse` |
| `import httpx` | `import httpx2` |
| `python-jose`, `passlib` | `pyjwt`, `pwdlib` |
| A catch-all route for `index.html` | `app.frontend("/", directory="dist")` |
| `FastAPIInstrumentor` | Built-in telemetry |
| `FastAPI(root_path=...)` | `fastapi run --root-path ...` |
| `uvicorn main:app --reload` | `fastapi dev` |

# Troubleshooting

| Problem | Fix |
|---|---|
| 422 and you do not know why | Read `detail`: `loc` says where, `msg` says why |
| 422 for a correct JSON body | Send `Content-Type: application/json` (4.6) |
| 404 for a path that exists | A variable path above it matched first (2.2), or a missing prefix |
| 405 Method Not Allowed | The path exists, but not for this method |
| 307 redirect | A slash is missing or extra at the end of the address |
| "Form data requires python-multipart" | Install `fastapi[standard]` |
| "Lifespan dependency ... was not initialized" | Use `with TestClient(app) as client:` |
| Everything becomes slow at once | A blocking call inside `async def` (Part 11) |
| CORS error in the browser | Add your site to `allow_origins`. Check that the real error is not a 500 |
| `Table ... is already defined` | You ran a table cell twice. Call `fresh_models()` first (18.1) |
| "Port ... is used by another program" | Change the number in `serve(...)` |
| `ModuleNotFoundError` | Wrong kernel. Start with `uv run jupyter lab` |
| `NameError` | An earlier cell has not run. Use Run All Above |

# Practice Plan

| Session | Parts | You can now |
|---|---|---|
| 1 | 0 to 4 | Build and document a CRUD API |
| 2 | 5 to 9 | Design good inputs, outputs and errors |
| 3 | 10 to 12 | Use dependencies, async and middleware well |
| 4 | 13 to 17 | Stream, chat live and manage resources |
| 5 | 18 and 19 | Add a database and a secure login |
| 6 | 20 to 23 | Structure, document and test a real project |
| 7 | 24 to 27 | Protect, watch and deploy it, and serve AI models |
| 8 | 28 | Finish the capstone |

For each part: run the cells, change one thing and predict the result first, then do the practice task without looking back.

# Cheat Sheet

```python
# App            app = FastAPI();  @app.get("/items/{id}")  def f(id: int, q: str | None = None): ...
# Body           class Item(BaseModel): name: str;   def f(item: Item)
# Rules          Annotated[int, Query(ge=1, le=100)] = 10      Path  Query  Header  Cookie  Form  File  Body
# Output         def f() -> Item      or  response_model=Item, status_code=201
# Error          raise HTTPException(404, "Not found")         @app.exception_handler(MyError)
# Dependency     UserDep = Annotated[User, Depends(get_user)];  def f(user: UserDep)
# Clean up       def get_db(): with Session(engine) as s: yield s
# Shared         Depends(load_model, scope="lifespan")
# Files          def f(file: UploadFile): file.file.read()     FileResponse(path)
# Stream         def f() -> Iterable[Item]: yield item         response_class=EventSourceResponse
# WebSocket      @app.websocket("/ws")  await ws.accept();  await ws.receive_text();  await ws.send_text("hi")
# Background     def f(tasks: BackgroundTasks): tasks.add_task(send, "a@b.c")
# Middleware     app.add_middleware(CORSMiddleware, allow_origins=["https://..."])
# Router         r = APIRouter(prefix="/items", tags=["items"]);  app.include_router(r)
# Settings       class Settings(BaseSettings): api_key: SecretStr
# Login          OAuth2PasswordBearer(tokenUrl="token") + jwt.decode(token, KEY, algorithms=["HS256"])
# Test           with TestClient(app) as c: assert c.get("/").status_code == 200
#                app.dependency_overrides[get_user] = lambda: fake_user
# Limits         FastAPI(max_body_size=1_000_000)              Depends(slot, max_concurrency=5)
# Run            uv run fastapi dev      uv run fastapi run --workers 4
```

**Official docs:** https://fastapi.tiangolo.com
