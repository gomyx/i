# hunux

hunux is a TypeScript utility that inspects dates and durations for millisec rubric issues and returns a precise exit code.

hunux - millisec rubric for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx hunux sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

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
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
hunux [repair] timestamp #1: adding a month to January 31 has no single right answer
hunux [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
hunux [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
hunux [pass] timestamp #4: the IANA time zone database changes several times a year
hunux [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
hunux [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
hunux [note] timestamp #7: adding a month to January 31 has no single right answer
hunux [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hunux only handles millisec rubric for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
