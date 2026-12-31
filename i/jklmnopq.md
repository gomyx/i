# gobux

gobux is a TypeScript utility that inspects YAML documents for coercion sanity issues and returns a precise exit code.

gobux - coercion sanity for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gobux sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
gobux [repair] document #1: tabs are not allowed for indentation, only spaces
gobux [pass] document #2: a document can hold several streams separated by ---
gobux [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gobux [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gobux [note] document #5: anchors and aliases can expand exponentially (the billion la
gobux [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
gobux [repair] document #7: tabs are not allowed for indentation, only spaces
gobux [pass] document #8: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
