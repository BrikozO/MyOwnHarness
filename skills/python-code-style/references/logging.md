# Logging

## Contents
- Use the project's logger
- Messages and arguments
- Levels
- What to log
- Personal data and secrets
- Errors

## Use the project's logger

Use the logger that the project already has and follow its conventions. Do not add a new one
and do not bring in another logging library. Only if the project has nothing at all, use the
standard library: one logger per module, `logger = logging.getLogger(__name__)`.

All log messages are in English.

## Messages and arguments

- **The template is a literal; data goes into arguments.** Never build the message in advance
  with an f-string, `.format()`, `%` or `+`. The logger formats the message only when the
  level is enabled, so a filtered-out message costs nothing, and data that happens to contain
  formatting characters (`%`, `{}`) cannot break the template:

  ```python
  logger.info('Employee %s created in %s', employee_id, org_unit_id)
  ```

- Ruff `G004` and the rest of the `G` group report pre-formatted messages, but only for loggers
  they recognise (the standard library by default). If the project's logger is not the
  standard one, list it under `logger-objects` in the Ruff config so the `G` rules check it.
- Structured context (key-value fields) goes through the mechanism the project's logger
  provides for it, not into the message text. Type a reusable set of context fields with a
  `TypedDict`.
- Expensive values (serialization, payload sizes, diffs) are computed only when the level is
  enabled (`if logger.isEnabledFor(logging.DEBUG):` in the standard library, or the project
  logger's equivalent).

## Levels

| Level | For |
|---|---|
| `DEBUG` | diagnostic detail useful while investigating: inputs, intermediate values, branches taken |
| `INFO` | notable events in normal operation: a task processed, a file exported |
| `WARNING` | something unexpected that the code recovered from: a retry, a fallback, skipped invalid data |
| `ERROR` | an operation failed and needs attention |
| `CRITICAL` | the program cannot continue |

High-volume events (every incoming item, every outgoing request) are `DEBUG`, so that normal
operation does not drown in them.

## What to log

- Log identifiers and the fields needed to trace the event (`message_id`, `employee_id`,
  file name), not whole objects, payloads or request bodies.
- One event, one log line. Do not log the same event at several levels or in several places.

## Personal data and secrets

- New code does not put personal data or secrets (passwords, tokens, keys, connection
  strings, documents, emails, logins) into log messages or structured fields beyond what the
  project already accepts.
- Exception messages of drivers and validation libraries often contain field values, and
  `logger.exception()` writes the message as part of the traceback. Whether the project logs
  exception messages, or only the class and the stack, is a project-wide decision made in its
  log formatting.
- **Existing behaviour is the project's decision.** If existing logs, log formatting, masking
  or `repr` already expose personal data or secrets, do not change them on your own: report
  where and ask.

## Errors

- An error is logged once, where it is handled, with `logger.exception()` (it records the
  traceback, ruff `TRY400`). Code that wraps an exception and re-raises it does not log it.
- Do not repeat the exception object in the message (ruff `TRY401`); the traceback already
  contains it.
- See `exceptions.md` for raising and catching.
