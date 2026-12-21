# Quick Start

## Basic Usage

Add to `.github/workflows/security-scan.yml`:

```yaml
name: Security Scan
on:
  push:
    branches: [main]
  pull_request:

permissions:
  security-events: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ugiordan/kube-security-action@v1
```

## What happens

1. The action checks out your code
2. Installs tekton-guard and helm-guard (and kube-chainsaw when enabled)
3. Auto-detects `.tekton/` dirs and `Chart.yaml` files
4. Runs the appropriate scanner(s)
5. Uploads SARIF to GitHub Code Scanning
6. Reports finding counts

## Fail on severity

```yaml
      - uses: ugiordan/kube-security-action@v1
        with:
          fail-on: HIGH  # Only fail on HIGH+ findings
```

## Text output (no SARIF)

```yaml
      - uses: ugiordan/kube-security-action@v1
        with:
          format: text
          upload-sarif: 'false'
```

---

## Complete security scanning setup

For full coverage including RBAC privilege chain analysis, enable kube-chainsaw in the same Action:

```yaml
name: Security Scan
on: [push, pull_request]

permissions:
  security-events: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: ugiordan/kube-security-action@v1
        with:
          chainsaw-paths: config/ deploy/
          fail-on: HIGH
```

Or run all tools explicitly:

```yaml
      - uses: ugiordan/kube-security-action@v1
        with:
          tools: all
          chainsaw-paths: config/ deploy/
```

Standalone RBAC scanning is still supported via its own Action:

```yaml
      - uses: ugiordan/kube-chainsaw@v1
        with:
          paths: config/ deploy/
          fail-on: HIGH
```

| Tool | What it scans | Checks |
|------|---------------|--------|
| kube-security-action (tekton-guard + helm-guard) | `.tekton/` + `Chart.yaml` | 111 (60 + 51) |
| kube-security-action + kube-chainsaw (`chainsaw-paths`) | + RBAC / workload / NetworkPolicy manifests | 142 (60 + 51 + 31) |
