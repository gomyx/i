# monon

I wrote monon after the third time decade triage in measured quantities broke a release; it is one TypeScript file.

monon - decade triage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx monon sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
monon [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
monon [note] quantity #2: the abbreviation m can mean metre or minute depending on con
monon [note] quantity #3: dimensionless ratios still need a stated base to compare
monon [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
monon [note] quantity #5: floating-point rounding makes repeated unit conversion drift
monon [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
monon [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
monon [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
monon [repair] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
