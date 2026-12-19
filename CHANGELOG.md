# Changelog

## [0.8.2] — 2026-12-19
### Fixed
- `/analyze-log` said it calls Claude Haiku 4.5; it calls Claude Opus 5.5 (low effort), like the web app. The skill FAQ no longer refers to Haiku

### Security
- `semver` 6.x (dev dependency, via the build toolchain) updated: ReDoS in range parsing (GHSA-rfgr-cjwv-66j6)
- `SECURITY.md`: report vulnerabilities privately through GitHub

### Changed
- GitHub Actions are pinned to commit SHAs (Dependabot keeps them updated)

## [0.8.1] — 2026-11-15
### Security
- `minimatch` 10.2.6 → 11.0.8 through an npm override: the 10.x line had a denial-of-service issue (Dependabot alert #60). Even the latest ESLint still asks for 10.x, so the override stays until it moves to 11. Development dependency only
- CI workflows declare read-only token permissions

### Changed
- `@anthropic-ai/sdk` 1.7.0 → 1.8.0
- TypeScript 5.9 → 6.0 (development only). TypeScript 7 is skipped for now because typescript-eslint doesn't support it yet

## [0.8.0] — 2026-11-10
### Changed
- Analyses run on **Claude Opus 5.5** (`claude-opus-5-5`) instead of Opus 4.7, in the web app and in `/analyze-log`. Opus 5.5 always thinks before answering, so effort is set to `low`: measured on two NetWorker/PPDM logs, that kept the cost per analysis ($0.043–0.051) and the time to first words (under 1 s) in line with Opus 4.7 and gave the same diagnoses, while the default effort (`medium`) doubled the cost and delayed the first words by 15–20 s
- `max_tokens` 2048 → 8000, because thinking and the report share the limit
- `@anthropic-ai/sdk` 0.95 → 1.7 (API version `2026-10-21`; the SDK now sends the key as `Authorization: Bearer`)
- Removed the obsolete `anthropic-beta: prompt-caching-2024-07-31` header; prompt caching is generally available and still on

### Fixed
- Batch mode read only the first content block, which on a thinking model is the (empty) thinking block, so each file's analysis would have come back blank. It now joins the text blocks
- Refusals are handled: if Claude declines, the request is retried on a fallback model (`fallbacks: "default"`), and if that declines too the user gets a clear message instead of an empty report. A report cut off at the length limit says so

### Added
- Unit tests for the request settings and the report-text extraction (44 tests in total)

## [0.7.5] — 2026-11-10
### Security
- `minimatch` 10.2.6 → 11.0.5 under `@typescript-eslint/typescript-estree` via a scoped npm `overrides` entry: fixes GHSA-g3hv-75wg-m249 (moderate, ReDoS via globparts amplification). Upstream typescript-eslint still pins `^10`, so the override stays until it moves to 11. Dev-only; `npm audit` now reports 0 vulnerabilities including dev dependencies

### Changed
- `next` and `eslint-config-next` 16.4.5 → 16.4.6 (patch release)

## [0.7.4] — 2026-11-07
### Security
- `next` and `eslint-config-next` 16.3.8 → 16.4.5: fixes critical unauthenticated remote code execution in `use cache` functions and further high-severity Next.js advisories; `npm audit --omit=dev` reports 0 vulnerabilities
- `vitest` / `@vitest/coverage-v8` → 5.1.0 and `vite` → 8.3.6 (dev): code injection via manual mock registration, and files outside `server.fs.allow` being served
- Known, dev-only: `minimatch` (moderate) via the ESLint toolchain; npm's only suggested fix is downgrading `eslint-config-next` to 15

## [0.7.3] — 2026-10-12
### Fixed
- Claude Code plugin manifest passes `claude plugin validate`: `repository` is a URL, `license` is MIT and the unsupported `components` field is gone; the `/analyze-log` command in `.claude/commands/` is now declared, so it loads
- Install docs: the plugin is now installed from the Moodswing9 marketplace (`claude plugin marketplace add Moodswing9/claude-plugins`, then `claude plugin install backup-log-analyzer@moodswing9`). The previously documented `npx skills add` installs only the skill, not the slash commands

### Added
- CI validates the plugin manifest on every push and pull request

## [0.7.2] — 2026-10-08
### Security
- Upgrade `next` and `eslint-config-next` 16.3.6 → 16.3.8: fixes SSRF in Image Optimization, SSG/ISR cache poisoning, Draft Mode leakage via `use cache`, metadata image route disclosure and dev-server MCP endpoint disclosure (GHSA-cjq9-62q9-8jv4, GHSA-mcj8-r9mp-w47p, GHSA-4jqv-mc3x-m676, GHSA-3w37-wq28-93x7, GHSA-f87g-xv8r-7p7x, GHSA-39w2-rjm5-chcv)
- `npm audit fix` for `sharp` (librsvg CVE) and `source-map-js`; `npm audit --omit=dev` reports 0 vulnerabilities
- Known, dev-only: `braces` advisory GHSA-vfj7-8cjw-p6xm via the ESLint toolchain has no fixed release yet

### Changed
- Upgrade `vitest` and `@vitest/coverage-v8` 2.1.9 → 5.0.1 (vite 5 → 8), clearing the vitest/vite dev-dependency advisories
- Require Node.js ≥ 22.12 (`engines`); CI matrix moves from Node 20/22 to 22/24 (Node 20 is end-of-life). `@types/node` → ^22

## [0.7.1] — 2026-09-24
### Security
- Upgrade `next` and `eslint-config-next` 16.2.6 → 16.3.6, fixing critical/high Next.js advisories (Image Optimization RCE, Middleware/Proxy bypass, SSRF, cache confusion) and the bundled `sharp`, `postcss` and `nanoid` advisories — `npm audit --omit=dev` now reports 0 vulnerabilities

### Fixed
- `GET /api/health` reported version `0.3.0`; it now reads the version from `package.json`
- README badge and `.claude-plugin/plugin.json` versions synced
- ESLint errors resolved (removed `as any` casts on cached system prompts, unused test import, documented the post-mount history load)

### Changed
- CI runs `npm run lint` in addition to tests

## [0.7.0] — 2026-07-16
### Added
- **Analysis history** — the last 20 analyses are saved to `localStorage`; the history panel shows timestamp, label and mode, with Load, Delete and Clear all

## [0.6.0] — 2026-07-14
### Added
- **Batch mode** — analyze up to 5 log files at once (upload or paste); each file goes through the taxonomy fast-path, then Claude, and results are merged into one Markdown report

## [0.5.0] — 2026-07-10
### Added
- **Structured error taxonomy** (`src/lib/error-taxonomy.ts`) — 12 known patterns (6 PPDM, 4 NetWorker, 2 Data Domain) classified offline with error code, root cause and fix commands; no API call when a pattern matches
- 16 taxonomy unit tests

## [0.4.0] — 2026-06-10
### Changed
- Log analysis upgraded from Claude Haiku 4.5 to Claude Opus 4.7, with prompt caching on both system prompts
- `SKILL.md` and `/analyze-log` command synced to Opus 4.7
- README screenshot from the live Vercel deployment

## [0.3.0] — 2026-05-23
### Added
- **Diff Mode** — compare two log captures (reference vs current) to surface regressions, resolved issues, and changed patterns
- Streaming UX: bouncing dots while waiting for first chunk; blinking cursor while stream is writing
- Download as `.md` button — saves dated markdown file (`analysis-YYYY-MM-DD.md`)
- `GET /api/health` endpoint returning `{status, version, ts}`
- `src/lib/redact.ts` extracted as standalone module with 16 vitest unit tests
- `src/__tests__/rateLimit.test.ts` — 6 tests for rate limiter using `vi.useFakeTimers()`
- GitHub Actions CI — vitest on Node 20 and 22

### Changed
- Copy button shows "Copied!" confirmation for 2 seconds after click

## [0.2.0] — 2026-04-15
### Added
- Server-side PII redaction: Bearer/Basic tokens, AWS key IDs, AWS secret keys, DB connection strings, PEM private keys, emails, IPv4 addresses
- Per-IP rate limiting: 10 requests per 60-second window, 429 on breach
- Copy Analysis button

## [0.1.0] — 2026-04-01
### Added
- Streaming log analysis via Claude Haiku 4.5
- Severity badge (CRITICAL / HIGH / MEDIUM / LOW / INFO) extracted from markdown response
- Structured markdown output: Summary, Issues Detected, Root Causes, Recommended Actions, Prevention
- 50,000-character input limit with character counter
- Next.js 16 App Router, Tailwind CSS, deployed on Vercel
