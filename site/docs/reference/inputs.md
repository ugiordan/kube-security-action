# Action Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `fail-on` | Minimum severity to fail on | `HIGH` |
| `format` | Output format (json, sarif, text) | `sarif` |
| `config-tekton` | Config file for tekton-guard | none |
| `config-helm` | Config file for helm-guard | none |
| `chainsaw-paths` | Space-separated dirs for kube-chainsaw | none (disabled in `auto` unless set) |
| `chainsaw-version` | kube-chainsaw version (`latest` or `v1.1.2`) | `latest` |
| `chainsaw-suppressions` | Suppressions YAML file for kube-chainsaw | none |
| `upload-sarif` | Upload SARIF to GitHub Code Scanning | `true` |
| `tools` | Which tools to run | `auto` |

## `tools` options

| Value | Behavior |
|-------|----------|
| `auto` | Detect `.tekton/` and `Chart.yaml`, run matching tools; run kube-chainsaw if `chainsaw-paths` is set |
| `tekton-guard` | Only run tekton-guard |
| `helm-guard` | Only run helm-guard |
| `kube-chainsaw` | Only run kube-chainsaw (defaults `chainsaw-paths` to `.`) |
| `all` | Run all tools regardless of detection (defaults `chainsaw-paths` to `.` if unset) |

`fail-on` is mapped for kube-chainsaw: `MEDIUM` -> `WARNING`, `LOW` -> `INFO`. `format=text` maps to `console` for kube-chainsaw. Both tools still write machine-readable JSON/SARIF for counting and upload.
