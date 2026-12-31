# vitoq

I wrote vitoq after the third time latitude roster in geographic coordinates broke a release; it is one Python file.

vitoq - latitude roster for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m vitoq sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
vitoq [repair] point #1: degrees-minutes-seconds strings use several symbol conventio
vitoq [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
vitoq [repair] point #3: ring winding order matters in GeoJSON RFC 7946
vitoq [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
vitoq [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
vitoq [pass] point #6: polygons that cross the antimeridian need special handling
vitoq [note] point #7: degrees-minutes-seconds strings use several symbol conventio
vitoq [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vitoq only handles latitude roster for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
