# puqaw

puqaw checks Git repositories for sign watch problems and prints a short, stable report you can diff in CI.

puqaw: compact git utility for sign watch (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sign watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/puqaw/releases) and [wiki](https://github.com/fehoz/puqaw/wiki)

## Why

Two details cause most bugs here. First, default branch names vary between main, master and others. Second, tags can be lightweight or annotated, with different metadata.

## Usage

```sh
python -m puqaw input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Shallow clones hide history that age checks depend on.
- Merged branches are not always deleted on the remote.
- Branch names can contain slashes, which look like paths.

## Install

```sh
pip install git+https://github.com/fehoz/puqaw
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N refs |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Default branch names vary between main, master and others. Tags can be lightweight or annotated, with different metadata. Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote. Branch names can contain slashes, which look like paths. Commit dates and author dates differ after a rebase.

## Example report

```
puqaw: ref 1: ok - default branch names vary between main, master and others
puqaw: ref 2: ok - tags can be lightweight or annotated, with different metadat
puqaw: ref 3: fix - shallow clones hide history that age checks depend on
puqaw: ref 4: fix - merged branches are not always deleted on the remote
puqaw: ref 5: fix - branch names can contain slashes, which look like paths
puqaw: ref 6: warn - commit dates and author dates differ after a rebase
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
