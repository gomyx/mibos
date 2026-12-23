# befis

befis checks Kubernetes manifests for pods that mount a Secret as environment variables from a Secret that is not defined.

## Why
A missing Secret leaves pods stuck in `CreateContainerConfigError`. In a namespace with many Secrets, a renamed one is easy to miss. The check lists every reference and whether a definition exists.

## Install
```sh
pip install befis
```

## Usage
```sh
befis k8s/
befis --cluster-secrets secrets.txt manifests/
```
```python
import befis

report = befis.missing_secret_refs("k8s")
if report.findings:
    raise SystemExit(report.summary())
```
A non-zero exit from befis means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `befis k8s/` meets this mistake, the report reads:
```
k8s/api.yaml:47  envFrom secretRef "api-credentails" is not defined (did you mean api-credentials?)
```

## Options
| Flag | What it does |
|---|---|
| `--cluster-secrets FILE` | names that exist in the cluster already |
| `--optional-ok` | skip references marked optional |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, befis gives the same answer on a laptop and on a build server. Point befis at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
befis:
  stage: test
  script:
    - befis k8s/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.befis]`, so local runs and CI use the same settings.
```toml
[tool.befis]
cluster_secrets = "secrets.txt"
optional_ok = true
json = true
```

## Limits
It never reads secret values. ExternalSecrets are treated as definitions of their target name.
