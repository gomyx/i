# xiqaj

xiqaj is a TypeScript utility that inspects version strings for advisory inventory issues and returns a precise exit code.

xiqaj - advisory inventory for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Running it

```sh
npx xiqaj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
xiqaj [note] version #1: build metadata after + is ignored for precedence
xiqaj [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
xiqaj [repair] version #3: leading zeros in numeric fields are invalid
xiqaj [pass] version #4: pre-release versions sort before the release with the same c
xiqaj [note] version #5: a leading v is common in tags but not part of the semver gra
xiqaj [note] version #6: numeric pre-release identifiers compare numerically, others 
xiqaj [repair] version #7: build metadata after + is ignored for precedence
xiqaj [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xiqaj only handles advisory inventory for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
