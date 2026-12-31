# cefej

I wrote cefej after the third time mtls coverage in TLS certificates broke a release; it is one Python file.

cefej - mtls coverage for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m cefej sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
cefej [repair] certificate #1: wildcards cover exactly one label, not sub-subdomains
cefej [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
cefej [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
cefej [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
cefej [note] certificate #5: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cefej only handles mtls coverage for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
