# mesan

mesan exists because cds assay on DNS records kept going wrong in our scripts.

mesan - cds assay for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx mesan sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
mesan [pass] record #1: TXT records longer than 255 bytes are split into several str
mesan [note] record #2: SPF allows at most 10 DNS lookups during evaluation
mesan [repair] record #3: wildcard records do not match names that exist with other ty
mesan [repair] record #4: trailing dots make a name absolute; without one it may be co
mesan [note] record #5: a CNAME cannot coexist with other records at the same name
mesan [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
mesan [note] record #7: TXT records longer than 255 bytes are split into several str
mesan [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
mesan [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mesan only handles cds assay for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
