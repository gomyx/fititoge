# xaros

I wrote xaros after the third time namespace catalog in Dockerfiles broke a release; it is one Python file.

xaros - namespace catalog for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fititoge/releases) and [wiki](https://github.com/gomyx/fititoge/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m xaros sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/fititoge
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
xaros [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
xaros [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
xaros [repair] instruction #3: build arguments declared before FROM are only visible to FRO
xaros [note] instruction #4: a .dockerignore file controls what reaches the build context
xaros [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
xaros [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
xaros [note] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
xaros [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
xaros [note] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
