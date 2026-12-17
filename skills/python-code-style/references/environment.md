# Environment variables and settings

## Contents
- Who reads the environment
- Structure: groups with prefixes
- Variant 1: pydantic-settings
- Variant 2: no pydantic
- Other settings libraries

## Who reads the environment

- Environment variables are read only in `infra/environment.py`. No `os.environ` / `os.getenv`
  anywhere else.
- The module creates one settings instance, `env`, at import time, so a missing or invalid
  variable stops the application at startup.
- `env` is imported only by `api` (wiring: queue names, dependency providers, entry-point
  machinery) and by `infra` (connectors and clients built from settings).
- `application` and `domain` never import `env`: they receive the values they need as
  parameters. Pass specific values or a specific group (`env.database`), not the whole
  settings object.

## Structure: groups with prefixes

- One group per subsystem, each with its own prefix: `DB_`, `RMQ_`, `LOG_`, ...
- A new setting goes into the existing group it belongs to (a new log level goes into the
  `LOG_` group, not into a new `LOG_LEVEL_` group whose names could collide with it). A new
  group is created only when no existing one fits.
- System variables that have no prefix (`HOSTNAME`) are read through
  `Field(validation_alias='HOSTNAME')`: `env_prefix` does not apply to a field with an alias.
- Groups are combined into one immutable `Settings` object.
- Everything is validated at startup: a missing variable or a typo (`INFOO` as a log level)
  stops the application immediately with a clear message, not on the first request.
- Secrets use masking types (`SecretStr`) or `field(repr=False)`, so printing or logging the
  settings never shows them.

## Variant 1: pydantic-settings

Use this when pydantic is in the project.

```python
from typing import Literal

from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

type LogLevel = Literal['DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL']


class _BaseSettings(BaseSettings):
    """Common config: every group reads the same .env file and is immutable."""

    model_config = SettingsConfigDict(env_file='.env', extra='ignore', frozen=True)


class DatabaseSettings(_BaseSettings):
    model_config = SettingsConfigDict(env_prefix='DB_')

    host: str
    port: int = 5432
    name: str
    user: str
    password: SecretStr


class BrokerSettings(_BaseSettings):
    model_config = SettingsConfigDict(env_prefix='RMQ_')

    url: SecretStr
    prefetch_count: int = 10


class LogSettings(_BaseSettings):
    model_config = SettingsConfigDict(env_prefix='LOG_')

    level: LogLevel = 'INFO'
    incoming_messages_level: LogLevel = 'DEBUG'


class RuntimeSettings(_BaseSettings):
    model_config = SettingsConfigDict(env_prefix='APP_')

    port: int = 8080
    hostname: str = Field(validation_alias='HOSTNAME')


class Settings(_BaseSettings):
    database: DatabaseSettings = Field(default_factory=DatabaseSettings)
    broker: BrokerSettings = Field(default_factory=BrokerSettings)
    log: LogSettings = Field(default_factory=LogSettings)
    runtime: RuntimeSettings = Field(default_factory=RuntimeSettings)


env = Settings()
```

- `DB_HOST` ends up in `env.database.host`, `LOG_INCOMING_MESSAGES_LEVEL` in
  `env.log.incoming_messages_level`, and the unprefixed `HOSTNAME` in `env.runtime.hostname`.
- The shared `_BaseSettings` matters: a nested `BaseSettings` does not inherit the `.env` file
  of its parent object. pydantic merges `model_config` of a base class and a subclass, so
  every group gets both `env_file` and its own `env_prefix`.
- Type checkers: strict mypy needs the `pydantic.mypy` plugin, otherwise it reports
  `default_factory=DatabaseSettings` (it does not know that required fields come from the
  environment). Other checkers may need a targeted ignore with the error code and a comment
  on those lines.

## Variant 2: no pydantic

The same structure on the standard library.

```python
import os
from dataclasses import dataclass, field
from typing import Final, Literal, Self, cast, get_args

from infra.exceptions import InfraError

type LogLevel = Literal['DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL']

_LOG_LEVELS: Final = frozenset(get_args(LogLevel.__value__))


class SettingsError(InfraError):
    """A required environment variable is missing or invalid."""


class _EnvReader:
    """Reads variables that share one prefix, so each settings group stays self-contained."""

    def __init__(self, prefix: str) -> None:
        self._prefix = prefix

    def get_str(self, name: str, *, default: str | None = None) -> str:
        key = f'{self._prefix}{name}'
        value = os.environ.get(key, default)
        if value is None:
            raise SettingsError(f'Environment variable {key} is not set')
        return value

    def get_int(self, name: str, *, default: int | None = None) -> int:
        raw = self.get_str(name, default=None if default is None else str(default))
        try:
            return int(raw)
        except ValueError as err:
            raise SettingsError(f'Environment variable {self._prefix}{name} must be an integer') from err

    def get_log_level(self, name: str, *, default: LogLevel) -> LogLevel:
        raw = self.get_str(name, default=default)
        if raw not in _LOG_LEVELS:
            raise SettingsError(f'Environment variable {self._prefix}{name} must be one of {sorted(_LOG_LEVELS)}')
        return cast('LogLevel', raw)


@dataclass(frozen=True, slots=True, kw_only=True)
class DatabaseSettings:
    host: str
    port: int
    name: str
    user: str
    password: str = field(repr=False)

    @classmethod
    def from_env(cls) -> Self:
        env = _EnvReader('DB_')
        return cls(
            host=env.get_str('HOST'),
            port=env.get_int('PORT', default=5432),
            name=env.get_str('NAME'),
            user=env.get_str('USER'),
            password=env.get_str('PASSWORD'),
        )


@dataclass(frozen=True, slots=True, kw_only=True)
class LogSettings:
    level: LogLevel
    incoming_messages_level: LogLevel

    @classmethod
    def from_env(cls) -> Self:
        env = _EnvReader('LOG_')
        return cls(
            level=env.get_log_level('LEVEL', default='INFO'),
            incoming_messages_level=env.get_log_level('INCOMING_MESSAGES_LEVEL', default='DEBUG'),
        )


@dataclass(frozen=True, slots=True, kw_only=True)
class Settings:
    database: DatabaseSettings
    log: LogSettings


env = Settings(database=DatabaseSettings.from_env(), log=LogSettings.from_env())
```

- `_EnvReader` keeps the prefix inside an object, so `os.environ` (a `dict`) is never passed
  between functions.
- This variant does not read a `.env` file by itself. Variables come from the environment
  (Docker, compose, systemd), or through `python-dotenv` if the project already has it.

## Other settings libraries

If the project uses another settings library (environs, dynaconf, ...), keep the same
structure with its tools: groups with prefixes, one immutable settings object, validation at
startup, masked secrets, reading only in `infra/environment.py`.
