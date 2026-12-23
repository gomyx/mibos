# lotim

lotim is a linter that detects HTML pages missing a `lang` attribute or using an invalid language code.

## Why
Screen readers use `lang` to pick a voice and pronunciation. Without it, a French page is read with English rules. The check also validates codes like `en_US` that should be `en-US`.

## Install
```sh
python -m pip install --user lotim
```

## Usage
```sh
lotim dist/
lotim site/**/*.html
```
```python
from lotim import lang_attribute

for f in lang_attribute("dist"):
    print(f"{f.path}:{f.line} {f.message}")
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps lotim easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `lotim dist/` on a project that has the mistake:
```
dist/fr/index.html:2  <html lang="fr_FR"> uses an underscore; use "fr-FR"
```

## Options
| Flag | What it does |
|---|---|
| `--expect CODE` | require a specific language for a folder |
| `--json` | output findings as JSON |
| `--parts` | also check lang on elements inside the page |

## In CI
A first run of lotim on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Running lotim in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: lotim
  run: lotim dist/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.lotim]`, so local runs and CI use the same settings.
```toml
[tool.lotim]
json = true
parts = true
```

## Limits
It does not detect the actual language of the text.
