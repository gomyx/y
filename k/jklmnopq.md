# simug

simug checks dates and durations for transition leak problems and prints a short, stable report you can diff in CI.

simug - transition leak for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx simug sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
simug [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
simug [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
simug [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
simug [note] timestamp #4: the IANA time zone database changes several times a year
simug [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
simug [pass] timestamp #6: adding a month to January 31 has no single right answer
simug [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
simug [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
simug [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
