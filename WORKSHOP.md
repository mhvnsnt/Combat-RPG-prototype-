# WORKSHOP — the control room for Combat-RPG-prototype-

**Repo:** `mhvnsnt/Combat-RPG-prototype-` (public) · **Purpose of this file:** the front door and control room. Every job in this repo starts here. · **Set up:** 2026-12-04

---

## 1. What this game is

A combat RPG prototype. That is as much as the repo agrees on — and the disagreement is the first thing a new agent must know:

- GitHub description: "Combat rpg". Language: TypeScript. Created 2026-09-04.
- `index.html` and `metadata.json`: "Web RPG Prototype" — a web-based 2D RPG prototype with physics-based combat, character customization, and narrative elements.
- `package.json` and `server.js`: "unreal-engine-workspace" / "Unreal Engine Workspace" — a C++ source workspace for the Lyra Starter Game, whose placeholder server (port 3000) says plainly: "No web-based gameplay prototypes or control dashboards are active."
- `HANDOFF.md` (2026-11-22): "a tiny combat RPG prototype — a Vite + TypeScript web prototype (48 KB on disk)… an early combat experiment, not a game," and, in its own words, a **parked prototype** until the boss says otherwise.

Those three identities cannot all be the live line. Which one is real is the boss's call — it is queue item #1 in `WORK_QUEUE.md`, and no agent guesses it.

State of the repo at this writing (verified 2026-12-04, live inventory through the GitHub connector):

- Default branch `main` (protected), head commit `3e6607fd8e53e4700e561dc8a8c6d56ef5f082d8` (2026-11-27, merge of PR #8, the PULL-IN-FIRST LAW).
- **No root `README.md`.** This file is the front door until queue item #3 lands one.
- **No `WORKLOG.md`** — even though `docs/NO-DATA-LOSS-RULES.md` §5 says every repo keeps one. Queue item #3.
- **0 open issues.** **2 open pull requests**, both docs-rule PRs from November: #5 (sourcing rule, 2026-11-19) and #6 (pre-made parts first rule, 2026-11-20), both based on the older commit `b7750e21…`.
- **9 branches:** `main` plus 8 older branches (`add-working-method`, `anti-clobber-laws`, `docs/no-data-loss-rules`, `docs/premade-parts-first`, `docs/sale-status-owner-rule-2026-10-14`, `docs/sourcing-rule`, `grok/pull-in-first-law-20261127`, `handoff-20261122`) — most of them already merged into `main`. Cleaning them up needs the boss's approval; the no-data-loss rules forbid branch deletion without it.
- **No tags, no releases.**
- The only CI is the no-deletion guard (see `PIPELINES.md`). Whether it is green on current `main` is **unknown** — no check-run result was read for this inventory.

## 2. Where everything lives

| Thing | Place |
|---|---|
| Pickup doc (read first) | `HANDOFF.md` (2026-11-22 — note: it predates PRs #7 and #8 landing, so its "DONE" list is one step behind `main`) |
| Agent law (binding) | `AGENTS.md` — Anti-Clobber Laws, no-data-loss rules, PULL-IN-FIRST LAW |
| Working method | `WORKING-METHOD.md` — source material is a construction kit; anything proprietary is replaced with the boss's own original material |
| Owner rules | `docs/NO-DATA-LOSS-RULES.md`, `docs/RULES.md` (sale-status rule, 2026-10-14) |
| Web entry (as declared) | `index.html` → `/src/main.tsx` — **that file does not exist in the repo** (see §4) |
| Placeholder server | `server.js` — plain Node `http`, port 3000, serves one static "Unreal Engine Workspace" page |
| Applet code | `app/applet/src/connector/github.ts` — an Octokit GitHub connector class (the only real TypeScript source file found in the tree) |
| Applet infra / scripts | `app/applet/infra/gcp/terraform/` (`main.tf`, `variables.tf`), `app/applet/scripts/bootstrap-unreal-runner.ps1` |
| Config | `package.json`, `vite.config.ts`, `tsconfig.json`, `metadata.json`, `.env.example` |
| Public assets | `public/assets/aistudio/` — contains only a `.gitignore`; no game assets are in the repo |
| CI | `.github/workflows/no-deletion-guard.yml` — the only workflow |
| This workshop set | `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` |

## 3. Reading order for any new job

1. `HANDOFF.md` — what is done, what is stuck, what the goal is. It is the pickup doc.
2. `AGENTS.md` — the law, including the Anti-Clobber Laws and the PULL-IN-FIRST LAW.
3. `docs/NO-DATA-LOSS-RULES.md` and `docs/RULES.md`.
4. This file, then `BOARD.md` (claim your work), `WORK_QUEUE.md` (what is next), `PIPELINES.md` and `TOOLCHAIN.md`.
5. `WORKING-METHOD.md` before any work that uses source material.

## 4. The broken entry — read this before you try to run anything

- `index.html` loads `/src/main.tsx`. There is **no `src/` folder in the repo**, and a code search for `main.tsx` returned zero results.
- `vite.config.ts` imports React (`@vitejs/plugin-react`) and Tailwind (`@tailwindcss/vite`). **Neither is listed in `package.json`.**
- `package.json` has **no build, test, lint, or typecheck script at all** — only `dev` and `start`, both `node server.js`, which does not use Vite at all.

So as the repo stands today, the web prototype cannot be built or run from its own declared files. That is a verified fact about the tree, not a guess — and fixing it comes before any new feature. See `WORK_QUEUE.md` item #1.

## 5. The boss's rules (apply to every job here)

- **The boss is the boss.** Direct, plain words, work and results first. Report what landed, with proof — never claim "done" without evidence you actually checked.
- **Stabilization before new features.** The broken entry, the stale PRs, and the missing WORKLOG/README get fixed before anything new gets built. The queue in `WORK_QUEUE.md` is ordered that way on purpose.
- **Parked means parked.** `HANDOFF.md` §6: do not start new feature work here unless the boss has named this prototype live, and do not assume it feeds another game.
- **Branch → PR → merge, always.** Never push to `main` directly. See `AGENT_WORKFLOW.md`.
- **Big binaries are tracked by checksum manifest, not by faith.** Today no binary game assets were found in the tree at all — the manifest job (queue item #5) records that properly instead of assuming it.
- **Credentials never get committed.** Real secrets live in `.env` (git-ignored) or GitHub repo secrets. Only `.env.example` is committed, with placeholders. Its key names are `GEMINI_API_KEY`, `APP_URL`, and `GITHUB_PAT` — names only, never values, in any doc or commit.
- **No deletions without the check.** Read the deletion list before every commit and merge. The no-deletion guard workflow enforces this on PRs; the Anti-Clobber Laws in `AGENTS.md` are the full text.
- **Pull in first.** Never hand-build what already exists — pull in complete existing work first and say in the PR what was searched (PULL-IN-FIRST LAW, `AGENTS.md`).

## 6. How a job starts and ends

**Start:** read in the order above → check `BOARD.md` for active claims → add your claim row → take the top unblocked item from `WORK_QUEUE.md` (or the job the boss named) → cut a feature branch.

**End:** checks that exist are green (see `PIPELINES.md`) → PR opened with proof → merged only when it merges cleanly, CI is green, and the deletion list is clean → claim row on `BOARD.md` closed with the state you left behind → `HANDOFF.md` updated in the same PR if the state of the game changed → work logged in `WORKLOG.md` once queue item #3 creates it.

If any step cannot be done, say which one, why, and what would unblock it. A named blocker with a next step is a result; silence is not.
