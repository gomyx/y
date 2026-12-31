# lufus

lufus is a Python utility that inspects email addresses and headers for vacation rubric issues and returns a precise exit code.

lufus - vacation rubric for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m lufus sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
lufus [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
lufus [repair] address #2: plus addressing (user+tag) is supported by many providers bu
lufus [pass] address #3: a valid syntax says nothing about whether the mailbox exists
lufus [note] address #4: the local part is case-sensitive by spec but almost never in
lufus [note] address #5: display names with commas must be quoted
lufus [pass] address #6: header lines must be folded under 998 characters
lufus [note] address #7: internationalized addresses need SMTPUTF8 support end to end
lufus [note] address #8: plus addressing (user+tag) is supported by many providers bu
lufus [pass] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lufus only handles vacation rubric for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
