# zupok

zupok is a TypeScript utility that inspects DNS records for servfail scorecard issues and returns a precise exit code.

zupok - servfail scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx zupok sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/i
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
zupok [repair] record #1: wildcard records do not match names that exist with other ty
zupok [note] record #2: trailing dots make a name absolute; without one it may be co
zupok [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
zupok [note] record #4: a CNAME cannot coexist with other records at the same name
zupok [repair] record #5: TXT records longer than 255 bytes are split into several str
zupok [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
zupok [pass] record #7: wildcard records do not match names that exist with other ty
zupok [note] record #8: trailing dots make a name absolute; without one it may be co
zupok [pass] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
