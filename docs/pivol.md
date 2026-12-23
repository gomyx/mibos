# pivol

pivol checks Dockerfiles for `WORKDIR` set with relative paths that depend on earlier instructions.

## Why
A relative WORKDIR builds on the previous one, so moving a line changes the final directory. Later COPY and RUN steps then write to unexpected places. Absolute paths make each stage readable on its own.

## Install
```sh
go install github.com/pivol-dev/pivol/cmd/pivol@latest
```

## Usage
```sh
pivol Dockerfile
pivol images/
```
```go
findings, err := pivol.RelativeWorkdir("Dockerfile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When pivol detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `pivol Dockerfile` reports:
```
Dockerfile:15  WORKDIR app is relative; resolves to /src/app because of line 8
```

## Options
| Flag | What it does |
|---|---|
| `--resolve` | print the effective directory at each line |
| `--allow-env` | accept paths built from ENV variables |
| `--json` | output findings as JSON |

## In CI
pivol is quick enough to run on every push, and it only reads files, so it never changes what it audits. pivol works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
pivol:
  stage: test
  script:
    - pivol Dockerfile
```

## Configuration
Defaults can live in a `.pivol.toml` file at the repository root, which pivol reads before parsing flags.
```toml
resolve = true
allow_env = true
json = true
```

## Limits
Variables in paths are expanded only when defined in the same file. Base image working directories are assumed to be /.
