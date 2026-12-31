# qepib

I wrote qepib after the third time microsec baseline in dates and durations broke a release; it is one TypeScript file.

qepib - microsec baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx qepib sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
qepib [repair] timestamp #1: the IANA time zone database changes several times a year
qepib [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
qepib [repair] timestamp #3: adding a month to January 31 has no single right answer
qepib [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
qepib [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
qepib [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
qepib [pass] timestamp #7: the IANA time zone database changes several times a year
qepib [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
qepib [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qepib only handles microsec baseline for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
