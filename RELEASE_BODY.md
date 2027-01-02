# oh-my-codex v0.37.1

Original target date: 2027-01-02

## Highlights

- **`omx team resume` finds a live team in any tmux session:** resume previously checked only tmux sessions named after the team (`omx-team-...`), so a live team started inside a session with the user's own name, such as `workbench`, was reported as not resumable. Resume now matches the saved tmux session and window target exactly, so the session name no longer matters (#5149, fixes #5148).
- **A surviving worker keeps a team resumable after its leader closes:** one live leader or worker pane that is recorded for the team and carries the team's pane owner tag is enough to resume, so a team can be resumed after its leader pane was closed while a worker is still running (#5149).
- **Grouped tmux sessions and linked windows keep working:** each session's view of a shared window is eligible independently against the saved session and window target (#5149).

## Compatibility notes

- An open tmux session alone is no longer enough to resume an interactive team. If no recorded pane of the team is alive, or the saved state has no pane or no pane owner tag, resume finds no team, even when the session name matches.
- Session and window matching is exact: saved targets that are prefixes or patterns of a live session or window do not match. If the saved state records the tmux session ID or session creation time, it must match too, and a recorded pane's saved PID, when present, must match.
- Dead panes do not count as live panes, and a recorded live pane must carry the team's pane owner tag.
- Prompt-mode teams are not affected by this change.

## Versioning rationale

This is a patch release: #5149 is a behavioral bug fix to `omx team resume` for interactive tmux teams, without adding a command, option, config source, or file section. #5146 brings v0.37.0 back into `dev` and bumps the base version to 0.37.1. Included PRs: #5146, #5149.

## Merged PR inventory

- [#5146](https://github.com/Yeachan-Heo/oh-my-codex/pull/5146) chore(dev): sync dev with main v0.37.0 and bump base version to 0.37.1
- [#5149](https://github.com/Yeachan-Heo/oh-my-codex/pull/5149) fix(team): resume from a live team pane in the saved tmux window (fixes #5148, reported by @Check4068, fixed by @Anarki247)

## Contributors

Thanks to @Check4068 for reporting #5148, and to @Anarki247 for #5149.

**Full Changelog**: https://github.com/Yeachan-Heo/oh-my-codex/compare/v0.37.0...v0.37.1
