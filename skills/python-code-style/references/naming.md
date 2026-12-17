# Naming

PEP 8 casing is checked by ruff `N`. This file covers what a linter cannot check: whether a
name says what the thing is.

## Casing

| Kind | Style | Example |
|---|---|---|
| Modules, packages | short `snake_case` nouns | `employees.py`, `environment.py` |
| Functions, methods, variables | `snake_case` | `calculate_bonus`, `hired_on` |
| Classes | `PascalCase` nouns | `Employee`, `EmployeesRepository` |
| Exceptions | `PascalCase` ending in `Error` | `InvalidPeriodError` |
| Constants | `UPPER_SNAKE_CASE`, `Final` | `_MAX_RETRIES: Final = 3` |
| Type parameters | short `PascalCase` | `T`, `KeyT`, `ResultT` |
| Private names | leading underscore | `_EnvReader`, `_build_index` |

## What names say

- **Functions are verbs** describing what they do: `fetch_report`, `calculate_bonus`,
  `ensure_employees`. A function that returns a value without side effects may be named
  after the value: `vacation_days(employee, on_date=...)`.
- **Booleans read as yes/no questions:** `is_active`, `has_manager`, `can_be_paid`,
  `should_retry`.
- **Collections are plural:** `employees`, `employee_ids`. Indexes say what they map:
  `orders_by_employee`.
- **No type in the name:** `employees`, not `employee_list` or `employees_dict`. The type is
  in the annotation.
- **Units in the name** when the type does not carry them: `timeout_seconds`, `size_bytes`,
  `delay_ms`. Prefer `timedelta` and `Decimal` types where they fit.
- **No abbreviations** except universally known ones (`id`, `url`, `http`, `db`, `dto`,
  `env`, `conn`) and the ones the project already uses consistently: `employee`, not `emp`;
  `message`, not `msg`; `response`, not `resp`.
- **No meaningless names:** `data`, `info`, `item`, `obj`, `tmp`, `result`, `manager`,
  `helper`, `common`, `misc`. Name the thing by its role.
- **No catch-all modules** such as `utils.py` or `helpers.py` that collect unrelated
  functions. A `utils/` package is fine when each module in it has a specific name and job
  (`utils/receive.py`, `utils/transaction.py`).
- **Short and single-letter names** only in a very small scope: a comprehension variable, a
  short lambda, `i` in a two-line loop, type parameters (`T`).

## Layer-specific names

- Interfaces carry no prefix or suffix: `EmployeesRepository`, not `IEmployeesRepository`
  or `EmployeesRepositoryProtocol`.
- Implementations are named by technology or role: `PostgresEmployeesRepository`,
  `InMemoryEmployeesRepository`.
- DTO names describe what the data is for: `EmployeeRow` (a repository row),
  `EmployeeMessage` (an incoming message). Follow the suffixes the project already uses.
- Async functions get no `async_` prefix or `_async` suffix; the `async def` and the
  annotation already say it.

## Consistency

The same concept has the same name everywhere: if it is `employee` in the domain, it is not
`worker` in the application layer and `user` in the API. Follow the terms the project and
its domain already use.
