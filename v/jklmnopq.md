# rewup

rewup is a TypeScript utility that inspects YAML documents for recursion hotspot issues and returns a precise exit code.

rewup - recursion hotspot for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx rewup sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
rewup [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
rewup [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
rewup [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
rewup [pass] document #4: tabs are not allowed for indentation, only spaces
rewup [repair] document #5: anchors and aliases can expand exponentially (the billion la
rewup [repair] document #6: a document can hold several streams separated by ---
rewup [note] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rewup only handles recursion hotspot for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
