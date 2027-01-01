# ClipRename Desktop Public (Agent Hub)

This file is the universal starting point for every AI coding agent (Claude Code, Codex, Antigravity, Cursor, GitHub Copilot) and human contributor working in `trysky1/Cliprename-desktop-public`.

## Critical Rule: This Repository Is Public

Every file, commit message, pull request, workflow file, and GitHub Actions run log in this repository is publicly readable on GitHub.

NEVER include any of the following in files, commits, PR descriptions, or workflow output:

- Private application source code, internal architecture details, or proprietary configs
- Credentials, API keys, personal access tokens, signing keys, or secret values
- Private email addresses or personal contact details
- Local machine file paths or workstation directories
- Internal security audit findings, exploit details, or unpublished vulnerability reports

## How All 3 ClipRename Repositories Fit Together

ClipRename spans three repositories. Before starting work that crosses product, website, or release boundaries, read `AGENTS.md` (and `docs/START-HERE.md` / `docs/REPO-MAP.md` in the private repos) in each relevant repository so everything stays aligned.

| Repository | Visibility | Role |
|---|---|---|
| `trysky1/Cliprename-desktop-public` (this repo) | **Public** | Official download storefront, GitHub Releases feed, and GitHub Actions build/release runners. Holds **no** application source code. |
| `trysky1/cliprename-desktop` | Private | Electron desktop application source code, automated tests, and desktop docs (`AGENTS.md`, `CLAUDE.md`, `docs/START-HERE.md`, `docs/REPO-MAP.md`, `docs/LEARNING-LOG.md`). |
| `trysky1/cliprename` | Private | Marketing website (`cliprename.com`) and backend (`AGENTS.md`, `CLAUDE.md`, `docs/START-HERE.md`, `docs/REPO-MAP.md`, `docs/LEARNING-LOG.md`). |

### Current Release Channels

- **Public stable release:** whatever `/releases/latest` returns (also what the website and the in-app stable updates serve). No version number is written here, so this file cannot go out of date.
- **Dev build stream:** `X.Y.Z-dev.N`, where `X.Y.Z` is the next patch after the `package.json` version of the commit being built (built as hidden drafts or private prereleases for internal testing, never exposed on `/releases/latest`).

## Repository Layout

- `README.md`: Public download page, install guidance for Windows and macOS, privacy overview, and support links.
- `LICENSE`: Proprietary license governing distributed ClipRename Desktop installers.
- `SECURITY.md`: Public vulnerability reporting policy.
- `AGENTS.md` and `CLAUDE.md`: Universal agent instructions and repository guardrails.
- `.github/workflows/`: Automated build, release, promotion, pruning, mirroring, and diagnostic workflows.
- `.github/ISSUE_TEMPLATE/bug_report.md`: Public bug report form.
- `.github/PULL_REQUEST_TEMPLATE.md`: Checklist for pull requests targeting `main`.

## Release and Build Workflows

Application source code is never committed here. Build workflows check out an exact 40-character commit SHA from `trysky1/cliprename-desktop` onto ephemeral GitHub-hosted runners using a scoped read-only token, run typecheck, unit tests, and packaged runtime checks, and upload only the compiled installers and updater feeds.

| Workflow | File | Trigger | What it does |
|---|---|---|---|
| Build installers | `.github/workflows/build.yml` | Manual (`workflow_dispatch`) | Validates `source_sha` and `release_tag`, builds Windows + macOS (Apple Silicon and Intel) installers, merges `latest-mac.yml`, verifies all 9 required assets, and leaves a draft unless `publish=true`. |
| Promote a test build to stable | `.github/workflows/promote-release.yml` | Manual (`workflow_dispatch`) | Verifies all 9 required assets on an existing `vX.Y.Z` release and promotes it to stable (`--draft=false --prerelease=false --latest`) without rebuilding. |
| Dev build | `.github/workflows/dev-build.yml` | Manual (`workflow_dispatch`) | Builds `X.Y.Z-dev.N` installers from a pinned private commit SHA into a private prerelease (when `DEV_RELEASE_TOKEN` is configured) or a hidden draft here, then prunes older dev drafts. |
| Prune old releases | `.github/workflows/prune-releases.yml` | After `Build installers` or manual | Keeps only the newest stable release (and a newer prerelease if one exists) so outdated builds cannot be downloaded. Defaults to `dry_run=true` on manual runs. |
| Mirror downloads to R2 | `.github/workflows/mirror-downloads.yml` | After `Build installers` / `Promote`, release publish/edit, or manual | Copies the current `/releases/latest` installers and `-latest-` aliases to Cloudflare R2 (`dl.cliprename.com`) when the `R2_*` secrets are configured; exits cleanly otherwise. |
| Delete draft release | `.github/workflows/delete-draft.yml` | Manual (`workflow_dispatch`) | Safely deletes a validated draft release tag only; refuses to delete any published release or prerelease. |
| Probe ffmpeg mpegts | `.github/workflows/ffmpeg-probe.yml` | Manual (`workflow_dispatch`) | One-shot diagnostic verifying `ffmpeg-static` mpegts handling across OS runners. |

### Safe Release Flow

1. Run `Build installers` with a tested 40-character `source_sha` and `vX.Y.Z` tag, keeping `publish=false` (draft) or `prerelease=true` for smoke testing.
2. Smoke-test the downloaded installers on real machines.
3. Run `Promote a test build to stable` with the tested tag so the exact verified bytes go live as `/releases/latest`.
4. `Prune old releases` and `Mirror downloads to R2` run automatically after successful completion.

## Non-Negotiable Guardrails

1. **Branch and PR only:** NEVER push directly to `main`, and NEVER merge a pull request without explicit approval from the owner.
2. **No unapproved releases or workflow runs:** NEVER trigger any release, dev-build, promote, prune, or delete-draft workflow, and NEVER create, edit, publish, or delete GitHub Releases unless the owner explicitly instructs you to do so.
3. **Public-repo hygiene:** NEVER commit private source code, credentials, private emails, local file paths, or internal security details.
4. **Workflow security standards:**
   - Keep top-level `permissions: contents: read`; grant `contents: write` only at the job level for jobs that create, edit, upload, or delete releases.
   - Pass all `inputs.*`, `matrix.*`, and dynamic step outputs through `env:`; never interpolate them directly inside `run:` shell scripts.
   - Validate commit SHAs (`^[0-9a-f]{40}$`) and release tags before passing them to `gh` or shell file commands.
   - Pin third-party actions (`actions/checkout`, `actions/setup-node`, etc.) to full 40-character commit SHAs and keep `persist-credentials: false` on every checkout step.
   - Scope release and storage tokens (`GH_TOKEN`, `DEV_RELEASE_TOKEN`, `R2_*`) only to the individual upload/publish steps that need them, never job-wide across `npm ci` or build steps.
   - Never add `pull_request_target` workflows that check out untrusted PR code.
5. **Writing style:** Never use em dashes or en dashes in documentation, workflow summaries, or PR text.

## Verification Checklist Before Opening a PR

1. Parse every `.github/workflows/*.yml` file with a YAML parser (`python3 -c` with `yaml.safe_load` or Node YAML parser) to confirm valid syntax.
2. Review the full `git diff` to confirm zero secrets, zero private emails, zero local paths, and zero em/en dashes.
3. Confirm no existing release workflow behavior (`Build installers`, `Promote a test build to stable`, `Dev build`, `Prune old releases`, `Mirror downloads to R2`, `Delete draft release`) is broken.

## Agent Handoff Protocol

- Update `AGENTS.md` in the same PR whenever you add, remove, or change a workflow, release rule, or repository file role.
- Keep cross-repo references (the release channels and the 3-repo structure) consistent with `trysky1/cliprename-desktop` and `trysky1/cliprename`.
- When coordinating a release or workflow change that affects the desktop app, record the change in the private desktop repository's `docs/LEARNING-LOG.md` (keeping internal details in the private repo only).
