# semij

semij checks color values for tonemap glance problems and prints a short, stable report you can diff in CI.

semij - tonemap glance for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m semij sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
semij [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
semij [note] color #2: alpha may be written as 0-1 or as a percentage
semij [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
semij [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
semij [repair] color #5: named CSS colors differ slightly from X11 names with the sam
semij [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
semij [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
semij [pass] color #8: alpha may be written as 0-1 or as a percentage
semij [pass] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

semij only handles tonemap glance for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
