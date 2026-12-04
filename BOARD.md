# BOARD — who is working on what in Combat-RPG-prototype- right now

**Repo:** `mhvnsnt/Combat-RPG-prototype-` (public) · **Purpose of this file:** the claim board. It stops two agents from working the same files at the same time without knowing it. · **Set up:** 2026-12-04

---

**Read this file before you touch anything in this repo.** This repo family has already lived the failure this board prevents: on 2026-10-17 a commit in a sister repo deleted 54,456 files against 105 additions and nobody read the deletion list before merging (the Anti-Clobber Laws in `AGENTS.md` tell the full story). Claims, plus reading the deletion list every time, are how that stops happening again. This repo is also **parked** per `HANDOFF.md` — a claim is not permission to start feature work the boss has not named.

## The rules

1. **Look before you start.** Read the Active Claims table below, then read the recent commits on the area you are about to touch and check the open PR list. If someone is mid-work in your area, do not start a second, conflicting edit — coordinate in your claim line or pick a different area.
2. **Claim before you edit.** Add one row to Active Claims: today's date, your agent/session name, the exact files or area, and one plain sentence on what you are doing. One claim per work item.
3. **Branch → PR → merge.** All work lands through a feature branch and a PR (see `AGENT_WORKFLOW.md`). Never push work-in-progress to `main`.
4. **Close your claim when you stop**, finished or not, and say the state you left behind (checks green/red, PR number, what is still open). A stale claim older than a day with no commits is free for the next agent to take over — note the takeover in the row.
5. **Deletions are named, never silent.** Before every commit and every merge, read the deletion list. Every deleted file must be one your task meant to delete. The `no-deletion-guard` CI workflow fails any PR that deletes files unless the boss adds the `approved-deletion` label. Full text: Anti-Clobber Laws in `AGENTS.md`, and `docs/NO-DATA-LOSS-RULES.md`.
6. **No sparse or partial checkouts for commits.** A commit made from a tree that cannot see the whole repo silently deletes what it cannot see. Verify your tree matches the branch before you commit. If the trees do not match, stop.
7. **Do not touch another lane's work.** Never delete or overwrite work another agent left in progress. If it blocks you, say so on this board and in your report.

## Active claims

| Date | Agent | Files / area | Doing what | State left behind |
| --- | --- | --- | --- | --- |
| 2026-12-04 | Muse (boss's session) | Docs only: `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` (new files, repo root) | Setting up the workshop/studio document set for this repo, matched to its real state | Game files untouched by this change; no deletions |

## Standing ownership (until triage says otherwise)

| Area | State | Note |
| --- | --- | --- |
| Docs-rule PR #5 (sourcing rule, 2026-11-19) | **Unclaimed — needs a verdict** | Open, based on older commit `b7750e21…`; needs a freshness check before any merge. Boss decides merge-or-hold |
| Docs-rule PR #6 (pre-made parts first, 2026-11-20) | **Unclaimed — needs a verdict** | Same situation as #5 |
| Broken web entry (`index.html` → missing `/src/main.tsx`; Vite deps missing from `package.json`) | Unclaimed | Queue item #1. Needs the boss's call on which identity is live before code is written |
| Stale branches (8, most already merged) | Unclaimed | Branch deletion needs the boss's approval under `docs/NO-DATA-LOSS-RULES.md` — list them, do not delete them on your own |

## Recently closed

| Date | Agent | What happened |
| --- | --- | --- |
| 2026-11-27 | mhvnsnt (via PR #8) | PULL-IN-FIRST LAW landed on `main` — current head `3e6607fd8e53e4700e561dc8a8c6d56ef5f082d8` |
| 2026-11-22 | mhvnsnt (via PR #7) | `HANDOFF.md` pickup doc landed on `main` |
| 2026-10-27 | (session per git log) | `WORKING-METHOD.md` statement added — the last code-era commit on `main` per `HANDOFF.md` |
