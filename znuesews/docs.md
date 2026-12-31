# sacal

sacal is a Python utility that inspects Dockerfiles for tmpfs recap issues and returns a precise exit code.

sacal - tmpfs recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m sacal sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context.

## Sample output

```
sacal [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
sacal [repair] instruction #2: build arguments declared before FROM are only visible to FRO
sacal [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
sacal [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
sacal [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
sacal [pass] instruction #6: a .dockerignore file controls what reaches the build context
sacal [note] instruction #7: the latest tag is mutable and breaks reproducible builds
sacal [pass] instruction #8: build arguments declared before FROM are only visible to FRO
sacal [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
