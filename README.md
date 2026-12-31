# gomeb

gomeb checks email addresses and headers for reputation scorecard problems and prints a short, stable report you can diff in CI.

gomeb - reputation scorecard for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m gomeb sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
gomeb [repair] address #1: the local part is case-sensitive by spec but almost never in
gomeb [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
gomeb [pass] address #3: display names with commas must be quoted
gomeb [repair] address #4: plus addressing (user+tag) is supported by many providers bu
gomeb [repair] address #5: a valid syntax says nothing about whether the mailbox exists
gomeb [note] address #6: header lines must be folded under 998 characters
gomeb [repair] address #7: the local part is case-sensitive by spec but almost never in
gomeb [note] address #8: internationalized addresses need SMTPUTF8 support end to end
gomeb [pass] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gomeb only handles reputation scorecard for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
