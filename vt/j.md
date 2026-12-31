# qibuk

qibuk exists because stop breakdown on color values kept going wrong in our scripts.

qibuk - stop breakdown for color values, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m qibuk sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
qibuk [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
qibuk [repair] color #2: named CSS colors differ slightly from X11 names with the sam
qibuk [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
qibuk [pass] color #4: alpha may be written as 0-1 or as a percentage
qibuk [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
qibuk [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
qibuk [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
qibuk [repair] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qibuk only handles stop breakdown for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
