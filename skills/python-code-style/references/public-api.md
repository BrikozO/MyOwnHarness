# Public API: libraries and HTTP APIs

## Contents
- What is public
- Compatible and breaking changes
- Deprecating library code
- Deprecating HTTP API endpoints and fields

## What is public

- In a library, the public API is every name without a leading underscore in the modules
  that consumers are meant to import, plus what the root package re-exports. Names with a
  leading underscore, and modules whose name starts with one, are private and can change
  freely.
- The root `__init__.py` of a library may re-export the main public names so consumers can
  write short imports (`from mylib import Client`). It lists them in `__all__`. Code inside
  the library never imports through these re-exports, only from concrete modules, which
  avoids circular imports.

```python
# mylib/__init__.py
__all__ = ['Client', 'ClientError', 'Report']

from mylib.client import Client
from mylib.exceptions import ClientError
from mylib.reports import Report
```
- In an HTTP API, the public API is every endpoint, parameter and field in the OpenAPI
  schema of a released API version.

## Compatible and breaking changes

Libraries follow semantic versioning: breaking changes only in a major release, after a
deprecation period.

| Compatible (minor release) | Breaking (major release) |
|---|---|
| A new function, class or module | Removing or renaming a public name |
| A new keyword-only parameter with a default | Changing the order of positional parameters |
| Accepting a wider input type (`Sequence` instead of `list`) | Making an optional parameter required |
| Returning a narrower type | Accepting a narrower input type or returning a wider one |
| A new optional field in a DTO | Raising different exceptions for the same situation |
| | Changing the meaning of a default value |

For HTTP APIs the same table applies to endpoints, parameters and response fields; a
breaking change goes into a new API version (`api/v<N+1>/`), and the old version stays
until it is retired.

Changing public API (even compatibly) is a decision for the user: stop and ask.

## Deprecating library code

Mark the old API as deprecated in a minor release, keep it working, remove it in the next
major release.

- Python 3.13+: `@warnings.deprecated`. On 3.12, `typing_extensions.deprecated` has the same
  behaviour, if `typing_extensions` is a declared dependency of the project. Without it, call
  `warnings.warn(message, DeprecationWarning, stacklevel=2)` at the start of the function.
- The decorator emits a `DeprecationWarning` at call time and type checkers flag every usage
  (PEP 702), so callers see the deprecation in their editors.
- The message says what to use instead and when the old API disappears.
- A renamed function keeps the old name as a deprecated thin wrapper around the new one.

```python
@deprecated('Use load_report() instead; get_report() will be removed in 3.0.')
def get_report(report_id: ReportId) -> Report:
    return load_report(report_id)
```

- Tests keep covering the deprecated path and check the warning:
  `with pytest.warns(DeprecationWarning): get_report(report_id)`.
- The changelog lists every deprecation and every removal.

## Deprecating HTTP API endpoints and fields

OpenAPI has a standard `deprecated: true` flag for operations, parameters and schema fields.
Swagger UI shows deprecated items struck through, so API consumers see it without reading
the changelog.

- Mark the endpoint, parameter or field as deprecated through the framework's way of setting
  that flag (in FastAPI: `deprecated=True` on the route decorator, on `Query`/`Path`/`Body`
  parameters and on model fields).
- Say what to use instead in the description of the deprecated item.
- Keep it working until the API version that contains it is retired; remove it in the next
  API version, not in place.
