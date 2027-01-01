## Summary

<!-- Explain what changed in 1 to 3 plain sentences. -->

## Public-Repo Safety Checklist

- [ ] Targets `main` via PR (no direct pushes to `main`)
- [ ] Contains NO private source code, credentials, API keys, tokens, or secrets
- [ ] Contains NO private email addresses or local machine paths
- [ ] Contains NO internal security audit findings or exploit details

## Workflow Verification (if `.github/workflows/` changed)

- [ ] Parsed every modified workflow file with a YAML parser (valid syntax)
- [ ] Top-level `permissions: contents: read` kept (write scoped only to jobs that mutate releases)
- [ ] All `inputs.*`, `matrix.*`, and dynamic step outputs passed through `env:` (no direct interpolation in `run:`)
- [ ] Checkout steps set `persist-credentials: false` and third-party actions are pinned to commit SHAs
- [ ] Release and storage tokens scoped only to upload/publish steps (not exposed to `npm ci` or build scripts)
- [ ] No release workflow was triggered and no GitHub Release was created, edited, or published

## Docs and Style

- [ ] `AGENTS.md` updated if workflows, release rules, or repo structure changed
- [ ] No em dashes or en dashes in docs, workflow summaries, or PR text
