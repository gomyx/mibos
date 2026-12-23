# mibos

mibos: point it at your email addresses and headers, get a list of display quote findings, nothing more.

mibos - display quote for email addresses and headers, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/mibos
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mibos sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, display names with commas must be quoted.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
mibos [repair] address #1: the local part is case-sensitive by spec but almost never in
mibos [pass] address #2: display names with commas must be quoted
mibos [pass] address #3: a valid syntax says nothing about whether the mailbox exists
mibos [repair] address #4: header lines must be folded under 998 characters
mibos [note] address #5: internationalized addresses need SMTPUTF8 support end to end
mibos [repair] address #6: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Docs files

- https://raw.githubusercontent.com/gomyx/mibos/main/docs/lefus.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/lotim.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/bilam.md
- https://raw.githubusercontent.com/fehoz/cojoz/main/docs/fosuk.md
- https://raw.githubusercontent.com/fehoz/vajaw/main/docs/fefil.md
