# sopir

sopir finds HTTP redirects in a site map file that chain more than two hops.

## Why
Each hop adds latency and some clients stop following after a few. Chains usually grow one migration at a time, so nobody sees the whole path.

## Install
```sh
pip install ./sopir
```

## Usage
```sh
sopir redirects.csv
sopir --max-hops 1 _redirects
```
```python
from sopir import long_chains
for c in long_chains('redirects.csv'):
    print(' -> '.join(c))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
/docs/v1/intro -> /docs/intro -> /guide/intro -> /guide/start  (3 hops)
```

## Options
| Flag | Function |
|---|---|
| `--max-hops N` | report chains longer than N |
| `--format NAME` | csv, netlify or nginx map |
| `--loops` | also report redirect loops |

It works on the redirect table itself, so no network requests are made.

## Limits
Query strings are ignored when matching redirect sources unless --keep-query is set.
