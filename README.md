# OpenOrbitNova Shared GitHub Workflows

Centralized reusable GitHub Actions workflows (`workflow_call`) shared across all OpenOrbitNova services.

## Workflows

- **`.github/workflows/reusable-pr-checks.yml`**
  - Enforces branch promotion flow (`Development`/`Development-*` → `Release`/`Release-*`, `Release` → `master`).
  - Runs `Test & Build` on PRs targeting `Release`, `Release-*`, or `master` (skipped on `Development` PRs).
- **`.github/workflows/reusable-release-uat.yml`**
  - Runs tests & build, builds and pushes multi-arch Docker images to `ghcr.io/<owner>/<repo>:uat`, triggers Coolify via `POST`, and polls until the container is healthy (`finished`).
