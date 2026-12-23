# vobur

vobur checks YAML files for keys whose values are the bare words yes, no, on or off.

## Why
YAML 1.1 turns these into booleans, so a country code `NO` or a setting `on` becomes true or false, depending on the parser version.

## Install
```sh
pip install ./vobur
```

## Usage
```sh
vobur config/
vobur --quote config/app.yaml
```
```python
from vobur import ambiguous_scalars
for s in ambiguous_scalars('config/'):
    print(s.file, s.line, s.value)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
config/countries.yaml:12  code: NO  parsed as false under YAML 1.1
```

## Options
| Flag | Function |
|---|---|
| `--quote` | rewrite findings as quoted strings |
| `--yaml12` | only report values that differ between 1.1 and 1.2 |
| `--keys GLOB` | limit to matching keys |

Quoting is the safe fix for both parser generations.

## Limits
Anchors and aliases are expanded before checking, so a shared ambiguous value is reported once per use.
