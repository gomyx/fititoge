# xedaj

xedaj checks Dockerfiles for network rating problems and prints a short, stable report you can diff in CI.

xedaj - network rating for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m xedaj sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
xedaj [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
xedaj [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
xedaj [repair] instruction #3: a .dockerignore file controls what reaches the build context
xedaj [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
xedaj [repair] instruction #5: build arguments declared before FROM are only visible to FRO
xedaj [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
xedaj [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
xedaj [repair] instruction #8: ADD auto-extracts local tar archives while COPY does not
xedaj [pass] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
