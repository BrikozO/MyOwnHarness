# Public names and deprecation

## Contents
- What is public
- Deprecating a function or class

## What is public

- A name without a leading underscore, in a module that other code is meant to import, is
  public. Names with a leading underscore, and modules whose name starts with one, are private
  and can change freely.
- Keep helpers private (`_build_index`) unless other modules really need them; every public
  name is a promise to the code that uses it.
- Renaming or removing a public name, or changing its signature, breaks its callers. Outside
  an agreed refactoring scope, that is a decision for the user: stop and ask.

## Deprecating a function or class

When a public name has callers you cannot update in the same change (other teams, other
repositories, a published library), keep the old name working for a while and mark it as
deprecated instead of removing it at once.

- Python 3.13+: `@warnings.deprecated`. On 3.12, `typing_extensions.deprecated` behaves the
  same, if `typing_extensions` is already a dependency of the project. Without it, call
  `warnings.warn(message, DeprecationWarning, stacklevel=2)` at the start of the function.
- The decorator emits a `DeprecationWarning` at call time, and type checkers flag every usage
  (PEP 702), so callers see the deprecation in their editors.
- The message says what to use instead and when the old name disappears.
- A renamed function keeps the old name as a deprecated thin wrapper around the new one.

```python
@deprecated('Use load_report() instead; get_report() will be removed in 3.0.')
def get_report(report_id: ReportId) -> Report:
    return load_report(report_id)
```

- Tests keep covering the deprecated path and check the warning:
  `with pytest.warns(DeprecationWarning): get_report(report_id)`.
