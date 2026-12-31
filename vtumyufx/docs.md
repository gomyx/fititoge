# qivul

I wrote qivul after the third time maintainer assay in Dockerfiles broke a release; it is one Python file.

qivul - maintainer assay for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qivul sample.docker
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: shell-form CMD runs under /bin/sh -c and does not receive signals directly, while a .dockerignore file controls what reaches the build context.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
qivul [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
qivul [note] instruction #2: a .dockerignore file controls what reaches the build context
qivul [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
qivul [note] instruction #4: the latest tag is mutable and breaks reproducible builds
qivul [note] instruction #5: build arguments declared before FROM are only visible to FRO
qivul [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
qivul [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
qivul [note] instruction #8: a .dockerignore file controls what reaches the build context
qivul [pass] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
