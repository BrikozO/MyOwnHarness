# Security

Three rules that are easy to break by accident and expensive to fix later.

## SQL is never built from strings

Values never become part of the SQL text: no f-strings, `.format()`, `%` or `+` with data.
Pass them as bind parameters of the driver or ORM. The placeholder style depends on the
driver (`$1` in asyncpg, `%s` in psycopg, `:name` in SQLAlchemy `text()`, `?` in sqlite3).

```python
# Wrong: employee_id becomes part of the SQL text.
await connection.execute(f"DELETE FROM employees WHERE id = '{employee_id}'")

# Right: the value travels separately from the query.
await connection.execute('DELETE FROM employees WHERE id = $1', employee_id)
```

Identifiers (table names, column names, sort direction) cannot be bind parameters. When they
must be dynamic, check them against a fixed set of allowed values first:

```python
_SORTABLE_COLUMNS: Final = frozenset({'full_name', 'hired_on'})


def order_by_clause(column: str) -> str:
    if column not in _SORTABLE_COLUMNS:
        raise UnsupportedSortColumnError(column)
    return f'ORDER BY {column}'
```

Values inside `LIKE` patterns are bind parameters too; escape `%` and `_` in user input when
they must be matched literally.

## No hard-coded secrets

Passwords, tokens, API keys, connection strings with credentials and private keys never
appear in code, default values of settings, tests, examples, docstrings or comments.

- Secrets come from the environment through `infra/environment.py` (see `environment.md`).
- Secret settings have no default value, so a missing secret stops the application at
  startup instead of silently using a placeholder.
- Secrets are typed with masking types (`SecretStr`) or `field(repr=False)` so they do not
  leak into logs and tracebacks.
- Tests use obviously fake values (`'test-password'`) or test environment variables, never
  real credentials.
- `.env` files with real values are not committed; a `.env.example` lists the variables with
  placeholder values.

## Every outgoing HTTP request has a timeout

A request without a timeout can hang forever and hold a worker, a connection and memory.

- `requests` has no timeout by default at all; `httpx` and `aiohttp` have defaults that may
  not suit the target. Always set the timeout explicitly.
- Configure it once on the client (`httpx.AsyncClient(timeout=...)`), with the value taken
  from settings, not scattered across individual calls.
- In async code an overall deadline for a whole operation goes through
  `async with asyncio.timeout(seconds):` (see `async.md`).
