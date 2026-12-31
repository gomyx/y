# nufut

nufut checks measured quantities for bit survey problems and prints a short, stable report you can diff in CI.

nufut - bit survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx nufut sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
nufut [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
nufut [pass] quantity #2: dimensionless ratios still need a stated base to compare
nufut [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
nufut [note] quantity #4: US customary and imperial gallons differ by about 20 percent
nufut [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
nufut [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
nufut [note] quantity #7: the abbreviation m can mean metre or minute depending on con
nufut [repair] quantity #8: dimensionless ratios still need a stated base to compare
nufut [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nufut only handles bit survey for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
