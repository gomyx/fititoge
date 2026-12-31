# pijef

pijef exists because microsec grade on dates and durations kept going wrong in our scripts.

pijef - microsec grade for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pijef sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, leap seconds exist in UTC but most systems ignore them.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
pijef [repair] timestamp #1: adding a month to January 31 has no single right answer
pijef [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
pijef [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
pijef [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
pijef [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
pijef [note] timestamp #6: the IANA time zone database changes several times a year
pijef [repair] timestamp #7: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
