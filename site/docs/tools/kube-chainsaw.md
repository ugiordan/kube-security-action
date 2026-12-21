# kube-chainsaw

Graph-level RBAC privilege chain analysis for Kubernetes manifests.

**Full documentation:** [ugiordan.github.io/kube-chainsaw](https://ugiordan.github.io/kube-chainsaw/)

**Repository:** [github.com/ugiordan/kube-chainsaw](https://github.com/ugiordan/kube-chainsaw)

kube-chainsaw builds permission graphs (ServiceAccount -> RoleBinding -> Role) and checks workload security, NetworkPolicy, and OpenShift SCC posture. It runs 31 detection rules across RBAC, workload, network, exposure, Secret, and OpenShift categories.

This Action bundles kube-chainsaw. Enable it by setting `chainsaw-paths`:

```yaml
- uses: ugiordan/kube-security-action@v1
  with:
    chainsaw-paths: config/ deploy/
    chainsaw-version: latest          # or pin: v1.1.2
    chainsaw-suppressions: suppressions.yaml
    fail-on: HIGH
```

Inputs specific to kube-chainsaw:

| Input | Description | Default |
|-------|-------------|---------|
| `chainsaw-paths` | Space-separated directories to scan | `.` when `tools` is `kube-chainsaw` or `all`, otherwise disabled |
| `chainsaw-version` | Version to install (`latest` or `v1.1.2`) | `latest` |
| `chainsaw-suppressions` | Path to suppressions YAML file | |

Global `fail-on` is translated: `MEDIUM` -> `WARNING`, `LOW` -> `INFO`. Global `format` is translated: `text` -> `console`.

Standalone usage via its own Action is still supported: `ugiordan/kube-chainsaw@v1` with `paths:`.
