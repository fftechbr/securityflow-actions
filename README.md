# SecurityFlow scan

Runs open-source scanners in your own CI and sends the raw results to your SecurityFlow instance:

- **SAST** (OpenGrep)
- **SCA and IaC** (Trivy)
- **Secrets** (Gitleaks, including git history)

Findings are deduplicated, scored and routed in SecurityFlow like any other. Nothing is scanned on SecurityFlow's side.

## Usage

```yaml
name: SecurityFlow
on:
  push:
    branches: [main]
  schedule:
    - cron: "17 3 * * 1"

jobs:
  securityflow:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # full history, so secrets removed from the tree are still found
      - uses: fftechbr/securityflow-actions@v1
        with:
          securityflow-url: ${{ vars.SF_URL }}
          api-key: ${{ secrets.SF_API_KEY }}
```

Create the key in SecurityFlow under **Settings → Ingestion API Keys** (type *SARIF pipeline*), then add it as the repository secret `SF_API_KEY` and your instance URL as the variable `SF_URL`.

## Inputs

| Input | Required | Default | |
|---|---|---|---|
| `securityflow-url` | yes | | Base URL of your SecurityFlow instance |
| `api-key` | yes | | Ingestion API key (`ingest:sarif` scope) |
| `categories` | no | `sast,sca,secret` | Scans to run |
| `sarif-files` | no | | Send SARIF files you already produce instead of scanning (one `<file>:<category>` per line; categories `sast`, `sca`, `secret`, `dast`, `cspm`, `iac`). No scanner runs and `categories` is ignored |
| `fail-on` | no | `none` | Fail the job when this run leaves findings at this severity or above (`critical`, `high`, `medium`, `low`; `none` never blocks). On the default branch it counts **open** findings seen in the run; on a pull request it counts only **new** findings (compared with the default branch, nothing from the PR is stored). Needs `wait: true` |
| `default-branch` | no | auto | Default branch of the repository. Detected from the GitHub event; set it only to override |
| `manifest` | no | `auto` | Sends the repository manifest (`.securityflow.yml` / `.yaml`: tier, team, tags, `internet_facing`) found in the checkout, together with the result, **only on a default-branch run** (never on a pull request or another branch). SecurityFlow learns it without any git credential. `off` disables it; a problem sending it is a warning, never a failure |
| `manifest-path` | no | — | Path of the manifest when it is not in the working directory root |
| `scan-mode` | no | `full` | `full` closes findings that disappeared (default branch only); `partial` only adds |
| `wait` | no | `true` | Fail the step if SecurityFlow fails to process the results |

### Already have your own security pipeline?

Keep your scanners and send their results. Each entry is `<file>:<category>`; several files of the same category are fine:

```yaml
      - uses: fftechbr/securityflow-actions@v1
        with:
          securityflow-url: ${{ vars.SF_URL }}
          api-key: ${{ secrets.SF_API_KEY }}
          sarif-files: |
            semgrep.sarif:sast
            trivy-sca.sarif:sca
            trivy-iac.sarif:iac
            gitleaks.sarif:secret
```

If you send two outputs of the same tool in the same category (for example `trivy fs` and `trivy image`, both `sca`), give each one a stream so they never close each other's findings: `trivy-container.sarif:sca:container`. Your files are not modified; the stream is added to what is sent.

Pull request runs are accepted and recorded but do not change the official findings.

## Requirements

- Linux runners (this is a container action).
- Outbound access to your SecurityFlow URL and to `ghcr.io`. Trivy downloads its vulnerability database on each run.

## License

Apache-2.0
