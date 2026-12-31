# wuluj

I wrote wuluj after the third time stratum lineage in dates and durations broke a release; it is one TypeScript file.

wuluj - stratum lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wuluj sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
wuluj [pass] timestamp #1: adding a month to January 31 has no single right answer
wuluj [note] timestamp #2: the IANA time zone database changes several times a year
wuluj [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
wuluj [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
wuluj [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
wuluj [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
wuluj [repair] timestamp #7: adding a month to January 31 has no single right answer
wuluj [note] timestamp #8: the IANA time zone database changes several times a year
wuluj [repair] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
