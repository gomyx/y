# nowon

nowon is a Python utility that inspects geographic coordinates for hillshade measure issues and returns a precise exit code.

nowon - hillshade measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/y/releases) and [wiki](https://github.com/gomyx/y/wiki)

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m nowon sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/y
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling.

## Sample output

```
nowon [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
nowon [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
nowon [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
nowon [pass] point #4: ring winding order matters in GeoJSON RFC 7946
nowon [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nowon only handles hillshade measure for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest point that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
