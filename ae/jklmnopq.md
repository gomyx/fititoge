# bivud

bivud checks Dockerfiles for capadd catalog problems and prints a short, stable report you can diff in CI.

bivud - capadd catalog for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bivud sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
bivud [note] instruction #1: build arguments declared before FROM are only visible to FRO
bivud [note] instruction #2: a .dockerignore file controls what reaches the build context
bivud [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
bivud [note] instruction #4: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bivud only handles capadd catalog for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
