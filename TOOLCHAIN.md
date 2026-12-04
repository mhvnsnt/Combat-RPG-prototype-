# TOOLCHAIN — the tools Combat-RPG-prototype- is built with

**Repo:** `mhvnsnt/Combat-RPG-prototype-` (public) · **Purpose of this file:** every tool in the chain, with the version the repo itself declares. Versions below come from `package.json` (read 2026-12-04) — if a version is not listed there, this file says so instead of guessing. · **Set up:** 2026-12-04

---

## 1. Core build chain (as declared)

| Tool | Version (per `package.json`) | Used for |
|---|---|---|
| Node.js | version not pinned (no `engines` field) | Runs the only declared scripts: `dev` / `start` = `node server.js` |
| npm / Bun | **both lockfiles are committed** — `package-lock.json` and `bun.lock` — and no doc in the repo says which is canonical | Installing the two declared dependencies. Pick one per job and do not regenerate the other by accident |
| TypeScript | **not declared in `package.json`** | `tsconfig.json` exists (target ES2022, module ESNext, `moduleResolution: bundler`, `jsx: react-jsx`, `noEmit`, paths `@/*` → `./*`), but no TypeScript package, script, or CI step runs it |

Declared dependencies — the complete list:

| Package | Version | Used for |
|---|---|---|
| `dotenv` | `^17.4.2` | Loads env vars in `app/applet/src/connector/github.ts` |
| `octokit` | `^5.0.5` | The GitHub connector class in `app/applet/src/connector/github.ts` |

There are **no devDependencies** in `package.json`.

## 2. The configured-but-undeclared stack

`vite.config.ts` imports three packages that `package.json` does **not** declare, at any version:

| Tool | Where it appears | Status |
|---|---|---|
| Vite | `vite.config.ts` | Configured (React + Tailwind plugins, `@` alias, `DISABLE_HMR` watch settings) — not installed by the declared manifest |
| `@vitejs/plugin-react` | `vite.config.ts` | Not declared |
| `@tailwindcss/vite` (Tailwind CSS) | `vite.config.ts` | Not declared |
| React | implied by the plugin, `tsconfig.json` (`jsx: react-jsx`), and `index.html`'s `/src/main.tsx` entry | Not declared, and the entry file itself does not exist |

This is not a version dispute — the packages are simply absent. Reconciling the declared chain (§1) with the configured chain (§2) is `WORK_QUEUE.md` item #1, and it waits on the boss naming the live line.

## 3. Code quality

**None declared.** No ESLint, Prettier, test runner, or gitleaks config exists in `package.json`, the root tree, or `.github/`. The no-data-loss rules require a clean gitleaks run before merge — in this repo that is a local agent step, not a tool the repo provides (see `AGENT_WORKFLOW.md` §3).

## 4. Runtime code and what it needs

| Piece | What it is |
|---|---|
| `server.js` | Plain Node `http` server, no framework, port 3000. Serves one hard-coded HTML page ("Unreal Engine Workspace" — Lyra Starter Game C++ workspace). It imports nothing from `package.json`'s dependencies |
| `app/applet/src/connector/github.ts` | Octokit-based GitHub connector class: authenticate, list/inspect repositories, read/write files, create branches and PRs. Throws at construction if the `GITHUB_PAT` env var is missing (name only — never write a value anywhere) |
| `index.html` + `metadata.json` | The "Web RPG Prototype" shell. `metadata.json` declares a server-side Gemini API major capability; `.env.example` carries the matching key name `GEMINI_API_KEY`, plus `APP_URL` and `GITHUB_PAT` — placeholders only |

## 5. Infra and external tools

| Piece | What it is |
|---|---|
| Terraform | `app/applet/infra/gcp/terraform/main.tf` + `variables.tf` — Google Cloud infra for the applet. No version pin was read for Terraform itself; whether this infra was ever applied is **unknown** from the repo |
| PowerShell | `app/applet/scripts/bootstrap-unreal-runner.ps1` — bootstrap script for an Unreal runner machine. External to the web chain; no CI calls it |
| Unreal Engine | Named by `package.json`'s description ("Unreal Engine C++ development workspace") and `server.js` (Lyra Starter Game) — but **no Unreal project files** (`.uproject`, C++ source) were found in the tree listings read on 2026-12-04. The Unreal line is a label and a bootstrap script, not code in this repo |

## 6. Environment files

- `.env.example` is the only committed env file. Key names: `GEMINI_API_KEY`, `APP_URL`, `GITHUB_PAT`. Values are placeholders — real values live in `.env` or GitHub secrets, never in this file or any doc.
- `.gitignore` excludes `node_modules/`, `build/`, `dist/`, `coverage/`, `*.log`, and `.env*` (with `!.env.example` re-included). That part of the chain is correct and verified.
