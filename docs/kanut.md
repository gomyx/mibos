# kanut

kanut audits Node.js code for `JSON.parse` on request bodies without a size limit or try/catch.

## Why
Malformed JSON throws and can crash the process if nothing catches it. Huge bodies can also block the event loop for seconds. The audit points at parse calls on untrusted input.

## Install
```sh
npm install -g kanut
```

## Usage
```sh
kanut src/
kanut --sources req.body,event.body src/
```
```javascript
import { unsafeParse } from "kanut";

const report = await unsafeParse("src");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps kanut easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `kanut src/` on a tree with this mistake prints a line like:
```
src/routes/hook.js:15  JSON.parse(rawBody) outside try/catch; malformed input will throw
```

## Options
| Flag | What it does |
|---|---|
| `--sources LIST` | expressions treated as untrusted input |
| `--json` | output findings as JSON |
| `--quiet` | only print counts |

## In CI
kanut needs no network access and no running services, which makes it safe for locked-down build agents. Point kanut at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: kanut
      name: kanut
      entry: kanut src/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.kanutrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "sources": "req.body,event.body",
  "json": true,
  "quiet": true
}
```

## Limits
Framework body parsers with limits are assumed safe. Flow is traced within one function.
