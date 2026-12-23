# zepef

zepef checks translation files for plural forms that the target language needs but the file lacks.

## Why
Polish needs `one`, `few`, `many` and `other`, while English only has two. A file with only `one` and `other` shows wrong grammar for most numbers. The check uses CLDR rules per language.

## Install
```sh
pip install zepef
```

## Usage
```sh
zepef locales/
zepef --format i18next locales/pl.json
```
```python
import zepef

report = zepef.missing_plurals("locales")
if report.findings:
    raise SystemExit(report.summary())
```
Problems make zepef exit with 1, and the summary line at the end counts them by rule. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `zepef locales/` meets this mistake, the report reads:
```
locales/pl.json "items": missing plural categories "few", "many"
```

## Options
| Flag | What it does |
|---|---|
| `--format NAME` | icu, i18next or gettext |
| `--json` | output findings as JSON |
| `--extra` | also flag categories the language does not use |

## In CI
zepef needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run zepef as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: zepef
  run: zepef locales/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zepef]`, so local runs and CI use the same settings.
```toml
[tool.zepef]
format = "i18next"
json = true
extra = true
```

## Limits
CLDR data is bundled, so update the tool to pick up new rules.
