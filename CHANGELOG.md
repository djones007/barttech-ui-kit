# Changelog

All notable changes to this repository. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-01] — cross-spawn 7.0.6 → 7.1.2 (GHSA-ghv9-86vm-4v8m)

### Fixed
- **`cross-spawn` bumped to 7.1.2 in `package-lock.json`** (dev dependency via ESLint; Windows-only command-injection advisory GHSA-ghv9-86vm-4v8m, affected 7.0.0–7.0.6). Lockfile-only change, no code or production-dependency change. Fix Engine e9e3f58b / 7ab6110a.

## [2026-11-29] — web-core CI pin bumped to `bf79a8c`

### Changed
- **`@barttech/web-core` CI pin bumped to `bf79a8c`** (from `7872a16`) by `tools/web-core-propagate.sh`.

Upstream commits in this bump:

- `bf79a8c` — build(deps-dev): bump the all-dependencies group across 1 directory with 5 updates (#25)
- `76d7f64` — validation.test: lint disable for fresh require (#38)
- `0684ff0` — siteLock: shared signed site-lock cookie token (estate issue 82e6f187) (#37)
- `5d8c0cd` — sentryNoise: drop injected src/preload/document.js canPlayType recursion (#36)
- `54148f4` — web-core gates: follow helper-wrapped primary writes, /cron/ no longer a blanket webhook skip, unreadable files fail (b4bd94c4) (#35)
- `870cd28` — Merge pull request #34 from djones007/fx/2026-11-24-web-core-limiter
- `0d5620e` — web-core: shared rate limiter (durable RPC + pruned sliding window); gates require sanitiser call, await, more success shapes (b4bd94c4)
- `3c102e6` — bartmailOptin: stop lifting suppressions on form submit; gates fail when they check nothing (b4bd94c4) (#33)
- `b2bd655` — vercel-ignore: optional BUILD_PREVIEW_TAG skips repeat preview builds
- `668c6ed` — bartmailOptin: trim + lowercase email before lookup/insert
- `8ec8fa7` — Dependencies: bump minimatch override to ^11.0.7 (GHSA-cf2h-pxjq-68xw)
- `bacba9c` — Add check-foreign-service-key gate (d74fff61)
- `e1f58cb` — bartmailTrigger: report duplicate (already-handled eventId) (#32)
- `a7ce5af` — bartmailTrigger: start or stop a lifecycle sequence by declared tag (#31)
- `e1d16dc` — bartmailOptin: name the tag writer (applied_by 'web') (#30)
- `9b042a2` — Merge pull request #29 from djones007/fix/2026-11-07-purchase-contact-retry
- `e6cf00b` — bartmailPurchase: retry 404 Contact not found (parallel optin race)
- `81e33b1` — metaCapi: accept pre-hashed identity (hashedUserData)
- `9a8be00` — lighthouse-gate: a budget breach must reproduce across confirm rounds (shared-runner TBT noise)
- `d1bd685` — Clear minimatch Dependabot advisories via npm overrides (GHSA-g3hv-75wg-m249)
- `7898efb` — vercel-ignore: optional BUILD_ONLY_REF and BUILD_SKIP_PATHS
- `c1b2769` — Prepaid redeem: public-host check and optional allowlist; weekly dependency audit (#28)
- `e577540` — Tests: neutral fixtures and generic comments (#27)
- `aa4ec36` — Public hygiene: match separator variants; remove leaks the old gate missed
- `548b6d6` — sentryNoise: drop server-action scanner probes (#24)
- `3a027bb` — bartmailMarkRefunded: stamp purchases.refunded_at on a full refund (#23)
- `96a04b4` — sentryNoise: drop Meta iOS in-app browser injected-script throws (#22)
- `9741441` — sentryNoise: drop Meta iOS in-app-browser window._META.IABInnerFrame throws (#21)
- `16231b3` — bartmailEvent: occurredAt, dedupeKey, source + bartmailEventResult
- `18c238a` — sentryNoise: drop Google app (iOS) in-app browser injected-script throws (#20)
- `ea2b6c0` — pageEvents: drop import server-only (golden rule 5, Fix Engine b8461f49) (#19)
- `9088ddf` — Security: bump sanitize-html to 2.18.1 (Dependabot GHSA-x3q4-9hxx-gx8m and 2 more)
- `f099022` — check-sentry-instrumentation: fail when environment is set from NODE_ENV alone (Fix Engine f560d9c5) (#18)
- `e9409f9` — CHANGELOG: palette contrast gate, metaCapi server-only removal and tests
- `87a1387` — metaCapi: drop import server-only (golden rule 5) and add metaCapi.test.ts (CC 30336d7f)
- `242d133` — Add palette contrast gate: static WCAG check for hardcoded colour pairs (CC 7e8f23d2)
- `a4e86c4` — Add migration grants gate: new public tables must GRANT to service_role

`WEB_CORE_REF` is the commit CI fetches its shared gate scripts from and runs with `node`. Bumping it is what makes a gate-script fix take effect here — pinning is why that no longer happens on its own, and adopting a change deliberately is the point.


A propagation push is a production deploy, so it gets an entry like any other. Review the upstream commits above for anything behaviour-affecting in this repo.

## [2026-11-18] — Dependencies: minimatch bumped to 11.0.7+ (GHSA-cf2h-pxjq-68xw)

### Changed
- `overrides.minimatch` raised to `^11.0.7` and lockfile refreshed (resolves 11.0.9). Dev-only path (eslint / typescript-estree / glob), Low severity. No runtime change.

## [2026-10-24b] — Docs: apps with existing tokens skip theme.css

### Changed
- CLAUDE.md: an app that already defines the standard tokens should not import `theme.css` (it would override them in a different colour format).

## [2026-10-24] — First release

### Added
- 21 components adapted from shadcn/ui (new-york style, Tailwind v4): accordion, alert, badge, button, card, checkbox, dialog, dropdown-menu, input, label, popover, progress, select, separator, skeleton, slider, switch, table, tabs, textarea, tooltip.
- `utils.ts` (`cn`), `icons.tsx` (inline SVG chevrons, tick, circle, close — no icon library), `theme.css` (brand-neutral slate/indigo tokens, light and dark, plus `success` and `warning`).
- Self-gating CI (lint, typecheck, third-party font check) and the public-hygiene denylist gate.
