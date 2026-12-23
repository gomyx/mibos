# nukup

nukup audits OAuth client configs for redirect URIs with wildcards, plain http or localhost in production.

## Why
A loose redirect URI lets attackers receive authorization codes. Localhost and http entries are often left from development. The audit reads exported client configs and lists risky URIs.

## Install
```sh
pipx install nukup
```

## Usage
```sh
nukup clients.json
nukup --env production auth/
```
```python
from pathlib import Path
from nukup import risky_redirects

problems = list(risky_redirects(Path("clients.json")))
print(len(problems), "problems")
```
nukup exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `nukup clients.json` that catches the mistake shows:
```
client "web-app": redirect URI http://localhost:3000/callback in production config
```

## Options
| Flag | What it does |
|---|---|
| `--env NAME` | environment the file belongs to |
| `--json` | output findings as JSON |
| `--allow URI` | accept a reviewed URI |

## In CI
Most teams run nukup as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Running nukup in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
nukup:
  stage: test
  script:
    - nukup clients.json
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nukup]`, so local runs and CI use the same settings.
```toml
[tool.nukup]
env = "production"
json = true
```

## Limits
It reads files only and does not query your identity provider.
