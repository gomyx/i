# gikov

gikov exists because bar rollup on measured quantities kept going wrong in our scripts.

gikov - bar rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx gikov sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
gikov [note] quantity #1: US customary and imperial gallons differ by about 20 percent
gikov [note] quantity #2: floating-point rounding makes repeated unit conversion drift
gikov [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
gikov [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
gikov [note] quantity #5: dimensionless ratios still need a stated base to compare
gikov [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
gikov [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
gikov [note] quantity #8: floating-point rounding makes repeated unit conversion drift
gikov [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

gikov only handles bar rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
