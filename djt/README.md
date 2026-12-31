# rogex

rogex checks TOML files for boolean glance problems and prints a short, stable report you can diff in CI.

rogex - boolean glance for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rogex sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
rogex [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
rogex [repair] table #2: dotted keys and table headers can define the same table in c
rogex [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
rogex [repair] table #4: a table cannot be defined twice, even with the same keys
rogex [repair] table #5: local date-times carry no offset and are easy to misread as 
rogex [repair] table #6: integers are 64-bit, so larger values must be strings
rogex [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
rogex [note] table #8: dotted keys and table headers can define the same table in c
rogex [repair] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
