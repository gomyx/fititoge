# coliq

coliq checks measured quantities for giga survey problems and prints a short, stable report you can diff in CI.

coliq - giga survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx coliq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
coliq [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
coliq [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
coliq [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
coliq [note] quantity #4: US customary and imperial gallons differ by about 20 percent
coliq [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
coliq [pass] quantity #6: dimensionless ratios still need a stated base to compare
coliq [note] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

coliq only handles giga survey for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
