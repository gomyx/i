# sovoz

sovoz is a Python utility that inspects URLs for referrer recap issues and returns a precise exit code.

sovoz - referrer recap for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m sovoz sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form.

## Sample output

```
sovoz [repair] URL #1: query parameter order is not significant to most servers but
sovoz [note] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sovoz [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
sovoz [note] URL #4: default ports (80, 443) are usually dropped in canonical for
sovoz [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
sovoz [note] URL #6: internationalized domain names are compared in punycode form
sovoz [repair] URL #7: query parameter order is not significant to most servers but
sovoz [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sovoz [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sovoz only handles referrer recap for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
