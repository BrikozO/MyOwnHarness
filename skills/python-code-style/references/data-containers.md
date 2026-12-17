# Data containers

Data container classes exist for three jobs only: describing domain objects, carrying data
between layers (DTOs) and holding settings (see `environment.md`). Behaviour lives in
functions and services.

## Contents
- Which tool to use
- Dataclass defaults
- Domain objects
- Equality of entities
- DTOs
- `dict`, `TypedDict`, `NamedTuple`
- Secrets in containers

## Which tool to use

| Situation | Tool |
|---|---|
| Domain objects, DTOs between internal layers | `@dataclass` (standard library) |
| Data entering the system: API input, messages, external responses, settings | pydantic (default), or another validation library that the project already uses (attrs, msgspec, ...) |
| Dict-shaped data that is only typed, not validated (external payload already checked, `**kwargs`) | `TypedDict` |
| A small immutable result such as `(min, max)` | `NamedTuple` |

Why the domain is not built on pydantic:

- the domain must not depend on third-party libraries; the pydantic v1 to v2 migration broke
  projects whose domain was built on it;
- pydantic coerces types by default (`User(age='42')` silently becomes `42`). That is useful
  at the boundary when parsing JSON and harmful inside, where a wrong type is a bug that
  should surface;
- data is validated once at the boundary; re-validating it on every layer is wasted work.

If the project already builds its domain on pydantic, follow the project.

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

## Domain objects

A domain object contains only:

1. data;
2. validation of its invariants in `__post_init__`, raising a domain exception;
3. simple derived values based on its own fields (properties such as a full name, a period
   length, an assembled address).

Business logic (anything that coordinates several objects, calls repositories, or decides a
business outcome) lives in the `application` layer, not in domain objects.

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

The domain layer imports only the standard library and other domain modules: no ORM, no HTTP
clients, no pydantic.

## Equality of entities

Decide by context:

- **Value objects** (`Money`, `Period`, `Address`) are equal when all fields are equal. This
  is the dataclass default.
- **Entities with identity and a lifecycle** (`Employee`, `Order`), where two snapshots of the
  same record must count as the same object, compare by identifier:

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

## DTOs

- DTOs between internal layers are dataclasses with the same defaults.
- Repository DTOs live next to the repository interfaces: `domain/repositories/dto/`.
- Conversion between a boundary model (pydantic) and a domain object or DTO is explicit
  (a function or a classmethod), never an implicit `**model.model_dump()` passed around.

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
- Constant tables: a `Final` module or domain constant may be passed as an argument when it
  has its own type alias. The alias names the role of the table and keeps it read-only:

  ```python
  type FieldMap = Mapping[str, str]

  _EMPLOYEE_FIELD_MAP: Final[FieldMap] = {'fio': 'full_name', 'tab_num': 'personnel_number'}


  def rename_fields(row: EmployeeRow, field_map: FieldMap) -> EmployeeRow: ...
  ```

  This covers only constants defined in code, not mappings built at runtime.
- Structured log context (`**details`) is typed with a `TypedDict`.
- If a `dict` really seems necessary for passing data, stop and ask the user first.

Internal state of an object (a `dict` attribute of a cache or an in-memory fake repository)
is fine as long as it does not leak out through parameters or return values.

- `TypedDict` has no runtime checks; it is a plain `dict` with a declared shape.
- `NamedTuple` is still a tuple: it equals a plain tuple with the same values and can be
  unpacked in the wrong order. Use it only for small results; prefer a dataclass for
  anything larger.

## Secrets and personal data in containers

- If the project has masking types (`SecretStr`, `SecretBytes` from pydantic, or its own),
  declare passwords, tokens and keys in new containers with them. Call `.get_secret_value()`
  only where the value is actually used.
- The generated dataclass `__repr__` prints every field, so a token or a personal value
  (email, login, document number) ends up in logs and tracebacks. In new dataclasses, use
  `field(repr=False)` for secrets and personal data.
- In existing containers, masking and `repr` are the project's accepted behaviour: if they
  expose secrets or personal data, report it and ask instead of changing them.
