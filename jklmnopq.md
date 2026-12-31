# timih

I wrote timih after the third time clock scorecard in dates and durations broke a release; it is one TypeScript file.

timih - clock scorecard for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while the IANA time zone database changes several times a year.

## Running it

```sh
npx timih sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
timih [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
timih [repair] timestamp #2: the IANA time zone database changes several times a year
timih [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
timih [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
timih [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
timih [repair] timestamp #6: adding a month to January 31 has no single right answer
timih [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

timih only handles clock scorecard for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
