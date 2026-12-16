# Using fuqeh

This usage guide shows how to run fuqeh on file paths, from a one-off path depth check to a step in a CI job.

```sh
python -m fuqeh sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
