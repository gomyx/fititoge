# daher

daher checks measured quantities for calorie ranking problems and prints a short, stable report you can diff in CI.

daher - calorie ranking for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx daher sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
daher [pass] quantity #1: dimensionless ratios still need a stated base to compare
daher [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
daher [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
daher [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
daher [note] quantity #5: the abbreviation m can mean metre or minute depending on con
daher [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
daher [repair] quantity #7: dimensionless ratios still need a stated base to compare
daher [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
daher [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
