# hifim

hifim is a TypeScript utility that inspects dates and durations for zoneinfo quota issues and returns a precise exit code.

hifim - zoneinfo quota for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx hifim sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
hifim [pass] timestamp #1: adding a month to January 31 has no single right answer
hifim [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
hifim [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
hifim [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
hifim [note] timestamp #5: the IANA time zone database changes several times a year
hifim [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
hifim [pass] timestamp #7: adding a month to January 31 has no single right answer
hifim [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
hifim [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

hifim only handles zoneinfo quota for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
