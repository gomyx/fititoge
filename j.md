# dozon

I wrote dozon after the third time rfc3339 ranking in dates and durations broke a release; it is one TypeScript file.

dozon - rfc3339 ranking for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dozon sample.time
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
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
dozon [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
dozon [note] timestamp #2: adding a month to January 31 has no single right answer
dozon [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
dozon [note] timestamp #4: the IANA time zone database changes several times a year
dozon [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
dozon [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
dozon [note] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
dozon [note] timestamp #8: adding a month to January 31 has no single right answer
dozon [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
