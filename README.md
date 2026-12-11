# Gardawg Audit (GitHub Action)

Entropy and structure triage for keys, nonces, firmware captures, and telemetry dumps, using [Gardawg](https://github.com/Oceans-Niagara/gardawg). The audit runs offline on the runner, so the file is never uploaded anywhere. Results go to GitHub code scanning as SARIF and the job fails on a Fail verdict.

```yaml
name: gardawg-audit
on: [push, pull_request]

permissions:
  contents: read
  security-events: write

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: Oceans-Niagara/gardawg-action@v1
        with:
          path: captures/session-key.bin
          policy: pqc-key-material
```

## Inputs

| Input | Default | Notes |
|---|---|---|
| `path` | required | File of raw bytes to audit |
| `policy` | `default` | `pqc-key-material`, `csprng-stream`, `ml-kem-ciphertext`, `rf-telemetry-trace`, `firmware-image` |
| `fail-on-inconclusive` | `false` | Fail on inputs too small for a verdict (under 64 bytes) |
| `upload-sarif` | `true` | Needs `security-events: write`; code scanning on private repos requires GitHub Advanced Security |
| `version` | `v0.6.4` | Release to run (`v0.5.1`, `v0.5.2`, `v0.6.0`, `v0.6.1`, `v0.6.2`, `v0.6.3`, `v0.6.4` pinned); verifies SHA-256 before executing |

## What the verdicts mean

This is statistical triage, not certification. A Pass means no structural or statistical weakness was detected at that sample size; it cannot prove a seed is secure. Inputs under 64 bytes return Inconclusive by design.

Free for public repositories. Private-repository CI requires a Team license: https://oceansniagara.com/gardawg