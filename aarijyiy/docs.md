# figoz

figoz checks measured quantities for psi rating problems and prints a short, stable report you can diff in CI.

figoz - psi rating for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx figoz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
figoz [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
figoz [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
figoz [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
figoz [repair] quantity #4: dimensionless ratios still need a stated base to compare
figoz [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
figoz [note] quantity #6: US customary and imperial gallons differ by about 20 percent
figoz [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
figoz [pass] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
figoz [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

figoz only handles psi rating for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
