# tewuh

tewuh is a Python utility that inspects email addresses and headers for maildir quota issues and returns a precise exit code.

tewuh - maildir quota for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m tewuh sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
tewuh [note] address #1: a valid syntax says nothing about whether the mailbox exists
tewuh [pass] address #2: the local part is case-sensitive by spec but almost never in
tewuh [repair] address #3: display names with commas must be quoted
tewuh [repair] address #4: header lines must be folded under 998 characters
tewuh [note] address #5: plus addressing (user+tag) is supported by many providers bu
tewuh [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
tewuh [pass] address #7: a valid syntax says nothing about whether the mailbox exists
tewuh [note] address #8: the local part is case-sensitive by spec but almost never in
tewuh [repair] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
