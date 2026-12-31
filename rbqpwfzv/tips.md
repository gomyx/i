# mejeq

mejeq checks TOML files for inlinetab review problems and prints a short, stable report you can diff in CI.

mejeq - inlinetab review for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mejeq sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, integers are 64-bit, so larger values must be strings.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
mejeq [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
mejeq [repair] table #2: integers are 64-bit, so larger values must be strings
mejeq [pass] table #3: dotted keys and table headers can define the same table in c
mejeq [repair] table #4: local date-times carry no offset and are easy to misread as 
mejeq [note] table #5: a table cannot be defined twice, even with the same keys
mejeq [note] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
mejeq [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
mejeq [repair] table #8: integers are 64-bit, so larger values must be strings
mejeq [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
