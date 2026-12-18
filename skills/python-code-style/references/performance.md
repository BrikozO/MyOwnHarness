# Efficient algorithms

Linters do not catch quadratic algorithms: ruff `PERF` suggests a comprehension for a nested
loop but does not notice that the loop is O(n * m). Watching complexity is the author's job.

The goal is not micro-optimization. Readability comes first, and for collections that are
small and fixed by nature (a few enum members, a handful of config entries) a nested loop is
fine. The rules below target data whose size grows over time.

## Matching two collections: build an index

O(n + m) instead of O(n * m):

```python
orders_by_employee: defaultdict[EmployeeId, list[Order]] = defaultdict(list)
for order in orders:
    orders_by_employee[order.employee_id].append(order)

matched = [(employee, order) for employee in employees for order in orders_by_employee[employee.id]]
```

## Membership checks: `set`, not `list`

`x in some_list` scans the whole list. Inside a loop that becomes O(n * m). Convert once
before the loop:

```python
banned_ids = frozenset(banned)
allowed = [item for item in items if item.id not in banned_ids]
```

## Pick the right structure

| Task | Use |
|---|---|
| Counting | `collections.Counter` |
| Queue, removing from the front | `collections.deque` (not `list.pop(0)` / `insert(0, ...)`) |
| Top N items | `heapq.nlargest` / `heapq.nsmallest` |
| Search in a sorted sequence | `bisect` |
| Deduplicate keeping order | `list(dict.fromkeys(items))` |
| Grouping | `defaultdict(list)` or `itertools.groupby` on sorted data |
| Building a string | `''.join(parts)`, not `+=` in a loop |

## Do not repeat work inside loops

Anything that does not depend on the iteration is computed before the loop: compiled regular
expressions, sorting, index building, settings lookups.

## Generators for large data

When a result is consumed once and in order, use a generator or a generator expression
instead of building the whole list in memory.

## I/O inside loops

- Do not perform I/O one item at a time inside a loop (a query, a request or a file read per
  item) when a batch operation exists: n round trips instead of one. Collect the items and
  make one batch call, then process the result in memory.
- When there is no batch operation (a service that only accepts one item per request), do not
  await the calls one after another in a loop. Run them concurrently with
  `asyncio.TaskGroup`, and limit concurrency with a semaphore when the target cannot take the
  load:

```python
async with asyncio.TaskGroup() as group:
    tasks = [group.create_task(client.fetch(report_id)) for report_id in report_ids]
reports = [task.result() for task in tasks]
```
