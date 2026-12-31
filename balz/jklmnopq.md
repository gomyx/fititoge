# kabup

kabup exists because coercion rubric on YAML documents kept going wrong in our scripts.

kabup - coercion rubric for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, a document can hold several streams separated by ---.

## Running it

```sh
npx kabup sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
kabup [repair] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kabup [pass] document #2: a document can hold several streams separated by ---
kabup [repair] document #3: anchors and aliases can expand exponentially (the billion la
kabup [pass] document #4: tabs are not allowed for indentation, only spaces
kabup [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
kabup [repair] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
kabup [repair] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kabup [pass] document #8: a document can hold several streams separated by ---
kabup [note] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kabup only handles coercion rubric for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
