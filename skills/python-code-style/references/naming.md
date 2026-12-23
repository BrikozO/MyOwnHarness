# Naming

PEP 8 naming conventions (casing, the `Error` suffix of exceptions, a leading underscore for
private names) are not repeated here: they apply as they are, and ruff `N` and `E741` check
most of them. This file covers only what neither PEP 8 nor ruff checks: whether a name says what the
thing is.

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
  short lambda, `i` in a two-line loop, type parameters (`T`). Ruff `E741` catches only the
  ambiguous letters `l`, `O` and `I`, not short names in general.

## Protocols, implementations, async functions

- A `Protocol` or abstract base class carries no prefix or suffix: `EmployeesRepository`, not
  `IEmployeesRepository` or `EmployeesRepositoryProtocol`.
- Async functions get no `async_` prefix or `_async` suffix; the `async def` and the
  annotation already say it.

## Consistency

The same concept has the same name everywhere: if it is `employee` in one module, it is not
`worker` in another and `user` in a third. Follow the terms the project and its subject area
already use.
