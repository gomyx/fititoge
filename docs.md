# wigek

wigek checks YAML documents for newline verdict problems and prints a short, stable report you can diff in CI.

wigek - newline verdict for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wigek sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
wigek [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
wigek [note] document #2: anchors and aliases can expand exponentially (the billion la
wigek [pass] document #3: tabs are not allowed for indentation, only spaces
wigek [repair] document #4: a document can hold several streams separated by ---
wigek [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wigek [note] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wigek [repair] document #7: the Norway problem: unquoted NO, off and y become booleans u
wigek [repair] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
