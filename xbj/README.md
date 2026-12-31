# remik

remik checks version strings for resolve baseline problems and prints a short, stable report you can diff in CI.

remik - resolve baseline for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx remik sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
remik [pass] version #1: leading zeros in numeric fields are invalid
remik [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
remik [note] version #3: build metadata after + is ignored for precedence
remik [repair] version #4: pre-release versions sort before the release with the same c
remik [repair] version #5: a leading v is common in tags but not part of the semver gra
remik [repair] version #6: numeric pre-release identifiers compare numerically, others 
remik [pass] version #7: leading zeros in numeric fields are invalid
remik [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
remik [note] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
