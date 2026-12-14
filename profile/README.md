# Runbook Cloud

Hands-on Linux, Kubernetes, and Chaos Engineering practice environments for SRE, DevOps, and Platform Engineers.

Website: [runbooks.cloud](https://runbooks.cloud)

## Projects

| Repository | Description |
|---|---|
| [`sevzero`](https://github.com/runbook-cloud/sevzero) | Local Linux and Kubernetes troubleshooting sandboxes graded by behavior — 168 scenarios across 30 topics, 400 quiz questions, all 6 CNCF Kubestronaut certifications (`KCNA`, `KCSA`, `CKA`, `CKAD`, `CKS`, `CKNE`), Linux Foundation `LFCS`, Chaos Engineering drills, and timed SRE interview mocks. |
| [`homebrew-tap`](https://github.com/runbook-cloud/homebrew-tap) | Homebrew formula tap for installing Runbook Cloud CLIs (`brew install runbook-cloud/tap/sev`). |

## Quick start (`sevzero`)

```bash
brew install runbook-cloud/tap/sev
sev init
sev doctor
sev next cka
```

Or pull the signed multi-arch OCI container image (`ghcr.io/runbook-cloud/sevzero:1.1.0`) or install with Go (`go install github.com/runbook-cloud/sevzero/cmd/sev@v1.1.0`).

## Security and supply chain

Releases are signed with keyless Sigstore `cosign`, attested with SLSA build provenance, and continuously audited with OpenSSF Scorecard, CodeQL, `govulncheck`, and `zizmor`. To report a vulnerability, use GitHub Private Vulnerability Reporting in the affected repository.
