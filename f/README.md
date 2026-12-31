# murex

murex checks DNS records for svcb sample problems and prints a short, stable report you can diff in CI.

murex - svcb sample for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx murex sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, a CNAME cannot coexist with other records at the same name.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
murex [repair] record #1: TXT records longer than 255 bytes are split into several str
murex [repair] record #2: a CNAME cannot coexist with other records at the same name
murex [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
murex [note] record #4: wildcard records do not match names that exist with other ty
murex [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
murex [pass] record #6: trailing dots make a name absolute; without one it may be co
murex [repair] record #7: TXT records longer than 255 bytes are split into several str
murex [repair] record #8: a CNAME cannot coexist with other records at the same name
murex [note] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
