# tevov

tevov checks HTTP exchanges for alt stats problems and prints a short, stable report you can diff in CI.

tevov: compact http utility for alt stats (python)


## Links

- [Releases](https://github.com/gomyx/vigaj/releases) and [wiki](https://github.com/gomyx/vigaj/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and Vary: Origin is needed when the allowed origin depends on the request.

## Usage

```sh
python -m tevov input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/gomyx/vigaj
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter.

## Example report

```
tevov: request 1: ok - header names are case-insensitive but some proxies still man
tevov: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
tevov: request 3: warn - a CORS preflight is only sent for non-simple methods or head
tevov: request 4: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

tevov only handles alt stats for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
