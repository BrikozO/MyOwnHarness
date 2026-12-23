# Exceptions

## Contents
- Own exception classes
- Raising
- Catching
- Logging errors

## Own exception classes

- The code base raises its own exception classes, organised as a small hierarchy under a
  common base class (`class ReportError(Exception)` with subclasses such as
  `ReportNotFoundError`). Follow the hierarchy the project already has; for new code, add
  subclasses to it rather than a parallel one.
- Names end with `Error` (ruff `N818`).
- Exception messages are in English.

## Raising

- Raise a specific subclass, never bare `Exception` (ruff `TRY002`), and never a generic
  built-in such as `ValueError` for a situation the code base has its own class for (this part
  is not checked by ruff). Built-ins stay for their usual meaning: `TypeError` for a wrong
  argument type (ruff `TRY004`), `ValueError` for an invalid argument value in a small utility.
- When raising inside `except`, always chain: `raise ReportStorageError(...) from err`
  (ruff `B904`), so the original cause stays in the traceback.
- Exceptions of third-party libraries are caught in the code that wraps the library and
  re-raised as the project's own exceptions, so the rest of the code does not depend on
  which library is used.

## Catching

- Keep `try` minimal: only the call that can fail goes inside; the rest goes to `else`
  (ruff `TRY300`).
- Catch where the error can actually be handled. Do not catch exceptions on the way up just to
  pass them on (ruff `TRY203` reports a `try/except` that only re-raises).
- No `except Exception: pass` and no bare `except:` (ruff `E722`). If an error is really
  expected and harmless, catch the specific class and say why in a comment.
- In async code, never swallow `asyncio.CancelledError` (see `async.md`).
- Re-raise with bare `raise`, not `raise err` (ruff `TRY201`), so the traceback is kept.

## Logging errors

- Log an error once, where it is handled, with `logger.exception()`, which records the
  traceback (ruff `TRY400`). Code that wraps and re-raises an exception does not log it,
  otherwise the same failure appears in the logs several times.
- Do not repeat the exception object in the message (ruff `TRY401`); the traceback already
  contains it.
- The traceback includes the exception message, and messages of drivers and validation
  libraries can contain field values: see `logging.md` about personal data.
