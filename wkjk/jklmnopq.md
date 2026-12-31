# nuson

nuson exists because sunday roster on dates and durations kept going wrong in our scripts.

nuson - sunday roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nuson sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
nuson [pass] timestamp #1: the IANA time zone database changes several times a year
nuson [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nuson [note] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
nuson [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
nuson [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
nuson [note] timestamp #6: adding a month to January 31 has no single right answer
nuson [pass] timestamp #7: the IANA time zone database changes several times a year
nuson [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
nuson [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
