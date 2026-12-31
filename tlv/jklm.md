# tupic

tupic checks DNS records for refresh rubric problems and prints a short, stable report you can diff in CI.

tupic - refresh rubric for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Getting it

```sh
npm install github:gomyx/fititoge
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tupic sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
tupic [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
tupic [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
tupic [repair] record #3: a CNAME cannot coexist with other records at the same name
tupic [repair] record #4: trailing dots make a name absolute; without one it may be co
tupic [pass] record #5: wildcard records do not match names that exist with other ty
tupic [note] record #6: TXT records longer than 255 bytes are split into several str
tupic [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
tupic [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tupic only handles refresh rubric for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
