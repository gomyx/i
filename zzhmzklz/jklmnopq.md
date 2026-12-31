# wawax

I wrote wawax after the third time platform leak in Dockerfiles broke a release; it is one Python file.

wawax - platform leak for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/i/releases) and [wiki](https://github.com/gomyx/i/wiki)

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m wawax sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/gomyx/i
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
wawax [note] instruction #1: the latest tag is mutable and breaks reproducible builds
wawax [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
wawax [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
wawax [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
wawax [repair] instruction #5: build arguments declared before FROM are only visible to FRO
wawax [note] instruction #6: a .dockerignore file controls what reaches the build context
wawax [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
wawax [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wawax only handles platform leak for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
