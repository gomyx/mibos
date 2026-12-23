# kolof

kolof is a linter that detects imports of Node built-ins without the `node:` prefix in ESM code.

## Why
Bundlers and edge runtimes treat `fs` and `node:fs` differently, and some only polyfill one. A package named like a built-in can also shadow it. The prefix makes the source clear.

## Install
```sh
npm install -g kolof
```

## Usage
```sh
kolof src/
kolof --fix lib/
```
```javascript
const { bareBuiltins } = require("kolof");

const findings = await bareBuiltins("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
kolof returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `kolof src/` that catches the mistake shows:
```
src/io/read.mjs:1  import fs from "fs"; use "node:fs"
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | add the prefix |
| `--cjs` | also check require() calls |
| `--json` | output findings as JSON |

## In CI
Point kolof at a single file while editing, or at the repository root in CI to audit everything at once. Running kolof in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
kolof:
  stage: test
  script:
    - kolof src/
```

## Configuration
Defaults can live in a `.kolofrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "fix": true,
  "cjs": true,
  "json": true
}
```

## Limits
It uses the built-in list of the running Node version.
