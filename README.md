# monaf

monaf validates file paths for dotdot guard and reports problems in a stable, sortable format.

Entry map checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/faxot/releases) and [wiki](https://github.com/gomyx/faxot/wiki)

## Quick start

```sh
python -m monaf sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that a small archive can expand to a huge size (decompression bombs).

## Setup

```sh
pip install git+https://github.com/gomyx/faxot
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Tar stores Unix permissions and owners that zip usually does not.
- The central directory at the end of a zip is the authoritative index.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest entry that shows the problem.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[OK] monaf entry=1 entries with ../ in the name can write outside the target di
[FIXABLE] monaf entry=2 a small archive can expand to a huge size (decompression bom
[WARN] monaf entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] monaf entry=4 tar stores Unix permissions and owners that zip usually does
[FIXABLE] monaf entry=5 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

monaf only handles entry map for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
