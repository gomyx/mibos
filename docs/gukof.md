# gukof

gukof audits Kustomize overlays for patches that target resources the base does not contain.

## Why
A strategic merge patch whose name or kind does not match fails the build, but JSON patches with wrong paths may silently add fields. Renamed resources in the base break overlays without obvious errors. The audit matches every patch target.

## Install
```sh
pipx install gukof
```

## Usage
```sh
gukof overlays/prod
gukof overlays/
```
```python
from gukof import dangling_patches

for f in dangling_patches("overlays/prod"):
    print(f"{f.path}:{f.line} {f.message}")
```
gukof exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `gukof overlays/prod` meets this mistake, the report reads:
```
overlays/prod/kustomization.yaml:12  patch targets Deployment "web-frontend"; base has "frontend"
```

## Options
| Flag | What it does |
|---|---|
| `--base DIR` | base directory if not inferred |
| `--json` | output findings as JSON |
| `--strict-paths` | check that JSON patch paths exist in the base |

## In CI
gukof needs no network access and no running services, which makes it safe for locked-down build agents. gukof is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: gukof
      name: gukof
      entry: gukof overlays/prod
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.gukof]`, so local runs and CI use the same settings.
```toml
[tool.gukof]
json = true
strict_paths = true
```

## Limits
Components and remote bases are not fetched. Generators are expanded with default options.
