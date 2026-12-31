# vuzot

vuzot checks geographic coordinates for latitude rubric problems and prints a short, stable report you can diff in CI.

vuzot - latitude rubric for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m vuzot sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
vuzot [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
vuzot [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
vuzot [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
vuzot [repair] point #4: ring winding order matters in GeoJSON RFC 7946
vuzot [pass] point #5: polygons that cross the antimeridian need special handling
vuzot [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
vuzot [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
vuzot [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
vuzot [note] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vuzot only handles latitude rubric for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
