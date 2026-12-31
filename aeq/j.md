# mosaj

mosaj is a TypeScript utility that inspects measured quantities for fahrenheit checkup issues and returns a precise exit code.

mosaj - fahrenheit checkup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx mosaj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
mosaj [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
mosaj [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
mosaj [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
mosaj [note] quantity #4: dimensionless ratios still need a stated base to compare
mosaj [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
mosaj [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
mosaj [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
mosaj [pass] quantity #8: US customary and imperial gallons differ by about 20 percent
mosaj [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mosaj only handles fahrenheit checkup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
