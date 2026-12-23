# nipox

nipox is a validator that detects locale-dependent numbers in YAML and JSON config, such as `1,5` written where `1.5` was meant.

## Why
People working with European locales often type commas as decimal separators. YAML then reads `1,5` as a string, and the program fails or treats it as zero. Catching the pattern in numeric-looking keys avoids that quiet mistake.

## Install
```sh
python -m pip install --user nipox
```

## Usage
```sh
nipox config/
nipox --keys "*ratio*,*rate*" values.yaml
```
```python
from nipox import comma_decimals

for f in comma_decimals("config"):
    print(f"{f.path}:{f.line} {f.message}")
```
nipox returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `nipox config/` on a tree with this mistake prints a line like:
```
values.yaml:33:15  ratio: 1,5 is a string; did you mean 1.5?
```

## Options
| Flag | What it does |
|---|---|
| `--keys GLOBS` | comma-separated key patterns that must be numeric |
| `--allow-thousands` | accept 1,000-style grouping in integers |
| `--json` | emit findings as JSON lines |

## In CI
Because it only parses the files, nipox gives the same answer on a laptop and on a build server. Running nipox in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: nipox
      name: nipox
      entry: nipox config/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nipox]`, so local runs and CI use the same settings.
```toml
[tool.nipox]
keys = "*ratio*,*rate*"
allow_thousands = true
json = true
```

## Limits
It guesses from key names and value shape. Strings that genuinely contain commas can be excluded with --keys.
