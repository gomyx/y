# luhow

I wrote luhow after the third time pop3 measure in email addresses and headers broke a release; it is one Python file.

luhow - pop3 measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m luhow sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
luhow [pass] address #1: the local part is case-sensitive by spec but almost never in
luhow [repair] address #2: a valid syntax says nothing about whether the mailbox exists
luhow [repair] address #3: display names with commas must be quoted
luhow [repair] address #4: plus addressing (user+tag) is supported by many providers bu
luhow [note] address #5: internationalized addresses need SMTPUTF8 support end to end
luhow [repair] address #6: header lines must be folded under 998 characters
luhow [repair] address #7: the local part is case-sensitive by spec but almost never in
luhow [repair] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

luhow only handles pop3 measure for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
