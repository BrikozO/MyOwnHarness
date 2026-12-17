# Functions: signatures, lambdas, branching, complexity

## Contents
- Signatures: `/` and `*`
- Lambdas
- Replacing branch chains
- Reducing cyclomatic complexity
- Limits checked by ruff

## Signatures: `/` and `*`

There is no limit on the number of parameters, but they must be clearly separated:

- the main required arguments that the function is "about" come first and may be
  positional-only (`/`) when their names are not part of the contract;
- options, settings and flags come after `*` and are keyword-only;
- `bool` parameters are always keyword-only: `send(url, True)` cannot be read without opening
  the signature (ruff `FBT`).

```python
def fetch_report(
    client: ReportClient, report_id: ReportId, /, *, include_drafts: bool = False, page_size: int = _DEFAULT_PAGE_SIZE
) -> Report: ...
```

A flag that switches the function between two different behaviours is a sign that there
should be two functions (`export_csv()` and `export_json()` instead of `export(as_csv=...)`).

Signatures dictated by a framework (entry points with injected dependencies, framework hooks
and callbacks) follow the framework; the rules above apply to the project's own functions.

## Lambdas

A lambda is allowed only as an argument to a higher-order function (`key=` for `sorted`,
`max`, `min`; a `defaultdict` factory; a short callback) and only when it is one simple
expression without nested calls. Otherwise write a named, annotated function.

- Never assign a lambda to a name (ruff `E731`): `square = lambda x: x**2` is a function
  without a name, annotations or docstring.
- Instead of `map`/`filter` with a lambda, write a comprehension (ruff `C417`).
- Instead of `lambda item: item['id']` or `lambda item: item.id`, use `operator.itemgetter`
  and `operator.attrgetter`.
- If the filtering condition is not trivial, give it a name: a function such as
  `is_active_employee(employee)` reads better than any lambda.

```python
active = [employee for employee in employees if is_active_employee(employee)]
by_hire_date = sorted(active, key=attrgetter('hired_on'))
```

## Replacing branch chains

- Branching on a **value**: a dispatch table, a local `dict` from value to handler.
- Branching on the **type of the first argument**: `functools.singledispatch`
  (`singledispatchmethod` for methods).
- Branching on the **shape of data**: `match`.
- Branching on a **set of related behaviours**: a `Protocol` with several implementations.

```python
@singledispatch
def to_cents(amount: object) -> int:
    raise UnsupportedAmountError(type(amount))


@to_cents.register
def _(amount: Decimal) -> int:
    return int((amount * _CENTS_IN_UNIT).to_integral_value(rounding=ROUND_HALF_UP))


@to_cents.register
def _(amount: int) -> int:
    return amount * _CENTS_IN_UNIT
```

## Reducing cyclomatic complexity

Apply where it makes the code clearer:

1. **Guard clauses.** Handle edge cases first with an early `return` or `raise`, keep the
   main path unindented. Instead of `if valid: <whole body> else: raise`, write
   `if not valid: raise` and continue.
2. **Nesting depth at most 3** (`for` -> `if` -> `if` is the limit). Deeper code goes into a
   helper function.
3. **Name complex conditions.** `if is_eligible_for_discount(order):` instead of three `and`
   clauses inline.
4. **`any()` / `all()`** instead of a loop with a flag and `break`.
5. **One function, one job.** If describing the function needs the word "and", split it.
6. **Minimal `try`.** Only the call that can fail goes into `try`; the rest goes to `else`
   (ruff `TRY300`).

```python
def vacation_days(employee: Employee, *, on_date: date) -> int:
    if employee.hired_on > on_date:
        raise EmployeeNotHiredYetError(employee.id)
    if employee.terminated_on is not None:
        return 0
    years_of_service = (on_date - employee.hired_on).days // _DAYS_IN_YEAR
    return _BASE_VACATION_DAYS + years_of_service * _EXTRA_DAYS_PER_YEAR
```

## Limits checked by ruff

| Rule | Checks | Limit |
|---|---|---|
| `C901` | cyclomatic complexity | 10 |
| `PLR0912` | branches | 12 |
| `PLR0911` | `return` statements | 6 |
| `PLR0915` | statements in one function | 50 |

Nesting depth (`PLR1702`) is still a preview rule in ruff, so the depth-of-3 limit is kept by
this skill, not by the linter. Argument count limits (`PLR0913`, `PLR0917`) are deliberately
switched off: separation with `/` and `*` is the rule instead.
