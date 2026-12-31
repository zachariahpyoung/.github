# Shared GitHub Actions Workflows (`zachariahpyoung/.github`)

Central, generic reusable workflows shared across repositories (no secrets, project IDs, or private URLs stored here).

## Workflows
- `.github/workflows/reusable-require-issue.yml` — Requires PRs to reference a GitHub Issue (`Fixes #<N>`, `Closes #<N>`, or `Resolves #<N>`).
- `.github/workflows/reusable-node-ci.yml` — Node.js CI (`npm ci`, `tsc --noEmit`, `npm run lint`, `npm test`, optional `npm run build`).
- `.github/workflows/reusable-cloud-run-deploy.yml` — WIF auth, Buildx image build/push (`provenance: false`, `sbom: false`), Cloud Run canary deploy (`--no-traffic --tag=canary`), JSON `CANARY_URL` smoke checks, traffic shift to 100%, optional Firebase Hosting/rules deploy, and `:latest` promotion.

> **Note:** GitHub requires the `on:` trigger block (`workflow_run`, `paths-ignore`) to live inside each repo's caller workflow. Everything inside the jobs is centrally managed here.
