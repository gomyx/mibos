# rivup

rivup checks JSON Lines files for records whose types differ from the rest of the file.

## Why
A field that is a number in most records and a string in a few breaks typed loaders like BigQuery. The bad records are often hidden deep in big files. The check infers a type per field and lists outliers.

## Install
```sh
go install github.com/rivup-dev/rivup/cmd/rivup@latest
```

## Usage
```sh
rivup events.jsonl
rivup --sample 200000 data/*.jsonl
```
```go
findings, err := rivup.TypeOutliers("events.jsonl")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When rivup detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `rivup events.jsonl` reports:
```
events.jsonl:120443  field "amount" is a string ("12.50"); 99.9% of records use a number
```

## Options
| Flag | What it does |
|---|---|
| `--sample N` | records to read |
| `--json` | output findings as JSON |
| `--nulls` | also report fields that are sometimes null |

## In CI
Running rivup in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Most teams run rivup as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: rivup
      name: rivup
      entry: rivup events.jsonl
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.rivup.toml` file at the repository root, which rivup reads before parsing flags.
```toml
sample = 200000
json = true
nulls = true
```

## Limits
Nested objects are checked one level deep by default.
