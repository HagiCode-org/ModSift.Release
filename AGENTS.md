# AGENTS.md

Guidance for AI coding agents working on ModSift.Release, the public download mirror for ModSift builds. It holds the readmes, the license and the sync workflow. Release downloads are attached to GitHub releases, not committed. It holds no application code.

## Workflow

This repository follows the `local-hub-source` form. `origin` is the NAS Gitea copy, and `github` is this GitHub repository (`HagiCode-org/ModSift.Release`). Commit on `main` and run `git push origin main`; the `sync-main` workflow in `.gitea/workflows/` then fast-forwards GitHub's `main`. Do not push to the `github` remote yourself, and do not force-push.

Commit messages use Conventional Commits. Most existing commits end with a `Co-Authored-By: Hagicode <noreply@hagicode.com>` trailer; keep it on new commits.

## What lives here

- `README.md` (English) and `README_cn.md` (Chinese). Keep the two in step when you change either one.
- `LICENSE`: ModSift's proprietary license, all rights reserved. Do not relicense or reword it without the owner's decision.
- `.gitea/workflows/sync-main.yml`: keeps GitHub's `main` equal to this repository's `main` on the NAS. Fast-forward only, no force. Do not edit it without the owner's decision.
- `.hagicode/project.yaml`: declares the `local-hub-source` workflow form for the `hagicode-extend` skill kit, as described under Workflow.
- Release downloads. These are not committed here. The `sync-public-release` job of `ModSift/.github/workflows/build.yml` copies them from the matching ModSift tag build, using the `GH_PAT` secret (exposed to the job as `MIRROR_TOKEN`).

## Rules

- **Do not upload release files by hand** unless the owner asks. The mirror release follows the CI copy.
- **Draft state.** The source release is published by the scheduled `release-publish-scheduled.yml` in ModSift (daily, America/Los_Angeles). The mirror release stays a draft while the source release is a draft, and `sync-public-release` publishes it once the source is published.
- **Keep the download list accurate.** The list in the readmes must match the files that ModSift's build workflow checks for every release (AppImage, Linux zip and tar.gz, Windows zip, Setup and portable `.exe`, unsigned `.msix`). If a package type is added or removed there, update both readmes.
- **No application code.** The application is developed in the private ModSift repository.
- **Factual wording.** A rule match is not a verdict that a mod is malicious. Keep that sentence in the readmes.
