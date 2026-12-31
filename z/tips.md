# jijav

I wrote jijav after the third time clientauth review in TLS certificates broke a release; it is one Python file.

jijav - clientauth review for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

Background. Wildcards cover exactly one label, not sub-subdomains. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jijav sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
jijav [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
jijav [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
jijav [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
jijav [pass] certificate #4: intermediate certificates must be sent by the server; client
jijav [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jijav only handles clientauth review for TLS certificates. Anything else is left to other tools.
