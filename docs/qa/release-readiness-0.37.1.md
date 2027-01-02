# Release readiness: v0.37.1

## Scope and metadata

- Dev source: `0989764c1f763def17f93d6628245759f8e48b60` (also `origin/dev`).
- Main source: `6b4a9d349eae16b5b70b57f78a1a23e4ac403c12` (the v0.37.0 release merge, tag object `76cf30b08925f85a47f0a8fb748e16a6f7196d44`), already an ancestor of `dev` `0989764c1f763def17f93d6628245759f8e48b60`.
- Candidate branch: `release/v0.37.1`, based on `dev` `0989764c1f763def17f93d6628245759f8e48b60` without rebase or reset.
- Compare inventory (`git log v0.37.0..HEAD`): 4 commits (1 merge commit), 2 PRs (#5146, #5149). #5146 carries the dev sync with v0.37.0 and the base version bump to 0.37.1.
- Versioning: patch release from `0.37.0` to `0.37.1` because #5149 is a behavioral bug fix to `omx team resume` for interactive tmux teams without adding a command, option, config source, or file section, and #5146 is the dev sync and version bump. Included PRs: #5146, #5149.
- Version metadata: `package.json`, `package-lock.json` (root and `packages[""]`), `Cargo.toml`, `Cargo.lock` workspace members (`omx-api`, `omx-explore-harness`, `omx-mux`, `omx-runtime`, `omx-runtime-core`, `omx-sparkshell`), and `plugins/oh-my-codex/.codex-plugin/plugin.json` are set to `0.37.1`.
- Prior release: v0.37.0 tag object `76cf30b08925f85a47f0a8fb748e16a6f7196d44` (commit `6b4a9d349eae16b5b70b57f78a1a23e4ac403c12`); publication status was not checked as part of this local preparation.

## PR inventory

- Full merged PR inventory with links and authors: [docs/release-notes-0.37.1.md](../release-notes-0.37.1.md) (2 PRs in the compare range; #5149 by @Anarki247, fixes #5148 reported by @Check4068; #5146 maintenance dev sync and version bump).
- Highlights: `omx team resume` now matches the saved tmux session and window target exactly, so the session name no longer matters and a live team in a session such as `workbench` is found (#5149). One live leader or worker pane recorded for the team and carrying its pane owner tag is enough, so a team can be resumed after the leader pane closes while a worker is still running. Grouped tmux sessions and linked windows continue to work. An open session alone is no longer enough: resume finds no team when no recorded pane is alive or saved state has no pane or owner tag, even when the session name matches, and prompt-mode teams are not affected (#5149). #5146 carries the dev sync with v0.37.0 and the base version bump to 0.37.1.

## Local gates

- `npm ci`: completed (`node_modules` and `dist` are ignored and not committed).
- `npm run build`: passed.
- `npm run lint`: passed (1017 files checked; one Biome configuration deprecation notice about the `recommended` field, no lint errors).
- `npx tsc --noEmit`: passed (no output).
- `npm run check:no-unused`: passed.
- `npm run verify:generated`: passed (24 canonical skill directories and plugin metadata verified; capabilities lock ok; prompt guidance check ok; catalog check ok).
- `node dist/scripts/check-version-sync.js --tag v0.37.1`: passed (`[version-sync] OK package=0.37.1 workspace=0.37.1 tag=v0.37.1`).
- `cargo metadata --locked --format-version 1`: exited 0 (confirmed `Cargo.lock` matches; no `cargo build` was run).
- `git diff --check`: passed.
- `node dist/scripts/run-test-files.js dist/team/__tests__/runtime.test.js dist/team/__tests__/tmux-session.test.js`: passed (568 passed, 0 skipped, 0 failed across 2 files).
  - `dist/team/__tests__/runtime.test.js`: 248 passed, 0 skipped, 0 failed.
  - `dist/team/__tests__/tmux-session.test.js`: 320 passed, 0 skipped, 0 failed.
  - Tests ran with `TMUX` and `TMUX_PANE` unset and an isolated temporary directory; an existing `omx-runtime` binary was supplied through `OMX_RUNTIME_BINARY`, and no runtime build was run.
- Ancestry: `git merge-base --is-ancestor origin/main origin/dev`, `git merge-base --is-ancestor origin/main HEAD`, and `git merge-base --is-ancestor v0.37.0 HEAD`: passed.

## Known gaps

- CI run IDs for the dev commits and for the release PR are not available locally; record the release PR `CI Status` run ID after opening the PR.
- No push, tag, publication, or GitHub release was performed at doc time; all verification above is local.
- GitHub CI, the release assets, and npm are checked later.

## Remaining gates

- Open release PR `release/v0.37.1` -> `main` titled `release: v0.37.1` and wait for green `CI Status` on the release PR head and zero unresolved review threads.
- Merge the release PR to `main` with a merge commit (never squash/rebase), verify the merge commit on `main` and main CI push run success.
- Create signed tag `v0.37.1` on the merge commit and push it; verify the Release workflow succeeds and GitHub release `v0.37.1` is published (non-draft, non-prerelease, native assets attached).
- Dispatch CI on `main` with `release_tag=v0.37.1` and `release_sha=<merge commit>`, wait for success including Publish npm, and verify npm registry `latest=0.37.1`.
