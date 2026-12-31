# xatuf

xatuf is a Python utility that inspects TLS certificates for tls11 catalog issues and returns a precise exit code.

xatuf - tls11 catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xatuf sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, public certificate lifetimes are capped and keep getting shorter.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
xatuf [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
xatuf [repair] certificate #2: public certificate lifetimes are capped and keep getting sho
xatuf [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
xatuf [pass] certificate #4: intermediate certificates must be sent by the server; client
xatuf [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
xatuf [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
