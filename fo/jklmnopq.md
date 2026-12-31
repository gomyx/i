# fewuv

fewuv checks email addresses and headers for tlsrpt leak problems and prints a short, stable report you can diff in CI.

fewuv - tlsrpt leak for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: display names with commas must be quoted. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m fewuv sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
fewuv [repair] address #1: display names with commas must be quoted
fewuv [note] address #2: header lines must be folded under 998 characters
fewuv [note] address #3: the local part is case-sensitive by spec but almost never in
fewuv [pass] address #4: plus addressing (user+tag) is supported by many providers bu
fewuv [repair] address #5: a valid syntax says nothing about whether the mailbox exists
fewuv [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
fewuv [repair] address #7: display names with commas must be quoted
fewuv [pass] address #8: header lines must be folded under 998 characters
fewuv [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fewuv only handles tlsrpt leak for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
