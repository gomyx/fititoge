# nupot

nupot exists because wkb assay on geographic coordinates kept going wrong in our scripts.

nupot - wkb assay for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Polygons that cross the antimeridian need special handling. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m nupot sample.geo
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
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
nupot [repair] point #1: polygons that cross the antimeridian need special handling
nupot [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
nupot [note] point #3: WGS84 and web mercator coordinates look alike but are not in
nupot [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
nupot [pass] point #5: ring winding order matters in GeoJSON RFC 7946
nupot [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
nupot [note] point #7: polygons that cross the antimeridian need special handling
nupot [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nupot only handles wkb assay for geographic coordinates. Anything else is left to other tools.
