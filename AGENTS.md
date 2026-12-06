# AGENTS.md

Guidance for AI coding agents working on ModSift.Release, the public download mirror for ModSift builds. It holds the readmes, the license and the release downloads. It holds no application code.

## Workflow

This repository follows the `public-source` form. `origin` is this GitHub repository (`HagiCode-org/ModSift.Release`), and people read it directly. Commit and push to `origin main`.

Commit messages use Conventional Commits. The existing commits end with a `Co-Authored-By: Hagicode <noreply@hagicode.com>` trailer; keep it.

## What lives here

- `README.md` (English) and `README_cn.md` (Chinese). Keep the two in step when you change either one.
- `LICENSE`: ModSift's proprietary license, all rights reserved. Do not relicense or reword it without the owner's decision.
- Release downloads. These are not committed here. The `sync-public-release` job of `ModSift/.github/workflows/build.yml` copies them from the matching ModSift tag build, with the `MIRROR_TOKEN` secret.

## Rules

- **Do not upload release files by hand** unless the owner asks. The mirror release follows the CI copy.
- **Draft state.** The mirror release stays a draft while the source release is a draft. Both are published by hand.
- **Keep the download list accurate.** The list in the readmes must match the files that ModSift's build workflow checks for every release (AppImage, Linux zip and tar.gz, Windows zip, Setup and portable `.exe`, unsigned `.msix`). If a package type is added or removed there, update both readmes.
- **No application code.** The application is developed in the private ModSift repository.
- **Factual wording.** A rule match is not a verdict that a mod is malicious. Keep that sentence in the readmes.
