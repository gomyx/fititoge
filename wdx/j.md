# bumuq

bumuq is a Python utility that inspects TLS certificates for revoked review issues and returns a precise exit code.

bumuq - revoked review for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m bumuq sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.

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

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
bumuq [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
bumuq [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
bumuq [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
bumuq [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
bumuq [note] certificate #5: public certificate lifetimes are capped and keep getting sho
bumuq [repair] certificate #6: intermediate certificates must be sent by the server; client
bumuq [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
bumuq [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bumuq only handles revoked review for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
