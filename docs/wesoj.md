# wesoj

wesoj checks that every timezone name used in a config file exists in the installed tz database.

## Why
Names such as `US/Pacific-New` or misspelled `Europe/Kiev` variants pass YAML validation and fail at runtime, often only in the region whose zone was renamed.

## Install
```sh
pip install ./wesoj
```

## Usage
```sh
wesoj settings.yaml
wesoj --tzdata /usr/share/zoneinfo app.toml
```
```python
from wesoj import check_file
print(check_file('settings.yaml').unknown)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
settings.yaml:4  scheduler.tz = Europe/Kiev  unknown; closest: Europe/Kyiv
```

## Options
| Flag | Function |
|---|---|
| `--tzdata DIR` | zoneinfo directory to validate against |
| `--suggest` | propose the closest valid name |
| `--keys PATTERN` | only inspect keys matching the glob |

Pair it with the container's own zoneinfo path, since slim images often ship a trimmed database.
