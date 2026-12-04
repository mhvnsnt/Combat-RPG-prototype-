# AGENT WORKFLOW — how agents work in Combat-RPG-prototype-

**Repo:** `mhvnsnt/Combat-RPG-prototype-` (public) · **Purpose of this file:** the working method for any agent (Muse, Grok, or any other) doing a job in this repo. It pulls this repo's own laws together in one place — it does not replace them. The binding texts are `AGENTS.md`, `HANDOFF.md`, `docs/NO-DATA-LOSS-RULES.md`, and `docs/RULES.md`. · **Set up:** 2026-12-04

---

## 1. Before you touch anything

1. Read `HANDOFF.md` first — it is the pickup doc. Then `AGENTS.md` and `WORKING-METHOD.md` (that is `HANDOFF.md` §7's own order).
2. Read `WORKSHOP.md` and claim your work on `BOARD.md` — one row, before your first edit.
3. Take the job from `WORK_QUEUE.md` (top unblocked item) or the job the boss named. Resume from the stated next step — never restart, never re-derive finished work.
4. **Remember this repo is parked.** `HANDOFF.md` §6: do not start new feature work unless the boss has named this prototype live, and do not assume it feeds another game — ask, or find it written down.
5. Check the tree you are standing on: recent commits on your area, open PRs that touch it (today: #5 and #6, both docs-rule PRs), and that your checkout is complete (no sparse/partial tree — see §4).
6. Know the broken entry before you promise a run: `index.html` points at a `/src/main.tsx` that does not exist, and the Vite packages are not in `package.json` (see `WORKSHOP.md` §4). Do not report the game as "running" from `node server.js` — that server serves a placeholder page, not the game.

## 2. The shape of every job

**Feature branch + PR for everything.** Never push to `main` directly. The repo's own rule (`HANDOFF.md` §4): "Branch → PR → merge, always. Never push to main directly. Add-only, zero-conflict PRs, no force pushes."

1. **Branch** from current `main` (head `3e6607fd8e53e4700e561dc8a8c6d56ef5f082d8` at this writing). Name it for the job.
2. **Build in small, finished steps.** Land work in the repo as it completes — no temp storage, nothing left only in a scratch folder (the no-temp-storage law, `HANDOFF.md` §4).
3. **Run the gates that exist — and say which ones do not.** Today the honest list is short: there are **no** test, lint, typecheck, or build scripts in this repo (see `PIPELINES.md`). Your pre-PR gate is: read the full diff, run the deletion check in §3, and — for docs work — check that every file and rule you cite actually exists in the repo. If a job restores real build scripts (queue item #1/#6), run them and report the output. Never claim a gate ran when it does not exist.
4. **Open the PR** with: what changed, what was searched/used that already existed (the PULL-IN-FIRST LAW in `AGENTS.md` — the PR must say what was searched), the checks you actually ran, and proof for anything visual (screenshots you actually looked at).
5. **Merge it yourself when — and only when — all of these are true** (the merge rule, `docs/NO-DATA-LOSS-RULES.md` §3): GitHub says the PR is mergeable and clean; CI is green; the deletion list (`git diff --diff-filter=D --name-only origin/main...HEAD`) is empty or the boss added the `approved-deletion` label; gitleaks is clean; and the build passes — for a repo with no build yet, that last point means: say so in the PR instead of pretending it was checked. A red, conflicting, or lossy PR stays open with a comment naming the blocker. Never close someone else's PR.
6. **After merge:** close your `BOARD.md` claim with the state you left, update `HANDOFF.md` in the same PR if the state of the game changed, and log the work in `WORKLOG.md` once queue item #3 creates it (until then, the PR description is the log).

## 3. Secrets and safety checks before every push

- **Run gitleaks before every push.** No secrets, no personal info, ever. Note honestly: there is no gitleaks config or workflow in this repo today — so the check is a local step the agent runs and reports, not a CI gate. If you cannot run it, say so in the PR instead of claiming it was run.
- **Credentials never get committed.** `.env` is git-ignored; only `.env.example` (placeholders) is committed. Its key names are `GEMINI_API_KEY`, `APP_URL`, and `GITHUB_PAT`. An agent never writes a secret value into a file, a doc, a PR, or a chat report. Names of secrets may be written; values may not.
- **Deletion check before every commit and every merge.** Read `git status` and the diff stat. Every deleted file must be one your task meant to delete. A deletion you cannot explain is a hard stop: do not commit, do not push, report what you found. (Anti-Clobber Laws, `AGENTS.md` — written after a 54,456-file wipe in a sister repo. The `no-deletion-guard` workflow enforces the same rule on PRs.)
- **Never delete game files.** Game files and archives come off disk only after 100% hash/size-verified storage elsewhere, with the deletion logged (`HANDOFF.md` §4). In this repo today there are no binary game assets in the tree — keep it that way unless a job names them.

## 4. Tree and history discipline

- **Own the tree.** Never commit from a working tree you did not fully populate or verify. Before committing, check the file count against the branch you started from (your own changes aside). A tree missing files you did not delete is damaged — do not sweep it into history. Never `git add -A` or `git commit -a` in a tree you did not fully populate yourself (Anti-Clobber Law 2).
- **No sparse-commit.** Never commit or push from a sparse or partial checkout; it silently deletes everything it cannot see. If the tree does not match the branch, stop.
- **No history rewriting.** No force-push, no rebase/amend of pushed work, no branch or asset deletion without a backup and the boss's approval (`docs/NO-DATA-LOSS-RULES.md`). To undo, use a revert commit, never a rewrite.
- **Conflicts: keep both sides.** Where two lines of work conflict, keep and integrate both sides with zero unexplained deletions — the standing pattern in this repo family. If keeping both sides is impossible, stop and name the conflict — do not pick a winner silently.
- **Circuit breaker.** If a commit would delete more than a handful of files outside your task's scope, stop and report instead of committing (Anti-Clobber Law 3). The commit message names every deletion it contains (Law 4).

## 5. How to report to the boss

- **Plain, simple words.** The boss is an artist and a creative, not a developer. Lead with what he can see: what changed, what to open, what happens next. Keep code and file talk to the minority, and translate it when it is needed.
- **Proof, not process.** "Done" means there is evidence: a PR link, a check output, a screenshot actually viewed. No faked progress, no "verified" without saying what was checked.
- **Failures first and honestly.** If something is blocked, name the exact blocker, the exact error, and the one step that unblocks it. A blocker named early is useful; a blocker hidden behind a cheerful summary is not.
- **The boss's interests first:** his money, his time, and no advertising of unfinished games. Do exactly what was asked; when a request is ambiguous, ask instead of quietly swapping in a cheaper or placeholder approach — and if you do take a shortcut, say so in the open.
- **Sale status** (`docs/RULES.md`): no game is on a commercial or sale track until the boss explicitly says he is going to sell it. Do not withhold or water down work over sale-readiness worries he has not raised.
