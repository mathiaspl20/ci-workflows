# ci-workflows

Reusable GitHub Actions workflows and shared Renovate preset.

## Workflows

| Workflow | Permissions | Description |
|---|---|---|
| `.github/workflows/reusable-security.yml` | `contents: read`, `security-events: write`, `actions: read` | Secret scanning (Gitleaks), filesystem vulnerability/misconfig scanning (Trivy), and conditional CodeQL & SARIF uploads on public repositories. |
| `.github/workflows/reusable-node-ext-ci.yml` | `contents: read` | Read-only CI for Node.js apps and browser extensions (`npm ci`, `npm audit`, checks/tests, packaging, optional forbidden-API bundle check). |
| `.github/workflows/reusable-node-ext-release.yml` | `contents: write`, `id-token: write`, `attestations: write` | Strict SemVer (`vX.Y.Z[-prerelease][+build]`) release pipeline with `package.json` version check, SPDX SBOM (optional CycloneDX), `SHA256SUMS`, GitHub Release publishing, and conditional Sigstore attestations on public repositories. |
| `.github/workflows/reusable-docker-ci.yml` | `contents: read`, `security-events: write` | Single-arch (`linux/amd64`) local Docker build and Trivy image scan without pushing to a registry. |
| `.github/workflows/reusable-docker-release.yml` | `contents: write`, `packages: write`, `security-events: write`, `id-token: write`, `attestations: write` | Multi-arch (`linux/amd64,linux/arm64`) GHCR release pipeline with strict SemVer validation, BuildKit SBOM & provenance attestations, Trivy image scan, Syft SPDX SBOM (optional CycloneDX), `SHA256SUMS`, and GitHub Release publishing with immutable image digest. |
| `.github/workflows/reusable-android-ci.yml` | `contents: read` | Read-only Android/Gradle CI (JDK setup, Gradle caching, unit tests & debug APK build). |

## Usage

Caller templates live in [`examples/`](./examples):

- `examples/security-caller.yml` — standalone security baseline
- `examples/node-ext-ci.yml` / `examples/node-ext-release.yml` — Node.js apps & browser extensions
- `examples/docker-ci.yml` / `examples/docker-release.yml` — containerized apps (GHCR)
- `examples/android-ci.yml` — Android / Gradle apps
- `examples/renovate.json` — minimal Renovate config extending `default.json`

## Design Notes

- **Visibility-aware:** Works on both private and public GitHub repositories without failing on GitHub Advanced Security-only endpoints. CodeQL, SARIF Security tab uploads, and Sigstore attestations (`actions/attest`) activate automatically when `github.event.repository.visibility == 'public'`.
- **SHA-pinned actions:** Third-party actions are pinned to full 40-character commit SHAs and kept current via Renovate (`default.json`).
- **Strict SemVer releases:** Release workflows validate tags against `vX.Y.Z[-prerelease][+build]` and suppress moving major image tags for `v0.x` releases.
- **Least privilege:** Pull-request CI jobs run with `contents: read` only; write permissions are isolated to tag-triggered release workflows.
