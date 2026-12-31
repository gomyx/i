# miciq

miciq is a Python utility that inspects URLs for semicolon overview issues and returns a precise exit code.

miciq - semicolon overview for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m miciq sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
miciq [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
miciq [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
miciq [note] URL #3: internationalized domain names are compared in punycode form
miciq [note] URL #4: query parameter order is not significant to most servers but
miciq [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
miciq [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
miciq [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
miciq [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
miciq [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

miciq only handles semicolon overview for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
