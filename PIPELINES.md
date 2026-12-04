# PIPELINES — how Combat-RPG-prototype- builds, checks, and ships

**Repo:** `mhvnsnt/Combat-RPG-prototype-` (public) · **Purpose of this file:** the build/release pipeline **as it actually is** in the repo today. Anything proposed but not yet real is labelled **PROPOSED** so nobody mistakes a plan for a working gate. · **Set up:** 2026-12-04

---

## 1. Local pipeline (from `package.json`, version 1.0.0)

| Step | Command | What it does |
|---|---|---|
| Run it | `npm run dev` or `npm start` | Both are `node server.js` — a plain Node `http` server on port 3000 that serves one static placeholder page ("Unreal Engine Workspace"). It does not run Vite, does not serve `index.html`, and does not run any game code |
| Build | — | **There is no build script.** `package.json` declares no `build`, `preview`, `test`, `lint`, or `typecheck` script |
| Type check | — | **No script.** `tsconfig.json` exists (`noEmit: true`, `jsx: react-jsx`, paths `@/*` → `./*`), but nothing in the repo runs `tsc` |

That is the whole local pipeline today. Anything else you may expect from `vite.config.ts` is configuration with no runner behind it — see §2.

## 2. The Vite line (configured, not runnable as declared)

`vite.config.ts` configures Vite with the React plugin (`@vitejs/plugin-react`) and the Tailwind CSS Vite plugin (`@tailwindcss/vite`), alias `@` → repo root, and AI Studio HMR/watch settings driven by the `DISABLE_HMR` env var. `index.html` (title "Web RPG Prototype") loads `/src/main.tsx` as its entry.

Three verified breaks stop this line from running:

1. **The entry file does not exist.** There is no `src/` folder in the repo; a code search for `main.tsx` returned zero results.
2. **The plugins are not declared.** Neither `vite`, `react`, `@vitejs/plugin-react`, nor `@tailwindcss/vite` appears in `package.json` (its only dependencies are `dotenv` and `octokit`).
3. **No script invokes Vite.** Even with the packages installed, no `package.json` script runs `vite` or `vite build`.

Fixing this is `WORK_QUEUE.md` item #1, and it waits on the boss naming the live line. Do not cite the Vite line as "the build" until its proof exists.

## 3. Verification scripts

**There are none.** No test files, no lint config, no audit scripts, and no verification npm scripts were found in the tree listings and configs read on 2026-12-04. The only machine check in this repo is the CI deletion guard in §4. The local gate before a PR today is therefore manual, and `AGENT_WORKFLOW.md` states it honestly: read the diff, read the deletion list, and say which checks do not exist instead of claiming they ran.

## 4. CI (GitHub Actions — what exists today)

One workflow, in `.github/workflows/`:

### `no-deletion-guard.yml` — "no-deletion-guard"
- **Trigger:** pull requests (opened, synchronize, reopened, labeled, unlabeled).
- **Runs on:** `ubuntu-latest` (hosted — unlike some sister repos, this one was not moved to a self-hosted runner in anything read during this inventory).
- **Permissions:** `contents: read`, `pull-requests: read`.
- **Steps:** checkout with full history (`fetch-depth: 0`), then compare the PR's base and head: if any file is deleted, the job fails — unless the PR carries the `approved-deletion` label, which only the boss adds.
- This is the machine form of the Anti-Clobber Laws in `AGENTS.md` and `docs/NO-DATA-LOSS-RULES.md`.

### CI state, honestly
Whether the guard is green on current `main` (head `3e6607fd8e53e4700e561dc8a8c6d56ef5f082d8`) is **not verified** — no check-run result was read when this was written. Do not tell the boss CI is green until a run on current `main` has been seen green.

**What CI does not run today:** no build, no typecheck, no tests, no lint, no secret scan. There is no workflow that would catch the broken entry in §2.

## 5. Other pipelines present in the tree

| Pipeline | Where | Notes |
|---|---|---|
| GCP infra | `app/applet/infra/gcp/terraform/` (`main.tf`, `variables.tf`) | Terraform for the applet's Google Cloud hosting. No workflow runs it; whether it was ever applied is not documented in the repo — **unknown** |
| Unreal runner bootstrap | `app/applet/scripts/bootstrap-unreal-runner.ps1` | A PowerShell bootstrap script, tied to the Unreal-workspace identity. No CI job calls it in anything read during this inventory |
| GitHub connector | `app/applet/src/connector/github.ts` | Runtime code, not a pipeline: an Octokit class (list/inspect repos, read/write files, create branches and PRs) that requires the `GITHUB_PAT` env var (name only — never a value in any doc) |

## 6. Release pipeline

- **There is none.** No tags, no releases (both verified empty on 2026-12-04), no release workflow, no deploy workflow, no changelog.
- `package.json` carries a version (`1.0.0`), but nothing tags, publishes, or deploys from it.
- The "ship" step today is only: merge to `main`. Nothing is hosted from this repo by any step documented in it.

## 7. PROPOSED additions (not real yet — do not cite as gates)

1. **PROPOSED — build/verify CI.** After `WORK_QUEUE.md` item #1 names the live line and restores its scripts, add a workflow that installs the declared packages and runs the build (and `tsc --noEmit` for the TypeScript line) on every PR and push to `main`. This is queue item #6.
2. **PROPOSED — secret scanning in CI.** The no-data-loss rules require gitleaks to be clean before merge, but no gitleaks config or workflow exists in this repo — today that check is an agent habit, not a machine gate (see `AGENT_WORKFLOW.md` §3).
3. **PROPOSED — committed checksum-manifest check.** After queue item #5 lands a committed SHA-256 manifest, add a CI step that regenerates it and fails if it differs from the committed one — the same source-vs-shipped sync-check pattern the Bannon repo adopted after its two-agent drift.

Each proposal needs its own PR and the boss's go-ahead where it changes a gate. Until merged, they are plans, not pipeline.
