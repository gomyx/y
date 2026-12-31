# xiwid

xiwid is a TypeScript utility that inspects YAML documents for nodes breakdown issues and returns a precise exit code.

xiwid - nodes breakdown for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xiwid sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, a document can hold several streams separated by ---.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
xiwid [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xiwid [pass] document #2: a document can hold several streams separated by ---
xiwid [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
xiwid [repair] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xiwid [note] document #5: tabs are not allowed for indentation, only spaces
xiwid [repair] document #6: anchors and aliases can expand exponentially (the billion la
xiwid [pass] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xiwid [pass] document #8: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
