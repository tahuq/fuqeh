# fuqeh

fuqeh exists because path depth on file paths kept going wrong in our scripts.

Path depth checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about path depth
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fuqeh/releases) and [wiki](https://github.com/tahuq/fuqeh/wiki)

## Quick start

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

## The problem

Unicode file names may be stored in NFC or NFD depending on the OS. That alone justifies a check. Add the fact that path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/tahuq/fuqeh
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file.

## Example run

```
[OK] fuqeh path=1 Unicode file names may be stored in NFC or NFD depending on 
[WARN] fuqeh path=2 path length limits differ between systems and APIs
[OK] fuqeh path=3 case-insensitive file systems make Readme.md and README.md c
[FIXABLE] fuqeh path=4 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

fuqeh only handles path depth for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
