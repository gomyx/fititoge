# kubiq

I wrote kubiq after the third time blockmap findings in YAML documents broke a release; it is one TypeScript file.

kubiq - blockmap findings for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. A document can hold several streams separated by ---. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx kubiq sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
kubiq [note] document #1: a document can hold several streams separated by ---
kubiq [pass] document #2: anchors and aliases can expand exponentially (the billion la
kubiq [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
kubiq [repair] document #4: tabs are not allowed for indentation, only spaces
kubiq [pass] document #5: the Norway problem: unquoted NO, off and y become booleans u
kubiq [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kubiq [pass] document #7: a document can hold several streams separated by ---
kubiq [repair] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kubiq only handles blockmap findings for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

kubiq only handles blockmap findings for YAML documents. Anything else is left to other tools.
