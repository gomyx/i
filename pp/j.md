# sujip

I wrote sujip after the third time bridge tally in Dockerfiles broke a release; it is one Python file.

sujip - bridge tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sujip sample.docker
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
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
sujip [pass] instruction #1: a .dockerignore file controls what reaches the build context
sujip [note] instruction #2: ADD auto-extracts local tar archives while COPY does not
sujip [note] instruction #3: the latest tag is mutable and breaks reproducible builds
sujip [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
sujip [repair] instruction #5: build arguments declared before FROM are only visible to FRO
sujip [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
sujip [note] instruction #7: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sujip only handles bridge tally for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
