# mapud

mapud audits dependency trees for packages under licences that your policy forbids.

## Why
A copyleft or non-commercial dependency deep in the tree can block a product release. Legal reviews often find it late. The audit reads lockfiles and package metadata to list each licence.

## Install
```sh
pnpm add -D mapud
```

## Usage
```sh
mapud .
mapud --deny GPL-3.0,AGPL-3.0 --production
```
```javascript
const { forbiddenLicenses } = require("mapud");

const findings = await forbiddenLicenses(".");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
A non-zero exit from mapud means it detected at least one problem, so a CI step fails without extra glue. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `mapud .` meets this mistake, the report reads:
```
node_modules/some-chart-lib (AGPL-3.0) pulled in by dashboard-kit 2.1.0
```

## Options
| Flag | What it does |
|---|---|
| `--deny LIST` | SPDX identifiers that are not allowed |
| `--production` | skip dev dependencies |
| `--json` | output findings as JSON |

## In CI
mapud is quick enough to run on every push, and it only reads files, so it never changes what it audits. Point mapud at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
mapud:
  stage: test
  script:
    - mapud .
```

## Configuration
Defaults can live in a `.mapudrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "deny": "GPL-3.0,AGPL-3.0",
  "production": true,
  "json": true
}
```

## Limits
Packages with no licence field are reported as unknown.
