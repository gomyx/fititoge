# hipox

hipox exists because fbl rubric on email addresses and headers kept going wrong in our scripts.

hipox - fbl rubric for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hipox sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
hipox [repair] address #1: plus addressing (user+tag) is supported by many providers bu
hipox [repair] address #2: the local part is case-sensitive by spec but almost never in
hipox [repair] address #3: header lines must be folded under 998 characters
hipox [note] address #4: internationalized addresses need SMTPUTF8 support end to end
hipox [repair] address #5: display names with commas must be quoted
hipox [note] address #6: a valid syntax says nothing about whether the mailbox exists
hipox [pass] address #7: plus addressing (user+tag) is supported by many providers bu
hipox [note] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
