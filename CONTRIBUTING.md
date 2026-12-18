# Contributing

Thanks for helping improve search-mcp.

## Before you open a PR

1. Run `npm run typecheck` and `npm test`. Typecheck is two projects: Workers
   (`tsc --noEmit`) and scripts tests (`tsc --noEmit -p tsconfig.scripts.json`).
2. Keep changes focused; match existing style (TypeScript strict, vanilla JS for the widget, no build step).
3. No em-dashes or en-dashes in prose (use commas, semicolons, or parentheses).
4. No secrets in the diff (tokens, real `wrangler.toml` / `wrangler.mcp.toml`, R2 keys,
   live `targets.json`). `wrangler.rockenhaus.toml` is intentionally committed.

## What fits

- Fixes and tests for the MCP Worker, query Worker, or sync pipeline
- Ingest remapping for additional text-like extensions AI Search skips
- Documentation and deploy ergonomics
- Dependency updates that keep `npm ci` green (watch wrangler / workers-types peer alignment)

## What is unlikely to merge

- Framework migrations or a frontend build step for the ask widget
- Replacement of Cloudflare AI Search / R2 / Workers with non-Cloudflare alternatives
- Features that expand scope without a clear, general-purpose use case

## Maintainers: release (Workers + npm)

1. Bump `version` in `package.json` and update `CHANGELOG.md` on a release PR; merge to `main`.
2. Tag `vX.Y.Z` matching package.json and push the tag -- that deploys the three production
   Workers (public, MCP, rockenhaus). See `CLAUDE.md`.
3. Create a **GitHub Release** for the same tag (`gh release create vX.Y.Z ...`). Publishing
   the Release runs [publish-npm.yml](.github/workflows/publish-npm.yml) (org secret `NPM_TOKEN`).

## Pull requests

See the PR template checklist. Maintainers cut releases; do not bump version or CHANGELOG unless asked.

### Merging

- `main` merges through a GitHub merge queue (squash). When your PR is approved and green,
  use "Merge when ready" (add it to the queue).
- Do not rebase or update an approved PR just to bring it up to date. The queue tests it on
  the latest `main`.
- The required checks (`ci` and `coverage`) run twice: on the PR, and on the queue's merge
  group. If a merge group fails, it leaves the queue and `main` does not change.
- The required checks also include `codeql-gate / gate`, which reads the CodeQL analysis of the exact commit being merged (the pull request merge commit, or the merge queue group commit).
- An approval is required at the PR's head. A push after approval needs a new approval.

## Sign your work

Sign off commits with `git commit -s` ([Developer Certificate of Origin](https://developercertificate.org/)).

## License

Contributions are licensed under AGPL-3.0-only, same as the project.
