# zuxez

zuxez is a Python utility that inspects geographic coordinates for quadkey coverage issues and returns a precise exit code.

zuxez - quadkey coverage for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m zuxez sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
zuxez [pass] point #1: ring winding order matters in GeoJSON RFC 7946
zuxez [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
zuxez [note] point #3: degrees-minutes-seconds strings use several symbol conventio
zuxez [note] point #4: WGS84 and web mercator coordinates look alike but are not in
zuxez [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
zuxez [pass] point #6: polygons that cross the antimeridian need special handling
zuxez [pass] point #7: ring winding order matters in GeoJSON RFC 7946
zuxez [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zuxez only handles quadkey coverage for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
