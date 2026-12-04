# WORK QUEUE — what gets done next in Combat-RPG-prototype-, in order

**Repo:** `mhvnsnt/Combat-RPG-prototype-` (public) · **Purpose of this file:** the ordered queue. Stabilization first, new features after. Take the top unblocked item; do not skip down the list because a lower item looks more fun. · **Set up:** 2026-12-04

Every item says **why**, the **proof** that counts as done, and its **status**. An item is only done when its proof exists and was checked — not when the work was started.

This repo is a **parked prototype** (`HANDOFF.md` §6). Nothing in this queue is a new feature. Every item is stabilization, triage, or a decision the boss owns.

---

## 1. Decide which identity is live, then fix the broken web entry

- **Why:** The repo declares three different things at once. `package.json` (name `unreal-engine-workspace`, version `1.0.0`) and `server.js` say this is an Unreal Engine C++ workspace whose server serves a placeholder page saying no web prototypes are active. `index.html` and `metadata.json` say it is a "Web RPG Prototype." `HANDOFF.md` says it is a Vite + TypeScript web prototype. Worse, the web line cannot run as written: `index.html` loads `/src/main.tsx`, and **there is no `src/` folder in the repo** (code search for `main.tsx`: zero results); `vite.config.ts` imports `@vitejs/plugin-react` and `@tailwindcss/vite`, and **neither package is in `package.json`**; and `package.json` has no `build` script at all — only `dev`/`start`, both `node server.js`. Until the boss names the live line, every agent who opens this repo guesses.
- **Proof:** One named live line, in writing, in `WORKSHOP.md`, `PIPELINES.md`, and `TOOLCHAIN.md`. Then, for the web line if it is live: a `src/main.tsx` entry that exists, the Vite/React/Tailwind packages declared in `package.json`, a `build` script, and a build that passes. For the Unreal/server line if it is live: `index.html`, `metadata.json`, and `vite.config.ts` marked legacy/do-not-edit in the docs (no silent removal — deletions need the boss's `approved-deletion` label). Either way, the three conflicting descriptions are reconciled.
- **Status:** Not started. **Needs the boss's call first** — `HANDOFF.md` §6 already flags "is this prototype parked, or does it feed a live game?" as his decision.

## 2. Decide the two open docs-rule PRs (#5, #6)

- **Why:** PR #5 (sourcing rule, 2026-11-19) and PR #6 (pre-made parts first rule, 2026-11-20) are the only open work in the repo. Both are docs-only and add-only, but both are based on the older commit `b7750e21…`, not current `main` (`3e6607fd…`, which has since gained PRs #7 and #8). Rules that sit in open PRs are not rules — agents on `main` cannot see them. Note the pattern from the sister repos: the same two rules later landed in other repos through fresh PRs, so a freshness check may find these two are already covered in spirit by the PULL-IN-FIRST LAW now on `main` — check, do not assume.
- **Proof:** Each PR merged, refreshed-then-merged, or closed with a reason, with the deletion check clean. The triage itself (state, conflicts, what each PR actually changes vs current `main`) is agent work and comes before the boss's merge call.
- **Status:** Not started.

## 3. Add the missing WORKLOG.md and a root README.md

- **Why:** Two front-door files are missing. (a) `WORKLOG.md`: `docs/NO-DATA-LOSS-RULES.md` §5 says "Every repo keeps `WORKLOG.md`" and the merge rule in `AGENTS.md` says "keep WORKLOG" — this repo has none, so there is nowhere the rules themselves say to log work. (b) `README.md`: there is no root README at all (GitHub shows the file list with no front page); `HANDOFF.md` is a pickup doc for agents, not a front door. The workshop set fixes the inside; a short README fixes the entrance.
- **Proof:** `WORKLOG.md` on `main`, started with the entries for the work already verifiable from git history (PRs #7 and #8, this workshop set), in the format §5 names: date, agent, branch, what, why, source, backups. Plus `README.md` on `main`: what the prototype is (using the identity decided in item #1), how to run what actually runs today (`node server.js`, port 3000), and links to `HANDOFF.md`, `WORKSHOP.md`, and `AGENTS.md`. Nothing in either file that the linked files contradict.
- **Status:** Not started.

## 4. Refresh HANDOFF.md to match current main

- **Why:** `HANDOFF.md` is dated 2026-11-22 and says PRs #5 and #6 are the in-progress work and the working-method commit (2026-10-27) is the last thing done. Since then PR #7 landed `HANDOFF.md` itself and PR #8 (2026-11-27) landed the PULL-IN-FIRST LAW, which is now binding law in `AGENTS.md` but is not mentioned in the handoff's standing-rules summary in a current form. The pickup doc being one step behind `main` is exactly how a new agent re-derives finished work.
- **Proof:** `HANDOFF.md` updated in a normal add/mend PR: date refreshed, DONE list includes PRs #7 and #8, §6 open decisions match item #1 and #2 above. No deletions.
- **Status:** Not started.

## 5. Full-tree inventory + checksum manifest

- **Why:** The boss's rule is that big binaries are tracked by checksum manifest. In this repo the tree listings read on 2026-12-04 found **no binary game assets at all** — `public/assets/aistudio/` holds only a `.gitignore`, and the root tree is docs, config, and a handful of source files. That is a finding, not a manifest: nobody has counted the full tree, listed every file with its size, or hashed what is here, so "there are no assets" rests on folder listings, not a complete count.
- **Proof:** A full clone counted (files + bytes, by folder), and a committed SHA-256 manifest covering every file in the repo (it is small — a complete manifest is cheap here), recording the no-binary-assets finding explicitly if the count confirms it. The count reconciled in `WORKSHOP.md`.
- **Status:** Not started. First verification job — it is cheap in a repo this small and it settles what is actually here.

## 6. Add a build/verify CI workflow — after item #1

- **Why:** The only workflow in `.github/workflows/` is `no-deletion-guard.yml`. There is no CI that builds anything, runs a typecheck, or runs tests — and there are no tests, and no `build`/`typecheck` scripts in `package.json`, for it to run. That is partly a consequence of item #1 (you cannot build a line nobody has named as live), which is why this item sits after it, not before.
- **Proof:** A workflow on PRs and pushes to `main` that installs the declared packages and runs the named live line's build (and `tsc --noEmit` if the TypeScript line is live), seen green on a real run — or a named, exact failure recorded here with the unblock step.
- **Status:** Not started. Blocked on item #1. Also honestly: whether the existing no-deletion guard is green on current `main` is **unknown** today — no check-run result was read during this inventory.

## 7. List the stale branches for the boss's cleanup call

- **Why:** 8 branches sit beside `main`: `add-working-method`, `anti-clobber-laws`, `docs/no-data-loss-rules`, `docs/premade-parts-first`, `docs/sale-status-owner-rule-2026-10-14`, `docs/sourcing-rule`, `grok/pull-in-first-law-20261127`, `handoff-20261122`. From git history, most of their work is already merged (PRs #1, #2, #7, #8 and the direct law commits). A branch list nobody has reconciled invites an agent to branch off stale work — but `docs/NO-DATA-LOSS-RULES.md` forbids branch deletion without backup + owner approval, so cleanup is a decision, not a chore an agent does alone.
- **Proof:** A written list, in a PR or issue, marking each branch merged / unmerged (with the PR or commit that proves it) — then the boss decides which, if any, get deleted. Nothing deleted before that call.
- **Status:** Not started.

## 8. Land this workshop set

- **Why:** This document and its six companions only help if they are in the repo, on `main`, where agents actually read.
- **Proof:** `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` present at repo root on `main`, via branch → PR → merge, no deletions.
- **Status:** In progress (drafted 2026-12-04; the `BOARD.md` claim row is already written).
