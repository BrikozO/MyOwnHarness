# Writing tests

How tests are written. What to test and at which level is decided by the project.

pytest only. If the project has no tests, do not create a test suite on your own; say in
your answer that the change is untested. If the project has tests, every change in behaviour
comes with new or updated tests.

## Contents
- Layout
- Substituting dependencies
- Conventions

## Layout

Follow the project's test layout. Inside it, mirror the source layout
(`tests/.../reports/test_export.py` for `reports/export.py`) so a test is easy to find from
the code.

## Substituting dependencies

Dependencies that do I/O (storage, network, clock) are substituted through the interfaces
the code already uses (`Protocol` classes), not by patching modules. A fake is a small class
that satisfies the protocol:

```python
class InMemoryEmployeesRepository(EmployeesRepository):
    def __init__(self) -> None:
        self._rows: dict[UUID, EmployeeRow] = {}

    async def upsert(self, employees: Sequence[EmployeeRow]) -> None:
        self._rows.update((row.id, row) for row in employees)

    async def ensure(self, employee_ids: Sequence[UUID]) -> list[UUID]:
        return [employee_id for employee_id in employee_ids if employee_id in self._rows]
```

- Data objects and pure functions are tested without mocks at all.
- `unittest.mock` / `monkeypatch` are a last resort for code without an interface (time,
  randomness, third-party calls that nothing wraps yet).

## Conventions

- Test names describe behaviour: `test_period_rejects_end_before_start`, not `test_period_2`.
- One behaviour per test; arrange, act, assert separated by blank lines.
- Shared setup goes into fixtures in the nearest `conftest.py`; factories for test data
  instead of copy-pasted constructors.
- `@pytest.mark.parametrize` instead of loops inside a test.
- Tests are typed like the rest of the code (`-> None` on test functions, typed fixtures).
- Magic values in assertions are fine in tests (ruff `PLR2004` is off for `tests/**`).
- Custom marks are registered in the pytest config (`markers = [...]`); otherwise pytest warns
  about an unknown mark, and with `--strict-markers` fails.
