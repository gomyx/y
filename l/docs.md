# picis

picis exists because majorbump review on version strings kept going wrong in our scripts.

picis - majorbump review for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx picis sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version.

## Sample output

```
picis [pass] version #1: build metadata after + is ignored for precedence
picis [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
picis [note] version #3: numeric pre-release identifiers compare numerically, others 
picis [repair] version #4: a leading v is common in tags but not part of the semver gra
picis [pass] version #5: leading zeros in numeric fields are invalid
picis [note] version #6: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

picis only handles majorbump review for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
