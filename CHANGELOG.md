# Changelog

All notable changes to this project will be documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Changed (2026-12-02; owner: "approve Slice 2" of booking-platform `plans/2026-12-02-widget-email-required.md`)
- `index.html` now loads `assets/booking-widget.91b4ba38.js` and `assets/booking-widget.f9752625.css` (booking-platform `555d546`, built from a clean export; SHA-256 `91b4ba38…` and `f9752625…`), with the unchanged theme `booking-widget.theme.856c0ad2.css`. The details step now requires an email and checks it with the server's own rule before the customer can continue; before, the field said "Optional – for appointment reminders." although every booking without a valid email was rejected at the last step, after a slot hold (booking-platform audit finding F-BP-004). Nothing else on the page changes.
- The previous files `booking-widget.39815412.js` and `booking-widget.70e439a1.css` stay in `assets/` and on the server: rollback is pointing `index.html` back at them. The manage page (`manage/index.html`) is unchanged and keeps its own files.

### Added (2026-11-22; LIVE on the server, owner: "place the Jones manage page")
- `manage/index.html` — the customer manage page (`https://jones-barbor-shop.craftandconscious.com/manage/`): the booking widget in `data-mode="manage"`, where a customer opens the emailed link `/manage/#<token>` to see the booking, cancel it or move it to another time. `noindex`, `referrer no-referrer`, no third-party request (no font host, no analytics); the token stays after the `#` and the widget removes it from the address. `data-resend-link` is off until the shop's email is on. It is not linked from any page and no email is sent yet (R-018), so nothing points to it.
- `assets/booking-widget.9fe9bce3.js`, `assets/booking-widget.544f5b4b.css` — the widget build that has manage mode (booking-platform `f8848e0`; SHA-256 `9fe9bce3…` and `544f5b4b…`, the same bytes the end-to-end proof drove). The manage page loads them with the existing theme `assets/booking-widget.theme.856c0ad2.css`. The booking page `index.html` still loads the 2026-11-18 files; it is unchanged.
- Placed on the VPS with the parallel-page pattern (read-only preflight, `.part` then `mv -n`, `root:root` 644, server-side SHA-256 equal to the name, assets first and the page last). Undo: `rm --` of those three paths and the `manage` directory; no restart or reload.

### Added (2026-11-18; the three assets were first placed on the server as an unlinked preview, then used by the live page)
- `assets/booking-widget.39815412.js`, `assets/booking-widget.70e439a1.css` — the rebuilt booking widget (grouped times, accessibility, "Add to calendar") and its stylesheet, built from booking-platform commit `fed5f34`; file names carry the first 8 hex of each file's SHA-256 so browsers cannot mix old and new files
- `assets/booking-widget.theme.856c0ad2.css` — the shop's dark gold theme as the widget's `--bw-*` colour variables (WCAG 2.1 AA; five values nudged to pass: red button, "no times" text, input border, focus ring, error text)
- `booking-next.html` — a parallel preview page (not linked, `noindex`) that loaded the new files for the owner's review; removed again on 2026-11-18 (see Removed)
- `plans/2026-11-18-new-booking-widget-parallel-page.md`

### Changed (cutover, LIVE on the server since 2026-11-18, owner: "I accept, put the new widget on the live page")
- `index.html` — loads the versioned widget stylesheet and then the shop theme (the order matters: the theme's variables must win) and the versioned script; the 29 inline colour rules written for the old widget are replaced by a 3-rule layout block (flush card, font, step-dot alignment); the `.bw-fallback` rules are kept. Copied by hand as root over SSH after a whole-web-root snapshot (`/var/www/jones-barbor-shop.snapshot-pre-widget-v2-20261118T182440Z`, never served); the old `assets/booking-widget.js` and `.css` were left in place. Rollback: copy the snapshot's `index.html` back (sha256 prefix `c5806afedf8f20ec`)

### Removed (2026-11-18, owner: "do the cleanup, remove the preview page")
- `booking-next.html` — the preview page, deleted from the web root on the server (`rm --` of that one path after its hash `ec1cb2997c543af8` was checked; the other 21 files are unchanged) and from the repository; to restore it, `git show f04f1c6:booking-next.html`. The three hash-named widget files stay (the live page uses them).

### Fixed (documentation)
- `docs/DEPLOYMENT.md` — corrected from verified facts: the live site is served by nginx on the VPS and changes only when files are copied there (GitHub Pages is a secondary mirror that rebuilds on every push to `main` and cannot book, because the API's CORS allows only the shop's origin); the booking API runs under systemd, not PM2; the placement, snapshot and rollback procedure of the 2026-11-18 release is written down

---

## [1.15.4] — 2026-07-29

### Added
- `MODEL_SELECTION_GATE.md` — required model-selection brief for substantial AI-assisted work
- `PROMPT_MODEL_SELECTION_GATE.md` — reusable prompt for invoking the model-selection gate

### Changed
- `AGENTS.md` and `CLAUDE.md` — require the model-selection brief before substantial AI-assisted
  work, including explicit Codex-vs-Claude Code routing when VS Code is the current surface
- `ai/agents/AGENT_HANDOFF_TEMPLATE.md` — adds a model usage record section for handoffs

> Governance/docs only — no site, code, deployment, or runtime behavior change. Work commit
> `b915062`.

### Tag / Snapshot
`v1.15.4__model-selection-gate__commit-b915062`

---

## [1.15.3] — 2026-07-24

### Fixed
- `STATUS.md`, `CONTEXT.md`, `ROLLBACK_PLAN.md`, `docs/DEPLOYMENT.md`,
  `docs/governance/REPOSITORY_HANDOFF_CONFIG.md` — all documented the booking API as running under
  systemd (`booking-platform.service`); verified via read-only checks on the live VPS that this
  unit has been inactive since 2026-06-16, the same day the real process was migrated to PM2
  (`booking-platform`, cluster mode, id 0). Corrected all commands and references.

> Docs-only — no restart, deploy, or config change performed on the VPS. Work commit `42b3b77`.

### Tag / Snapshot
`v1.15.3__pm2-docs-correction__commit-42b3b77`

---

## [1.15.2] — 2026-07-24

### Fixed
- `docs/VERSIONING.md` — release history table stopped at v1.14.0 despite the repo being at v1.15.1;
  backfilled the two missing rows (v1.15.0, v1.15.1) using the real commit/tag data already recorded
  here and in git tags

### Added
- `docs/governance/REPOSITORY_HANDOFF_CONFIG.md` — repository-specific handoff configuration
  (validation contract, snapshot destination, deployment contract). `deploy_vps` authorization
  explicitly `requires_separate_explicit_authorization` — not granted this release.

> Workflow/docs only — no site, code, or runtime behavior change. No deployment occurred.
> Work commits `f674697`, `b770fb2`.

### Tag / Snapshot
`v1.15.2__versioning-table-sync__commit-b770fb2` (tag applied at final HEAD, after both commits)

---

## [1.15.1] — 2026-06-26

### Added
- `prompts/repo_push_handoff_snapshot_tag_prompt_snapshot_naming_refined.md` — refined repo push/handoff/snapshot/tag workflow prompt with strict descriptive snapshot-folder naming (`vX.Y.Z__work-desc__commit-HASH`) and a mandatory RepoBackups path confirmation step

> Workflow tooling only — no site, code, or runtime behavior change. Work commit `ee6d64b`.

---

## [1.15.0] — 2026-06-16

### Changed
- `index.html` — `data-api-url` changed from `http://localhost:3000` to `https://jones-barbor-shop.craftandconscious.com/api` (production HTTPS endpoint)
- `index.html` — `data-service-id` updated to `cmqejj538000412vsed526d5u` (seeded production ID)
- `index.html` — `data-location-id` updated to `cmqejj534000212vsf1pmccpy` (seeded production ID)

### Added
- HTTPS booking API live: Let's Encrypt TLS, nginx `/api/` reverse proxy, systemd `booking-platform.service` on port 3001
- `assets/booking-widget.js` and `assets/booking-widget.css` deployed to VPS static root

### Tag / Snapshot
`v1.15.0__https-booking-platform__commit-91d81a0`

---

## [1.14.0] — 2026-06-14

### Added
- `.claude/agents/repo-cartographer.md` — repo structure mapper, read-only ([`9341635`](../../commit/9341635))
- `.claude/agents/project-steward.md` — source-of-truth alignment checker, read-only ([`9341635`](../../commit/9341635))
- `.claude/agents/slice-planner.md` — vertical slice planner, read-only ([`9341635`](../../commit/9341635))
- `.claude/agents/debugger.md` — single-bug investigator, minimal fix ([`9341635`](../../commit/9341635))
- `.claude/agents/test-verifier.md` — safe verification runner, pass/fail reporter ([`9341635`](../../commit/9341635))
- `.claude/agents/security-reviewer.md` — security risk reviewer, read-only ([`9341635`](../../commit/9341635))
- `.claude/agents/docs-promoter.md` — session-to-docs promotion advisor, read-only ([`9341635`](../../commit/9341635))

### Tag / Snapshot
`v1.14.0__sub-agents__commit-9341635`

---

## [1.13.0] — 2026-06-14

### Added
- `ai/README.md` — AI engineering memory folder guide ([`c0164b3`](../../commit/c0164b3))
- `ai/ai.config.json` — AI memory config: paths, rules, version ([`c0164b3`](../../commit/c0164b3))
- `ai/agents/AGENT_HANDOFF_TEMPLATE.md` — sub-agent invocation template ([`c0164b3`](../../commit/c0164b3))
- `ai/agents/AGENT_ROSTER.md` — available agents and when to use them ([`c0164b3`](../../commit/c0164b3))
- `ai/agents/AGENT_USAGE_RULES.md` — agent guardrails, workflow, hard limits ([`c0164b3`](../../commit/c0164b3))
- `ai/checkpoints/`, `ai/patterns/`, `ai/prompts/`, `ai/reports/` — folder placeholders ([`c0164b3`](../../commit/c0164b3))
- `ai/sessions/debug/`, `ai/sessions/designs/`, `ai/sessions/features/`, `ai/sessions/optimization/` — session folder placeholders ([`c0164b3`](../../commit/c0164b3))
- `ai/templates/` — 7 session templates: ai_prompt, api_design, checkpoint, debug, design, feature, pattern ([`c0164b3`](../../commit/c0164b3))

### Tag / Snapshot
`v1.13.0__ai-system__commit-c0164b3`

---

## [1.12.0] — 2026-06-14

### Added
- `START_HERE.md` — unified project starter kit orientation and workflow guide ([`10a5f0a`](../../commit/10a5f0a))
- `PROJECT_BRIEF.md` — project goal, users, core action, success criteria, risks ([`10a5f0a`](../../commit/10a5f0a))
- `PLAN.md` — active project plan and current vertical slice ([`10a5f0a`](../../commit/10a5f0a))
- `PHASE_GATES.md` — phase gate status (Gates 1–4 complete, Gate 5 in progress) ([`10a5f0a`](../../commit/10a5f0a))
- `BACKLOG.md` — work queue: Build Now / Build Next / Build Later / Maybe / Do Not Build ([`10a5f0a`](../../commit/10a5f0a))
- `SLICE_REVIEWS.md` — post-slice review log; seeded with Group 1 review ([`10a5f0a`](../../commit/10a5f0a))
- `LESSONS_LEARNED.md` — lessons log; seeded with 3 lessons from this session ([`10a5f0a`](../../commit/10a5f0a))
- `AGENTS.md` — agent instructions, commit rules, sub-agent workflow, quality gate rules ([`10a5f0a`](../../commit/10a5f0a))
- `PROGRESS_NOTES.md` — historical progress log; seeded with v1.10.0 and v1.11.0 entries ([`10a5f0a`](../../commit/10a5f0a))
- `DECISION_LOG.md` — key decisions log; seeded with 4 active decisions ([`10a5f0a`](../../commit/10a5f0a))

### Tag / Snapshot
`v1.12.0__root-tracking__commit-10a5f0a`

---

## [1.11.0] — 2026-06-14

### Added
- `DONE_CRITERIA.md` — defines done criteria for every slice type (feature, debug, design, migration) ([`c047563`](../../commit/c047563))
- `CHANGE_CONTROL.md` — defines what AI agents may edit freely, what requires approval, and what is never automatic ([`c047563`](../../commit/c047563))
- `REPO_HEALTH_CHECK.md` — baseline snapshot of repo stack, important files, risks, and verification status ([`c047563`](../../commit/c047563))
- `ROLLBACK_PLAN.md` — escape path template for migrations and risky changes ([`c047563`](../../commit/c047563))
- `PROJECT_RISK_REGISTER.md` — open and closed risk log, seeded with known Jones Barber Shop risks ([`c047563`](../../commit/c047563))
- `ai/agents/AGENT_REVIEW_GATES.md` — mandatory gate rules for sub-agent invocation by change type ([`c047563`](../../commit/c047563))

### Tag / Snapshot
`v1.11.0__quality-gates__commit-c047563`

---

## [1.10.0] — 2026-05-20

### Added
- `assets/booking-widget.js` — booking widget redesigned to 3-step flow: (1) customer info, (2) service + preferred barber dropdowns loaded live from API, (3) available time slots + notes ([`17a9246`](../../commit/17a9246))
- `assets/booking-widget.js` — new `GET /catalog/options?locationId=X` API endpoint integration; services and barbers are fetched dynamically, not hardcoded ([`17a9246`](../../commit/17a9246))
- `assets/booking-widget.js` — 12-hour AM/PM time format on slot grid (e.g. "9:00 AM", "2:30 PM") ([`67a1a19`](../../commit/67a1a19))

### Changed
- `assets/booking-widget.css` — dark theme color scheme: gold labels (`#f5b544`), warm cream text (`#f0ede4`), gold-tinted borders; overrides moved to end of file so cascade order is correct ([`67a1a19`](../../commit/67a1a19))
- `index.html` — booking widget `<style>` block: `#booking-widget { padding: 0 }` removes redundant outer padding; `.bw-root { border: none }` removes nested inner border (`.form-card` provides the outer border); `select` and `option` elements styled for dark theme ([`67a1a19`](../../commit/67a1a19))

### Fixed
- `index.html` — step indicator misalignment: `line-height: 1` corrects Space Grotesk vertical offset inside dot circles; `align-self: center` anchors the 2px connecting line in the flex row ([`67a1a19`](../../commit/67a1a19))

### Tag / Snapshot
`v1.10.0__three-step__commit-67a1a19`

---

## [1.9.9] — 2026-05-19

### Fixed
- `index.html` — reverted `data-api-url` to `http://localhost:3000` for local dev; previous release (`v1.9.8`) incorrectly set it to the VPS address ([`eaa2b40`](../../commit/eaa2b40))

### Tag / Snapshot
`v1.9.9__dev-api-url__commit-eaa2b40`

---

## [1.9.8] — 2026-05-19

### Fixed
- `assets/booking-widget.js` — rebuilt with `process.env.NODE_ENV` replaced at build time; widget no longer crashes silently in browser ([`2975d62`](../../commit/2975d62))
- `assets/booking-widget.css` — rebuilt from latest source; dark-theme overrides prepended so widget UI is visible on `#12121e` surface ([`2975d62`](../../commit/2975d62))
- `index.html` — `data-api-url` restored to `http://74.208.9.49:3001`; seed IDs updated to current database values ([`2975d62`](../../commit/2975d62))

### Added
- `index.html` — `.bw-fallback` HTML + CSS: displays phone CTA when booking API is unreachable instead of a blank box ([`2975d62`](../../commit/2975d62))

### Tag / Snapshot
`v1.9.8__widget-render__commit-2975d62`

---

## [1.9.7] — 2026-05-15

### Added
- `CONTEXT.md` — stable project background: what this project is, stack, design constraints, canonical docs ([`82bf7c7`](../../commit/82bf7c7))
- `STATUS.md` — present project state: current version, live deployment, what's next, open audit items, blockers ([`82bf7c7`](../../commit/82bf7c7))

### Changed
- `RELEASE_NOTES.md` — backfilled v1.9.4, v1.9.5, and v1.9.6 entries; file now covers v1.0.0–v1.9.6 ([`82bf7c7`](../../commit/82bf7c7))
- `ROADMAP.md` — added v1.9.6 to Completed ([`82bf7c7`](../../commit/82bf7c7))
- `PROGRESS_NOTE.md` — replaced placeholder with full session-end summary (v1.9.4–v1.9.6) ([`82bf7c7`](../../commit/82bf7c7))
- `prompts/Update.md` — added CONTEXT.md and STATUS.md to the target file list ([`82bf7c7`](../../commit/82bf7c7))
- `prompts/Snapshot` — added Mac path option alongside Windows path ([`82bf7c7`](../../commit/82bf7c7))

### Removed
- `prompts/FIRST_PROMPT_BACKEND_DATA_MODEL.md` — moved out of this repo (belongs in booking-platform) ([`82bf7c7`](../../commit/82bf7c7))

### Tag / Snapshot
`v1.9.7__full-context__commit-82bf7c7`

---

## [1.9.6] — 2026-05-15

### Fixed
- `index.html` — `data-api-url` corrected from `http://localhost:3000` to `http://74.208.9.49:3001`; the widget was unable to reach any API on the live site because the dev server address was never replaced ([`0fbc068`](../../commit/0fbc068))

### Tag / Snapshot
`v1.9.6__fix-api-url__commit-0fbc068`

---

## [1.9.5] — 2026-05-14

### Added
- `prompts/Commit notes` — template for GitHub-style commit notes with real hashes, no Co-Authored-By, tag and push convention
- `prompts/Snapshot` — template for archiving repo snapshots to `E:\Projects\RepoBackups\Jones-Barbor-Shop\` named after commit tag
- `prompts/Update.md` — template for multi-file docs updates (RELEASE_NOTES, ROADMAP, CHANGELOG, etc.)
- `prompts/FIRST_PROMPT_BACKEND_DATA_MODEL.md` — Phase 1 backend data model build prompt (TypeScript, Node.js, PostgreSQL, Prisma, 13 models, 10 enums)

### Tag / Snapshot
`v1.9.5__prompt-vault__commit-dfedf5d`

---

## [1.9.4] — 2026-05-14

### Added
- `COMMIT_NOTES.md` — documents commit message format, tag convention, version rules, and push protocol for this repository
- `PROGRESS_NOTE.md` — snapshot of live deployment status, released versions, open audit items, and next recommended work as of v1.9.4

### Changed
- `RELEASE_NOTES.md` — backfilled v1.8.2 and v1.9.0–v1.9.3 entries; file now covers all releases v1.0.0–v1.9.3
- `ROADMAP.md` — added Completed section (v1.4.0 docs, v1.7.0 redesign, v1.9.0–v1.9.3 widget, live deployment); removed resolved Active and Planned items

### Tag / Snapshot
`v1.9.4__open-record__commit-2039482`

---

## [1.9.3] — 2026-05-14

### Fixed
- `index.html` — replaced placeholder `data-service-id` and `data-location-id` on the widget `<script>` tag with real Neon database IDs from seeded Jones Barber Shop data (Standard Cut: `cmp4e8n600004nocrj81r59y6`, Main Street: `cmp4e8n570002nocre1fi7bvk`) ([`9b20ce4`](../../commit/9b20ce4))

### Tag / Snapshot
`v1.9.3__fix-widget-ids__commit-9b20ce4`

---

## [1.9.2] — 2026-05-14

### Fixed
- `index.html` — removed `data-reveal` attribute from the `#booking-widget` container; the scroll-reveal IntersectionObserver does not fire correctly for React-injected content, leaving the widget invisible at `opacity: 0` ([`f6aef01`](../../commit/f6aef01))

### Tag / Snapshot
`v1.9.2__fix-widget-reveal__commit-f6aef01`

---

## [1.9.1] — 2026-05-14

### Fixed
- `assets/booking-widget.css` — added; Vite library builds emit CSS separately from the JS bundle. Only the JS was copied initially, leaving the widget unstyled ([`81cb25a`](../../commit/81cb25a))
- `index.html` — added `<link rel="stylesheet" href="./assets/booking-widget.css">` to `<head>`

### Tag / Snapshot
`v1.9.1__fix-widget-css__commit-81cb25a`

---

## [1.9.0] — 2026-05-13

### Added
- `assets/booking-widget.js` — booking widget UMD bundle, built from booking-platform widget source

### Changed
- `index.html` — replaced the 3-step placeholder booking form (`form-card` div) with `<div id="booking-widget" class="form-card">` container; removed the dead multi-step form JS handler block; added Jones dark-theme CSS overrides (`.bw-*` class targeting); added widget `<script>` tag with `data-api-url`, `data-container`, `data-service-id`, `data-location-id` attributes ([`91ad411`](../../commit/91ad411))

### Tag / Snapshot
`v1.9.0__booking-widget-embed__commit-91ad411`

---

## [1.8.2] - 2026-05-08 - Open Book

### Fixed
- `RELEASE_NOTES.md` — backfilled all 11 releases (v1.0.0 – v1.8.1) including previously undocumented v1.6.0 Local Photography; file now matches the `/releases/` vault in full ([`b6d766b`](../../commit/b6d766b))
- `releases/v1.8.2-2026-05-08-Open-Book.md` — release snapshot added

### Tag / Snapshot
`v1.8.2__open-book__commit-b6d766b`

---

## [1.8.1] - 2026-05-08 - Full Record

### Fixed
- `CHANGELOG.md` — backfilled all missing entries from v1.2.0 through v1.8.0, reconstructed undocumented v1.6.0 Local Photography from git history, and wired all version diff links to real tags ([`263dcae`](../../commit/263dcae))
- `releases/v1.8.1-2026-05-08-Full-Record.md` — release snapshot added

### Tag / Snapshot
`v1.8.1__full-record__commit-263dcae`

---

## [1.8.0] - 2026-05-08 - Sharp Eye

### Added
- `plans/2026-05-08-full-site-audit.md` — full site diagnostic audit covering runtime behavior, accessibility, security, SEO, performance, structural integrity, and documentation drift across all canonical docs and `index.html`
- `releases/v1.8.0-2026-05-08-Sharp-Eye.md` — release snapshot

### Tag / Snapshot
`v1.8.0__sharp-eye__commit-eb79816`

---

## [1.7.2] - 2026-05-04 - True Line

### Fixed
- `.btn-primary` — applied asymmetric horizontal padding (`right: 1.8rem / left: 1.2rem`) to compensate for the optical right-shift of uppercase text inside the pill button, achieving visual dead-center alignment ([`299bf11`](../../commit/299bf11))

### Tag / Snapshot
`v1.7.2__true-line__commit-299bf11`

---

## [1.7.1] - 2026-05-04 - Lined Up

### Fixed
- `.header-inner` — switched from `flex` + `justify-content: space-between` to a 3-column CSS grid (`auto 1fr auto`) so nav anchors to the center column and the CTA sits right-aligned ([`0894640`](../../commit/0894640))
- `.header-inner nav` — added `display: flex; justify-content: center` so nav links sit centered in the grid's middle column ([`0894640`](../../commit/0894640))
- `.nav-cta` — reduced `gap` from `1rem` to `0.75rem` to tighten the walk-in label and button grouping ([`77cf282`](../../commit/77cf282))
- `.btn-primary` — reduced `letter-spacing` from `0.16em` → `0.06em` → `0` to eliminate the invisible trailing-space offset that made button text appear left-shifted inside the pill ([`98aec0f`](../../commit/98aec0f))

### Tag / Snapshot
`v1.7.1__lined-up__commit-98aec0f`

---

## [1.7.0] - 2026-05-04 - The Chair

### Added — Fonts
- `Bebas Neue` — display headings via Google Fonts
- `Space Grotesk` — body text replacing system-ui stack

### Added — CSS Animations
- `float` — hero card continuous levitate
- `pulse-glow` — gold elements breathe with light
- `gradient-shift` — primary button background color bleed
- `marquee` — reviews auto-scroll in seamless horizontal loop
- `scanline` — CRT scanline sweep across hero
- `preloader-spin` — barber pole stripe animation on load screen
- `bounce-down` — scroll indicator chevron pulse

### Added — JavaScript Modules
- Preloader, Custom cursor, Scroll progress bar, Scroll-aware header, Intersection Observer reveal, Animated counters, Text scramble, Hero parallax, 3D card tilt, Magnetic button, Drag-scroll gallery, Marquee reviews, Multi-step booking wizard

### Changed — Full Section Redesign
- Header/Nav, Hero, About, Services, Barbers, Gallery, Pricing, Reviews, Booking, Footer — cinematic dark-cinema treatment preserving all content, section IDs, dark theme, and 90s soul identity ([`f70fe7f`](../../commit/f70fe7f))

### Tag / Snapshot
`v1.7.0__the-chair__commit-f70fe7f`

---

## [1.6.0] - 2026-05-04 - Local Photography

### Added
- `pics/` — 15 local barbershop JPG files sourced from Pexels ([`7114ae4`](../../commit/7114ae4))

### Changed
- `index.html` — replaced all external Pexels CDN `src` URLs with local `pics/` paths, removing the external image dependency ([`95a66d0`](../../commit/95a66d0))

### Tag / Snapshot
`v1.6.0__local-photography__commit-7114ae4`

---

## [1.5.0] - 2026-05-04 - Release Notes Vault

### Added
- `releases/` — individual GitHub-style release note files for v1.1.0 through v1.4.1, each with title, code name description, What's Changed, snapshot table, and linked Full Changelog ([`ea5608b`](../../commit/ea5608b164091ed17bce0dabc5616660c3665cb5))

### Tag / Snapshot
`v1.5.0__release-notes-vault__commit-ea5608b`

---

## [1.4.1] - 2026-05-04 - DS Store Ignore

### Fixed
- `.gitignore` — added `.DS_Store` and `**/.DS_Store` to prevent macOS metadata files from entering version control ([`61abcc2`](../../commit/61abcc26fd46a61054b5f8a7bae6262e74ad6b99))

### Tag / Snapshot
`v1.4.1__ds-store-ignore__commit-61abcc2`

---

## [1.4.0] - 2026-05-04 - Blueprint

### Added
- `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `REPO_PLANNING.md`, `ROADMAP.md`, `CONTRIBUTING.md`, `.env.example` — full root-level documentation scaffold
- `.claude/settings.json` — Claude Code harness configuration
- `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE.md`
- `docs/STRATEGY.md`, `docs/DESIGN.md`, `docs/CONTENT.md`, `docs/ACCESSIBILITY.md`, `docs/PERFORMANCE.md`, `docs/TESTING.md`, `docs/DEPLOYMENT.md`, `docs/VERSIONING.md`, `docs/workflow/claude-code-workflow.md`
- `plans/PLAN_TEMPLATE.md`, `plans/open-decisions.md`, `plans/2026-05-04-initial-project-docs.md`
- `design/`, `sample-data/` scaffolding

> 26 files, 2,194 insertions — `CHANGELOG.md`, `RELEASE_NOTES.md`, `index.html` preserved untouched ([`5b4804a`](../../commit/5b4804a063d6fcab360266438e34bc8f085c8e10))

### Tag / Snapshot
`v1.4.0__blueprint__commit-5b4804a`

---

## [1.3.0] - 2026-05-04 - Docs Scaffold

### Added
- `Documents/00 Core Documents/` — 11 ordered setup prompts (`00_RUN_FIRST.md` through `10_FIRST_TASK_PLAN_PROMPT.md`)
- `Documents/01 Reference Documents/` — 18 files including `VERSIONING.md` and full `project-planning-stack-template/`
- `Documents/03 Optional Documents/` — `10_CODEX_AND_CLAUDE_IMPLEMENTATION_BRIDGE.md`

> 37 files, 2,810 insertions ([`db584c2`](../../commit/db584c2356b6067b2fdb4207bf4a8ee019a89782))

### Tag / Snapshot
`v1.3.0__docs-scaffold__commit-db584c2`

---

## [1.2.0] - 2026-05-03 - Stable Changelog

### Added
- `CHANGELOG.md` — Keep a Changelog format covering Foundation (v1.0.0) and Marquee (v1.1.0), with diff links between all versions ([`f038b92`](../../commit/f038b928c6fec511a0d326fb8b526df520b8446d))

### Tag / Snapshot
`v1.2.0__stable-changelog__commit-f038b92`

---

## [1.1.0] - 2026-05-03 - Marquee

### Added
- `RELEASE_NOTES.md` — GitHub-style release notes for v1.1.0 ([`72b5629`](../../commit/72b56294fa0376e135db9a97a2a16ba37d75ef53))

### Renamed
- `Jones Barbor Shop.html` → `index.html` — establishes the web-standard entry point, removes spaces from filename, and corrects the "Barbor" typo ([`62c3f70`](../../commit/62c3f70adc63a37659efeb6fd99ab89481b659d4))

### Tag / Snapshot
`v1.1.0__index-rename__commit-62c3f70`

---

## [1.0.0] - 2026-04-03 - Foundation

### Added
- Initial website import — full single-page site for Jones Barber Shop including hero, services, barbers, gallery, pricing, booking, location, and reviews sections ([`75314be`](../../commit/75314be45448429ce0c4fdbac4130cd9c2c7d3bd))
- Repository scaffolding — `.gitignore`, `.gitattributes`, `.vscode/settings.json` ([`96bb8b2`](../../commit/96bb8b2e4fc5cfb7b9042a269a6b2468d12a6bb9))

---

[Unreleased]: ../../compare/v1.9.7__full-context__commit-82bf7c7...HEAD
[1.9.7]: ../../compare/v1.9.6__fix-api-url__commit-0fbc068...v1.9.7__full-context__commit-82bf7c7
[1.9.6]: ../../compare/v1.9.5__prompt-vault__commit-dfedf5d...v1.9.6__fix-api-url__commit-0fbc068
[1.9.5]: ../../compare/v1.9.4__open-record__commit-2039482...v1.9.5__prompt-vault__commit-dfedf5d
[1.9.4]: ../../compare/v1.9.3__fix-widget-ids__commit-9b20ce4...v1.9.4__open-record__commit-2039482
[1.9.3]: ../../compare/v1.9.2__fix-widget-reveal__commit-f6aef01...v1.9.3__fix-widget-ids__commit-9b20ce4
[1.9.2]: ../../compare/v1.9.1__fix-widget-css__commit-81cb25a...v1.9.2__fix-widget-reveal__commit-f6aef01
[1.9.1]: ../../compare/v1.9.0__booking-widget-embed__commit-91ad411...v1.9.1__fix-widget-css__commit-81cb25a
[1.9.0]: ../../compare/v1.8.2__open-book__commit-b6d766b...v1.9.0__booking-widget-embed__commit-91ad411
[1.8.2]: ../../compare/v1.8.1__full-record__commit-263dcae...v1.8.2__open-book__commit-b6d766b
[1.8.1]: ../../compare/v1.8.0__sharp-eye__commit-eb79816...v1.8.1__full-record__commit-263dcae
[1.8.0]: ../../compare/v1.7.2__true-line__commit-299bf11...v1.8.0__sharp-eye__commit-eb79816
[1.7.2]: ../../compare/v1.7.1__lined-up__commit-98aec0f...v1.7.2__true-line__commit-299bf11
[1.7.1]: ../../compare/v1.7.0__the-chair__commit-f70fe7f...v1.7.1__lined-up__commit-98aec0f
[1.7.0]: ../../compare/v1.6.0__local-photography__commit-7114ae4...v1.7.0__the-chair__commit-f70fe7f
[1.6.0]: ../../compare/v1.5.0__release-notes-vault__commit-ea5608b...v1.6.0__local-photography__commit-7114ae4
[1.5.0]: ../../compare/v1.4.1__ds-store-ignore__commit-61abcc2...v1.5.0__release-notes-vault__commit-ea5608b
[1.4.1]: ../../compare/v1.4.0__blueprint__commit-5b4804a...v1.4.1__ds-store-ignore__commit-61abcc2
[1.4.0]: ../../compare/v1.3.0__docs-scaffold__commit-db584c2...v1.4.0__blueprint__commit-5b4804a
[1.3.0]: ../../compare/v1.2.0__stable-changelog__commit-f038b92...v1.3.0__docs-scaffold__commit-db584c2
[1.2.0]: ../../compare/v1.1.0__index-rename__commit-62c3f70...v1.2.0__stable-changelog__commit-f038b92
[1.1.0]: ../../compare/96bb8b2...v1.1.0__index-rename__commit-62c3f70
[1.0.0]: ../../commit/96bb8b2e4fc5cfb7b9042a269a6b2468d12a6bb9
