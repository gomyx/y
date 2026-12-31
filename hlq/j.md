# nezeq

nezeq is a Python utility that inspects color values for shade outline issues and returns a precise exit code.

nezeq - shade outline for color values, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nezeq sample.color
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
nezeq [repair] color #1: alpha may be written as 0-1 or as a percentage
nezeq [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
nezeq [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
nezeq [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
nezeq [repair] color #5: named CSS colors differ slightly from X11 names with the sam
nezeq [note] color #6: hex colors come in 3, 4, 6 and 8 digit forms
nezeq [repair] color #7: alpha may be written as 0-1 or as a percentage
nezeq [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
nezeq [pass] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
