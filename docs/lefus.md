# lefus

lefus lints `dependabot.yml` files for update entries whose `directory` has no matching manifest.

## Why
Dependabot quietly does nothing for a directory without the expected lockfile. After a monorepo reshuffle, whole ecosystems stop getting updates. The check matches each entry with the files really present.

## Install
```sh
npm install --save-dev lefus
```

## Usage
```sh
lefus .github/dependabot.yml
lefus --root . .github/dependabot.yml
```
```typescript
import { deadUpdateEntries } from "lefus";

for (const f of await deadUpdateEntries(".github/dependabot.yml")) {
  console.warn(f.rule, f.location, f.message);
}
```
When lefus detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `lefus .github/dependabot.yml` reports:
```
dependabot.yml:14  ecosystem npm in directory /web finds no package.json (moved to /apps/web?)
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | repository root |
| `--missing` | also list manifests with no update entry |
| `--json` | output findings as JSON |

## In CI
lefus is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, lefus gives the same answer on a laptop and on a build server.
```yaml
lefus:
  stage: test
  script:
    - lefus .github/dependabot.yml
```

## Configuration
Defaults can live in a `.lefusrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "root": ".",
  "missing": true,
  "json": true
}
```

## Limits
Glob directories are expanded with simple rules. Private registry settings are not checked.
