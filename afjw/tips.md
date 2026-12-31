# hedot

hedot is a Python utility that inspects URLs for origin review issues and returns a precise exit code.

hedot - origin review for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m hedot sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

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
| `--limit N` | inspect at most N URLs |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
hedot [pass] URL #1: query parameter order is not significant to most servers but
hedot [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
hedot [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
hedot [note] URL #4: internationalized domain names are compared in punycode form
hedot [note] URL #5: default ports (80, 443) are usually dropped in canonical for
hedot [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hedot [note] URL #7: query parameter order is not significant to most servers but
hedot [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
hedot [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hedot only handles origin review for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
