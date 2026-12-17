# Logging

## Contents
- Use the project's logger
- Formatting
- What to log and what never to log
- Configurable levels for noisy logs
- Errors

## Use the project's logger

Use the logger that the project already has (its own logging module, structlog, loguru, a
configured standard `logging`). Do not add a new one and do not bring in another logging
library. Only if the project has nothing at all, use `logging.getLogger(__name__)` per module.

All log messages are in English.

## Formatting

Follow the conventions of the project's logger and keep formatting lazy, so that a message
filtered out by level costs nothing:

- standard `logging`: `logger.info('Employee %s created', employee_id)` (ruff `G004` forbids
  f-strings in logging calls);
- loguru: `logger.info('Employee {} created', employee_id)`;
- structlog: `logger.info('employee_created', employee_id=employee_id)`.

Expensive data (serialization, payload sizes, diffs) is computed only under
`if logger.isEnabledFor(level):`.

## What to log and what never to log

- Log identifiers and the fields needed to trace the event (`message_id`, `queue`,
  `employee_id`), not whole objects, payloads or request bodies.
- Never log secrets or personal data: passwords, tokens, keys, connection strings, documents.
- If the project has masking types (`SecretStr` and the like), use them for sensitive fields
  so that an accidental log line prints a mask. Remember that a dataclass `__repr__` prints
  every field (see `data-containers.md`).

## Configurable levels for noisy logs

Some logs are noise most of the time but valuable for tracing: incoming broker messages,
outgoing HTTP calls, SQL statements. Their level is not hard-coded; it comes from settings
(environment variables), with a quiet default. The setting lives in the `LOG_LEVEL_` group of
`infra/environment.py` (see `environment.md`):

```python
class LogLevelSettings(_BaseSettings):
    model_config = SettingsConfigDict(env_prefix='LOG_LEVEL_')

    incoming_messages: LogLevel = 'DEBUG'
```

Where the noisy log is written in `api` (for example, the shared receive helper in
`api/v<N>/utils/`) or in `infra`, the module resolves the level from `env` once:

```python
_INCOMING_MESSAGE_LOG_LEVEL: Final = logging.getLevelNamesMapping()[env.log_levels.incoming_messages]

logger.log(_INCOMING_MESSAGE_LOG_LEVEL, 'Message received: message_id=%s', message.message_id)
```

`application` does not import `env`; if a noisy log is written there, the level arrives as a
parameter from `api`.

- Default `DEBUG`; `LOG_LEVEL_INCOMING_MESSAGES=INFO` enables tracing without a code change.
- The `Literal` type makes a typo such as `INFOO` fail at startup, not on the first message.
- One setting per meaningful group of logs (incoming messages, outgoing HTTP, SQL), not per
  log line.
- If the project's logger is not the standard one, use its own way of passing a level; the
  principle stays the same.

## Errors

The configurable-level mechanism is not used for errors; they stay at `ERROR` or above.

- An error is logged once, where it is handled, with `logger.exception()` (it records the
  traceback, ruff `TRY400`). Code that wraps an exception and re-raises it does not log it.
- Do not repeat the exception object in the message (ruff `TRY401`); the traceback already
  contains it.
