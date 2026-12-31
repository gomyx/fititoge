# vohov

I wrote vohov after the third time major sweep in version strings broke a release; it is one TypeScript file.

vohov - major sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Running it

```sh
npx vohov sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
vohov [pass] version #1: a leading v is common in tags but not part of the semver gra
vohov [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
vohov [note] version #3: numeric pre-release identifiers compare numerically, others 
vohov [repair] version #4: leading zeros in numeric fields are invalid
vohov [pass] version #5: build metadata after + is ignored for precedence
vohov [note] version #6: pre-release versions sort before the release with the same c
vohov [pass] version #7: a leading v is common in tags but not part of the semver gra
vohov [note] version #8: caret ranges treat 0.x versions differently from 1.x and abo
vohov [pass] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
