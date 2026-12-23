# lulis

lulis checks spreadsheet exports for numeric IDs that lost leading zeros or turned into scientific notation.

## Why
Opening a CSV in a spreadsheet turns `00123` into `123` and long IDs into `1.23E+15`. The file is saved back and the IDs no longer match. The check finds these patterns by column.

## Install
```sh
pip install lulis
```

## Usage
```sh
lulis data/*.csv
lulis --id-columns zip,sku export.csv
```
```python
import lulis

report = lulis.mangled_ids("data")
if report.findings:
    raise SystemExit(report.summary())
```
lulis returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `lulis data/*.csv` that catches the mistake shows:
```
export.csv column "sku": 88 values in scientific notation (e.g. 4.0123E+12)
```

## Options
| Flag | What it does |
|---|---|
| `--id-columns LIST` | columns that hold identifiers |
| `--json` | output findings as JSON |
| `--widths` | check that IDs keep a fixed width |

## In CI
lulis works well as one step among other linters, because it checks a single thing and says exactly where. Point lulis at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
lulis:
  stage: test
  script:
    - lulis data/*.csv
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.lulis]`, so local runs and CI use the same settings.
```toml
[tool.lulis]
id_columns = "zip,sku"
json = true
widths = true
```

## Limits
It cannot restore lost digits; it only finds where they were lost.
