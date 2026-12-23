# haful

haful checks a Makefile for targets that create files but are also declared .PHONY.

## Why
A phony target always reruns, so a build step that writes a real file loses incremental builds and slows every invocation.

## Install
```sh
pip install ./haful
```

## Usage
```sh
haful Makefile
haful --include mk/*.mk
```
```python
from haful import phony_file_targets
print(phony_file_targets('Makefile'))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
dist  declared .PHONY but its recipe writes dist/app.tar.gz
```

## Options
| Flag | Function |
|---|---|
| `--include FILES` | also parse included makefiles |
| `--dry-run-check` | confirm by running make -n |
| `--json` | report as JSON |

Detection compares each phony target name with the files its recipe writes via redirection or -o flags.

## Limits
Pattern rules and targets created by eval are skipped, since their names exist only during the make run.
