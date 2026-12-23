# diziz

diziz is a validator that detects NDJSON log and data files with lines that are truncated mid-record.

## Why
Writers that crash or hit disk limits leave a half-written last line. Batch loaders fail on the whole file because of it. The check reports truncated lines and can cut them off.

## Install
```sh
go install github.com/diziz-dev/diziz/cmd/diziz@latest
```

## Usage
```sh
diziz exports/*.ndjson
diziz --fix events.ndjson
```
```go
findings, err := diziz.TruncatedLines("exports")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When diziz detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `diziz exports/*.ndjson` on a project that has the mistake:
```
events.ndjson:908112  record ends early: unexpected end of input after "status":"pend
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | remove truncated lines |
| `--json` | output findings as JSON |
| `--all` | report every bad line, not just the last |

## In CI
A first run of diziz on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. diziz works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: diziz
      name: diziz
      entry: diziz exports/*.ndjson
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.diziz.toml` file at the repository root, which diziz reads before parsing flags.
```toml
fix = true
json = true
all = true
```

## Limits
Truncation in the middle of a file is reported but never removed.
