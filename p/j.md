# qacit

qacit checks TOML files for keyname findings problems and prints a short, stable report you can diff in CI.

qacit - keyname findings for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m qacit sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.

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
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
qacit [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
qacit [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
qacit [pass] table #3: local date-times carry no offset and are easy to misread as 
qacit [note] table #4: dotted keys and table headers can define the same table in c
qacit [repair] table #5: a table cannot be defined twice, even with the same keys
qacit [note] table #6: integers are 64-bit, so larger values must be strings
qacit [note] table #7: inline tables cannot span multiple lines in TOML 1.0
qacit [pass] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qacit only handles keyname findings for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
