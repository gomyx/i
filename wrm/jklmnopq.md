# somor

I wrote somor after the third time teaspoon catalog in measured quantities broke a release; it is one TypeScript file.

somor - teaspoon catalog for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx somor sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
somor [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
somor [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
somor [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
somor [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
somor [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

somor only handles teaspoon catalog for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
