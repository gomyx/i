# simeq

simeq is a Python utility that inspects email addresses and headers for rua baseline issues and returns a precise exit code.

simeq - rua baseline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Running it

```sh
python -m simeq sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
simeq [repair] address #1: a valid syntax says nothing about whether the mailbox exists
simeq [pass] address #2: internationalized addresses need SMTPUTF8 support end to end
simeq [note] address #3: the local part is case-sensitive by spec but almost never in
simeq [pass] address #4: header lines must be folded under 998 characters
simeq [pass] address #5: display names with commas must be quoted
simeq [repair] address #6: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

simeq only handles rua baseline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
