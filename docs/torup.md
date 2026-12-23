# torup

torup detects DNS CNAME records that sit at the zone apex or alongside other records.

## Why
A CNAME cannot coexist with other records at the same name. At the apex it breaks MX and NS lookups. Some providers allow it with odd results.

## Install
```sh
pipx install torup
```

## Usage
```sh
torup zones/example.com.zone
torup --provider-export records.json
```
```python
from torup import cname_conflicts

for f in cname_conflicts("zones"):
    print(f"{f.path}:{f.line} {f.message}")
```
torup returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `torup zones/example.com.zone` that catches the mistake shows:
```
example.com.zone:4  CNAME at apex "@" conflicts with NS and MX records
```

## Options
| Flag | What it does |
|---|---|
| `--provider-export FILE` | read records from a JSON export |
| `--json` | output findings as JSON |
| `--alias-ok` | accept provider ALIAS records |

## In CI
Running torup in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. torup is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: torup
  run: torup zones/example.com.zone
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.torup]`, so local runs and CI use the same settings.
```toml
[tool.torup]
provider_export = "records.json"
json = true
alias_ok = true
```

## Limits
It works on zone data, not live DNS.
