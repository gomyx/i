# derec

derec exists because uppercase triage on TOML files kept going wrong in our scripts.

derec - uppercase triage for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m derec sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
derec [note] table #1: integers are 64-bit, so larger values must be strings
derec [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
derec [pass] table #3: local date-times carry no offset and are easy to misread as 
derec [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
derec [pass] table #5: a table cannot be defined twice, even with the same keys
derec [note] table #6: dotted keys and table headers can define the same table in c
derec [repair] table #7: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

derec only handles uppercase triage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

derec only handles uppercase triage for TOML files. Anything else is left to other tools.
