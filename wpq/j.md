# jafus

jafus exists because keytag measure on DNS records kept going wrong in our scripts.

jafus - keytag measure for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jafus sample.dns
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
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, a CNAME cannot coexist with other records at the same name.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
jafus [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
jafus [repair] record #2: a CNAME cannot coexist with other records at the same name
jafus [repair] record #3: wildcard records do not match names that exist with other ty
jafus [note] record #4: trailing dots make a name absolute; without one it may be co
jafus [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
jafus [pass] record #6: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jafus only handles keytag measure for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

jafus only handles keytag measure for DNS records. Anything else is left to other tools.
