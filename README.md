# kugev

kugev validates INI and config files for merge files and reports problems in a stable, sortable format.

Merge files checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/kugev
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kugev sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N settings |

## The problem

Edge cases drive this project. Example one: keys outside any section are accepted by some parsers and rejected by others. Example two: inline comments after a value are part of the value for some parsers.

## Checks

- Line continuation with leading whitespace is a Python configparser feature.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[FIXABLE] kugev setting=1 keys outside any section are accepted by some parsers and re
[WARN] kugev setting=2 inline comments after a value are part of the value for some
[OK] kugev setting=3 line continuation with leading whitespace is a Python config
[FIXABLE] kugev setting=4 there is no INI standard; every parser picks its own comment
[WARN] kugev setting=5 section names may or may not be case-sensitive
[WARN] kugev setting=6 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- No release yet.
