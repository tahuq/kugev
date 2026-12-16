# kugev

Lint-style grandfathered tags checks for locale identifiers, implemented in Python with zero dependencies.

Grandfathered tags checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/kugev/releases) and [wiki](https://github.com/tahuq/kugev/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/kugev
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kugev sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

Fallback chains decide what a user sees when a translation is missing. That alone justifies a check. Add the fact that sorting order depends on locale, not on code point order.

## Checks

- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Plural rules vary: some languages have six plural forms.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] kugev locale=1 fallback chains decide what a user sees when a translation i
[FIXABLE] kugev locale=2 sorting order depends on locale, not on code point order
[FIXABLE] kugev locale=3 number formatting swaps comma and period between locales
[OK] kugev locale=4 script subtags like zh-Hant matter more than region for Chin
[WARN] kugev locale=5 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

kugev only handles grandfathered tags for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
