# fekal

fekal checks npm lockfiles that are out of sync with `package.json`.

## Why
When a dependency is added to package.json but the lock is not updated, `npm ci` fails. CI then breaks on a change that looked fine locally. The check compares ranges with locked versions.

## Install
```sh
pnpm add -D fekal
```

## Usage
```sh
fekal .
fekal --workspaces
```
```javascript
const { lockDrift } = require("fekal");

const findings = await lockDrift(".");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
fekal returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `fekal .` that catches the mistake shows:
```
package.json wants "zod": "^3.23.0"; package-lock.json has 3.22.4
```

## Options
| Flag | What it does |
|---|---|
| `--workspaces` | check every workspace |
| `--json` | output findings as JSON |
| `--manager NAME` | npm, pnpm or yarn |

## In CI
fekal needs no network access and no running services, which makes it safe for locked-down build agents. Point fekal at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: fekal
      name: fekal
      entry: fekal .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.fekalrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "workspaces": true,
  "json": true
}
```

## Limits
Peer dependency rules are not evaluated.
