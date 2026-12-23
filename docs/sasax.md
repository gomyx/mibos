# sasax

sasax is a linter that checks nginx configs for `proxy_pass` with a trailing slash mismatch that strips or doubles path parts.

## Why
`location /api/ { proxy_pass http://app; }` and `proxy_pass http://app/;` send different paths. The difference is subtle and causes 404s at the backend. The check explains the rewritten path for each block.

## Install
```sh
go install github.com/sasax-dev/sasax/cmd/sasax@latest
```

## Usage
```sh
sasax /etc/nginx/nginx.conf
sasax sites-enabled/
```
```go
findings, err := sasax.ProxyPaths("/etc/nginx/nginx.conf")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from sasax means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `sasax /etc/nginx/nginx.conf` reports:
```
sites-enabled/app.conf:14  location /api with proxy_pass http://app/ turns /api/users into //users
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--sample PATH` | show how a sample request path is rewritten |
| `--include` | follow include directives |

## In CI
sasax is quick enough to run on every push, and it only reads files, so it never changes what it audits. A first run of sasax on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: sasax
      name: sasax
      entry: sasax /etc/nginx/nginx.conf
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.sasax.toml` file at the repository root, which sasax reads before parsing flags.
```toml
json = true
include = true
```

## Limits
Variables in proxy_pass are reported as unknown.
