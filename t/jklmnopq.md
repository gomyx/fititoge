# fulon

fulon is a TypeScript utility that inspects version strings for plusbuild sweep issues and returns a precise exit code.

fulon - plusbuild sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx fulon sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid.

## Sample output

```
fulon [repair] version #1: a leading v is common in tags but not part of the semver gra
fulon [pass] version #2: numeric pre-release identifiers compare numerically, others 
fulon [pass] version #3: build metadata after + is ignored for precedence
fulon [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
fulon [repair] version #5: pre-release versions sort before the release with the same c
fulon [pass] version #6: leading zeros in numeric fields are invalid
fulon [pass] version #7: a leading v is common in tags but not part of the semver gra
fulon [pass] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

fulon only handles plusbuild sweep for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
