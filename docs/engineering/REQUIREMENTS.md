# Requirements completion register — namaste-wix-headless-nextjs

| Field | Value |
|---|---|
| Repository | [Souravsuvro/namaste-wix-headless-nextjs](https://github.com/Souravsuvro/namaste-wix-headless-nextjs) |
| Default branch | `feat/app-pages-menu-order-bar` |
| Visibility | public |
| Primary language | TypeScript |
| Last push seen | 2026-12-08 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Headless restaurant storefront on Next.js using Wix eCommerce, Bookings, and CMS. Default branch is `feat/app-pages-menu-order-bar`, not `main`.

- **Live:** No homepage set.
- **Host:** Next.js. Do not assume Vercel until a vercel.json exists (it does not at the root).
- **Stack evidence:** Next.js, TypeScript, Tailwind. Open branches: `main`, `add-main-pages`, `fix/phase-1-wix-env-and-business-data`.
- **GitHub description:** Wix Headless Restaurant Platform — Full-stack Next.js app with Wix eCommerce, Bookings, and CMS APIs. Headless restaurant website with food 

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `add-main-pages`
- `feat/app-pages-menu-order-bar` **(default)**
- `fix/phase-1-wix-env-and-business-data`
- `main`

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-fb9dfeb05e`
- `imgbot`

## Open pull requests (do not merge from a docs pass)

- #5 [ImgBot] Optimize images (`imgbot` → `feat/app-pages-menu-order-bar`)
- #4 Bump the npm_and_yarn group across 1 directory with 14 updates (`dependabot/npm_and_yarn/npm_and_yarn-fb9dfeb05e` → `feat/app-pages-menu-order-bar`)

## Register

### REQ-WH-001 — Default branch is the feature branch

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** The repository default shall stay `feat/app-pages-menu-order-bar` until the owner merges it. Agents shall not recreate `main` as if it were the latest menu/order work.
- **Rationale:** GitHub default_branch is this feature branch. Treating `main` as truth drops the order bar.
- **Acceptance:**
  - [x] default_branch metadata is `feat/app-pages-menu-order-bar`
- **Evidence:** GitHub repository metadata.
- **Stop rule:** Do not fast-forward `main` over it. Do not open a second order-bar implementation.

### REQ-WH-002 — Wix env and business facts

- **Status:** `OPEN`
- **Priority:** P0
- **Statement:** Environment variable names and business facts shall follow `fix/phase-1-wix-env-and-business-data`. Secrets stay in the host, never in git.
- **Rationale:** That branch exists because env and facts drifted.
- **Acceptance:**
  - [x] Branch exists
  - [ ] Not merged in this audit
- **Evidence:** Branch list.
- **Stop rule:** Do not invent new `WIX_*` variable names on another branch.

### REQ-WH-003 — ImgBot and Dependabot are not product work

- **Status:** `OPEN`
- **Priority:** P2
- **Statement:** PRs #5 (ImgBot) and #4 (npm group) target the default branch and shall be reviewed separately from menu features.
- **Rationale:** Image optimization and dependency bumps must not ride with checkout changes.
- **Acceptance:**
  - [x] Both PRs are open
- **Evidence:** GitHub PR list.
- **Stop rule:** Do not commit product changes onto `imgbot` or `dependabot/*`.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
