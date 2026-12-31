# wovub

wovub exists because zeroone assay on version strings kept going wrong in our scripts.

wovub - zeroone assay for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wovub sample.semver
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
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
wovub [pass] version #1: pre-release versions sort before the release with the same c
wovub [pass] version #2: leading zeros in numeric fields are invalid
wovub [repair] version #3: a leading v is common in tags but not part of the semver gra
wovub [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
wovub [repair] version #5: numeric pre-release identifiers compare numerically, others 
wovub [pass] version #6: build metadata after + is ignored for precedence
wovub [note] version #7: pre-release versions sort before the release with the same c
wovub [pass] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
