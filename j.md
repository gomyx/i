# rarim

rarim is a TypeScript utility that inspects measured quantities for grain findings issues and returns a precise exit code.

rarim - grain findings for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx rarim sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
rarim [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
rarim [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
rarim [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
rarim [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
rarim [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
rarim [repair] quantity #6: dimensionless ratios still need a stated base to compare
rarim [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
rarim [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
rarim [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rarim only handles grain findings for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
