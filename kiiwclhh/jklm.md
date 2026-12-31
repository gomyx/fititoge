# zipal

zipal checks URLs for emptyseg verdict problems and prints a short, stable report you can diff in CI.

zipal - emptyseg verdict for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m zipal sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
zipal [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
zipal [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
zipal [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zipal [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
zipal [repair] URL #5: query parameter order is not significant to most servers but
zipal [note] URL #6: internationalized domain names are compared in punycode form
zipal [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
zipal [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
zipal [repair] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zipal only handles emptyseg verdict for URLs. Anything else is left to other tools.
