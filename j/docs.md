# cilac

cilac is a Python utility that inspects Dockerfiles for init assay issues and returns a precise exit code.

cilac - init assay for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cilac sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, the latest tag is mutable and breaks reproducible builds.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
cilac [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
cilac [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
cilac [repair] instruction #3: build arguments declared before FROM are only visible to FRO
cilac [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
cilac [repair] instruction #5: a .dockerignore file controls what reaches the build context
cilac [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
cilac [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
cilac [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
