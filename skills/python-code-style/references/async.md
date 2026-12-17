# Asynchronous code

## Contents
- Red and blue functions
- `async` only where there is real waiting
- Blocking calls inside coroutines
- Concurrency
- Timeouts and cancellation
- Entry points
- What ruff checks

## Red and blue functions

Functions come in two colours: synchronous ("blue") and asynchronous ("red"). A red function
can call both colours; a blue one cannot `await` a red one. So async spreads upward: one
`async def` deep in the call chain forces every caller above it to become async too.

That makes every `async def` a cost for the whole call chain, not just a local choice.
Keep the red part as thin as possible:

- I/O (network, database, broker, files through async libraries) is red;
- domain objects, calculations, validation, mapping between DTOs, formatting are blue.

Blue functions can be called from both worlds, need no event loop in tests and are easier to
reason about.

```python
# Blue: pure logic, usable from sync and async code alike.
def calculate_bonus(salary: Decimal, rating: Rating) -> Decimal:
    return salary * _BONUS_RATES[rating]


# Red: only the part that waits for I/O.
async def pay_bonus(employee_id: EmployeeId, repository: PayrollRepository) -> None:
    employee = await repository.get(employee_id)
    bonus = calculate_bonus(employee.salary, employee.rating)
    await repository.save_bonus(employee_id, bonus)
```

## `async` only where there is real waiting

A coroutine gives control back to the event loop only at an `await` (or `async for` /
`async with`) that actually waits for something. An `async def` with no `await` inside never
gives control back: it runs exactly like a normal function, but still forces its callers to
become async and adds coroutine overhead.

- Do not declare a function `async` if it does not `await`, `async for` or `async with`
  anything. Make it a normal function.
- Do not wrap synchronous logic in `async def` "for uniformity" with the rest of a module.
- `await` on a coroutine is not a guarantee of switching: if the awaited coroutine itself
  never reaches real I/O, the whole chain runs synchronously.
- Exception: a method that implements an async interface (an async `Protocol` method, an
  in-memory fake of an async repository, a framework hook that must be a coroutine) stays
  `async` even without `await`, because the contract requires it.
- Exception: a framework that runs synchronous handlers and callbacks in a thread pool
  (FastStream, FastAPI and similar). There a short, non-blocking handler is cheaper as
  `async def`: it runs directly on the event loop instead of paying for a thread hand-off.
  This applies only to code that does not block; blocking code stays synchronous and goes to
  the thread pool on purpose.

## Blocking calls inside coroutines

Anything that blocks inside a coroutine stops the whole event loop: all other requests and
messages wait.

| Blocking | Instead |
|---|---|
| `time.sleep()` | `await asyncio.sleep()` |
| `requests`, sync `httpx.Client`, `urllib` | the async client of the project (`httpx.AsyncClient`, `aiohttp`, ...) |
| sync database drivers | the project's async driver |
| `open()`, `pathlib.Path.read_text()` on large files | an async file library, or `await asyncio.to_thread(...)` |
| `subprocess.run()` | `asyncio.create_subprocess_exec()` |
| a third-party sync API with no async version | `await asyncio.to_thread(func, ...)` |
| heavy CPU work (parsing large files, crypto, image processing) | a process pool (`loop.run_in_executor` with `ProcessPoolExecutor`), or move it out of the request path |

A long pure-Python loop inside a coroutine also blocks the loop, even with no I/O at all.
Split heavy computation out of async code.

## Concurrency

- Independent awaits run concurrently with `asyncio.TaskGroup` (it cancels the remaining
  tasks if one fails), not one after another in a loop.
- Limit concurrency with `asyncio.Semaphore` when the target (a database, an external API)
  cannot take unlimited parallel requests.
- Keep a reference to every task created with `asyncio.create_task()`; a task without a
  reference can be garbage-collected mid-flight (ruff `RUF006`). Prefer `TaskGroup` over
  free-floating tasks.

## Timeouts and cancellation

- Every external call has a timeout: `async with asyncio.timeout(seconds):` or the client's
  own timeout setting. A missing timeout means a hung request holds resources forever.
- Do not add a `timeout` parameter to your own async functions; callers wrap the call in
  `asyncio.timeout()` (ruff `ASYNC109`).
- Never swallow `asyncio.CancelledError`. It derives from `BaseException`, so `except
  Exception` does not catch it, but bare `except:` and `except BaseException` do. If cleanup
  is needed, do it and re-raise.

## Entry points

- `asyncio.run()` only at the entry point of the program (or the framework does it).
- Never call `asyncio.run()` or `loop.run_until_complete()` inside library code or inside an
  already running loop to "call async from sync". If sync code needs async results, the
  boundary between colours is in the wrong place: move it.

## What ruff checks

The `ASYNC` group catches blocking calls inside async functions: HTTP (`ASYNC210`,
`ASYNC212`), subprocesses (`ASYNC220`-`ASYNC222`), `open()` (`ASYNC230`), blocking `Path`
methods (`ASYNC240`), `input()` (`ASYNC250`), `time.sleep()` (`ASYNC251`), plus busy-wait
loops (`ASYNC110`) and `timeout` parameters (`ASYNC109`). `RUF006` catches dangling tasks.

The rule for `async def` without `await` (`RUF029`) is still a preview rule in ruff, so the
"no needless red functions" rule is kept by this skill, not by the linter.
