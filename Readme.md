# Trivy Demo: Container Vulnerability Scanning in GitHub Actions

A small DevSecOps project that adds automated security scanning to a CI pipeline. Every push builds a Docker image, scans it with [Trivy](https://github.com/aquasecurity/trivy), and **fails the build if HIGH or CRITICAL vulnerabilities are found**.

![CI](https://github.com/Sharvilwange/trivy-demo/actions/workflows/trivy.yml/badge.svg)

## Why this project

Docker images bundle an operating system and many packages, and some of them contain publicly known security flaws (CVEs). Catching these during CI, before an image is deployed, is a core "shift-left security" practice.

## How it works

```
Push / PR  ->  Build Docker image  ->  Trivy scan (JSON report)
                                              |
                                              v
                                   Summarize severities (jq)
                                              |
                                              v
                              Trivy --exit-code 1 on HIGH/CRITICAL
                                   |                     |
                                 found                 none
                                   |                     |
                              Build FAILS           Build PASSES
```

| Step | What it does |
|------|--------------|
| 1. Build image | `docker build` tags the image with the commit SHA |
| 2. Scan | `trivy image` writes a JSON report for HIGH and CRITICAL issues |
| 3. Parse | `jq` counts findings per severity level |
| 4. Upload | The JSON report is saved as a workflow artifact |
| 5. Gate | `trivy image --exit-code 1` returns a non-zero code, which aborts the pipeline |

## Project structure

```
trivy-demo/
├── .github/
│   └── workflows/
│       └── trivy.yml     # CI workflow with Trivy scan
├── Dockerfile            # Image being scanned
├── app.py                # Sample app
└── README.md
```

## Workflow summary

File: `.github/workflows/trivy.yml`

- **Triggers:** push to `main`, and pull requests
- **Severity filter:** `HIGH,CRITICAL`
- **`--ignore-unfixed`:** skips vulnerabilities that have no patch available yet
- **Report:** `trivy-report.json`, downloadable from the run's Artifacts section

## Running locally

Prerequisites: Docker and Trivy.

```bash
# Install Trivy (macOS)
brew install trivy

# Install Trivy (Linux)
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Build and scan
docker build -t trivy-demo .
trivy image --severity HIGH,CRITICAL --ignore-unfixed trivy-demo

# Check the exit code (1 = issues found)
trivy image --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed trivy-demo
echo $?
```

## Demo: vulnerable vs. fixed image

| Run | Base image | Result |
|-----|-----------|--------|
| #1 | `python:3.7` (old, end-of-life) | Fails: many HIGH/CRITICAL CVEs |
| #2 | `python:3.12-slim` / `python:3.12-alpine` | Fewer findings; passes when none remain |

To reproduce:

1. Set `FROM python:3.7` in the `Dockerfile`, then commit and push. The pipeline fails.
2. Change it to `FROM python:3.12-alpine`, then commit and push. The pipeline should pass.

## Reading the results

1. Open the **Actions** tab and select a run.
2. Open the `build-and-scan` job.
3. Expand **Summarize severities** to see the CRITICAL and HIGH counts.
4. Expand **Fail build on HIGH/CRITICAL** to see the full vulnerability table (package, CVE ID, installed version, fixed version).

## Customizing

| Goal | Change |
|------|--------|
| Fail only on critical issues | `--severity CRITICAL` |
| Include MEDIUM findings | `--severity MEDIUM,HIGH,CRITICAL` |
| Stricter scan (include unpatched) | Remove `--ignore-unfixed` |
| Suppress a known false positive | Add the CVE ID to a `.trivyignore` file |

## Troubleshooting

- **Workflow doesn't start:** confirm the file is at `.github/workflows/trivy.yml` and you pushed to `main`.
- **Still failing after changing the base image:** read the table in the failing step, then upgrade the named package or add `RUN apk update && apk upgrade --no-cache` (Alpine) to the Dockerfile.
- **Push rejected for workflow files:** your token needs the `workflow` scope.

## Tech stack

GitHub Actions, Docker, Trivy, jq, Python (sample app)

## License

MIT

## Author

Sharvil Wange ([@Sharvilwange](https://github.com/Sharvilwange))
