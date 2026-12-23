# bukez

bukez checks shell scripts for `cd` without error handling followed by destructive commands.

## Why
If `cd /tmp/build` fails, `rm -rf *` runs in the current directory. This has wiped home directories. The check flags `cd` calls without `||` handling when `set -e` is off.

## Install
```sh
go install codeberg.org/bukez/bukez@latest
```

## Usage
```sh
bukez scripts/
bukez --all .
```
```go
findings, err := bukez.UnsafeCd("scripts")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from bukez means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `bukez scripts/` on a tree with this mistake prints a line like:
```
scripts/cleanup.sh:22  cd "$WORK" is not checked; next line runs rm -rf *
```

## Options
| Flag | What it does |
|---|---|
| `--all` | flag every unchecked cd |
| `--json` | output findings as JSON |
| `--set-e-ok` | accept unchecked cd when set -e is active |

## In CI
Running bukez in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Point bukez at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: bukez
      name: bukez
      entry: bukez scripts/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.bukez.toml` file at the repository root, which bukez reads before parsing flags.
```toml
all = true
json = true
set_e_ok = true
```

## Limits
Subshell and function scopes are tracked simply.
