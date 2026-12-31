# zozeb

zozeb is a TypeScript utility that inspects dates and durations for weekend outline issues and returns a precise exit code.

zozeb - weekend outline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zozeb sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, adding a month to January 31 has no single right answer.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
zozeb [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
zozeb [note] timestamp #2: adding a month to January 31 has no single right answer
zozeb [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
zozeb [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
zozeb [repair] timestamp #5: the IANA time zone database changes several times a year
zozeb [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
zozeb [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
zozeb [pass] timestamp #8: adding a month to January 31 has no single right answer
zozeb [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
