# vomur

vomur grew out of a script I kept copying between projects to handle spf fix in network identifiers.

vomur: compact net utility for spf fix (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about spf fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vomur/releases) and [wiki](https://github.com/fehoz/vomur/wiki)

## Why

Two details cause most bugs here. First, leading zeros in dotted IPv4 are octal to some libraries. Second, 4-byte ASNs can be written as plain integers or in asdot notation.

## Usage

```sh
python -m vomur input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/vomur
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
vomur: record 1: fix - leading zeros in dotted IPv4 are octal to some libraries
vomur: record 2: fix - 4-byte ASNs can be written as plain integers or in asdot not
vomur: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
vomur: record 4: ok - CIDR blocks with host bits set are accepted by some tools an
vomur: record 5: warn - IPv6 addresses have several valid textual forms for the same
vomur: record 6: warn - private and reserved ranges change slowly but do change (RFC
vomur: record 7: ok - leading zeros in dotted IPv4 are octal to some libraries
vomur: record 8: ok - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
