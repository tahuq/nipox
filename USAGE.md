# Using nipox

This usage guide shows how to run nipox on archives, from a one-off extra fields check to a step in a CI job.

```sh
python -m nipox sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
