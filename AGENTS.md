# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository manages a Terraform network mirror, served at `https://hashicorp-mirror.cloudarmor.io`. It holds the pinned Terraform providers and the HashiCorp and Terragrunt tool downloads that the mirror serves. The README describes how to use the mirror.

It is not a Terraform module and has no deployable Terraform of its own. `providers/versions.tf` only lists the providers to mirror. GitHub Actions builds the mirror and syncs it to an S3 bucket.

### What not to run

The `build` workflow writes to a real S3 bucket and a CloudFront distribution when it runs outside a pull request. The `release` workflow creates a GitHub release. A person starts them, or they run on a push to `main`. Don't run their commands (`aws s3 cp`, `aws s3 sync`, `aws cloudfront create-invalidation`) locally.

### Checks you can run

- `make lint`, the tardigrade-ci lint targets.
- `make terraform/download`, `make packer/download`, `make packer-plugins/download`, `make terragrunt/download`, and `make download-all` download release binaries into `.mirror/repo/` (ignored by git). They make network requests and need `jq`. They don't touch AWS.

### Files

- `providers/versions.tf` — the providers and versions that go into the mirror
- `Dockerfile.tools` — pins the Packer and Terraform versions for Dependabot; the `Makefile` reads the versions from it
- `.github/workflows/dependabot_hack.yml` — pins the Terragrunt and Packer plugin versions for Dependabot; the `Makefile` reads the versions from it. It only triggers on pushes to the branch `never-trigger-this-dependabot-hack-workflow`.
- `Makefile` — adds the `*/download` targets and `download-all`, and includes tardigrade-ci
- `Dockerfile` — pins the tardigrade-ci version only

### Testing

There are no tests. Run `make lint`. The mirror build, including `terraform init` against the new local mirror, runs only in `.github/workflows/build.yml`.

### CI/CD

- `lint.yml` runs on every pull request. It calls the reusable `lint.yml` in `plus3it/actions-workflows`.
- `build.yml` (job `build-mirror`) runs on `workflow_dispatch`, on pull requests to `main` that change `Dockerfile.tools`, `.github/workflows/build.yml`, `.github/workflows/dependabot_hack.yml`, or `providers/versions.tf`, and when a release is released. It runs `make download-all`, installs Terraform, runs `terraform providers mirror` for `linux_amd64`, `linux_arm64`, `windows_amd64`, and `darwin_amd64`, and checks the mirror with `terraform init`. Outside a pull request it also assumes an AWS role, syncs the tools and mirror to the S3 bucket, and invalidates the CloudFront cache.
- `release.yml` runs on `workflow_dispatch` and on a push to `main` that changes `Dockerfile.tools`, `.github/workflows/dependabot_hack.yml`, or `providers/versions.tf`. See Releases.
- `dependabot_hack.yml` only triggers on pushes to the branch `never-trigger-this-dependabot-hack-workflow`; it exists so Dependabot can update the versions listed in it.
- `.mergify.yml` approves Dependabot pull requests when `build-mirror` succeeds, or when they change none of `Dockerfile.tools`, `build.yml`, `dependabot_hack.yml`, or `providers/`. It merges approved Dependabot pull requests.

### Releases

This repository does not use `.bumpversion.cfg`. Skip the version-bump steps in "Before you finish", including `make bumpversion/*` and the comparison link.

`release.yml` creates a GitHub release and tag named `release/<commit sha>` on each qualifying push to `main`, with generated release notes. Publishing the release triggers `build.yml`. `CHANGELOG.md` has only a `1.0.0` entry, so don't add entries to it.
