# jaquk

jaquk is a TypeScript utility that inspects YAML documents for anchorref leak issues and returns a precise exit code.

jaquk - anchorref leak for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jaquk sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |

## What it catches

- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
jaquk [repair] document #1: tabs are not allowed for indentation, only spaces
jaquk [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jaquk [note] document #3: a document can hold several streams separated by ---
jaquk [note] document #4: the Norway problem: unquoted NO, off and y become booleans u
jaquk [pass] document #5: anchors and aliases can expand exponentially (the billion la
jaquk [note] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jaquk [note] document #7: tabs are not allowed for indentation, only spaces
jaquk [repair] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jaquk [repair] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
