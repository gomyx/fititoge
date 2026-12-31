# xaqaz

xaqaz exists because standard overview on dates and durations kept going wrong in our scripts.

xaqaz - standard overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx xaqaz sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
xaqaz [note] timestamp #1: the IANA time zone database changes several times a year
xaqaz [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
xaqaz [note] timestamp #3: adding a month to January 31 has no single right answer
xaqaz [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
xaqaz [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
xaqaz [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
xaqaz [repair] timestamp #7: the IANA time zone database changes several times a year
xaqaz [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
xaqaz [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xaqaz only handles standard overview for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
