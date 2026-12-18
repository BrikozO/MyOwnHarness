# Modules: imports, packages, constants

## Contents
- Imports
- Packages, `__init__.py` and `__all__`
- Constants

## Imports

- Absolute imports only: `from reports.exceptions import ReportError`, never
  `from ..exceptions import ReportError` (ruff `TID252` with `ban-relative-imports = "all"`).
- Import names from the concrete module that defines them:
  `from reports.models import Report`, not from a package that happens to re-export it.
- Import order and grouping (standard library, third-party, local) is handled by ruff `I`;
  do not reorder by hand.

## Packages, `__init__.py` and `__all__`

- Every directory with code is a regular package with an `__init__.py`; no implicit
  namespace packages (ruff `INP001`). Directories that are not Python packages (`tests`,
  `scripts`, `migrations`, `docs`, ...) are excluded in the ruff config.
- Packages do not re-export the contents of their modules through `__init__.py`. Exceptions:
  - an `__init__.py` that assembles one object from its submodules (a router, a registry, a
    plugin list) exposes that object, and only the code that wires the program together
    imports it;
  - a small package with a few public functions may expose them through `__init__.py` for
    short imports. When the package grows to many functions, nothing is exposed and callers
    import each function from its module. Moving an existing package to direct imports is a
    separate refactoring: propose it instead of doing it in passing;
  - the root package of a library may re-export its public API for short imports by
    consumers (`from mylib import Client`). Code inside the library still imports from
    concrete modules, which avoids circular imports.
- `__all__` lives only in `__init__.py`, never in other modules, and lists the names that
  `__init__.py` defines or re-exports. An empty `__init__.py` has no `__all__`. Ruff sorts
  `__all__` (`RUF022`) but does not require it, so keeping it is this skill's rule.
- Following PEP 8, `__all__` goes right after the module docstring and before the imports.

```python
# mylib/__init__.py
__all__ = ['Client', 'ClientError', 'Report']

from mylib.client import Client
from mylib.exceptions import ClientError
from mylib.reports import Report
```

## Constants

- Constants used by one module: at the top of that module, after the imports, private and
  `Final`: `_MAX_RETRIES: Final = 3`.
- Constants shared by several modules: in a `constants.py` module of the package that uses
  them.
- No magic numbers or strings in logic: a value that means something gets a name
  (ruff `PLR2004` catches comparisons with magic values).
- Constant tables are typed `Final[Mapping[K, V]]` (see `typing.md`); such a constant may be
  passed as an argument when it has its own type alias (see `data-containers.md`).
- Values that differ between environments (hosts, credentials, limits per installation) are
  not constants: they are read from the environment, in one place of the program, and passed
  on as values. No `os.environ` / `os.getenv` scattered through the code.
- Names that a framework or tool looks up by name (for example, through `hasattr`) stay
  public and keep the name it expects, even if only one module uses them.
- Before adding a constant, check whether the code base already has it.
