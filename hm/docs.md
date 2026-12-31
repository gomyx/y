# zotek

zotek checks TLS certificates for fips coverage problems and prints a short, stable report you can diff in CI.

zotek - fips coverage for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zotek sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: the subject CN is ignored by modern clients when a SAN extension is present. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
zotek [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
zotek [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
zotek [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
zotek [note] certificate #4: intermediate certificates must be sent by the server; client
zotek [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
zotek [repair] certificate #6: public certificate lifetimes are capped and keep getting sho
zotek [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
zotek [pass] certificate #8: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
