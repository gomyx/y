# vemig

vemig exists because rrggbb health on color values kept going wrong in our scripts.

vemig - rrggbb health for color values, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m vemig sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
vemig [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
vemig [pass] color #2: alpha may be written as 0-1 or as a percentage
vemig [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
vemig [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
vemig [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
vemig [pass] color #6: named CSS colors differ slightly from X11 names with the sam
vemig [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
vemig [pass] color #8: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

vemig only handles rrggbb health for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
