# CLAUDE.md — mcp-marketplace

This repo is a **Claude Code marketplace catalog**: a single
`.claude-plugin/marketplace.json` that indexes Chris Hall's MCP servers, each
referenced by its own GitHub source repo. It contains no application code.

## Conventions

- **`.claude-plugin/marketplace.json` is generated, not hand-edited.** It is
  produced by `scripts/regen.py`, which lists the `chrischall` GitHub repos
  (**public repos only** — the catalog is public, so private repos are skipped
  and never read unless named in `PRIVATE_ALLOWLIST`, which ships empty;
  archived skipped; forks only via `INCLUDE_FORKS`), reads each one's
  `.claude-plugin/marketplace.json` **from its default branch on GitHub** (via
  `gh`, never from local clones), and rewrites each `source` to a GitHub source
  (`git-subdir` for monorepo subpackages like `gogcli-mcp`). A listed plugin
  that disappears fails the run unless passed as `--allow-removal <name>`
  (one whose repo went private is dropped without failing). Empty repos are
  skipped; a repo whose manifests can't be fetched is warned about and skipped,
  but fails the run when it backs an already-listed plugin. To
  change the catalog, merge the change in the source repo, then run
  `python3 scripts/regen.py` and commit the result — or let `regen.yml`
  (daily + `workflow_dispatch`, via `RELEASE_PAT`) open the
  `bot/regen-catalog` PR (`scripts/regen-pr.sh`; when `main` is already
  current it closes a stale open regen PR instead). regen also rewrites the README's `## Servers` list,
  and a test fails if the committed README and catalog disagree.
- **A git-source install runs no build.** `claude plugin install <name>@chrischall`
  clones the source repo, so a plugin MCP config launching
  `${CLAUDE_PLUGIN_ROOT}/dist/...` from a repo that gitignores `dist/` installs
  and then fails to connect (fleet-audit#1195, reproduced). The catalog cannot
  fix it: an entry's own `mcpServers` does not override the plugin's, even with
  `strict: false`. `regen.py` warns, per plugin, when the launched file is not
  tracked; the fix belongs in the source repo (`npx -y <npm package>`, as
  ofw-mcp does).
- **Formatting is canonical** `json.dumps(..., indent=2)` + trailing newline.
  CI fails if `marketplace.json` doesn't match that exact formatting.
- **Plugin `name`s must be unique** across the catalog.
- Every plugin entry must have a `name`, a `description`, and a `source`. A
  root-level plugin uses
  `{ "source": "github", "repo": "chrischall/<repo>" }`. A monorepo subpackage
  uses `{ "source": "git-subdir", "url": "https://github.com/chrischall/<repo>.git", "path": "<subdir>" }`
  — the `github` source type has **no** `path` field (Claude Code silently
  ignores it and looks at the repo root), so subdirectory plugins must use
  `git-subdir` or they won't load.
- **`metadata.version`** is the catalog's own version and is bumped by
  release-please (see below). Per-plugin `version` fields mirror their upstream
  source repos and are carried over by `regen.py` — do not bump them here.

## Releases

release-please (`release-type: simple`) drives versioning from Conventional
Commit messages on `main`. It opens a release PR that bumps `metadata.version` +
`.release-please-manifest.json` and updates `CHANGELOG.md`. Merging that PR
tags `v<version>` and cuts a GitHub Release.

## CI

`ci.yml` (job `ci`, check context `ci-gated`, the required status check in the
branch ruleset) runs the script tests (`python3 -m unittest discover -s tests -t .`),
`scripts/validate.py` (which also fails if `metadata.version` drifts from
`.release-please-manifest.json`, or if any `source`, `homepage` or
`repository` points anywhere but a `chrischall` GitHub repo) and the formatting check. No build,
no Node — Python only. The job's first and last steps are the shared
`arm-gate` and `report-ci-gated` actions from `chrischall/workflows`. Only the
Python steps between them belong to this repo.

<!-- pr-workflow:v3 -->
## Pull requests & release notes

Fleet policy — Conventional-Commit PR titles, labels, the auto-review /
auto-merge ladder, auto-review follow-up issues, PR timing, and release PRs —
lives in `~/.claude/CLAUDE.md`. Don't restate it here; the copies drifted.

Shared technical conventions (publishing, bundling, versioning guards,
write-verification, transport archetypes, testing traps) live in
[`chrischall/workflows`](https://github.com/chrischall/workflows):
`docs/fleet-conventions.md`, plus `README.md` for the CI pipeline contract.

