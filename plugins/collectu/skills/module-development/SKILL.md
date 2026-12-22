---
name: module-development
description: "Write, review or fix a Collectu module (input, variable, tag, processor or output) - in a module folder of your own in a Collectu Core. Covers the class contract, the Configuration dataclass and its metadata, the start/stop/_run lifecycle, sync vs. async methods and their event loops, the readiness gate (self.started), parent input modules, buffering, data requirements, dynamic variables, dashboard cards (card, show_card), testing a module and sending it to the Collectu Hub. Use whenever a Collectu module - a Python file under inputs/, processors/ or outputs/ of a module folder - is created, changed or reviewed."
---

# Collectu module development

A module is a single Python file. The runtime (the **collectu-core** repository) discovers it,
validates its configuration, instantiates it and drives it. This skill describes the contract that
file must satisfy, how to test it and how it reaches the Collectu Hub (section 14).

A module lives in a module folder of your own in a Collectu Core: `collectu-core/src/modules/<folder>/`,
named by `custom_module_folder` in the Core's `settings.ini` (often a git repository added as a
submodule there). It has the directories `inputs/`, `processors/` and `outputs/`, each with an
`__init__.py`, like every directory below them.

Look at existing modules before writing a new one: the Collectu Hub's MCP server finds them
(`module_search`, `module_search_for_agents`) and shows their code (`module_get_by_id`).

## 1. Pick the module type

There are five module classes. They are *not* interchangeable — pick by what the module does.

| Class | Role | Produces data? | Receives data? | `_run` |
|---|---|---|---|---|
| `InputModule` | Owns a **shared resource** (connection, session, client) for its variable/tag children. Has no `links` in its configuration model and therefore never forwards data itself. | no | no | none |
| `VariableModule` | **Produces** data. Reads its source every `interval` seconds with `_run`, or is told about new data and passes it on with `self._call_links(data)`. | yes | no | `_run() -> dict` (or data objects), only if it reads |
| `TagModule` | **Enriches** a passing data object with extra fields/tags. | no | yes | `_run() -> dict` |
| `ProcessorModule` | **Transforms** a passing data object. | no | yes | `_run(data) -> Data` |
| `OutputModule` | **Sink.** Writes data somewhere. Has no `links`. | no | yes | `_run(data) -> None` |

Two shapes exist for producing data:

- **Standalone variable module** (no parent) — one file, one `VariableModule`, which creates
  everything it needs itself. Example: a timer, a random generator, a file reader.
- **Input module + children** (with parent) — one `InputModule` holding a connection, plus a
  `VariableModule` and/or `TagModule` in the *same file* that use it through
  `self.input_module_instance`. Use this whenever several children must share one connection.

## 2. Naming

`module_name` is the dotted path of the file below your module folder (whose name is not part of
it), plus a suffix for children:

| File | Class | `module_name` |
|---|---|---|
| `<folder>/inputs/mqtt/client_1.py` | `InputModule` | `inputs.mqtt.client_1` |
| `<folder>/inputs/mqtt/client_1.py` | `VariableModule` | `inputs.mqtt.client_1.variable` |
| `<folder>/inputs/mqtt/client_1.py` | `TagModule` | `inputs.mqtt.client_1.tag` |
| `<folder>/processors/general/foo_1.py` | `ProcessorModule` | `processors.general.foo_1` |
| `<folder>/outputs/databases/bar_1.py` | `OutputModule` | `outputs.databases.bar_1` |

Rules:

- The class names are fixed. `InputModule`, `VariableModule`, `TagModule`, `ProcessorModule`,
  `OutputModule` — nothing else is discovered.
- By convention the filename ends with `_<n>`, the module version. A
  **breaking** change means a new file (`client_2.py`), never an edit of the old one.
- **Never edit `__version__` by hand** — the hub sets it when the module is sent (section 14).
- A module of your own folder with the `module_name` of an installed module replaces it on that
  Core (a warning is logged). Pick a name no official module has, unless replacing it is the point.

## 3. File anatomy

Module-level dunders are declared once and reused by every class in the file, so a file with an
input plus two children stays consistent.

```python
"""
Markdown documentation for this module. This docstring is published as the module's
documentation, so describe behaviour, required privileges and gotchas here.
"""
__version__: int = 1
"""The auto-generated version of the module."""
from dataclasses import dataclass, field
from typing import Any

# Internal imports.
import config
from models.validations import OneOf, Range, Regex
from modules.base.inputs.base import AbstractInputModule, AbstractVariableModule, AbstractTagModule, models

__public__: bool = True
__description__: str = "This module does..."
__author__: str = "Your Name"
__email__: str = "your.mail@address.de"
__deprecated__: bool = False
__third_party_requirements__: list[str] = []
```

`__public__ = True` publishes the module on the hub for everyone to read and use once it is sent;
keep a module with your own logic or your own systems in it at `False`.

Import the base classes from the matching package:

| Type | Import |
|---|---|
| input / variable / tag | `from modules.base.inputs.base import AbstractInputModule, AbstractVariableModule, AbstractTagModule, models` |
| processor | `from modules.base.processors.base import AbstractProcessorModule, models` |
| output | `from modules.base.outputs.base import AbstractOutputModule, DestinationUnreachable, models` |

### Required class attributes

```python
class OutputModule(AbstractOutputModule):
    version: int = __version__
    public: bool = __public__
    description: str = __description__
    author: str = __author__
    email: str = __email__
    deprecated: bool = __deprecated__
    third_party_requirements: list[str] = __third_party_requirements__
    field_requirements: list[str] = []   # processor + output only
    tag_requirements: list[str] = []     # processor + output only
    can_be_buffer: bool = False          # output only
```

`can_be_buffer = True` obliges the class to implement `store_buffer_data(module_id, data)` and
`get_buffer_data(module_id)`, both thread-safe — the threads of several output modules call them at once.
Either may be an `async def` (section 7). It then runs on the buffer module's own event loop, so it
uses the client its `start()` created, and the concurrent calls interleave at every `await` instead.
`get_buffer_data` returns `None` right away when nothing is buffered — it never waits for data, or
the calling thread hangs.

## 4. The Configuration dataclass

Declare it directly inside the module class, inheriting the matching base model.

```python
    @dataclass
    class Configuration(models.OutputModule):
        """The configuration model of the module."""
        host: str = field(
            metadata=dict(description="The host address of the database.",
                          category="basic",
                          required=False),
            default="127.0.0.1")
        password: str = field(
            metadata=dict(description="The password for the basic authentication.",
                          secret=True,
                          category="auth",
                          required=False),
            default=None)
        interval: float = field(
            metadata=dict(description="Interval in seconds. If 0, the module runs once.",
                          category="basic",
                          required=False,
                          validate=Range(min=0, max=86400, exclusive=False)),
            default=1)
```

Every field needs a `default` (or `default_factory`). The base models supply `id`, `module_name`,
`version`, `active`, `name`, `description`, `panel`, `x`, `y` and `start_priority`; variable, tag
and processor models add `links`; tag and processor models add `worker_count` and
`latest_data_only` (how the module works off its inbox, section 9); variable adds `measurement`;
tag adds `is_tag`, `is_field`, `replace_existing`; output adds `buffered`, `is_buffer` and
`latest_data_only`. Do not redeclare those.

### Metadata keys

Exactly six keys are read by the runtime. Anything else is ignored.

| Key | Default | Meaning |
|---|---|---|
| `description` | — | Shown in the UI and in generated docs. Always set it. |
| `category` | `"basic"` | UI grouping. Convention: `basic`, `advanced`, `auth`. |
| `required` | `False` | A `None` value fails validation with a message naming the field. |
| `validate` | — | `OneOf`, `Range`, `Regex` or `NestedListClassValidation`. |
| `secret` | `False` | Redacts the value in the UI, API and exports. Set it on passwords, tokens and keys. |
| `dynamic` | `False` | The value may contain dynamic variables, read with `self.dyn_parameter()` (section 12). Never on `interval`, which the runtime reads as it is. |

### Validators

```python
validate=OneOf(["disable", "require", "verify-ca"])
validate=Range(min=0, max=86400, exclusive=False)
validate=Regex(regex="^[a-zA-Z_][a-zA-Z0-9_]{0,39}$",
               error="{input} is not a valid name. Please use letters, digits and '_'.")
```

For a list of nested objects, use `NestedListClassValidation` and rebuild the children in
`__post_init__`:

```python
@dataclass
class Field:
    key: str = field(metadata=dict(description="Field key.", required=True, dynamic=True),
                     default=None)
    value: str | float | int | bool | list = field(
        metadata=dict(description="Field value.", required=False, dynamic=True),
        default="Your input")

    def __post_init__(self):
        validate_module(self)


    @dataclass
    class Configuration(models.VariableModule):
        fields: list[Field] = field(
            metadata=dict(description="Field list.",
                          required=False,
                          dynamic=True,
                          validate=NestedListClassValidation(child_class=Field,
                                                             child_field_name="fields")),
            default_factory=list)

        def __post_init__(self):
            super().__post_init__()
            setattr(self, "fields", [Field(**entry) for entry in self.fields])
```

### Offering choices to the UI

```python
    @staticmethod
    def get_config_data(input_module_instance=None) -> dict[str, Any]:
        """
        Retrieve options for selected configuration parameters of this module.

        :param input_module_instance: The parent instance, for variable and tag modules.
        :returns: A dictionary containing the parameter as key and a list of options as value.
        """
        return {"level": ["debug", "info", "error", "warning", "critical"]}
```

The editor calls it while the user fills in the module's form, and waits for the answer - also
without a parent (`input_module_instance=None`, also for variable and tag modules) when the parent
is not running yet. Return the static options, or empty lists, when there is no parent, and never
connect anywhere then. A module offering the ids of other modules declares a parameter `pipeline`
as well, and gets the running pipeline: its modules are `pipeline.modules`, by id.

## 5. Third-party packages

Never import them at file scope — the file is imported for discovery on machines where the
package is absent.

```python
    third_party_requirements: list[str] = ["psycopg2==2.9.13"]

    @classmethod
    def import_third_party_requirements(cls):
        """
        Import third-party requirements here and add them to third_party_requirements.
        """
        global psycopg2
        import psycopg2
        # Submodules are not pulled in by importing the package itself.
        import psycopg2.extras
```

Declare every package in `third_party_requirements`, pinned to an exact version with `==`. A Core
installs exactly these packages for the module, so a module that works only because another
package happens to be installed fails on the next Core.

- **Same version as the other modules.** A Core installs the requirements of all its modules into one
  environment, so two modules pinning one package differently fight over it. Pin the version the
  other modules pin (the hub's `module_get_by_id` shows the `third_party_requirements` of a
  module).
- **What collectu-core brings along** (`requests`, `PyYAML`, `cryptography`, `Markdown`,
  `packaging`, `tinydb`, `GitPython` and their dependencies, e.g. `urllib3` and `certifi`) needs no
  declaration and may be imported at file scope. Never declare another version of one of them:
  a core would install it over its own.
- **Installable on every Core.** A Core installs the requirements itself, together with
  collectu-core's, with the python version it runs (3.11 or 3.13). A package without a wheel for
  it is built on the Core, which fails without the compiler and system libraries the build needs.
- Do not leave them open (`>=`): a Core installs whatever is newest then, and the module breaks
  with the next incompatible release of the package.

## 6. Lifecycle and the readiness gate

This is the part most commonly got wrong. Read it fully.

`start()` runs in its **own thread** (`Start_<id>`) and is **retried** every
`config.RETRY_INTERVAL` seconds until it succeeds. Data can arrive long before that. The runtime
therefore does not execute module logic until the module reports that it is ready:

| Type | `_run` invoked from | Gated on |
|---|---|---|
| Output | the single thread of its inbox (`Inbox_<id>`) | own `started`, checked per data object |
| Processor `thread_safe=True` | the single thread of its inbox | own `started`, per data object |
| Processor `thread_safe=False` | the `worker_count` threads of its inbox | own `started`, per data object |
| Tag | the `worker_count` threads of its inbox | own `started`, per data object |
| Variable | its start thread (`Start_<id>`), every `interval` seconds | the parent's `started`, once before the start |
| Input | has no `_run` | — |

`self.started` is a `threading.Event` on every module. **It is set automatically when `start()`
returns**, and cleared again before every start attempt, when an attempt raises, and when the
module is stopped — so it always means "ready right now", never "was ready once". That yields
three rules:

### Rule 1 — a `start()` that returns needs no action

Establish the resource, then return. The runtime marks the module ready.

```python
    def start(self):
        """
        Start the module. Raise an exception if something went wrong.
        """
        self.client = SomeClient(self.configuration.host)
        self.client.connect()
        self.logger.info("Successfully connected to '{0}'.".format(self.configuration.host))
```

### Rule 2 — a `start()` that blocks must signal readiness itself

If `start()` runs a loop for the module's lifetime it never returns, so it must call
`self.started.set()` at the exact point the module becomes usable — after the resource its `_run`
depends on exists, and before the loop.

```python
    def start(self):
        with connect(self.configuration.url) as self.connection:
            self.logger.info("Successfully connected to '{0}'.".format(self.configuration.url))
            # This start method blocks for the lifetime of the module, so it reports
            # itself that the connection is established and data can be processed.
            self.started.set()
            while not self._stopped_within(1):
                self.connection.ping()
```

A variable module with a `_run` needs none of this: the `start()` of the base class loops and
signals (section 9).

Signal at the *right* point. If `_run` publishes through an object created in a connect callback,
signal in that callback after the object exists — not when the socket opens.

Forgetting this is not fatal: the first data object waits `config.START_TIMEOUT` (10 s), a warning
naming the module is logged, and processing continues without the guarantee.

### Rule 3 — `start()` must raise on failure, never swallow

The return value of `start()` is not evaluated. A `start()` that catches its exception and returns
normally — or returns `False` — is reported as a **successful** start: the module is marked ready
and **never retried**, and `_run` then runs against a resource that was never created.

```python
    def start(self):
        try:
            self.client = SomeClient(self.configuration.host)
            self.client.connect()
        except Exception as e:
            self.logger.error("Could not connect to '{0}': {1}"
                              .format(self.configuration.host, str(e)), exc_info=config.EXC_INFO)
            # Re-raise, otherwise the failed connection is treated as a successful start.
            raise
```

### `self.active` and `stop()`

`self.active` becomes `False` on shutdown. Every loop must test it (`while self.active:`) so the
module ends. `stop()` releases the resource and must tolerate a module that never started — a
Core also stops a module whose start keeps failing. So `__init__` only stores what it is given
(`self.client = None`); connecting and starting threads belong in `start()`, which is retried until
it succeeds.

**Never block longer than `config.STOP_TIMEOUT` (3 s) in an uninterruptible call.** Python cannot
kill a thread: a module still inside `time.sleep()` when the stop deadline expires is reported as
a leaked thread and keeps running until the process ends. This matters most in `_run`: a thread of
the inbox still inside it when the module is stopped is reported the same way. Wait with
`self._stopped_within(seconds)` instead of `time.sleep()`: it returns the moment the module is
stopped, and says whether it was:

```python
        if self._stopped_within(self.configuration.delay):
            return
```

A stopped module releases its resource in `stop()`:

```python
    def stop(self):
        """
        Stop the module.
        """
        try:
            if self.client is not None:
                self.client.close()
        except Exception:
            pass
```

### Start and stop order

Buffer → outputs → processors → inputs → tags → variables; stopped in reverse. Within a group,
higher `start_priority` starts first. Creation only *spawns* the start thread and does not wait,
which is exactly why the readiness gate exists.

## 7. Sync and async methods

`start`, `stop`, `_run` and the buffer methods `store_buffer_data` and `get_buffer_data` may each
be a plain `def` or an `async def`. The runtime detects which at call time and dispatches
accordingly, so they can be mixed freely. Choose async because the client library is
asyncio-based — not for speed: it does not change the threading model.

```python
    async def _run(self, data: models.Data) -> models.Data:
        data.fields["result"] = await fetch(data.fields["url"])
        return data
```

**How an async method is run.** Every module has **one event loop of its own**, running on a
dedicated thread (`Loop_<id>`). Whichever thread calls one of them — `Start_<id>`, `Stop_<id>`
or a thread of its inbox (`Inbox_<id>`) — the runtime hands the coroutine to that loop and the
calling thread waits for the result. Consequences:

- **One client for all methods.** Most asyncio objects (aiohttp `ClientSession`, asyncpg
  connections, asyncua clients, `asyncio.Lock`/`Queue`/`Event`, …) only work on the loop that
  created them. `start`, `_run` and `stop` share the loop, so create the client in `start`, use it
  in `_run` and close it in `stop`:

```python
    async def start(self):
        try:
            self.client = await create_client(self.configuration.host)
        except Exception:
            # start is retried, so what this attempt created is released before raising.
            await self._close()
            raise
        self.logger.info("Successfully connected to '{0}'.".format(self.configuration.host))

    async def _run(self, data: models.Data):
        await self.client.write(data.measurement, data.fields, data.tags, data.time)

    async def stop(self):
        await self._close()
```

- **The loop keeps running between calls.** Tasks created by an async `start()`
  (`asyncio.create_task`) and a client's own background work (keep-alives, reconnects,
  subscriptions, a server's sockets) keep running after `start()` returned. So an async `start()`
  that sets up a client or server **returns** (Rule 1) — it does not block to keep the loop alive.
  Keep a reference to every task you create (an unreferenced task can be garbage collected) and
  cancel it in `stop()`.
- **Children share the parent's loop.** Tag and variable modules run their async methods on the
  loop of their input module, so they `await` the parent's client directly — no stored
  `self.loop`, no `run_coroutine_threadsafe` from async code. Never cancel `asyncio.all_tasks()`
  either: the loop is shared, so that also cancels the module's own `stop()` and the calls of its
  children.
- **Same time budget.** The caller still waits: an async `_run` occupies the thread of the inbox
  which called it exactly like a sync one, data accumulates in the inbox while it runs, and
  `config.STOP_TIMEOUT` still applies. Async gives no concurrency per thread.
- **Never block the loop.** `time.sleep`, `requests` and other sync I/O inside an `async def`
  stall the loop — every coroutine of the module, *and of its parent and siblings*. Use
  `await asyncio.sleep(...)` in steps of a second at most, testing `self.active` after each, and
  `await asyncio.to_thread(...)` for an unavoidable blocking call. `self._stopped_within(...)`
  blocks as well.
- **The rules of section 6 are unchanged.** A blocking async `start()` calls `self.started.set()`;
  a failing one raises.

**Lifetime.** The loop opens with the module's first async call and closes once the module is
stopped — an input module's loop once it and every child that used it are stopped. Calls still
running get `config.STOP_TIMEOUT` to finish; then everything left, tasks included, is cancelled.
A module restarted after that gets a fresh loop, and its `start()` creates its clients again.

**From sync code into the loop.** Code that does not run on the loop — a sync `_run`, the static
`get_config_data` (called from an API thread), the callback of a sync library — runs a coroutine on
a module's loop with `_invoke(async_function, *args)`. It waits without a timeout, so bound the
coroutine itself where needed:

```python
    @staticmethod
    def get_config_data(input_module_instance=None) -> dict[str, Any]:
        if input_module_instance is None:
            return {"node_id": []}

        async def browse() -> list[str]:
            return await asyncio.wait_for(_browse(input_module_instance.client), timeout=BROWSE_TIMEOUT)

        # Called from an API thread, so the browsing is handed to the event loop of the input module.
        return {"node_id": input_module_instance._invoke(browse)}
```

Never wait for the loop from code that already runs on it (`_invoke`, or
`run_coroutine_threadsafe(...).result()`): it would wait for itself forever. `_invoke` raises a
`RuntimeError` there instead — `await` the coroutine.

**No loops of your own.** `asyncio.new_event_loop()` + `run_until_complete`, or `asyncio.run()`
per call, puts the module's clients on a loop that the runtime does not keep running, and
`asyncio.run()` closes its loop after every call (connection pools then fail with *"Event loop is
closed"*). Make the methods `async` instead.

## 8. Parent input modules

A variable or tag module reaches its parent through `self.input_module_instance`. The runtime
**waits for the parent's `started` before starting the child**, so the parent's resource is
guaranteed to exist by the time the child's `start()` or `_run()` runs. Do not write your own
wait loop or `is None` guard for it.

Declare the dependency in the child's configuration:

```python
        input_module: str = field(
            metadata=dict(description="The id of the input module. The required input module has to be "
                                      "module_name: inputs.mqtt.client_1",
                          required=True),
            default=None)
```

If the parent loses its connection later, the child is **not** re-gated: its `_run` raises and the
error is logged. A tag module drops the data object (links are not called), a variable module reads
again after its interval. That is intended — it recovers by itself once the parent reconnects.

An async client of the parent is used directly by the child's async methods: they run on the
parent's event loop (section 7).

## 9. `_run` per type

### Output

`_run` stores one data object. If it can not, it **raises** - the runtime logs the error and hands the
data object, as it arrived, to the buffer module if the user set `buffered`. The type of the
exception says what happens with it then:

```python
    def _run(self, data: models.Data):
        """
        Method called when new data has to be processed.

        :param data: The data object to be processed.
        :raises DestinationUnreachable: If the database can not be reached.
        """
        try:
            self.client.write(data.measurement, data.fields, data.tags, data.time)
        except (ConnectionError, TimeoutError) as e:
            raise DestinationUnreachable("The database does not answer: {0}".format(str(e))) from e
```

| `_run` raises | Meaning | The data object |
|---|---|---|
| `DestinationUnreachable` | The destination can not be reached. The data is fine. | Is buffered and tried again every `config.RETRY_INTERVAL` (10 s) until it is stored |
| anything else | The *data* can not be stored (bad format, illegal identifier, refused by the server) | Is kept in the bin of the buffer module (key `<id>_bin`) and never tried again |

- **Translate the errors of the connection, and only those** - with the exceptions of the client
  library: refused, timed out, connection lost, a 5xx answer. One which is not translated puts
  good data into the bin; one translated wrongly (`except Exception`) makes the buffer try data
  again forever that the destination refuses.
- **Check the answer.** A client which returns an error instead of raising it (a status code, a
  `success` flag) needs the check: a `_run` that returns has stored the data object.
- Without a successful `start()` there is no connection, so every error counts as
  `DestinationUnreachable` until then.
- Without a buffer module, or with `buffered` off, the data object is lost. The runtime logs that.

A module that **collects data objects and writes several together** has returned from `_run` when
the write fails. It hands over those that were not stored itself, with the same two kinds of errors:

```python
    def _flush(self, data_objects: list[models.Data]):
        try:
            self.client.write_many(data_objects)
        except (ConnectionError, TimeoutError) as e:
            self.logger.error("Could not store data: {0}".format(str(e)), exc_info=config.EXC_INFO)
            self._buffer_unstored(data_objects, DestinationUnreachable(str(e)))
        except Exception as e:
            self.logger.error("Could not store data: {0}".format(str(e)), exc_info=config.EXC_INFO)
            self._buffer_unstored(data_objects, e)
```

It waits until the buffer module stored them, so an async module calls it with
`await asyncio.to_thread(self._buffer_unstored, data_objects, error)`.

When the module is stopped, it gets most of `config.STOP_TIMEOUT` to work off what waits in its
inbox; the runtime drops what is left then, with a warning - a buffered output module as well.
`stop()` drains nothing. Buffered data is replayed before new data, once the thread of the inbox
runs; it starts with the first new data object. To replay right after connecting, call
`self._start_consumers()` at the end of `start()`.

### Processor

`_run` returns the data object. Returning `None` drops it.

```python
    def __init__(self, configuration: Configuration):
        super().__init__(configuration=configuration, thread_safe=False)

    def _run(self, data: models.Data) -> models.Data:
        data.fields["extra"] = 1
        return data
```

Every tag, processor and output module has an **inbox**. A module passing data on puts a copy into
the inbox of each linked module and carries on at once; threads of the receiving module
(`Inbox_<id>`) take it out and call `_run`. The configuration of the receiving module decides how:
`worker_count` threads (default 1: one data object after the other, in arrival order; 0: a thread
per data object), and `latest_data_only` keeps only the newest waiting data object of each sending
module (for cameras and fast sensors, never for audio). `thread_safe=True` gives the module a single
thread whatever `worker_count` says; use it when `_run` touches shared state or a client that is not
thread-safe. Otherwise, `_run` must be re-entrant: a user may raise `worker_count`. Do **not** call
`_call_links` from `_run` — the caller forwards the return value.

`self.current_sender` is the id of the module which passed on the data object being processed
(`None` for one no module passed on) — the way to tell apart the data of several modules linking to
this one. It is only known on the thread processing it, in `_run` (also an async one).

Another module of the running pipeline is `self.pipeline.modules.get(<id>)`, its name
`.configuration.module_name`.

### Tag

`_run` takes no data argument and returns the key/value pairs to merge. The current object is
available as `self.current_input_data`.

```python
    def _run(self) -> dict[str, Any]:
        """
        Method generates/requests the data for this module and returns it.

        :returns: A dict containing the generated key-value pairs.
        """
        return {"level": self.dyn_parameter("level")}
```

### Variable

There are two kinds. One that **reads its source again and again** (a file, a database, a register)
implements `_run`, which reads it once, and nothing else - no loop, no `time.sleep`, no error
handling:

```python
    def _run(self) -> dict[str, Any]:
        """
        Read the source once.

        :returns: The fields of the data object.
        """
        return {self.dyn_parameter("key"): self.client.read()}
```

The `start()` of the base class calls it and passes the result on to the linked modules:

- **`interval`** - the seconds between two calls, which include the time `_run` takes. `0`, or no
  such parameter: called once.
- **`only_forward_on_change`** - a `bool` the module may declare: if true, only the data objects which
  changed are passed on. `_run` always returns everything it read and compares nothing itself: the
  base class compares each data object to the one at the same position of the previous call
  (measurement, fields and tags, not the time). A module which returns only new data anyway (records
  since the last read) must not declare it, or a new entry with the values of the one before is lost.
- **An error** is raised, not caught: it is logged, and `_run` is called again after the interval.

`_run` may be async, and returns one of these:

| Returned | Passed on |
|---|---|
| a `dict` | One data object with these fields and the `measurement` of the configuration |
| a `models.Data` | That one - for tags, or a time of its own |
| a list or a generator of them | Each of them |
| `None` | Nothing |

**Something to prepare first** (open a camera, connect) goes into a `start()` which ends with
`super().start()` - that only returns once the module is stopped. It has to be a plain `def`; an
async preparation is run with `self._invoke(...)`:

```python
    def start(self):
        self.client = SomeClient(self.configuration.host)
        self.client.connect()  # Async: self._invoke(self._connect)
        super().start()
```

A preparation that raises is retried like any failed start. An error of `_run` does not repeat it, so
a module that can lose its connection makes sure in `_run` that there is one.

One that **is told about new data** (the callback of a client, a subscription, a server) implements no
`_run`. It subscribes in `start()`, returns, and passes each data object on:

```python
    def start(self):
        self.input_module_instance.client.subscribe(self.dyn_parameter("topic"), self._on_message)

    def _on_message(self, message):
        try:
            self._call_links(models.Data(measurement=self.configuration.measurement,
                                         fields={self.dyn_parameter("key"): message.payload}))
        except Exception as e:
            self.logger.error("Could not process the message: {0}".format(str(e)), exc_info=config.EXC_INFO)
```

The client library calls such a callback, not the runtime, so it catches and logs its errors itself.

## 10. The data object

```python
models.Data(measurement="my_measurement",   # str, required for the object to be forwarded
            fields={"temperature": 21.5},   # dict[str, Any] - the values
            tags={"machine": "m1"},          # dict[str, Any] - the metadata
            time=datetime.now(timezone.utc)) # datetime, defaults to now
```

A data object with an empty `measurement` is silently ignored by the runtime. `data.to_json()`
gives it as JSON, with every value written usefully (see below).

**Images** pass through a pipeline as OpenCV has them: a numpy array (`uint8`, height x width x 3,
BGR). A module passes an image on as it is - encoding it as base64 or JPEG for the next module costs
tens of milliseconds per frame, twice. It is encoded only where it leaves the pipeline:

- **An output writing JSON** writes the data object with `data.to_json()`, other values with
  `models.to_json(value)` or `json.dumps(value, default=models.json_default)` - never
  `default=str`, which writes an image as the shortened text numpy prints, without an error. They
  write an image as base64 JPEG, other numpy arrays as lists, numpy numbers as numbers, bytes as
  base64 and times as ISO 8601. `data.to_json()` writes `measurement`, `fields`, `time` and `tags`.
- **An output storing or sending a file** (object storage, a mail attachment) encodes the image with
  `models.encode_image(image, ".jpg")` (or `.png`, `.webp`, ...); `models.is_image(value)` tells one.
- **A card of type `image`** gets it as the bytes of an image file:
  `models.encode_image(image, ".jpg")` in the fields given to `show_card`. The data object the
  module returns keeps the array.

The Core requires neither numpy nor OpenCV. `models.encode_image` imports OpenCV when it encodes:
a module producing an image declares OpenCV (e.g. `opencv-python-headless`) as its requirement,
so it is installed wherever an image is.

## 11. Data requirements

`field_requirements` and `tag_requirements` are validated before `_run` on **processor and output**
modules. A requirement is a chain of `(...)` expressions joined by `and`; several entries in the
list form an `or`. Empty is `[]`.

```python
    field_requirements: list[str] = ["(key * with ints/floats)"]
    tag_requirements: list[str] = ["(keys == 1) and (value event == \"init\")"]
```

Keywords: `key` (named or `*`, negate with `!`), `keys` (count), `length` (list length), `value`,
`with` (type), `and` / `or`, and `()`. Types: `int`, `float`, `number`, `str`, `bool`, `list`,
`image` (a numpy array of two or three dimensions) and the list forms `ints`, `floats`, `numbers`,
`strs`, `bools`, `images`; combine with `/`.

## 12. Dynamic variables

A parameter with `dynamic=True` may name variables - `${<module id>.<key>}`, `${local.<key>}` (the
current data object), `${env.<name>}`. Read it with `self.dyn_parameter("<name>")`, never from
`self.configuration`, where it still names them:

```python
key = self.dyn_parameter("key")                                 # a parameter of the module
limit = self.dyn_parameter("limit", of=threshold)               # one of a nested configuration
text = self.dyn_value(entry["text"], str)                       # a value which is no parameter of its own
```

- The value has the type the field declares: a `str` stays a text (also `"12E5"`), an `int` is a
  number. A parameter that is `None` stays `None`.
- The variables in the entries of a `dict` or `list` parameter are replaced as well.
- `self.dyn_value(value)` without a type reads a text as the literal it says: `"5"` as 5.
- Read it each time it is needed, inside `_run`, not in `__init__`: the value depends on the current
  data object. `${local...}` works in tag, processor and output modules only.
- A variable without a value, or with one that does not fit the type, raises a
  `DynamicVariableException` (from `modules.base.base`). In `_run`, let it pass: the runtime logs it.
  In an output module, it puts the data object into the bin.

## 13. Dashboard cards

A module can show a card on a dashboard of its Core (`Dashboards` in the Core's interface): a text,
a chart, an image, a button. Most are processors that show the data object passing through and
return it unchanged.

**Declare the type** of the card as a class attribute. Every running module whose class declares
one is a card, from the moment it is created, so the dashboard holds its place before it shows
anything.

```python
class ProcessorModule(AbstractProcessorModule):
    ...
    card: str = "text"
    """The type of dashboard card the module shows."""
```

The type has to be one the dashboard draws, which are those in `CARD_TYPES` of `modules/base/card.py`
in collectu-core: a card of a type it does not know says so instead, and the module logs a warning.
The official modules declare `text`, `text_advanced`, `markdown`, `html`, `iframe`, `image`, `table`,
`data_view`, `threshold`, `bar`, `y_list`, `xy_single`, `xy_list`, `xyz_list`, `scatter`,
`point_cloud`, `alarm_list`, `andon`, `progress`, `share`, `clock`, `toast`, `chat`, `approval` and
`audio` (`processors.dashboard`), and `button`, `switch`, `push_to_talk` and `keyboard_control`
(`inputs.general`). Each type expects the fields its official module shows: read that module
(`module_search`, `module_get_by_id` on the hub) before using its type.

**Declare where it goes** in the `Configuration`: `dashboard` (the name of the dashboard it is on),
`width` (1 to 12 columns), `height` (1 to 50 rows of about 80 px), and `dashboard_column` (0 to 11)
and `dashboard_row` (from 0), both `None` by default - the dashboard sets them when the user
arranges it, and places a card without them in the first gap, by `start_priority`. Without the two
the user cannot move the card. `show_event: bool` highlights the card when it shows new data. Copy
the declarations, ranges and descriptions from an official card module.

**Show** with `self.show_card(...)`, giving the fields of the type. The card gets the module's id,
its `card`, and `dashboard`, `name`, `description`, `width`, `height`, `show_event` and
`start_priority` from the configuration, then the fields given - which win, except `id` and `type`.
Every call replaces what the card shows and reaches an open dashboard at once.

```python
    def _run(self, data: models.Data) -> models.Data:
        self.show_card(key=self.dyn_parameter("key"),
                       color=self.configuration.color,
                       data=data.__dict__)
        return data
```

- Give a list or dict the module keeps as a copy (`messages=list(self.messages)`): the dashboard
  compares a card with the one it showed last, and a list changed in place equals itself.
- A key starting with `_` reaches a dashboard only with the first frame it gets of the card - for
  something large that does not change, like a 3D model. A change of such keys alone is not sent
  to dashboards already open.
- `self.clear_card()` takes back what the card shows, e.g. when the module starts anew:
  `card_content` is `None` until the next `show_card`, and an open dashboard keeps the card's last
  picture until then.
- In a test, `module.card_content` is what the card shows: `None` before the first `show_card`.

**Add cards while the module runs** with `self.add_card(key, type=..., ...)`, e.g. one chart per result
of a training. It takes `dashboard`, `name`, `description`, `width`, `height`, `show_event` and
`start_priority`, and returns the card, which shows something with `show(...)`:

```python
for key, values in history.items():
    self.add_card(key, type="xy_list", dashboard="Training", name=key, width=4).show(
        x_key="Index", y_keys=[key], show_lines=True,
        data=models.Data(measurement="Training", fields={key: values}).__dict__)
```

- The same key again replaces the card, so give a result the same key every time.
- The card goes when the module does. It is no part of the configuration, so the user can not move
  it.
- The type and the settings are checked: an unknown type, a width outside 1 to 12 or a height outside
  1 to 50 raises a `ValidationError`, and no card is added. What `show(...)` is given is not checked.
- It only shows something. A type taking input (`button`, `switch`, `chat`, `approval`, `alarm_list`,
  `keyboard_control`, `push_to_talk`) is refused: it has to be a module's own card.
- The logic of the dashboard module of that type does not run, e.g. the one of `threshold_1` sorting
  its thresholds. If it is needed, link that module in the pipeline instead.
- Never create an instance of a dashboard module to show something: it is in no pipeline, so no
  dashboard shows it, and the module it is imported from may not be installed.
- In a test, `module.cards["<module id>-<key>"].content` is what it shows.

## 14. Testing and sending a module to the hub

### 14.1 Is it discovered?

A Core imports its modules when it starts - a new or changed file takes a restart. List what it
registered, from the root of collectu-core:

```
python src/main.py -m processors          # or inputs, outputs, all
```

The module has to appear with its `module_name` and description. A file that does not import is
missing there and logged as `Could not import and register custom module '...'` with the reason.

### 14.2 A test of its own

A module is a class; test it as one, with `unittest` and nothing else - from `collectu-core/src`,
where the imports of a module resolve. Create it from its `Configuration` as a Core does, start it,
drive `_run`, and stop it in `finally`:

```python
import unittest

import models
from modules.my_modules.processors.math.scale_1 import ProcessorModule


class TestScale(unittest.TestCase):
    def test_scales_the_field(self):
        module = ProcessorModule(configuration=ProcessorModule.Configuration(
            module_name="processors.math.scale_1", key="a", factor=3))
        try:
            module.start()
            result = module._run(models.Data(measurement="m", fields={"a": 2}))
        finally:
            module.stop()
        self.assertEqual(result.fields, {"a": 6})

    def test_resolves_a_dynamic_key(self):
        data = models.Data(measurement="m", fields={"name": "b", "b": 5})
        module = ProcessorModule(configuration=ProcessorModule.Configuration(
            module_name="processors.math.scale_1", key="${local.name}", factor=2))
        module.current_input_data = data  # What a Core sets before _run, for ${local...}.
        try:
            module.start()
            self.assertEqual(module._run(data).fields["b"], 10)
        finally:
            module.stop()
```

```
cd src && python -m unittest modules.my_modules.tests.test_scale_1
```

Cover what the module promises: every class of the file, a start that fails (against a port
nothing listens on - `start()` has to raise), what the `_run` of an output raises when its
destination is down (`DestinationUnreachable`) and when it refuses the data (anything else), what the
`_run` of a variable module returns, and data `_run` cannot handle. The `start()` of a variable module
with a `_run` only returns once the module is stopped, unless `interval` is 0: call `_run()` itself.
Serve a protocol inside the test (`http.server`, `socketserver`) rather than relying on a device, and
wait for what is expected instead of sleeping.

### 14.3 On a running Core

With the MCP server of a local Core connected (the `collectu-core` plugin), the Core runs the
module as it will in production:

| Step | Tool |
|---|---|
| Registered, in the version you expect | `get_all_modules` |
| Its configuration passes the validation | `validate_configuration` (no side effects) |
| A processor turns a data object into the expected one | `execute_processor_module` |
| An input or output works in a pipeline | `start_configuration` with `wait_seconds`, then `get_logs`, `get_metrics`, `get_module_data_by_id` |

`start_configuration` **replaces the pipeline the Core runs.** Use it only on a Core that is there
to experiment with, and ask before doing so on any other: read what runs there first
(`get_current_configuration`), and start that again afterwards.

### 14.4 Sending it to the hub

From the root of collectu-core, with `hub_api_access_token` set in `settings.ini`:

```
python src/main.py --send_modules processors.math.scale_1   # without a name: every module of your folder
```

Only the modules of your own folder are sent. The hub stores the module as a new version, sets
`__version__` and inspects the code. Other Cores receive it with `--update_modules`, or download it
when a configuration names it (`auto_download`). An owner whose module policy allows only approved
modules has to approve the new version before a configuration with it is accepted - an approval
binds to the exact code, so every new version needs one. The hub's `module_get_diff` shows what
changed between two versions.

## 15. Logging

`self.logger` is provided. Use `exc_info=config.EXC_INFO` on error logs, and `.format()` rather
than f-strings for log messages, matching the surrounding code.

| Level | Use for |
|---|---|
| `info` | successful connect, table created, policy applied |
| `warning` | degraded but working; something the user should fix |
| `error` | this data object or batch failed |
| `critical` | the module cannot work at all |

## 16. Checklist

- [ ] Class named exactly `InputModule` / `VariableModule` / `TagModule` / `ProcessorModule` / `OutputModule`
- [ ] `__version__` untouched; a breaking change means a new file
- [ ] Module docstring describes behavior, privileges and gotchas
- [ ] All class attributes set from the module-level dunders
- [ ] Every configuration field has `description` and a default; the defaults pass the validation
- [ ] `dynamic=True` fields are read with `self.dyn_parameter()`; `interval` is not dynamic
- [ ] Third-party packages imported only in `import_third_party_requirements`, declared, pinned with
      `==` at the version the other modules pin, installable with python 3.11 and 3.13 on Linux
- [ ] `get_config_data` returns a dict without a parent module, without connecting anywhere
- [ ] `__init__` neither connects nor starts threads
- [ ] `start()` raises on failure — never returns `False`, never swallows
- [ ] A blocking `start()` calls `self.started.set()` at the point the module becomes usable
- [ ] Every loop tests `self.active`; a thread waits with `self._stopped_within(...)`, never `time.sleep`
- [ ] `stop()` is safe when `start()` never ran, and ends every thread the module started
- [ ] Output `_run` raises `DestinationUnreachable` for errors of the connection, and only for those
- [ ] A variable module that reads its source has a `_run` and no loop; its own `start()` ends with
      `super().start()`
- [ ] An output writing JSON uses `data.to_json()` or `models.to_json`, never `default=str`
- [ ] Images stay numpy arrays between modules; only an output or a card encodes them
- [ ] Processor `_run` returns the data object and does not call `_call_links`
- [ ] No hand-written waiting for `input_module_instance` — the runtime guarantees it
- [ ] Errors logged with `exc_info=config.EXC_INFO`
- [ ] A module with a dashboard card declares `card` and the parameters `dashboard`, `width`,
      `height`, `dashboard_column` and `dashboard_row`, and shows through `show_card`
- [ ] Async methods: no sync blocking calls inside; no event loop of their own, no hand-over between loops
- [ ] An async `start()` that sets up a client returns; its tasks are referenced and cancelled in `stop()`
- [ ] A test covers every class of the file, the failing start, and what an output raises, and waits
      for results instead of sleeping
- [ ] The Core lists the module (`python src/main.py -m all`), and its configuration passes
      `validate_configuration`

## 17. Mistakes seen in review

| Mistake | Consequence |
|---|---|
| Blocking `start()` without `self.started.set()` | First data object stalls `config.START_TIMEOUT` (10 s), warning logged |
| `start()` catches its exception and returns | Failed start reported as success; never retried |
| `except SomeError:` without `as e`, body formats `str(e)` | `NameError` on every failure, hiding the real error |
| Signalling readiness at connect when `_run` needs a later object | `_run` runs against a `None` attribute |
| Two `connect()`/`run()` calls copied between an input and output variant | Second call is meaningless or reconnects needlessly |
| Swallowing a failed connect and entering the idle loop anyway | Module idles forever with no connection and is never retried |
| Own `while not ready: sleep()` guard for the parent | Dead code — the runtime already waits |
| Output `_run` catches an error, logs it and returns | The data object counts as stored: it is neither buffered nor kept in the bin |
| An error of the connection raised as it is, without `DestinationUnreachable` | Good data ends in the bin and is never tried again |
| `except Exception` turned into `DestinationUnreachable` | Data the destination refuses is tried again forever |
| `time.sleep(<configurable>)` in `_run` | Caller's thread outlives `STOP_TIMEOUT` and is reported leaked - `self._stopped_within(...)` |
| A variable module with a reading loop of its own in `start()` | Written again what the base class does, mostly without its error handling, change detection and readiness |
| An async `start()` of a variable module calling `super().start()` | Blocks the module's event loop until the module is stopped - a plain `start()` with `self._invoke(...)` |
| `self.configuration.<name>` read for a `dynamic=True` parameter | `${...}` ends up in the data as text |
| A guard clause that only returns when `self.active` | Falls through into code that assumes the other branch |
| Async `start()` blocking only to keep the loop alive (`await event.wait()`, an idle `while self.active`) | Dead weight — the loop runs anyway; `stop()` then has to release it |
| Own loop (`new_event_loop()`, `asyncio.run()` per call) or a stored `self.loop` hand-over | Clients on a loop nobody keeps running; *"Event loop is closed"* after `asyncio.run()` |
| Cancelling `asyncio.all_tasks()` when a module ends | Also cancels its own `stop()` and its children's calls — the loop is shared |
| `_invoke` / `.result()` on the module's loop from code running on it | `RuntimeError` instead of a deadlock |
| Task from `asyncio.create_task(...)` not stored or not cancelled in `stop()` | May be garbage collected mid-run; otherwise runs until the loop is closed |
| `time.sleep` / sync I/O inside an `async def` | Stalls the shared loop — the module, its parent and its siblings |
| `self._buffer_unstored(...)` called on the module's loop | Blocks the loop while the buffer module stores - `await asyncio.to_thread(...)` |
| Connecting or starting a thread in `__init__` | Creating the module fails without the device, instead of `start()` being retried until it is there |
| `stop()` using an attribute only `start()` sets | `AttributeError` when a core stops a module whose start keeps failing |
| `get_config_data` connecting without a parent | The editor waits on a connection |
| Changing a list in place and showing it again with `show_card` | The dashboard sees no change |
| A package pinned differently than in the other modules | The modules fight over one environment on a Core |
| `json.dumps(..., default=str)` in an output | An image becomes the shortened text numpy prints, bytes their repr - written without an error |
| An image encoded as base64 to pass it to the next module | Encoded and decoded again in every module: tens of milliseconds per frame each |
| `time.sleep(...)` in a test, then asserting | Passes once, fails when the machine is busy - wait for the expected result |
