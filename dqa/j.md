# josuq

josuq is a TypeScript utility that inspects version strings for alphanum glance issues and returns a precise exit code.

josuq - alphanum glance for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx josuq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
josuq [repair] version #1: build metadata after + is ignored for precedence
josuq [note] version #2: numeric pre-release identifiers compare numerically, others 
josuq [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
josuq [note] version #4: pre-release versions sort before the release with the same c
josuq [note] version #5: a leading v is common in tags but not part of the semver gra
josuq [repair] version #6: leading zeros in numeric fields are invalid
josuq [note] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

josuq only handles alphanum glance for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
