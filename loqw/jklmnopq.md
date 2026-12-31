# lubat

lubat checks Dockerfiles for network sample problems and prints a short, stable report you can diff in CI.

lubat - network sample for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

It is easy to assume this is solved. It is not: shell-form CMD runs under /bin/sh -c and does not receive signals directly, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m lubat sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
lubat [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
lubat [note] instruction #2: build arguments declared before FROM are only visible to FRO
lubat [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
lubat [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
lubat [note] instruction #5: the latest tag is mutable and breaks reproducible builds
lubat [note] instruction #6: a .dockerignore file controls what reaches the build context
lubat [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
lubat [repair] instruction #8: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
