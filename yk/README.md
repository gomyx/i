# tasam

I wrote tasam after the third time hinfo breakdown in DNS records broke a release; it is one TypeScript file.

tasam - hinfo breakdown for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tasam sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
tasam [note] record #1: trailing dots make a name absolute; without one it may be co
tasam [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
tasam [note] record #3: SPF allows at most 10 DNS lookups during evaluation
tasam [repair] record #4: wildcard records do not match names that exist with other ty
tasam [pass] record #5: a CNAME cannot coexist with other records at the same name
tasam [pass] record #6: TXT records longer than 255 bytes are split into several str
tasam [pass] record #7: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
