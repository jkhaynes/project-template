# CLAUDE.md

<!-- Keep this file short. It loads into every session. Put detail in docs/ and link to it. -->

## Project
**[PROJECT_NAME]**: [One sentence on what this is and who it's for.]
Full product context: `docs/prd.md`. Current status and next step: `docs/state.md`.

## Commands
```bash
# Build:   [e.g. dotnet build]
# Test:    [e.g. dotnet test]
# Run:     [e.g. dotnet run --project src/Api]
# Lint:    [e.g. dotnet format --verify-no-changes]
# Check: ./scripts/check.sh               # format, lint, test, build; the one definition of green
# Board: python ~/source/repos/home/scripts/dashboard.py --open   # live, read-only view of every feature
```

## Stack
[e.g. .NET 9 / C#, SQL Server, Angular 19. Keep to one or two lines; the why lives in docs/adr/.]

## Conventions
<!-- Top 5 or so rules Claude would otherwise get wrong. Delete what doesn't apply. -->
- [Folder layout / where new code goes]
- [Naming conventions]
- [Error handling pattern]
- [Data access pattern]
- Never commit secrets. Config goes in [appsettings.Development.json / .env], both gitignored.

## Temporary files
- Name throwaway files in the repo `<name>.tmp.<ext>` (gitignored by `*.tmp.*`).
- Temp folders, downloads and logs go in the session scratchpad, not the repo.
- Delete files with a plain `rm` on the exact file. Never `rm -rf`.

## Where things live
| Need | Read |
|------|------|
| What we're building and why | `docs/prd.md` |
| How the system fits together | `docs/architecture.md` |
| Why a past decision was made | `docs/adr/` (index in `docs/adr/README.md`) |
| How to test | `docs/testing.md` |
| The app's look | `design/` (guide: `~/source/repos/home/docs/design.md`) |
| Non-negotiable engineering rules | `.specify/memory/constitution.md` |
| What reviewers check here | `REVIEW.md` (shared rules: `~/source/repos/home/docs/review.md`) |
| Feature specs and tickets | `specs/NNN-feature-name/` |

Read these when the task needs them, not up front.

## Workflow

This project follows the shared workflow in `~/source/repos/home/docs/workflow.md`: Matt Pocock's skills to plan and build, then `/review-panel` before the PR. Read it before starting a feature, a bug fix or a review. If that file isn't on this machine, stop and ask the owner.

Particular to this project:

- The merge-gate hook (`.claude/hooks/merge-gate.py`) blocks merging on red, pushing to `main`/`master`, and local merges of a branch whose PR checks aren't green.

Before ending a session:

- Update `docs/state.md` (what changed, what's next, any blockers).
- Made a real architectural decision (library, data store, pattern, trade-off)? Add an ADR in `docs/adr/`.
- Changed how components connect? Update `docs/architecture.md`.
- Did a bug reach `main`? Log it under Escaped bugs in `docs/state.md` and close the loop.

## Learned rules

<!-- Short rules from owner corrections, dated. -->

- Stop only the processes you started, by PID. Never kill by image name (`taskkill /IM node.exe`, `chrome.exe`, `pkill node`): it ends the owner's browser and other sessions' servers. Run at most one dev server per worktree; agents that need the app at the same time serve their own copy of the build. (From back-room 007's review panel, 2026-10-20.)

