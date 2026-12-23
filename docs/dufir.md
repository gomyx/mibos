# dufir

dufir validates Kubernetes HorizontalPodAutoscalers that target a Deployment with a fixed `replicas` field managed by GitOps.

## Why
When Git sets `replicas: 3` and an HPA scales to 10, every sync resets the count. Pods flap up and down and latency spikes. Removing `replicas` from the Deployment fixes the fight.

## Install
```sh
go install github.com/dufir-dev/dufir/cmd/dufir@latest
```

## Usage
```sh
dufir k8s/
dufir --gitops argocd apps/
```
```go
findings, err := dufir.ReplicaFights("k8s")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When dufir detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `dufir k8s/` on a tree with this mistake prints a line like:
```
apps/api/deploy.yaml:9  Deployment api sets replicas: 3 and is scaled by HPA api-hpa
```

## Options
| Flag | What it does |
|---|---|
| `--gitops TOOL` | mention tool-specific ignore settings in the advice |
| `--json` | output findings as JSON |
| `--min-max` | also flag HPAs where minReplicas exceeds maxReplicas |

## In CI
A first run of dufir on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. dufir needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: dufir
  run: dufir k8s/
```

## Configuration
Defaults can live in a `.dufir.toml` file at the repository root, which dufir reads before parsing flags.
```toml
gitops = "argocd"
json = true
min_max = true
```

## Limits
Ignore rules configured in the GitOps tool are not read. KEDA ScaledObjects are treated like HPAs.
