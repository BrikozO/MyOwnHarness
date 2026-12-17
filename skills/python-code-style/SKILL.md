---
name: "python-code-style"
description: 'Production Python code style for writing, editing, refactoring and reviewing Python code - typing, dataclasses and DTOs, DDD layers, exceptions, constants, settings, security, naming, public API and deprecation, function design, complexity, efficient algorithms, async code, logging, tests (pytest), comments and TODOs, plus ready Ruff configs for services and libraries. Use it whenever you write or change Python code in a project, even for a small function or a quick fix, and when setting up or checking Ruff. Framework-specific skills (FastAPI, FastStream, SQLAlchemy and others) build on top of it.'
---

# Python code style

Framework-independent rules for production Python code. Framework-specific skills may add
their own rules on top; where they conflict with this skill on framework details, they win.

The project always comes first. If the existing code base does something differently from
this skill, follow the project and mention the difference in the final report instead of
rewriting it.

## Baseline: PEP 8

PEP 8 applies by default to everything this skill does not cover explicitly. Ruff and the
formatter enforce most of it; the rest is on the author. Deliberate deviations:

- line length 120 instead of 79;
- single quotes for strings (PEP 8 allows either, as long as it is consistent).

Module layout, in PEP 8 order:

1. module docstring;
2. `from __future__` imports, if any;
3. module-level dunders (`__all__`, only in `__init__.py`);
4. imports: standard library, third-party, local, separated by blank lines;
5. constants;
6. everything else.

PEP 8 points that linters miss and that are easy to forget:

- `if not employees:` instead of `if len(employees) == 0:`; `x is None` / `x is not None`;
  `isinstance(x, T)` instead of `type(x) == T`;
- `name.startswith('...')` / `name.endswith('...')` instead of slicing;
- `return None` stated explicitly when a function that returns values in some branches
  returns nothing in another;
- consistent naming and layout inside a module; when in doubt, match the surrounding code.

## Workflow

### 1. Before writing

- Read `pyproject.toml`: the minimum Python version (`requires-python`), dependencies, the
  Ruff config and the type checker config, if any.
- Read the neighbouring code. Find what already exists before creating anything new: the
  project's logger, exception classes, constants, settings, helpers, base classes.
- Use the newest language features allowed by the **minimum** Python version of the project
  (see `references/typing.md`).

### 2. While writing

Follow the rules below and the reference files they point to.

### 3. Before handing over

Run, in this order, and fix what remains by hand:

```bash
ruff check --fix .
ruff format .
<type checker, if the project configures one>
pytest <the affected tests>
```

If something could not be run, say so plainly. Then write the report (see the end of this
file).

## Audit mode

When the task is to review or audit a project ("check the project against the style",
"what needs fixing") rather than to write code, work in this order:

1. **Read only.** Run the checks without changing anything: `ruff check --no-fix .`,
   `ruff format --check .`, the type checker if configured. If the project has no Ruff config
   and the skill's config is used from outside the project, pass `--target-version` with the
   project's version (see "Ruff configuration").
2. **Sort the findings into three groups:**
   - caught by the linter (counts per rule are enough);
   - found only by reading the code against the reference files (layers, data containers,
     settings, async, logging);
   - decisions for the user (architecture choices, public API, deviations that the project
     may have adopted on purpose).
3. **Ask the 3-4 largest questions** before touching code: the decisions that change the
   shape of the refactoring.
4. **Change code only after the answers**, within the agreed scope.

During an agreed refactoring, changing signatures inside the agreed scope is part of the task
and needs no separate question. Stop and ask only about changes outside that scope, about
public API, and about the items in "Rules for AI assistants", point 8.

## Ruff configuration

Two ready configs live in `assets/`:

- `assets/ruff-service.toml`: **variant A, services.** Docstring format is checked when a
  docstring exists, but docstrings are not required.
- `assets/ruff-library.toml`: **variant B, libraries and SDKs.** Public classes, functions and
  methods must have docstrings.

They differ only in which `D` rules are ignored. Pick the library variant for packages that
other teams install and import; pick the service variant for applications. If it is unclear,
ask.

- If the project has no Ruff config, propose copying the matching file into the project root
  (as `ruff.toml`, or into `pyproject.toml`, where every section gets the `tool.ruff`
  prefix).
- Ruff takes the Python version from `requires-python` in the `pyproject.toml` next to the
  config. A config used through `--config` from outside the project does not see it, which
  gives wrong results (for example, `PERF203` reported for Python 3.11+). For a one-off check
  from outside, pass `--target-version` explicitly; for regular use, copy the config into the
  project. Do not hard-code `target-version` in a config that lives next to `pyproject.toml`.
- If the project already has a Ruff config, follow it. Do not overwrite it; suggest changes
  separately. When merging, keep the project's settings and add only what is missing. A full
  `exclude` list that copies Ruff's defaults becomes `extend-exclude` with only the project's
  own entries (Ruff's defaults change between versions; `build`, for example, is not in them).
- Projects on loguru: uncomment `logger-objects = ["loguru.logger"]` in the config, otherwise
  the `G` rules do not check loguru calls at all.
- The configs need Ruff 0.16 or newer. Recommend pinning the exact version in the dev
  dependencies, because the default behaviour of Ruff changes between minor versions, and
  update the project's lock file afterwards with the project's own tool (`uv lock`,
  `poetry lock`, ...).

## Core rules

### Typing → `references/typing.md`

- Annotations are mandatory for every parameter and return value, `-> None` included.
- Modern syntax for the project's Python version: `list[int]`, `X | None`, `def f[T]`,
  `type Alias = ...`, `collections.abc` for abstract collections.
- `Any` only at the boundary with untyped external code, with a comment, and parsed into a
  typed structure immediately. Prefer `object`, type parameters, `Protocol`, `TypedDict`,
  `ParamSpec`.
- Parameters take abstract types (`Sequence`, `Iterable`, `Collection`); return values are
  concrete (`list`, `tuple`, a dataclass).
- `NewType` for identifiers, kept in `domain/ids.py`.
- Constant tables are `Final[Mapping[K, V]]`: `Final` alone does not stop a `dict` from being
  mutated.
- Overriding framework methods: `@override`, a parametrized generic base, `object` instead of
  `Any` where the result is not used.
- With pydantic, a `type X = Annotated[...]` alias may hold constraints but not field
  parameters (`default`, `alias`); those aliases are plain assignments.

### Data containers → `references/data-containers.md`

- Data container classes are for domain objects, DTOs between layers and settings;
  behaviour lives in functions and services.
- `@dataclass(frozen=True, slots=True, kw_only=True)` by default; pydantic (or the
  project's validation library) at the boundaries of the system.
- Domain objects hold data, invariant validation in `__post_init__` and simple derived
  values. No business logic, no infrastructure imports.
- No `dict` as a parameter or return value between functions, neither records
  (`dict[str, Any]`) nor indexes (`dict[EmployeeId, Employee]`). Records become a dataclass,
  `TypedDict` or `NamedTuple`; indexes are built inside the function that uses them. Ask the
  user if a `dict` really seems necessary. `dict` inside a function (lookup tables,
  constants, indexes) is fine. A constant table (a `Final` module or domain constant) may be
  passed as an argument when it has its own type alias (`type FieldMap = Mapping[str, str]`).

### Architecture, imports, exceptions, constants → `references/architecture.md`

- Layers: `api/v<api version>/<group>` (a group of endpoints, consumers or other entry
  points) with `dependencies/` and `utils/` next to the groups, `application`, `domain`,
  `infra`. `api` may import `application`, `domain` and `infra`; `application` and `infra`
  may import `domain`; `domain` imports only itself and the standard library.
- `api` is the wiring layer and the contract for calling `application`: it builds
  dependencies from `infra` and the settings through the framework's dependency mechanism.
  An entry point has no business logic and no error handling: it gets the input and the
  dependencies, turns the input into the contract and calls one `application` function.
  Failures (rollback, ack/nack, reply, error response) are handled once, in shared machinery
  in `api/v<N>/utils/`.
- Absolute imports only, from the concrete module that defines the name
  (`from domain.employee import Employee`); packages do not re-export their modules.
  Exceptions:
  - `api/v<N>/__init__.py` assembles the group routers into one router, which only `main`
    imports;
  - a small `application` (a few use cases) may expose them through `__init__.py`
    (`from application import load_employee`); a large one may not, and `api` imports each
    use case from its module;
  - a library's root package may re-export its public API for short imports by consumers.
- Every code directory has an `__init__.py`. `__all__` lives only in `__init__.py`, right
  after the docstring and before the imports, and lists what that `__init__.py` defines or
  re-exports. An empty `__init__.py` has no `__all__`.
- Repository interfaces are `Protocol` classes in `domain`; their DTOs are in
  `domain/repositories/dto/`.
- A database connection passed into `application` (for transactions) is typed with a
  `Protocol` from `domain` that declares only what `application` uses. Importing the driver's
  type directly is a corner case for libraries whose interface cannot be described by a small
  `Protocol`, with a comment saying why.
- Process-wide clients (HTTP, storage, vault) are created once in `api/v<N>/dependencies/`
  and opened and closed in the application's lifespan.
- Own exceptions, in one of two shapes: by layer (`DomainError` / `InfraError`) or, for
  projects whose entry points are message consumers, by outcome (`ReplyError` /
  `TechnicalError` / `FatalError`, mapped to reply, nack/retry and stop). Library exceptions
  are wrapped in `infra` with `raise ... from err`. `ApplicationError` only if the project
  has it or the user asks.
- Domain constants in `domain/constants.py`; module constants at the top of the module as
  private `Final` names; layer-wide constants in the layer's common file. No magic numbers.
  Constants that a framework looks up by name stay public.

### Environment and settings → `references/environment.md`

- Environment variables are read only in `infra/environment.py`; nowhere else uses
  `os.environ`.
- With pydantic: `pydantic-settings`, one group class per prefix (`DB_`, `RMQ_`, ...) on a
  shared base config, combined into one immutable `Settings`. A new setting goes into the
  existing group it belongs to; a new group only when none fits. System variables without a
  prefix (`HOSTNAME`) use `Field(validation_alias=...)`. Without pydantic: the same structure
  on frozen dataclasses.
- One settings instance `env`, created at import time, so validation happens at startup;
  secrets masked. `env` is imported only by `api` (wiring) and `infra`; `application` and
  `domain` receive values as parameters.

### Security → `references/security.md`

- SQL only with bind parameters, never f-strings, `.format()`, `%` or `+` with values.
  Dynamic identifiers are checked against a fixed set of allowed values.
- No secrets in code, setting defaults, tests, examples or comments; they come from the
  environment and are masked.
- Every outgoing HTTP request has an explicit timeout, configured once on the client.

### Naming → `references/naming.md`

- Functions are verbs, booleans are questions (`is_`, `has_`, `can_`, `should_`),
  collections are plural, units in the name when the type does not carry them.
- No abbreviations beyond the common ones (`id`, `url`, `db`, `env`, `conn`), no type in the
  name, no meaningless names (`data`, `info`, `manager`), no catch-all `utils.py` modules.
- Interfaces without prefixes (`EmployeesRepository`), implementations named by technology
  (`PostgresEmployeesRepository`). One concept, one name across all layers.

### Public API → `references/public-api.md`

- Library public API is every name without a leading underscore in the modules consumers are
  meant to import, plus what the root package re-exports for short imports; HTTP public API
  is the OpenAPI schema of a released version.
- Breaking changes only in a major release (libraries) or a new API version (HTTP), after a
  deprecation period. Changing public API is a decision for the user.
- Library deprecation: `@warnings.deprecated` (3.13+), `typing_extensions.deprecated` or
  `warnings.warn(..., DeprecationWarning, stacklevel=2)` on 3.12. The message names the
  replacement and the removal version.
- HTTP deprecation: the OpenAPI `deprecated` flag, which Swagger UI shows struck through,
  plus the replacement in the description.

### Functions and complexity → `references/functions.md`

- No limit on the number of parameters, but main arguments first (optionally `/`), options
  and every `bool` after `*`.
- Lambdas only as short arguments to higher-order functions. Comprehensions instead of
  `map`/`filter` with lambdas; `itemgetter`/`attrgetter` instead of trivial lambdas.
- Replace branch chains with dispatch tables, `singledispatch`, `match` or a `Protocol`.
- Guard clauses, nesting depth at most 3, named conditions, one job per function, minimal
  `try`.

### Efficient algorithms → `references/performance.md`

- No nested loops over growing data where an index (`dict`) makes it O(n).
- Membership checks against a `set`, not a `list`.
- No database or API calls inside loops; batch them. Independent `await`s run concurrently.
- Readability first: no micro-optimizations, nested loops are fine for tiny fixed
  collections.

### Asynchronous code → `references/async.md`

- `async` spreads to every caller, so keep it thin: only code that really waits for I/O is
  `async`; domain logic, calculations and mapping stay synchronous.
- No `async def` without `await` / `async for` / `async with`, unless it implements an async
  interface, or the framework would run a synchronous handler in a thread pool (then a short,
  non-blocking handler is cheaper as `async def`).
- No blocking calls inside coroutines (`time.sleep`, sync HTTP clients and DB drivers, large
  file reads, heavy CPU work); use async libraries, `asyncio.to_thread` or a process pool.
- `TaskGroup` for concurrency, timeouts on every external call, never swallow
  `CancelledError`, `asyncio.run()` only at the entry point.

### Logging → `references/logging.md`

- Use the project's logger, with its lazy formatting style. loguru has its own rules:
  positional arguments only, the template is a literal, `logger-objects` in the Ruff config.
- New code does not put personal data or secrets into log messages beyond what the project
  already accepts. If existing logs, masking or `repr` already expose them, do not change
  that on your own: report it and ask.
- Noisy-but-useful logs get their level from settings: `logger.log(configured_level, ...)`,
  default `DEBUG`.
- An error is logged once, where it is handled, with `logger.exception()`; code that wraps and
  re-raises does not log.

### Testing → `references/testing.md`

- pytest. The suite follows the test pyramid: many `unit` tests at the base, fewer
  `integration` (application layer downward), very few `e2e` (the whole process, run on big
  changes).
- Test each behaviour at the lowest level that can check it; reproduce a bug found higher up
  with a lower-level test first. No inverted pyramid, no duplicate checks across levels.
- Infrastructure is substituted through domain interfaces with small fakes, not by patching.
- If the project has no tests, do not create a test suite on your own.

## Comments, docstrings, TODOs

- Comments, docstrings, log messages and exception messages are in **English**.
- Comments explain **why**, not what. No commented-out code.
- Docstrings use the Google convention (`Args:`, `Returns:`, `Raises:`), and `Args:` lists
  every parameter (ruff `D417`). In services they are optional; in libraries they are
  required for the public API.
- TODO format (Google style with a ticket; the author's name only when there is no ticket):

  ```python
  # TODO(jira.example.com/PROJ-123): Remove after the migration to v2.
  # TODO(o.yakushev): Drop the legacy path once all clients are on v2.
  ```

  Take the author's name from `git config user.email` (the part before `@`). If it is not
  available, ask. Never invent a name.

## Rules for AI assistants

1. **Read before writing.** Project config and neighbouring code first; reuse what exists.
2. **The project's style wins.** Where it differs from this skill, follow the project and
   say so in the report.
3. **Do only what was asked.** No drive-by refactoring, renaming or reformatting of code
   unrelated to the task. Suggest improvements separately.
4. **No new dependencies without asking.** Standard library first, then packages already
   installed.
5. **Do not invent APIs.** When unsure about a library's API, check the installed version and
   its source instead of guessing.
6. **Finished code only.** No `pass`/`...`/`NotImplementedError` stubs unless requested, no
   TODO in place of an implementation, no commented-out code, no debug `print`.
7. **Do not silence checks.** `# noqa`, `# type: ignore` and `ruff: ignore` only with a
   specific code and a comment on why there is no other way. Fix the cause by default.
8. **Stop and ask before:**
   - changing a public signature or interface (inside an agreed refactoring scope, signature
     changes are part of the task; see "Audit mode");
   - deleting code;
   - breaking the layer dependency direction;
   - passing a plain `dict` between functions;
   - changing the log format, masking or `repr` where existing code already exposes personal
     data or secrets;
   - touching database schemas or migrations;
   - adding a dependency.
9. **Secrets.** No tokens, passwords or connection strings in code, logs, tests or examples.
10. **Tests.** If the project has tests, update or add them for every behaviour change.
11. **Verify before handing over.** Ruff, formatter, type checker, tests, as in the workflow.
12. **Report** at the end, in this shape:

    ```
    Changed files: <list>
    Decisions: <non-obvious choices and why>
    Deviations: <where the project's style was followed instead of this skill, or a rule was bent>
    Checks: <what was run and the result; what could not be run>
    ```
