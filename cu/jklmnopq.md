# corob

corob exists because namespace metrics on Dockerfiles kept going wrong in our scripts.

corob - namespace metrics for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Running it

```sh
python -m corob sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
corob [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
corob [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
corob [note] instruction #3: the latest tag is mutable and breaks reproducible builds
corob [note] instruction #4: build arguments declared before FROM are only visible to FRO
corob [pass] instruction #5: a .dockerignore file controls what reaches the build context
corob [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

corob only handles namespace metrics for Dockerfiles. Anything else is left to other tools.
