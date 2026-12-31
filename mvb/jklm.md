# biris

I wrote biris after the third time truststore breakdown in TLS certificates broke a release; it is one Python file.

biris - truststore breakdown for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m biris sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
biris [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
biris [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
biris [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
biris [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
biris [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
biris [note] certificate #6: intermediate certificates must be sent by the server; client
biris [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
biris [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
biris [pass] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
