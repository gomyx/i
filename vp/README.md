# cinox

I wrote cinox after the third time mixedarr lineage in TOML files broke a release; it is one Python file.

cinox - mixedarr lineage for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m cinox sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys.

## Sample output

```
cinox [note] table #1: integers are 64-bit, so larger values must be strings
cinox [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
cinox [repair] table #3: local date-times carry no offset and are easy to misread as 
cinox [note] table #4: dotted keys and table headers can define the same table in c
cinox [note] table #5: inline tables cannot span multiple lines in TOML 1.0
cinox [pass] table #6: a table cannot be defined twice, even with the same keys
cinox [repair] table #7: integers are 64-bit, so larger values must be strings
cinox [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
cinox [note] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cinox only handles mixedarr lineage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
