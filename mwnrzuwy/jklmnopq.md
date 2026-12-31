# lojub

I wrote lojub after the third time inlinetab sample in TOML files broke a release; it is one Python file.

lojub - inlinetab sample for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lojub sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, a table cannot be defined twice, even with the same keys.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
lojub [repair] table #1: local date-times carry no offset and are easy to misread as 
lojub [note] table #2: a table cannot be defined twice, even with the same keys
lojub [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
lojub [note] table #4: integers are 64-bit, so larger values must be strings
lojub [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
lojub [repair] table #6: dotted keys and table headers can define the same table in c
lojub [note] table #7: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lojub only handles inlinetab sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
