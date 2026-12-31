# ronuf

ronuf is a Python utility that inspects geographic coordinates for epsg breakdown issues and returns a precise exit code.

ronuf - epsg breakdown for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Running it

```sh
python -m ronuf sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
ronuf [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
ronuf [note] point #2: polygons that cross the antimeridian need special handling
ronuf [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
ronuf [note] point #4: WGS84 and web mercator coordinates look alike but are not in
ronuf [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
ronuf [pass] point #6: ring winding order matters in GeoJSON RFC 7946
ronuf [note] point #7: distance on a sphere is not Euclidean; haversine is the usua
ronuf [note] point #8: polygons that cross the antimeridian need special handling
ronuf [repair] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
