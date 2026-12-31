# gagab

gagab exists because constraint scorecard on version strings kept going wrong in our scripts.

gagab - constraint scorecard for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gagab sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid.

## Sample output

```
gagab [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
gagab [repair] version #2: numeric pre-release identifiers compare numerically, others 
gagab [pass] version #3: build metadata after + is ignored for precedence
gagab [note] version #4: a leading v is common in tags but not part of the semver gra
gagab [repair] version #5: pre-release versions sort before the release with the same c
gagab [repair] version #6: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gagab only handles constraint scorecard for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
