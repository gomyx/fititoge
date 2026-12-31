# gijen

gijen exists because satisfies roster on version strings kept going wrong in our scripts.

gijen - satisfies roster for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, build metadata after + is ignored for precedence.

## Running it

```sh
npx gijen sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
gijen [note] version #1: leading zeros in numeric fields are invalid
gijen [note] version #2: build metadata after + is ignored for precedence
gijen [pass] version #3: pre-release versions sort before the release with the same c
gijen [pass] version #4: a leading v is common in tags but not part of the semver gra
gijen [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
gijen [repair] version #6: numeric pre-release identifiers compare numerically, others 
gijen [repair] version #7: leading zeros in numeric fields are invalid
gijen [note] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gijen only handles satisfies roster for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

gijen only handles satisfies roster for version strings. Anything else is left to other tools.
