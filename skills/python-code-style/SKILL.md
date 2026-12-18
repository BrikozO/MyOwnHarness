---
name: "python-code-style"
description: 'Python code style for writing, editing, refactoring and reviewing Python code - PEP 8 baseline, typing, data containers, modules and imports, exceptions, naming, functions and complexity, efficient algorithms, async code, logging, writing tests with pytest, security basics, deprecation, comments, docstrings and TODOs, plus ready Ruff configs for services and libraries. Use it whenever you write or change Python code, even for a small function or a quick fix, and when setting up or checking Ruff. Framework- and library-specific skills build on top of it.'
---

# Python code style

Rules for how Python code is written, independent of frameworks, libraries and the
architecture of the project. Framework- and library-specific skills may add their own rules
on top; where they conflict with this skill on their own details, they win.

The project always comes first. If the existing code base does something differently from
this skill, follow the project and mention the difference in your answer instead of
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

- Read `pyproject.toml`: the minimum Python version (`requires-python`), the Ruff config and
  the type checker config, if any.
- Read the neighbouring code. Find what already exists before creating anything new: the
  project's logger, exception classes, constants, helpers, base classes.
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

If something could not be run, say so plainly.

## Audit mode

When the task is to review or audit a project ("check the project against the style",
"what needs fixing") rather than to write code, work in this order:

1. **Read only.** Run the checks without changing anything: `ruff check --no-fix .`,
   `ruff format --check .`, the type checker if configured. If the project has no Ruff config
   and the skill's config is used from outside the project, pass `--target-version` with the
   project's version (see "Ruff configuration").
2. **Sort the findings into three groups:**
   - caught by the linter (counts per rule are enough);
   - found only by reading the code against the reference files (typing, data containers,
     exceptions, async, logging);
   - decisions for the user (public names and signatures, deviations that the project may
     have adopted on purpose).
3. **Ask the 3-4 largest questions** before touching code: the decisions that change the
   shape of the refactoring.
4. **Change code only after the answers**, within the agreed scope.

During an agreed refactoring, changing signatures inside the agreed scope is part of the task
and needs no separate question. Stop and ask only about changes outside that scope and about
the items in "Rules for AI assistants", point 7.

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
- If the project's logger is not the standard `logging`, list it under `logger-objects` in the
  config; otherwise the `G` rules do not check its calls.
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
- `NewType` for identifiers, kept together in one shared module.
- Constant tables are `Final[Mapping[K, V]]`: `Final` alone does not stop a `dict` from being
  mutated.
- Overriding methods of a base class: `@override`, a parametrized generic base, `object`
  instead of `Any` where the result is not used.

### Data containers → `references/data-containers.md`

- Data container classes hold data that travels through the program; behaviour lives in
  functions.
- `@dataclass(frozen=True, slots=True, kw_only=True)` by default. External data is validated
  once where it enters, with the project's validation library, and converted explicitly into
  internal dataclasses.
- A data object holds data, invariant validation in `__post_init__` and simple derived
  values; no I/O and no logic that coordinates other objects.
- No `dict` as a parameter or return value between functions, neither records
  (`dict[str, Any]`) nor indexes (`dict[EmployeeId, Employee]`). Records become a dataclass,
  `TypedDict` or `NamedTuple`; indexes are built inside the function that uses them. Ask the
  user if a `dict` really seems necessary. `dict` inside a function (lookup tables,
  constants, indexes) is fine. A `Final` constant table may be passed as an argument when it
  has its own type alias (`type FieldMap = Mapping[str, str]`).
- In new containers, secrets and personal data get `field(repr=False)` or the project's
  masking type.

### Modules, imports, constants → `references/modules.md`

- Absolute imports only, from the concrete module that defines the name; packages do not
  re-export their modules. Exceptions: an `__init__.py` that assembles one object from its
  submodules (a router, a registry); a small package with a few public functions; a
  library's root package re-exporting its public API.
- Every code directory has an `__init__.py`. `__all__` lives only in `__init__.py`, right
  after the docstring and before the imports, and lists what that `__init__.py` defines or
  re-exports. An empty `__init__.py` has no `__all__`.
- Module constants at the top of the module as private `Final` names; shared constants in a
  `constants.py` module. No magic numbers. Names that a framework looks up by name stay
  public.
- Environment variables are read in one place of the program and passed on as values; no
  `os.environ` scattered through the code.

### Exceptions → `references/exceptions.md`

- The project's own exception classes under a common base, names ending in `Error`; no bare
  `Exception`, no generic built-ins for situations the project has its own class for.
- `raise ... from err` inside `except`; third-party exceptions are wrapped where the library
  is used.
- Minimal `try`, catch only where the error can be handled, no `except: pass`.
- An error is logged once, where it is handled, with `logger.exception()`.

### Naming → `references/naming.md`

- Functions are verbs, booleans are questions (`is_`, `has_`, `can_`, `should_`),
  collections are plural, units in the name when the type does not carry them.
- No abbreviations beyond the common ones (`id`, `url`, `db`, `env`, `conn`), no type in the
  name, no meaningless names (`data`, `info`, `manager`), no catch-all `utils.py` modules.
- No `I` prefix or `Protocol` suffix on protocols. One concept, one name across the code
  base.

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
- No I/O one item at a time inside a loop when a batch operation exists; independent `await`s
  run concurrently.
- Readability first: no micro-optimizations, nested loops are fine for tiny fixed
  collections.

### Asynchronous code → `references/async.md`

- `async` spreads to every caller, so keep it thin: only code that really waits for I/O is
  `async`; calculations, validation and conversions stay synchronous.
- No `async def` without `await` / `async for` / `async with`, unless it implements an async
  interface, or the framework would run a synchronous handler in a thread pool (then a short,
  non-blocking handler is cheaper as `async def`).
- No blocking calls inside coroutines (`time.sleep`, synchronous HTTP and database clients,
  large file reads, heavy CPU work); use async libraries, `asyncio.to_thread` or a process
  pool.
- `TaskGroup` for concurrency, timeouts on every external call, never swallow
  `CancelledError`, `asyncio.run()` only at the entry point.

### Logging → `references/logging.md`

- Use the project's logger. The template is a literal and data goes into arguments, never an
  f-string or other pre-formatted message.
- Levels by meaning; high-volume events at `DEBUG`. Log identifiers, not whole payloads.
- New code does not put personal data or secrets into logs beyond what the project already
  accepts. If existing logs, masking or `repr` already expose them, do not change that on
  your own: report it and ask.
- An error is logged once, where it is handled, with `logger.exception()`.

### Writing tests → `references/testing.md`

- pytest. Tests mirror the source layout; names describe behaviour; one behaviour per test;
  fixtures, factories and `parametrize` instead of copy-paste and loops.
- Dependencies that do I/O are substituted through the protocols the code already uses, with
  small fakes, not by patching.
- If the project has tests, every behaviour change comes with updated or new tests. If it has
  none, do not create a test suite on your own.

### Security → `references/security.md`

- SQL only with bind parameters, never f-strings, `.format()`, `%` or `+` with values.
  Dynamic identifiers are checked against a fixed set of allowed values.
- No secrets in code, setting defaults, tests, examples or comments; they come from the
  environment and are masked.
- Every outgoing HTTP request has an explicit timeout, configured once on the client.

### Public names and deprecation → `references/deprecation.md`

- Names without a leading underscore are public; keep helpers private.
- A public name whose callers cannot be updated in the same change is deprecated before it is
  removed: `@warnings.deprecated` (3.13+), `typing_extensions.deprecated` or
  `warnings.warn(..., DeprecationWarning, stacklevel=2)` on 3.12. The message names the
  replacement and when the old name disappears.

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
   say so in your answer.
3. **Do only what was asked.** No drive-by refactoring, renaming or reformatting of code
   unrelated to the task. Suggest improvements separately.
4. **Do not invent APIs.** When unsure about a library's API, check the installed version and
   its source instead of guessing.
5. **Finished code only.** No `pass`/`...`/`NotImplementedError` stubs unless requested, no
   TODO in place of an implementation, no commented-out code, no debug `print`.
6. **Do not silence checks.** `# noqa`, `# type: ignore` and `ruff: ignore` only with a
   specific code and a comment on why there is no other way. Fix the cause by default.
7. **Stop and ask before:**
   - changing a public name or signature (inside an agreed refactoring scope, signature
     changes are part of the task; see "Audit mode");
   - passing a plain `dict` between functions;
   - changing the log format, masking or `repr` where existing code already exposes personal
     data or secrets.
8. **Verify before handing over.** Ruff, formatter, type checker, tests, as in the workflow.
