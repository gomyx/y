# gikag

gikag is a TypeScript utility that inspects version strings for satisfies sweep issues and returns a precise exit code.

gikag - satisfies sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Running it

```sh
npx gikag sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
gikag [pass] version #1: a leading v is common in tags but not part of the semver gra
gikag [repair] version #2: build metadata after + is ignored for precedence
gikag [pass] version #3: numeric pre-release identifiers compare numerically, others 
gikag [note] version #4: pre-release versions sort before the release with the same c
gikag [pass] version #5: leading zeros in numeric fields are invalid
gikag [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
gikag [pass] version #7: a leading v is common in tags but not part of the semver gra
gikag [pass] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
