# ci-workflows

Centralized, reusable GitHub Actions workflows and shared Renovate preset for `mathiaspl20` repositories.

Designed for **GitHub Free tier** where repositories start **private** and may become **public** later:
- **Keep this repository public** so both private and future public repositories can call its reusable workflows (GitHub blocks public repos from calling workflows in private repos).
- **Private-safe by default:** stays within the 2,000 min/month Linux compute pool and 500 MB artifact quota, and runs Trivy + Gitleaks + Syft without failing on GHAS-only steps.
- **Auto-upgrades when flipped public:** automatically enables CodeQL, SARIF Security tab uploads, and Sigstore attestations (`actions/attest@v4`) as soon as `github.event.repository.visibility == 'public'`.

---

## Included Reusable Workflows

| Workflow | Permissions | Purpose |
|---|---|---|
| `.github/workflows/reusable-security.yml` | `contents: read`, `security-events: write`, `actions: read` | Gitleaks secret scan + Trivy FS scan (job summary + conditional SARIF) + conditional CodeQL. |
| `.github/workflows/reusable-node-ext-ci.yml` | `contents: read` | Node/extension PR & push verification (`npm ci`, `npm audit`, checks, package, optional forbidden-API guard). |
| `.github/workflows/reusable-node-ext-release.yml` | `contents: write`, `id-token: write`, `attestations: write` | SemVer tag release (`v*.*.*`), tag-vs-`package.json` check, SPDX SBOM (optional CycloneDX), uniform `SHA256SUMS`, GitHub Release, and conditional Sigstore attestations. |
| `.github/workflows/reusable-docker-ci.yml` | `contents: read`, `security-events: write` | Single-arch (`linux/amd64`) local build + Trivy image scan (no registry push, saves private minutes). |
| `.github/workflows/reusable-docker-release.yml` | `contents: write`, `packages: write`, `security-events: write`, `id-token: write`, `attestations: write` | Multi-arch (`amd64` + `arm64`) GHCR push with BuildKit `sbom: true` + `provenance: mode=max`, SemVer + `sha-<short>` tags, Trivy image scan, Syft SPDX SBOM (optional CycloneDX), `SHA256SUMS`, and GitHub Release with immutable digest. |

---

## Initial Setup

1. Create a **public** GitHub repository named `mathiaspl20/ci-workflows` and push this folder to `main`.
2. Tag your first stable version (e.g. `git tag -a v1.0.0 -m "Initial reusable workflows" && git push origin v1.0.0`) and optionally maintain a moving `v1` tag—or reference `@main` until settled.
3. Install the **Renovate GitHub App** on your personal account (free for private & public repos; runs on Mend's infra and uses **0** of your private Actions minutes).
   - Renovate will automatically open a PR on this repo to pin every GitHub Action to its full 40-character commit SHA (`helpers:pinGitHubActionDigests`) and keep them updated weekly.
4. Set your GitHub Actions billing spending limit to **$0** under *GitHub Settings → Billing & plans* so private compute never incurs overages.
5. In each project repo, copy `examples/renovate.json` to `renovate.json` and the matching caller workflow(s) from `examples/` into `.github/workflows/`.

---

## Project Mapping

| Archetype | Projects | Callers to Use |
|---|---|---|
| Browser Extensions (Node 22) | `basic-auth-autofill`, `NuPage`, `familiar-history` | `node-ext-ci.yml` + `node-ext-release.yml` |
| Containerized Apps (GHCR) | `janus-anonymizer`, `e621-downloader`, `ToyTradingBot`, `cert-toolkit`, `OrgEngine`, `NuPage` (Docker) | `docker-ci.yml` + `docker-release.yml` |
| Other Repos (Python / Rust / Gradle / Scripts) | `crowdsec-tui`, `grid-star`, `SemantEx`, `VideoCode`, `oncall-alerter-app`, `filebarf` | `security-caller.yml` + project-specific test/build job |

---

## Pre-Flight Checklist Before Flipping Any Repo Public

1. **Full-history secret scan:** run `gitleaks detect --source .` locally across all branches and commits; rotate and rewrite history if any secret or `.env` credential ever leaked.
2. **Remove committed generated artifacts:** e.g. delete tracked `bom.json` snapshots once CI generates SBOMs at release time.
3. **Flip repository visibility to Public**, then enable:
   - *Settings → Code security*: Dependency Graph, Dependabot alerts & security updates, Secret scanning + Push protection.
   - Branch protection on `main`.
4. **Update GHCR package visibility** (independent from repo visibility) if you want public `docker pull`.
5. Trigger `CI` / `Security` once to confirm CodeQL and SARIF uploads appear in the Security tab.
