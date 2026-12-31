# weroc

I wrote weroc after the third time adobergb rollup in color values broke a release; it is one Python file.

weroc - adobergb rollup for color values, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m weroc sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, HSL lightness is not perceptually uniform; OKLCH is closer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
weroc [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
weroc [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
weroc [repair] color #3: alpha may be written as 0-1 or as a percentage
weroc [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
weroc [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
weroc [repair] color #6: named CSS colors differ slightly from X11 names with the sam
weroc [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
weroc [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

weroc only handles adobergb rollup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
