# CLAUDE.md

Read [AGENTS.md](AGENTS.md) first. It is the canonical guide for all AI agents working in `trysky1/Cliprename-desktop-public`.

## Quick Summary

- **Public repository only:** Hosts the ClipRename Desktop download storefront, GitHub Releases feed (stable releases and hidden dev drafts), and GitHub Actions build runners. Application source lives privately in `trysky1/cliprename-desktop` and the website lives privately in `trysky1/cliprename`.
- **Never commit private data:** No source code, credentials, tokens, private emails, local file paths, or internal security findings.
- **Branch and PR only:** Never push directly to `main` and never merge PRs without explicit owner approval.
- **Never trigger releases:** Do not run build, dev-build, promote, prune, or delete-draft workflows, and do not publish or edit releases unless the owner explicitly asks.
- **Workflow safety:** Keep top-level `permissions: contents: read`, pass dynamic inputs/outputs via `env:`, pin actions to commit SHAs, keep `persist-credentials: false`, validate YAML syntax before opening a PR, and never use em dashes or en dashes.
- **Cross-repo check:** Check `AGENTS.md` across all three ClipRename repositories (`Cliprename-desktop-public`, `cliprename-desktop`, `cliprename`) when work spans repos, and keep `AGENTS.md` up to date if workflows or rules change here.
