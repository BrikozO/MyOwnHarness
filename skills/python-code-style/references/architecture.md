# Architecture: layers, imports, interfaces, exceptions, constants

Projects follow DDD-style layering. If an existing project is organized differently, follow
the project and mention the difference in the report.

## Contents
- Layers and dependency direction
- Connections passed into application
- Process-wide clients
- Packages and imports
- Settings and environment
- Repository interfaces
- Exceptions
- Constants

## Layers and dependency direction

```
api/v<api version>/
├── <group>/          entry points: routers, subscribers, endpoints
├── dependencies/     dependency providers: build connections, repositories, clients from infra
└── utils/            shared entry-point machinery: receiving, transactions, acknowledgement
application/          use cases, business logic, orchestration of domain and interfaces
domain/               domain objects, repository interfaces, domain exceptions and constants
infra/                implementations: databases, brokers, HTTP clients, file storage, environment
```

`<group>` is a group of entry points that belong together: an endpoint group
(`api/v1/files/`), a group of message consumers (`api/v1/employees/`), or another kind of API
group.

Allowed imports (an arrow means "may import"):

```
api           -> application, domain, infra   (wiring: dependencies, settings, broker/app objects)
application   -> domain
infra         -> domain                       (implements the interfaces declared there)
domain        -> domain itself and the standard library only
```

- `domain` imports nothing from `application`, `infra` or `api`, and no third-party
  libraries.
- `application` never imports `infra` or the settings. It works through the interfaces from
  `domain` and receives repositories, connections and values as parameters.
- `api` is the wiring layer and the contract for calling `application`, together with the
  application startup module it is the composition root. It is the only layer that imports
  concrete `infra` implementations and the settings object, builds dependencies through the
  framework's dependency mechanism and passes them into `application`.
- An entry point contains no business logic and no error handling. It receives the input,
  gets its dependencies, turns the input into the contract, and calls one `application`
  function. Nothing more.
- What happens when processing fails (rollback, acknowledgement or rejection of a message, a
  reply, an error response) is decided once, in the shared entry-point machinery
  (`api/v<N>/utils/`: a transaction context manager, a receive helper, middleware, framework
  exception handlers), not in each entry point with its own `try/except`.

A message consumer in this shape (FastStream, as an example):

```python
@router.subscriber(RabbitQueue(env.queues.employees, declare=False), ack_policy=AckPolicy.MANUAL, no_reply=True)
async def handle_employees(
    message: RabbitMessage,
    decryptor: VaultDecryptorDependency,
    conn: ConnectionDependency,
    employees: EmployeesRepositoryDependency,
) -> None:
    received = await receive_or_reply(Employee, message, decryptor, reply)
    if received is None:
        return

    async with message_transaction(message, reply, received.key, conn):
        await load_employee(received.contract, conn, employees)
```

Breaking this direction is a decision for the user: stop and ask.

## Connections passed into application

Passing a database connection into `application` (for transactions, or to hand it to
repositories) is allowed: it is a parameter, not an import. To keep `application` free of the
driver, the connection is typed with a `Protocol` from `domain` that declares only what
`application` actually uses:

```python
# domain/repositories/connection.py
class TransactionScope(Protocol):
    async def __aenter__(self) -> object: ...

    async def __aexit__(
        self, exc_type: type[BaseException] | None, exc: BaseException | None, traceback: TracebackType | None, /
    ) -> bool | None: ...


class DatabaseConnection(Protocol):
    """What application code needs from a database connection."""

    def transaction(self) -> TransactionScope: ...
```

- The driver's connection satisfies the protocol structurally; no adapter class is needed.
  Positional-only parameters (`/`) make the protocol independent of the driver's parameter
  names.
- If `application` only forwards the connection to repositories, the repository interfaces
  in `domain` take the same `DatabaseConnection` type.
- Corner case: if the driver's interface cannot be described by a small protocol (methods
  generated dynamically, untyped, or spread over many classes), `application` may import the
  driver's type directly, with a comment saying why.

## Process-wide clients

Clients that should exist once per process (HTTP clients, storage, secret vault) are created
in `api/v<N>/dependencies/` by a cached provider (for example `functools.cache`) and are
opened and closed in the application's lifespan hook. Entry points receive them through the
framework's dependency mechanism like any other dependency.

## Packages and imports

- Absolute imports only: `from domain.exceptions import DomainError`, never
  `from ..exceptions import DomainError` (ruff `TID252` with `ban-relative-imports = "all"`).
- Every directory with application code is a regular package with an `__init__.py`; no
  implicit namespace packages (ruff `INP001`). Directories that are not Python packages
  (`tests`, `scripts`, `migrations`, `docs`, ...) are excluded in the ruff config.
- Import names from the concrete module that defines them:
  `from domain.employee import Employee`, `from infra.environment import env`. Packages do
  not re-export the contents of their modules through `__init__.py`.
- Exception: `api`. An `api/v<N>/__init__.py` assembles the routers of its groups (imported
  as modules) into one router. That router is the only thing `api` exposes through a package
  import, and only `main` (the application startup) imports it.
- Exception: a small `application`. When the business logic is small (a few use cases),
  `application/__init__.py` may expose the use-case functions so that `api` imports them
  briefly: `from application import load_employee`. When `application` has many use-case
  functions serving many `api` entry points, nothing is exposed through `__init__.py`, and
  `api` imports each function from its module: `from application.employees import
  load_employee`. If a small `application` has outgrown the short form, moving it to direct
  imports is a separate refactoring: propose it to the user instead of doing it in passing.
- Exception: libraries. The root package of a library may re-export its public API for short
  imports by consumers (`from mylib import Client`); see `public-api.md`. Code inside the
  library still imports from concrete modules.
- `__all__` lives only in `__init__.py`, never in other modules, and lists the names that
  `__init__.py` defines or re-exports (the assembled router, a library's public API). An
  empty `__init__.py` has no `__all__`. Ruff sorts `__all__` (`RUF022`) but does not require
  it, so keeping it is this skill's rule.
- Following PEP 8, `__all__` goes right after the module docstring and before the imports.

```python
# api/v1/__init__.py
__all__ = ['basic_router']

from faststream.rabbit import RabbitRouter

from api.v1 import adir_financial, employees, org_structure, persons
from infra.environment import env

basic_router = RabbitRouter(prefix=env.queues.prefix)

if env.toggles.adir_financial_queue_enabled:
    basic_router.include_router(adir_financial.router)
if env.toggles.employees_queue_enabled:
    basic_router.include_router(employees.router)
if env.toggles.persons_queue_enabled:
    basic_router.include_router(persons.router)
if env.toggles.org_structure_queue_enabled:
    basic_router.include_router(org_structure.router)
```

```python
# main.py: the application startup; the only importer of the api router.
app = FastStream(broker, lifespan=lifespan, logger=faststream_logger)
guard.bind(app)

broker.include_router(basic_router)
```

## Settings and environment

Environment variables are read only in `infra/environment.py`. The settings object is used by
`api` (wiring) and `infra`; `application` and `domain` receive values as parameters. Structure
and code for both pydantic and plain Python are in `environment.md`.

## Repository interfaces

Interfaces live in the domain as `Protocol` classes; their DTOs live in
`domain/repositories/dto/`.

```python
from abc import abstractmethod
from collections.abc import Sequence
from typing import Protocol, runtime_checkable
from uuid import UUID

from domain.repositories.dto.employees import EmployeeRow


@runtime_checkable
class EmployeesRepository(Protocol):
    @abstractmethod
    async def upsert(self, employees: Sequence[EmployeeRow]) -> None: ...

    @abstractmethod
    async def ensure(self, employee_ids: Sequence[UUID]) -> list[UUID]: ...
```

- Methods take abstract collection types and return concrete ones (see `typing.md`).
- Repository methods work in batches (`Sequence[...]`) so callers never query in a loop.
- `@abstractmethod` matters when implementations in `infra` inherit from the protocol
  explicitly: a class that forgets a method then fails on instantiation, not on the first
  call. Follow whichever style the project uses (explicit inheritance or structural typing).
- `@runtime_checkable` is needed only when the code calls `isinstance()` with the protocol.
  That check only looks at method names, not at signatures.
- Tests substitute `infra` through these interfaces (see `testing.md`).

## Exceptions

Exceptions are the project's own. Two hierarchies are equally valid; follow the one the
project uses, and for a new project pick by the kind of entry points.

**By layer** (where the error comes from), the default for HTTP services and libraries:

```
domain/exceptions.py   DomainError(Exception)  and subclasses: InvalidPeriodError, OrderAlreadyPaidError, ...
infra/exceptions.py    InfraError(Exception)   and subclasses: StorageUnavailableError, BrokerTimeoutError, ...
```

**By outcome** (what happens to the message), convenient when the entry points are message
consumers, because the class decides the handling directly:

```
domain/exceptions.py   ReplyError(Exception)      reply to the sender with the error, acknowledge the message
                       TechnicalError(Exception)  reject the message for a retry (nack)
                       FatalError(Exception)      stop the consumer
```

- The outcome base classes live in `domain`, because every layer raises them and `domain` is
  the only layer that all others may import.
- `infra` wraps library exceptions into `TechnicalError` subclasses (or `FatalError` where
  retrying makes no sense); business rule violations are `ReplyError` subclasses.
- The shared entry-point machinery in `api/v<N>/utils/` maps each base class to its action
  once.

Rules for both shapes:

- Names end with `Error` (ruff `N818`).
- Raise a specific subclass, never bare `Exception` (ruff `TRY002`) and never generic built-in
  exceptions such as `ValueError` for business situations (this part is not checked by ruff).
- Exceptions of third-party libraries (database drivers, HTTP clients, brokers) are caught in
  `infra` and wrapped: `raise StorageUnavailableError(...) from err`. Library exceptions do not
  leak above `infra`.
- Always chain with `from err` when raising inside `except` (ruff `B904`).
- Keep `try` minimal: only the call that can fail goes inside; the rest goes to `else`
  (ruff `TRY300`).
- Do not catch exceptions on the way up just to pass them on. No `except Exception: pass`.
  Entry points do not catch errors at all: failures are handled once, in the shared
  entry-point machinery (see "Layers and dependency direction").
- Log an error once, where it is handled, with `logger.exception()`, which records the
  traceback (ruff `TRY400`). Code that wraps and re-raises an exception does not log it,
  otherwise the same failure appears in the logs several times. The traceback includes the
  exception message, and messages of drivers and validation libraries can contain field
  values: see `logging.md` about personal data.
- Exception messages are in English.

`ApplicationError` (in `application/exceptions.py`) exists only for large, traceable business
flows in the layered shape. Create it only if the project already has one or the user asks
for it; in small projects domain and infra exceptions are enough.

## Constants

- Domain constants: `domain/constants.py`.
- Constants used by one module: at the top of that module, private and `Final`:
  `_MAX_RETRIES: Final = 3`.
- Constants shared by a whole layer: in that layer's common file
  (for example `infra/constants.py`). Values that differ between environments are not
  constants; they are settings (see `environment.md`).
- No magic numbers or strings in logic: a value that means something gets a name
  (ruff `PLR2004` catches comparisons with magic values).
- Constant tables are typed `Final[Mapping[K, V]]` (see `typing.md`); such a constant may be
  passed as an argument when it has its own type alias (see `data-containers.md`).
- Constants that a framework looks up by name (for example, a job contract read with
  `hasattr`) stay public and keep the name the framework expects, even if only one module
  uses them.
- Before adding a constant, check whether the project already has it.
