# nipox

nipox exists because extra fields on archives kept going wrong in our scripts.

Extra fields checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about extra fields
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/nipox/releases) and [wiki](https://github.com/tahuq/nipox/wiki)

## The problem

What goes wrong in practice: tar stores Unix permissions and owners that zip usually does not; and separately, timestamps in zip have two-second resolution and no time zone.

## Quick start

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

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/tahuq/nipox
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index.

## Example run

```
[OK] nipox entry=1 tar stores Unix permissions and owners that zip usually does
[FIXABLE] nipox entry=2 timestamps in zip have two-second resolution and no time zon
[FIXABLE] nipox entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] nipox entry=4 a small archive can expand to a huge size (decompression bom
[WARN] nipox entry=5 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nipox only handles extra fields for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
