# SecurityFlow scan

Runs open-source scanners in your own CI and sends the raw results to your SecurityFlow instance:

- **SAST** (OpenGrep, with the SecurityFlow rule pack)
- **SCA** and **IaC** (Trivy)
- **Secrets** (Gitleaks, including git history)
- **Container images** (Trivy over an image you built), **shell scripts** (ShellCheck)
- **Licenses** and **SBOM** (local only: checked or generated in the job, nothing is sent)

Findings are deduplicated, scored and routed in SecurityFlow like any other. Nothing is scanned on SecurityFlow's side.

## Quick start

Create the key in SecurityFlow under **Settings → Ingestion API Keys** (type *SARIF pipeline*), add it as the repository
secret `SF_API_KEY` and your instance URL as the variable `SF_URL`. Then:

```yaml
name: SecurityFlow
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "17 3 * * 1" # weekly: new CVEs appear in code that did not change

jobs:
  securityflow:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # full history, so secrets removed from the tree are still found
      - uses: fftechbr/securityflow-actions@v2
        with:
          securityflow-url: ${{ vars.SF_URL }}
          api-key: ${{ secrets.SF_API_KEY }}
          categories: sast,sca,secret,iac
          on-error: warn # a SecurityFlow problem never breaks your pipeline
```

## Reusable workflow

Even shorter, and it can build and scan your image too:

```yaml
name: SecurityFlow
on:
  push:
    branches: [main]
  schedule:
    - cron: "17 3 * * 1"
jobs:
  securityflow:
    uses: fftechbr/securityflow-actions/.github/workflows/scan.yml@v2
    with:
      securityflow-url: ${{ vars.SF_URL }}
      categories: sast,sca,secret,iac
      container-image: ghcr.io/acme/app:latest # optional: scans the image your deploy already published
    secrets:
      SF_API_KEY: ${{ secrets.SF_API_KEY }}
```

The reusable workflow defaults to `on-error: warn`.

### Container scanning

Prefer the image your deploy pipeline already publishes: `container-image` (with `registry-username` and the secret
`REGISTRY_PASSWORD`, a read-only token, for a private registry). Nothing is built or run on the runner.

Without a published image, the reusable workflow can build one: `dockerfile`, plus `docker-target` and
`docker-build-args` (one `NAME=value` per line) when needed. A build that needs a secret (a private package feed, for
example) gets it through BuildKit, never through a build argument or a file in the context, which would leave it in an
image layer:

```dockerfile
# Dockerfile
RUN --mount=type=secret,id=sf_build_secret \
    NUGET_TOKEN="$(cat /run/secrets/sf_build_secret)" dotnet restore
```

```yaml
    secrets:
      SF_API_KEY: ${{ secrets.SF_API_KEY }}
      DOCKER_BUILD_SECRET: ${{ secrets.NUGET_TOKEN }}
```

With your own build job, `docker save -o image.tar <image>` and call the action with `container-image-tar: image.tar`.

## Inputs

| Input | Default | |
|---|---|---|
| `securityflow-url` | (required) | Base URL of your SecurityFlow instance |
| `api-key` | (required) | Ingestion API key (`ingest:sarif` scope) |
| `categories` | `sast,sca,secret` | Sent: `sast`, `sca`, `secret`, `iac`, `container`, `shell`, `license`. Local only: `sbom` |
| `on-error` | `fail` | `warn` turns errors (scanner failure, upload refused, SecurityFlow unreachable) into a warning; the job summary lists what was not sent. A failed `fail-on` gate still fails |
| `fail-on` | `none` | Fail when this run leaves findings at this severity or above (`critical`, `high`, `medium`, `low`). Suggested: start with `none`, then `high` once the baseline is clean; on a pull request it only blocks what the PR adds, and the job summary says why it failed. Default branch: **open** findings seen in the run; pull request: only **new** findings compared with the default branch (nothing from the PR is stored). Needs `wait: true` |
| `scan-mode` | `full` | `full` closes findings that disappeared (default branch only, with safeguards); `partial` only adds, so fixed findings never close |
| `container-image` | | Image already in a registry, for `container` (preferred: nothing is built) |
| `registry-username`, `registry-password` | | Read-only registry credential for `container-image` (store the password as a secret) |
| `container-image-tar` | | Image saved with `docker save`, for `container` |
| `sarif-out` | | Directory where every result is also kept (required by `sbom`) |
| `sbom-format` | `cyclonedx` | `cyclonedx` or `spdx-json` |
| `license-allowlist` | | File with allowed SPDX ids, one per line, for `license` |
| `license-fail` | `false` | Fail when a license is outside the allowlist |
| `license-send` | `true` | `false` keeps the license check local only. By default the violations become license findings in SecurityFlow (Compliance page) |
| `skip-dirs` | | Directories every scanner skips, comma-separated |
| `sca-scanners` | `vuln` | `vuln` or `vuln,misconfig` |
| `strict` | `false` | Also fail when a category is skipped because its module is not enabled |
| `sarif-files` | | Send SARIF you already produce instead of scanning (one `<file>:<category>[:<stream>]` per line). No scanner runs |
| `default-branch` | auto | Detected from the GitHub event; set it only to override |
| `manifest` | `auto` | Sends `.securityflow.yml` (tier, team, tags, `internet_facing`) on default-branch runs; `off` disables it |
| `manifest-path` | | Manifest path when it is not in the working directory root |
| `wait` | `true` | Wait for SecurityFlow to process the results (needed by `fail-on` and by the counts) |

## Outputs

| Output | |
|---|---|
| `result` | `ok`, `error` (something was not sent) or `gate_failed` |
| `batches` | JSON object with the batch id of each category sent |
| `created`, `updated`, `closed` | Counts summed over the categories |
| `failed` | Categories not sent because of an error |

Every run also writes a job summary with one line per category.

### Already have your own security pipeline?

Keep your scanners and send their results:

```yaml
      - uses: fftechbr/securityflow-actions@v2
        with:
          securityflow-url: ${{ vars.SF_URL }}
          api-key: ${{ secrets.SF_API_KEY }}
          sarif-files: |
            semgrep.sarif:sast
            trivy-sca.sarif:sca
            trivy-iac.sarif:iac
            gitleaks.sarif:secret
```

If you send two outputs of the same tool in the same category (for example `trivy fs` and `trivy image`, both `sca`), give
each one a stream so they never close each other's findings: `trivy-container.sarif:sca:container`.

Pull request runs are accepted and recorded but do not change the official findings.

## Versions

`@v2` follows the latest 2.x release, and every release pins the scanner image by digest. `@v1` keeps working unchanged.

## Requirements

- Linux runners with Docker (the action runs the scanner image with `docker run`, as the runner user). GitHub-hosted `ubuntu-*` runners have it.
- Outbound access to your SecurityFlow URL and to `ghcr.io`. Trivy downloads its vulnerability database on each run.

## License

Apache-2.0
