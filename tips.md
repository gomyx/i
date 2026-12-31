# xopat

I wrote xopat after the third time dname lineage in DNS records broke a release; it is one TypeScript file.

xopat - dname lineage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while wildcard records do not match names that exist with other types.

## Running it

```sh
npx xopat sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
xopat [pass] record #1: a CNAME cannot coexist with other records at the same name
xopat [repair] record #2: wildcard records do not match names that exist with other ty
xopat [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
xopat [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
xopat [pass] record #5: TXT records longer than 255 bytes are split into several str
xopat [note] record #6: trailing dots make a name absolute; without one it may be co
xopat [note] record #7: a CNAME cannot coexist with other records at the same name
xopat [note] record #8: wildcard records do not match names that exist with other ty
xopat [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xopat only handles dname lineage for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
