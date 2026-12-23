# tupep

tupep checks GitLab CI `cache:` keys that are shared between jobs using different images or lockfiles.

## Why
Two jobs that write the same cache key overwrite each other's files. A Node 18 job and a Node 20 job sharing `node_modules` produce strange native module errors. Making keys depend on the image or lockfile avoids that.

## Install
```sh
python -m pip install --user tupep
```

## Usage
```sh
tupep .gitlab-ci.yml
tupep --lockfiles package-lock.json,poetry.lock .gitlab-ci.yml
```
```python
from pathlib import Path
from tupep import cache_collisions

problems = list(cache_collisions(Path(".gitlab-ci.yml")))
print(len(problems), "problems")
```
A non-zero exit from tupep means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `tupep .gitlab-ci.yml` on a tree with this mistake prints a line like:
```
.gitlab-ci.yml:40  cache key "deps" used by test:node18 and test:node20 with different images
```

## Options
| Flag | What it does |
|---|---|
| `--lockfiles LIST` | expect cache keys to include one of these files |
| `--ignore-policy-pull` | skip jobs that only read the cache |
| `--json` | output findings as JSON |

## In CI
tupep works well as one step among other linters, because it checks a single thing and says exactly where. Running tupep in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
tupep:
  stage: test
  script:
    - tupep .gitlab-ci.yml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tupep]`, so local runs and CI use the same settings.
```toml
[tool.tupep]
lockfiles = "package-lock.json,poetry.lock"
ignore_policy_pull = true
json = true
```

## Limits
Keys built from variables are compared as written. It cannot tell whether two images are binary-compatible.
