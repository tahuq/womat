# womat

A tiny Python checker: symlink stats for archives, readable in one sitting.

Symlink stats checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about symlink stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/womat/releases) and [wiki](https://github.com/tahuq/womat/wiki)

## The problem

Edge cases drive this project. Example one: a small archive can expand to a huge size (decompression bombs). Example two: ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Setup

```sh
pip install git+https://github.com/tahuq/womat
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m womat sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Checks

- The central directory at the end of a zip is the authoritative index.
- Tar stores Unix permissions and owners that zip usually does not.
- Timestamps in zip have two-second resolution and no time zone.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[WARN] womat entry=1 a small archive can expand to a huge size (decompression bom
[OK] womat entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] womat entry=3 the central directory at the end of a zip is the authoritati
[FIXABLE] womat entry=4 tar stores Unix permissions and owners that zip usually does
[FIXABLE] womat entry=5 timestamps in zip have two-second resolution and no time zon
[OK] womat entry=6 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
