# Testing

pytest only. If the project has no tests, do not create a test suite on your own; mention in
the report that the change is untested. If the project has tests, every change in behaviour
comes with new or updated tests.

## Contents
- The test pyramid
- Three levels
- Substituting infrastructure
- Conventions

## The test pyramid

```
        /\         e2e: a handful; the whole process, slow, run rarely
       /  \
      /----\       integration: fewer; application layer downward with real infra
     /      \
    /--------\     unit: the base; most tests, fast, isolated
```

The higher a test is, the slower and more fragile it gets, the more it costs to maintain, and
the harder it is to see from a failure what actually broke. The lower it is, the faster it
runs and the more precisely it points at the broken line. So the suite is shaped like a
pyramid: a wide base of unit tests, fewer integration tests, very few e2e tests.

- Test every behaviour at the **lowest level that can check it**. Business rules, invariants,
  edge cases and error branches are unit tests. An integration test checks that the pieces
  work together (the query is correct, the transaction commits), not every business branch
  again. An e2e test checks that the main scenario works end to end.
- When a bug is found by an integration or e2e test, or in production, first reproduce it
  with a test at the lowest possible level, then fix it.
- Do not duplicate the same check on several levels.
- Avoid the inverted pyramid ("ice-cream cone"): when most checks live in slow e2e or
  integration tests, the suite becomes slow and flaky, and people stop running it.
- A common rough orientation is about 70% unit, 20% integration, 10% e2e. It is a sanity check
  of the shape, not a quota to hit.

## Three levels

```
tests/
├── unit/          most tests: domain objects, pure functions, application logic with fakes
├── integration/   fewer: one layer from application downward, with real infra where needed
└── e2e/           very few: the whole process from the entry point to the result
```

| Level | Tests | Infrastructure | When it runs |
|---|---|---|---|
| unit | everything that is not covered by the other two levels: domain objects, invariants, functions, use cases | substituted through domain interfaces; no network, no disk, no containers | always, fast |
| integration | a slice from `application` downward: use case + real repository, real database or broker | real where the test needs it (containers, a test database) | in CI |
| e2e | the full process: entry point -> application -> infra -> result | container and HTTP imitations allowed | rarely: big refactorings, releases; not on every run |

Mirror the source layout inside each level (`tests/unit/domain/...`,
`tests/integration/application/...`) so a test is easy to find from the code.

## Substituting infrastructure

Infrastructure is substituted through the interfaces declared in `domain`, not by patching
modules. A fake is a small class that satisfies the `Protocol`:

```python
class InMemoryEmployeesRepository(EmployeesRepository):
    def __init__(self) -> None:
        self._rows: dict[UUID, EmployeeRow] = {}

    async def upsert(self, employees: Sequence[EmployeeRow]) -> None:
        self._rows.update((row.id, row) for row in employees)

    async def ensure(self, employee_ids: Sequence[UUID]) -> list[UUID]:
        return [employee_id for employee_id in employee_ids if employee_id in self._rows]
```

- Domain objects are tested without mocks at all.
- `unittest.mock` / `monkeypatch` are a last resort for code without an interface (time,
  randomness, third-party calls that `infra` does not wrap yet).

## Conventions

- Test names describe behaviour: `test_period_rejects_end_before_start`, not `test_period_2`.
- One behaviour per test; arrange, act, assert separated by blank lines.
- Shared setup goes into fixtures in the nearest `conftest.py`; factories for test data
  instead of copy-pasted constructors.
- `@pytest.mark.parametrize` instead of loops inside a test.
- Tests are typed like the rest of the code (`-> None` on test functions, typed fixtures).
- Magic values in assertions are fine in tests (ruff `PLR2004` is off for `tests/**`).
- Mark e2e tests (for example `@pytest.mark.e2e`) so they can be excluded from regular runs
  (`pytest -m "not e2e"`). Register the marker in the pytest config (`markers = [...]`),
  otherwise pytest warns about an unknown mark, and with `--strict-markers` fails.
