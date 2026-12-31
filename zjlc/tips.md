# napud

napud is a Python utility that inspects color values for ramp grade issues and returns a precise exit code.

napud - ramp grade for color values, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m napud sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
napud [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
napud [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
napud [repair] color #3: named CSS colors differ slightly from X11 names with the sam
napud [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
napud [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
napud [repair] color #6: alpha may be written as 0-1 or as a percentage
napud [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
napud [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
napud [note] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

napud only handles ramp grade for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
