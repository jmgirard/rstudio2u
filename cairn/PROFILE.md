# Profile

## Verify

Run by `/milestone-implement` (per task) and `/hotfix` (gate-lite). The hard
gate is lint + build; scanning is recommended-but-optional:
- After Dockerfile or build-context changes, before a task is checked off:
  `hadolint Dockerfile` clean and `docker build` succeeds.
- Recommended-but-optional (not a hard gate): a vulnerability scan
  (`trivy image` / `grype`) with no new high/critical findings, and a
  `container-structure-test` run when a structure spec exists.
- `/hotfix` gate-lite: `hadolint` clean + `docker build` succeeds; run the scan
  / structure test only if the repo already wires one.

Toolchain checks `/milestone-review` runs *in addition to* the universal
cairn-file checks (`cairn_validate`, coverage completeness, `cairn_impact`):
- `docker build` succeeds from a clean context and `hadolint Dockerfile` reports
  no violations.
- The base image is pinned (a digest `@sha256:…` or explicit version tag, never
  a bare `latest`) so the build is reproducible.
- No secrets are baked into layers (no credentials/tokens in `ENV`/`COPY`);
  build-time secrets use BuildKit `--secret` mounts (which never persist in the
  image), never `--build-arg` (visible in `docker history`) or committed files.
- A `.dockerignore` is present and excludes build-context noise (`.git`, local
  caches) — stray context is drift.
- The `## changelog` slot declares none as a file: the milestone's user-visible
  changes are stated in its archive summary so the next release's notes can be
  drafted from it (no milestone numbers in user-facing text).

## Changelog

The repo's changelog file, read by `/hotfix`, the release-walk, and the
consistency-gate: **none** as a file. Release notes live in the GitHub release
body of each `v<major>.<minor>.<patch>` tag, equal to the tag message (D-005).

## Release

Followed by `/cairn-release` — a container-registry release (never self-pushes):
- Version decision (patch/minor/major) from the milestone's user-visible
  changes under D-005: major = the environment changes under users; minor =
  something added or upgraded; patch = a fix. Docs, refactors, and rebuilds
  (R/RStudio/Pandoc/Quarto bumps included) get no release.
- Release notes: drafted from the milestone's user-visible changes into a
  notes file that becomes the annotated tag message and, unchanged, the
  GitHub release body. No file in the repo is edited for a release.
- Full local verification: `hadolint` clean and `docker build` succeeds; scan /
  structure test if wired. No local build or push. If a merge to main touches the
  Dockerfile, `scripts/`, the smoke test, the ci-failure script, or `docker.yml`,
  CI builds and pushes `jmgirard/rstudio2u` (both arches). Else the weekly run does.
- Handoff (user runs, on the merged commit): `git tag -a --cleanup=verbatim
  v<version> <commit> -F <notes>` (verbatim keeps Markdown `#` headings),
  `git push origin v<version>`, `gh release create v<version> --title
  v<version> --notes-file <notes> --latest`. cairn pushes nothing.
