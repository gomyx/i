# lomot

lomot checks dates and durations for naive sweep problems and prints a short, stable report you can diff in CI.

lomot - naive sweep for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx lomot sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
lomot [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
lomot [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
lomot [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
lomot [note] timestamp #4: adding a month to January 31 has no single right answer
lomot [note] timestamp #5: the IANA time zone database changes several times a year
lomot [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
lomot [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
lomot [note] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
lomot [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lomot only handles naive sweep for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
