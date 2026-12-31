# qunak

I wrote qunak after the third time refused listing in DNS records broke a release; it is one TypeScript file.

qunak - refused listing for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
npm install github:gomyx/y
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qunak sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, SPF allows at most 10 DNS lookups during evaluation.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
qunak [repair] record #1: TXT records longer than 255 bytes are split into several str
qunak [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
qunak [pass] record #3: a CNAME cannot coexist with other records at the same name
qunak [pass] record #4: wildcard records do not match names that exist with other ty
qunak [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
qunak [repair] record #6: trailing dots make a name absolute; without one it may be co
qunak [pass] record #7: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
