# lagud

lagud is a Python utility that inspects geographic coordinates for tin baseline issues and returns a precise exit code.

lagud - tin baseline for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lagud sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
lagud [pass] point #1: ring winding order matters in GeoJSON RFC 7946
lagud [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
lagud [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
lagud [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
lagud [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
lagud [pass] point #6: polygons that cross the antimeridian need special handling
lagud [pass] point #7: ring winding order matters in GeoJSON RFC 7946
lagud [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
lagud [pass] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
