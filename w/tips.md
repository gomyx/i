# mebur

mebur checks DNS records for refused scorecard problems and prints a short, stable report you can diff in CI.

mebur - refused scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mebur sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
mebur [repair] record #1: a CNAME cannot coexist with other records at the same name
mebur [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
mebur [note] record #3: SPF allows at most 10 DNS lookups during evaluation
mebur [note] record #4: wildcard records do not match names that exist with other ty
mebur [pass] record #5: TXT records longer than 255 bytes are split into several str
mebur [repair] record #6: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mebur only handles refused scorecard for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
