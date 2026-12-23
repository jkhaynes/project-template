# Project Template

Starter repo for new projects built with Claude Code. Matt Pocock's skills plan and build each feature, and my review panel checks it before the PR. Quality gates (a local check script, CI and a merge-gate hook) keep red code out of the default branch.

The workflow, the review panel, the design and prototype skills and the dashboard are shared by all my projects. They live in my private `home` repo (`~/source/repos/home`) and are linked into `~/.claude`, so nothing here has to be kept in sync.

> Replace this README with the real project README once the project has a name and a purpose. `CLAUDE.md` has the workflow, so nothing is lost.

## What's in here

```
CLAUDE.md                     Agent instructions (short, points to docs and the shared workflow)
AGENTS.md                     Pointer for non-Claude agents (Copilot, Codex, Cursor)
REVIEW.md                     This project's review paths, exceptions and learned rules
docs/
  prd.md                      Product-level requirements, goals, NON-goals
  architecture.md             Current system shape across all features
  testing.md                  Test levels, locations, rules, commands
  state.md                    Session-to-session status and next steps
  adr/                        One file per architectural decision + index
.specify/memory/constitution.md  Engineering rules: spec first, TDD, simplicity, recorded decisions
.claude/
  settings.json               Registers hooks, a few safe permissions
  hooks/merge-gate.(sh|py)    Blocks merging on red CI and pushing to main/master
  hooks/format-file.py        Formats each edited file using hooks/format.json
  hooks/format.json           Extension to formatter map (empty; see format.example.json)
.github/                      CI (runs scripts/check.sh) and the PR template
scripts/check.(ps1|sh)        Format, lint, test, build: the one definition of green
scripts/init-project.(ps1|sh) One-time placeholder fill + Matt's skills install
design/                       Created by /design-system: tokens.css, components.css, style.html, design-system.md
specs/                        One folder per feature: spec.md, issues/, reviews/, decision.md
```

## Prerequisites

- [Claude Code](https://code.claude.com)
- My `home` repo, with `scripts/link.ps1` run once
- Python 3, callable as `python3` (the hooks use it)
- Node.js, for `npx` (the design system and prototypes are reviewed in [Lavish](https://github.com/kunchenguid/lavish-axi))

## Starting a new project

The `/new-project` skill does all of this with you. By hand:

1. On GitHub: **Use this template** > **Create a new repository**, then clone it.
2. Run the init script from the repo root:
   ```powershell
   ./scripts/init-project.ps1 -Name "MyProject"
   ```
   ```bash
   ./scripts/init-project.sh "MyProject"
   ```
   This fills `[PROJECT_NAME]` and date placeholders and installs Matt Pocock's skills at user scope.
3. Write `docs/prd.md` yourself (or with Claude in chat). Non-goals matter most.
4. Tailor `.specify/memory/constitution.md`: fill the brackets and add principles that follow from the PRD.
5. Fill in **Commands** and **Stack** in `CLAUDE.md` once they exist, and the same commands at the top of `scripts/check.sh` and `scripts/check.ps1`. Uncomment the setup step for your stack in `.github/workflows/ci.yml`, and map file extensions to formatters in `.claude/hooks/format.json` if you want format-on-edit. In `REVIEW.md`, set **Review paths** so the UX and UI reviewers skip back-end-only changes and the smells reviewer skips docs-only changes.
6. If the app has UI: `/design-system` to decide its look.
7. First feature: a worktree, then `/grill-with-docs`. The rest of the flow is in `~/source/repos/home/docs/workflow.md`.

## Quality gates

Adapted from Anthropic's write-up on [solving code review](https://claude.dev/blog/solving-code-review-at-anthropic/). Everything here is free to run: no API keys or paid CI. The review panel uses your Claude subscription.

| Where | What | Cost |
|-------|------|------|
| Local, while editing | `format-file.py` hook formats each edited file (once `format.json` is filled in) | Free |
| Local, before the PR | `scripts/check` (format, lint, test, build); a code review; `/review-panel` (security, code, smells, UX and UI reviewers in parallel, a fix loop of at most 3 rounds, then an approver that escalates risky changes to you) | Free (subscription) |
| Watching | `python ~/source/repos/home/scripts/dashboard.py --open`: every feature by stage, with ticket progress, reviewer verdicts, the decision, CI and the files, refreshed every 2 seconds | Free |
| CI, on every PR | `ci.yml` job `check` runs `scripts/check.sh` | Free (Actions minutes) |
| Merge | `merge-gate.py` blocks `gh pr merge` until `gh pr checks` is green, blocks pushes to `main`/`master`, and lets a local `git merge`/`git pull` of a branch into them through only if that branch's PR checks are green (CI ran `scripts/check.sh` on it). If Python can't start, `merge-gate.sh` still blocks merges | Free |
| After merge | Escaped bugs in `docs/state.md` get a regression test and, when a reviewer should have caught them, a rule in `REVIEW.md` | Free |

On a private repo on the free GitHub plan, branch protection isn't available, so CI shows red or green but can't stop a merge. The merge-gate hook is the real gate there, and it only runs inside Claude Code. For a repo with no CI, set `MERGE_GATE_ALLOW_NO_CHECKS=1`.

## Notes and gotchas

- **One worktree per feature.** Each feature is built in `.worktrees/NNN-feature-name` while the main checkout stays on the default branch, so several features can run at once. Guide: `~/source/repos/home/docs/worktrees.md`.
- **Hooks need Python 3 on PATH as `python3`.** Both hooks are Python scripts. If `python3` isn't found, the merge gate blocks every merge and push and format-on-edit does nothing.
- **Other machines and cloud sessions** don't have the review panel or the workflow until `home` is cloned and linked there.
