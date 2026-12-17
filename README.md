# gafet

Need ptr diff for network identifiers without pulling in a framework? gafet does that one job in plain Python.

gafet: compact net utility for ptr diff (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ptr diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gafet/releases) and [wiki](https://github.com/fehoz/gafet/wiki)

## Usage

```sh
python -m gafet input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: IPv6 addresses have several valid textual forms for the same value, and leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/gafet
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

IPv6 addresses have several valid textual forms for the same value. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
gafet: record 1: ok - IPv6 addresses have several valid textual forms for the same
gafet: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
gafet: record 3: warn - private and reserved ranges change slowly but do change (RFC
gafet: record 4: fix - 4-byte ASNs can be written as plain integers or in asdot not
gafet: record 5: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
gafet: record 6: ok - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
