# hufuq

hufuq is a Python utility that inspects color values for colormix coverage issues and returns a precise exit code.

hufuq - colormix coverage for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m hufuq sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
hufuq [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
hufuq [pass] color #2: named CSS colors differ slightly from X11 names with the sam
hufuq [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
hufuq [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
hufuq [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
hufuq [repair] color #6: alpha may be written as 0-1 or as a percentage
hufuq [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
hufuq [repair] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hufuq only handles colormix coverage for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
