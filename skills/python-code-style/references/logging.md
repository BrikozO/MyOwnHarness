# Logging

## Contents
- Use the project's logger
- Formatting
- loguru
- Personal data and secrets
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
- structlog: `logger.info('employee_created', employee_id=employee_id)`;
- loguru: `logger.info('Employee {} created', employee_id)`, with the rules below.

Expensive data (serialization, payload sizes, diffs) is computed only when the level is
enabled (`if logger.isEnabledFor(level):` in the standard library, `logger.opt(lazy=True)` in
loguru).

## loguru

- **Ruff does not check loguru by default.** The `G` rules only know the standard library.
  Set `logger-objects = ["loguru.logger"]` in the `[lint]` section of the Ruff config (the
  line is there, commented out); then `G004` reports f-strings in loguru calls too.
- **Positional arguments only.** Keyword arguments of a loguru call are used for formatting
  and also copied into `record["extra"]`, so they end up in structured (JSON) sinks:
  `logger.info('User {} done', user_id, email=email)` writes the email into every JSON
  record. Context that should be in `extra` goes through `logger.bind(...)` explicitly.
- **The template is a literal; data goes into arguments.** loguru formats the message only
  when arguments are passed. A message that contains braces (`{"a": 1}`) together with
  arguments fails to format, while the same value passed as an argument is safe:
  `logger.info('Payload {} for {}', payload_json, message_id)`.
- **Levels.** `TRACE` and `SUCCESS` exist only in loguru. When a level from settings is passed
  both to loguru and to a framework that expects a standard `logging` level, declare two
  types and keep the framework's setting within the standard set:

  ```python
  type LoguruLevel = Literal['TRACE', 'DEBUG', 'INFO', 'SUCCESS', 'WARNING', 'ERROR', 'CRITICAL']
  type StdlibLevel = Literal['DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL']
  ```

## Personal data and secrets

- Log identifiers and the fields needed to trace the event (`message_id`, `queue`,
  `employee_id`), not whole objects, payloads or request bodies.
- New code does not put personal data or secrets (passwords, tokens, keys, connection
  strings, documents, emails, logins) into log messages beyond what the project already
  accepts.
- Exception messages of drivers and validation libraries (asyncpg, pydantic) often contain
  field values, and `logger.exception()` writes the message as part of the traceback.
  Whether the project logs exception messages, or only the class and the stack, is a
  project-wide decision made in its log formatting.
- **Existing behaviour is the project's decision.** If existing logs, log formatting, masking
  or `repr` already expose personal data or secrets, do not change them on your own: report
  where and ask.

## Configurable levels for noisy logs

Some logs are noise most of the time but valuable for tracing: incoming broker messages,
outgoing HTTP calls, SQL statements. Their level is not hard-coded; it comes from settings
(environment variables), with a quiet default. The setting goes into the logging group that
the project already has (see `environment.md`), not into a new group whose prefix could
collide with it:

```python
class LogSettings(_BaseSettings):
    model_config = SettingsConfigDict(env_prefix='LOG_')

    level: LogLevel = 'INFO'
    incoming_messages_level: LogLevel = 'DEBUG'
```

Where the noisy log is written in `api` (for example, the shared receive helper in
`api/v<N>/utils/`) or in `infra`, the module resolves the level from `env` once:

```python
_INCOMING_MESSAGE_LOG_LEVEL: Final = logging.getLevelNamesMapping()[env.log.incoming_messages_level]

logger.log(_INCOMING_MESSAGE_LOG_LEVEL, 'Message received: message_id=%s', message.message_id)
```

`application` does not import `env`; if a noisy log is written there, the level arrives as a
parameter from `api`.

- Default `DEBUG`; `LOG_INCOMING_MESSAGES_LEVEL=INFO` enables tracing without a code change.
- The `Literal` type makes a typo such as `INFOO` fail at startup, not on the first message.
- One setting per meaningful group of logs (incoming messages, outgoing HTTP, SQL), not per
  log line.
- With loguru, pass the level name itself: `logger.log(level_name, 'Message received: {}',
  message_id)`.

## Errors

The configurable-level mechanism is not used for errors; they stay at `ERROR` or above.

- An error is logged once, where it is handled, with `logger.exception()` (it records the
  traceback, ruff `TRY400`). Code that wraps an exception and re-raises it does not log it.
- Do not repeat the exception object in the message (ruff `TRY401`); the traceback already
  contains it.
