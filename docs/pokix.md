# pokix

pokix lints JSON and YAML config files for keys written in a different case style from the rest of the file.

## Why
A file that mostly uses `snake_case` but has one `maxRetries` key usually means a typo. The loader treats it as an unknown key and falls back to the default, which hides the mistake. The check reports the outlier with the dominant style it expected.

## Install
```sh
pnpm add -D pokix
```

## Usage
```sh
pokix config.yaml
pokix --style kebab settings/
```
```javascript
const { caseOutliers } = require("pokix");

const findings = await caseOutliers("config.yaml");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
A non-zero exit from pokix means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `pokix config.yaml` on a project that has the mistake:
```
config.yaml:27:3  key "maxRetries" is camelCase; 41 other keys use snake_case
```

## Options
| Flag | What it does |
|---|---|
| `--style NAME` | require snake, camel, kebab or pascal case |
| `--min-share N` | only flag when the dominant style covers N percent of keys |
| `--exclude-path PATH` | skip a subtree such as `labels` |

## In CI
Running pokix in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. pokix needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
pokix:
  stage: test
  script:
    - pokix config.yaml
```

## Configuration
Defaults can live in a `.pokixrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "style": "kebab"
}
```

## Limits
Maps whose keys are data, such as label sets, should be excluded. It cannot tell which style the reading program expects.
