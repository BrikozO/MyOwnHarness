# Typing

Type annotations are mandatory. The code should pass the strict mode of any mainstream
type checker (mypy, pyright, ty), because the project is not tied to one checker.

## Contents
- Where annotations are required
- Modern syntax by Python version
- `Any` policy
- What to use instead of `Any`
- `*args` and `**kwargs`
- Abstract in, concrete out
- Distinct identifier types
- Constant tables
- Overriding framework methods
- Type aliases and pydantic
- Silencing the type checker

## Where annotations are required

Every function and method: all parameters (including `*args` and `**kwargs`) and the return
type, `-> None` included (also for `__init__`). Ruff `ANN` enforces this.

Module-level constants get `Final`: `_MAX_RETRIES: Final = 3`.

Local variables are annotated only when the checker cannot infer the type
(an empty collection, a value that is narrowed later).

## Modern syntax by Python version

Read `requires-python` from `pyproject.toml` and use the newest features that the minimum
supported version allows. Ruff `UP` rewrites old syntax for the configured version, so the
linter backs this up. Never use a feature newer than the minimum version.

| Version | Use |
|---|---|
| 3.12 | `def first[T](items: Sequence[T]) -> T`, `class Box[T]:`, `type UserIds = list[UserId]`, `@typing.override`, `**kwargs: Unpack[SomeTypedDict]` |
| 3.13 | type parameter defaults `class Box[T = int]`, `typing.TypeIs`, `ReadOnly[...]` in `TypedDict`, `@warnings.deprecated`, `copy.replace()` |
| 3.14 | annotations are evaluated lazily: no quotes for forward references and no `from __future__ import annotations`; `except A, B:` without parentheses; t-strings |
| 3.15 | `lazy import`, built-in `frozendict` and `sentinel`, unpacking in comprehensions, `typing.TypeForm` |

Always, on any supported version: `list[int]` instead of `List[int]`, `X | None` instead of
`Optional[X]`, `collections.abc` instead of `typing` for `Sequence`, `Iterable`, `Collection`,
`Callable`.

## `Any` policy

`Any` switches type checking off, and it spreads: `x.foo()` on `x: Any` is `Any` too, so
errors stop being caught further down the chain. One `Any` in a signature can quietly undo
mandatory typing.

`Any` is allowed only at the boundary with untyped external code (a library without
annotations, `json.loads()`, a raw message body), and only when:

1. a comment says why a precise type is impossible there;
2. the value is parsed into a typed structure right away and only that structure travels
   further through the code.

```python
def read_document_metadata(path: Path) -> DocumentMetadata:
    # legacy_parser has no type annotations; its result is converted right here.
    raw: Any = legacy_parser.parse(path)
    return DocumentMetadata(title=str(raw['title']), pages=int(raw['pages']))
```

If a validation library can parse the raw input directly (pydantic's
`model_validate_json(raw_body)`), no `Any` is needed at all.

Ruff `ANN401` forbids `Any` as a whole parameter or return type. It does not catch nested
`Any` (`dict[str, Any]`, `list[Any]`), so watch for those yourself.

## What to use instead of `Any`

| Intent | Instead of `Any` |
|---|---|
| Accept anything, do nothing type-specific with it (logging, `repr`) | `object` |
| Return what was passed in | a type parameter: `def first[T](items: Sequence[T]) -> T` |
| Something with a `.read()` method | a `Protocol` |
| A known set of types | a union: `int \| str` |
| JSON of a known shape | `TypedDict` |
| Arbitrary JSON, at the boundary before it is parsed into a typed structure | `type JSON = dict[str, JSON] \| list[JSON] \| str \| int \| float \| bool \| None` |
| A decorator that forwards arguments | `ParamSpec`: `def retry[**P, R](func: Callable[P, R]) -> Callable[P, R]` |

## `*args` and `**kwargs`

They are fine when useful, but always annotated:

- known types: `*args: int`, `**kwargs: Unpack[RequestOptions]` where `RequestOptions` is a
  `TypedDict`;
- decorators: `ParamSpec` (see above), so the wrapped signature survives;
- pure pass-through to code whose signature cannot be described: `*args: Any, **kwargs: Any`
  is allowed (`allow-star-arg-any` in the ruff config).

## Abstract in, concrete out

Parameters take the most general type that the function needs (`Sequence`, `Iterable`,
`Collection` from `collections.abc`), so callers can pass a list, a tuple or a generator.
Return values are concrete (`list`, `tuple`, a dataclass), so callers know exactly what they
get. Dictionaries are not passed between functions at all (see `data-containers.md`).

```python
async def ensure(self, employee_ids: Sequence[UUID]) -> list[UUID]: ...
```

## Distinct identifier types

Use `NewType` for identifiers so the checker refuses an `OrderId` where a `UserId` is
expected. A plain alias (`type UserId = UUID`) gives no such protection.

```python
UserId = NewType('UserId', UUID)
OrderId = NewType('OrderId', UUID)
```

- Identifier types live in `domain/ids.py`, so every layer can use them.
- An optional identifier is `OrgUnitId | None`. At a pydantic boundary that has to convert
  the raw value first, attach the validator to the whole optional type:
  `Annotated[OrgUnitId | None, BeforeValidator(parse_org_unit_id)]`.

## Constant tables

`Final` protects the name, not the contents: a `Final` dict can still be changed in place.
Type constant tables as read-only mappings, so the type checker rejects any mutation:

```python
_STATUS_BY_CODE: Final[Mapping[str, EmployeeStatus]] = {'A': EmployeeStatus.ACTIVE, 'F': EmployeeStatus.FIRED}
```

On Python 3.15+, a `frozendict` also makes the table immutable at runtime.

## Overriding framework methods

- Mark every override with `@override` (`typing.override`), so renaming the base method breaks
  the build instead of silently leaving a dead method.
- Subclassing a generic framework base, pass its type arguments
  (`BaseMiddleware[PublishCommand, Any]`) instead of leaving it bare. `Any` as a type argument
  is acceptable when the framework itself declares it there.
- Where the base method returns `Any` and the project's code does not use the result, annotate
  the override with `-> object`, not `-> Any`.

## Type aliases and pydantic

`type X = ...` is the default way to declare an alias. With pydantic there is one exception:
inside a `type` alias, pydantic applies constraints (`Field(max_length=...)`, validators) but
ignores field parameters such as `default` and `alias`, with only a warning. An `Annotated`
alias that carries field parameters is a plain assignment:

```python
type ShortCode = Annotated[str, Field(max_length=8)]
PersonnelNumber = Annotated[str, Field(alias='tabNum')]
```

## Silencing the type checker

- `# type: ignore[code]` only with the specific error code (ruff `PGH003`) and a comment
  explaining why the checker is wrong here.
- `cast()` only with a comment explaining why the cast is safe.
- Prefer fixing the types over silencing them.
