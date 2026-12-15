# Release

## Application

`main` is released with [semantic-release](https://semantic-release.gitbook.io/) driven
by conventional commits (`.releaserc.yml`): `fix:` bumps patch, `feat:` bumps minor,
`BREAKING CHANGE:`/`!` bumps major. On each release the pipeline
(`.github/workflows/release.yml`):

1. Runs the race-enabled test suite.
2. Tags `v<version>`, generates `CHANGELOG.md`, and creates the GitHub release.
3. Builds and pushes a multi-arch (`linux/amd64`, `linux/arm64`) image to
   `ghcr.io/mkutlak/kargo-argocd-observer` with semver tags, build provenance, and an
   SBOM attestation.

Commits touching only `*.md`, `docs/**`, `charts/**`, `.claude/**`, `.github/**`, or
`tools/release/**` do not trigger an application release. In particular,
`fix(chart)`/`feat(chart)` commits never release the app; a chart change is published
only when `version` in `charts/kargo-argocd-observer/Chart.yaml` is bumped (see below).

semantic-release and its plugins are installed with `npm ci --ignore-scripts` from
`tools/release/package-lock.json`, so every package in the tree is pinned by version
and integrity hash. To change a version, edit `tools/release/package.json` and run
`npm install --package-lock-only --ignore-scripts` in that directory; commit both files.

`package.json` replaces `@semantic-release/npm` through `overrides` with an alias to
`@semantic-release/error`. semantic-release depends on that plugin, but `.releaserc.yml`
does not use it, and it is the only package that needs the npm CLI. The CLI ships its
own copies of `tar`, `glob` and `minimatch`, which cannot be updated separately, and
brings about 170 packages into the tree. Remove the override before adding the npm
plugin to `.releaserc.yml`.

semantic-release creates the tag and GitHub release before the image is built. If
`build-image` fails, use "Re-run failed jobs" on that run: a fresh dispatch finds nothing
left to release and skips the build.

## Helm chart

The chart is versioned independently via `charts/kargo-argocd-observer/Chart.yaml`.
When a push to `main` touches `charts/**`, the chart workflow
(`.github/workflows/release-chart.yml`):

1. Reads `.version` from `Chart.yaml` and skips if the `helm-v<version>` tag already
   exists — so releasing a new chart version means bumping `version:` in `Chart.yaml`.
2. Packages the chart and pushes it as an OCI artifact to
   `oci://ghcr.io/mkutlak/charts/kargo-argocd-observer`.
3. Tags the commit `helm-v<version>`.

Bump the chart's `appVersion` when a new application release should become the chart's
default image tag.
