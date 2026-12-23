# lodeg

lodeg checks Flyway migration folders for checksum changes on migrations already applied.

## Why
Editing an applied migration changes its checksum and breaks `flyway migrate` everywhere. The change might be a harmless comment, but the failure blocks every deploy. Comparing files with a recorded checksum list stops it at review time.

## Install
```sh
go install codeberg.org/lodeg/lodeg@latest
```

## Usage
```sh
lodeg db/migration --baseline checksums.txt
lodeg --git-base origin/main db/migration
```
```go
findings, err := lodeg.EditedMigrations("db/migration")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from lodeg means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `lodeg db/migration --baseline checksums.txt` that catches the mistake shows:
```
V12__add_orders.sql: content changed since origin/main; applied migrations must not be edited
```

## Options
| Flag | What it does |
|---|---|
| `--baseline FILE` | recorded checksums to compare with |
| `--git-base REF` | compare with files at this ref |
| `--json` | output findings as JSON |

## In CI
lodeg is quick enough to run on every push, and it only reads files, so it never changes what it audits. A first run of lodeg on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: lodeg
      name: lodeg
      entry: lodeg db/migration --baseline checksums.txt
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.lodeg.toml` file at the repository root, which lodeg reads before parsing flags.
```toml
baseline = "checksums.txt"
git_base = "origin/main"
json = true
```

## Limits
It uses Flyway's checksum method for SQL files only. Java-based migrations are skipped.
