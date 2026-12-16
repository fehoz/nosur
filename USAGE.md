# Using nosur

This usage guide shows how to run nosur on HTTP exchanges, from a one-off via chain check to a step in a CI job.

```sh
python -m nosur input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
