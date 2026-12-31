# kosek

I wrote kosek after the third time stdin leak in Dockerfiles broke a release; it is one Python file.

kosek - stdin leak for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kosek sample.docker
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, the latest tag is mutable and breaks reproducible builds.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
kosek [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
kosek [note] instruction #2: the latest tag is mutable and breaks reproducible builds
kosek [repair] instruction #3: build arguments declared before FROM are only visible to FRO
kosek [note] instruction #4: a .dockerignore file controls what reaches the build context
kosek [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
kosek [pass] instruction #6: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
