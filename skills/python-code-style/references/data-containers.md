# Data containers

Data container classes describe data that travels through the program: records, value
objects, entities, settings. Behaviour lives in functions; a data container holds data and
little else.

## Contents
- Which tool to use
- Dataclass defaults
- What a data object contains
- Equality
- Converting external data
- `dict`, `TypedDict`, `NamedTuple`
- Secrets and personal data in containers

## Which tool to use

| Situation | Tool |
|---|---|
| Data inside the program: records, value objects, entities, results passed between functions and modules | `@dataclass` (standard library) |
| Data entering the program from outside (parsed JSON, messages, files, environment) that has to be validated | the validation library the project already uses, once, where the data enters |
| Dict-shaped data that is only typed, not validated (data already checked, `**kwargs`) | `TypedDict` |
| A small immutable result such as `(min, max)` | `NamedTuple` |

Why validation models stay at the entry and are not passed through the whole program:

- validation libraries often coerce types by default (`'42'` silently becomes `42`). That is
  useful when parsing external input and harmful inside, where a wrong type is a bug that
  should surface;
- data is validated once where it enters; re-validating it at every step is wasted work;
- plain dataclasses keep most of the code independent of a third-party library and its
  major-version migrations.

If the project already passes validation models through its code, follow the project.

## Dataclass defaults

```python
@dataclass(frozen=True, slots=True, kw_only=True)
class Money:
    amount: Decimal
    currency: Currency
```

- `frozen=True`: instances cannot be changed by accident. Create a modified copy with
  `dataclasses.replace(obj, field=value)` (`copy.replace()` on 3.13+).
- `slots=True`: less memory, and assigning a misspelled attribute fails.
- `kw_only=True`: construction is readable and reordering fields does not break callers.
- `frozen` does not freeze nested collections. Use `tuple`, `frozenset`, and on 3.15+
  `frozendict` for collection fields, not `list`, `set`, `dict`.
- Mutable defaults only through `field(default_factory=...)`.

Drop `frozen` only when the object really has to change in place, and say why in a comment.

## What a data object contains

1. data;
2. validation of its invariants in `__post_init__`, raising one of the project's exceptions;
3. simple derived values based on its own fields (properties such as a full name, a period
   length, an assembled address).

Logic that coordinates several objects, performs I/O or decides an outcome lives in
functions, not in data objects.

```python
@dataclass(frozen=True, slots=True, kw_only=True)
class Period:
    starts_on: date
    ends_on: date

    def __post_init__(self) -> None:
        if self.ends_on < self.starts_on:
            raise InvalidPeriodError(starts_on=self.starts_on, ends_on=self.ends_on)

    @property
    def days(self) -> int:
        return (self.ends_on - self.starts_on).days + 1
```

## Equality

Decide by context:

- **Value objects** (`Money`, `Period`, `Address`) are equal when all fields are equal. This
  is the dataclass default.
- **Objects with an identity** (`Employee`, `Order`), where two snapshots of the same record
  must count as the same object, compare by identifier:

```python
@dataclass(frozen=True, slots=True, kw_only=True, eq=False)
class Employee:
    id: EmployeeId
    full_name: str
    email: str

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Employee):
            return NotImplemented
        return self.id == other.id

    def __hash__(self) -> int:
        return hash(self.id)
```

When it is unclear which kind of equality the code relies on, ask instead of guessing.

## Converting external data

Conversion between a validation model (or any external representation) and an internal
dataclass is explicit: a function or a classmethod such as `Employee.from_message(message)`.
Never pass an unpacked dump of a model around (`Employee(**model.dump())`): it hides which
fields are copied and silently breaks when either side changes.

## `dict`, `TypedDict`, `NamedTuple`

`dict` is fine **inside** a function: lookup tables, dispatch tables, constants, intermediate
results.

`dict` is **not** used to pass data between functions, methods or modules: not as a parameter
and not as a return value. This covers both records with heterogeneous keys
(`dict[str, Any]`) and indexes of same-type items (`dict[EmployeeId, Employee]`).

- Records: use a dataclass, `TypedDict` or `NamedTuple`.
- Indexes and lookups: build them inside the function that uses them (see
  `performance.md`). Pass the source collection (`Sequence[Employee]`) between functions, not
  the index.
- Constant tables: a `Final` module constant may be passed as an argument when it has its own
  type alias. The alias names the role of the table and keeps it read-only:

  ```python
  type FieldMap = Mapping[str, str]

  _EMPLOYEE_FIELD_MAP: Final[FieldMap] = {'fio': 'full_name', 'tab_num': 'personnel_number'}


  def rename_fields(row: EmployeeRow, field_map: FieldMap) -> EmployeeRow: ...
  ```

  This covers only constants defined in code, not mappings built at runtime.
- Structured log context (`**details`) is typed with a `TypedDict`.
- If a `dict` really seems necessary for passing data, stop and ask the user first.

Internal state of an object (a `dict` attribute of a cache or an in-memory fake) is fine as
long as it does not leak out through parameters or return values.

- `TypedDict` has no runtime checks; it is a plain `dict` with a declared shape.
- `NamedTuple` is still a tuple: it equals a plain tuple with the same values and can be
  unpacked in the wrong order. Use it only for small results; prefer a dataclass for
  anything larger.

## Secrets and personal data in containers

- If the project has masking types (a secret-string wrapper whose `repr` prints a mask), declare
  passwords, tokens and keys in new containers with them, and unwrap the value only where it
  is actually used.
- The generated dataclass `__repr__` prints every field, so a token or a personal value
  (email, login, document number) ends up in logs and tracebacks. In new dataclasses, use
  `field(repr=False)` for secrets and personal data.
- In existing containers, masking and `repr` are the project's accepted behaviour: if they
  expose secrets or personal data, report it and ask instead of changing them.
