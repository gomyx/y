# lizoj

lizoj exists because authority roster on URLs kept going wrong in our scripts.

lizoj - authority roster for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m lizoj sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
lizoj [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
lizoj [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lizoj [note] URL #3: internationalized domain names are compared in punycode form
lizoj [pass] URL #4: query parameter order is not significant to most servers but
lizoj [note] URL #5: percent-encoding is case-insensitive in hex digits but many 
lizoj [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
lizoj [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
lizoj [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lizoj [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lizoj only handles authority roster for URLs. Anything else is left to other tools.
