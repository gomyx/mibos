# lagab

lagab is a linter that detects multi-stage Dockerfiles with stages that no later stage or target uses.

## Why
Dead stages still build unless BuildKit skips them, wasting CI time. They also confuse readers about which stage ships. The check lists stages that nothing copies from.

## Install
```sh
go install github.com/lagab-dev/lagab/cmd/lagab@latest
```

## Usage
```sh
lagab Dockerfile
lagab --target runtime Dockerfile
```
```go
findings, err := lagab.UnusedStages("Dockerfile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from lagab means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `lagab Dockerfile` reports:
```
Dockerfile:12  stage "test-deps" is never used by COPY --from or as the final target
```

## Options
| Flag | What it does |
|---|---|
| `--target NAME` | stage you build in CI |
| `--all-targets` | treat every named stage as a possible target |
| `--json` | output findings as JSON |

## In CI
Point lagab at a single file while editing, or at the repository root in CI to audit everything at once. lagab is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
lagab:
  stage: test
  script:
    - lagab Dockerfile
```

## Configuration
Defaults can live in a `.lagab.toml` file at the repository root, which lagab reads before parsing flags.
```toml
target = "runtime"
all_targets = true
json = true
```

## Limits
Stages used by external bake files are invisible. Pass them with --target.
