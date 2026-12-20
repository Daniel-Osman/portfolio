# Tasks - portfolio

**Project:** daniel-osman-portfolio
**Source:** `tasks/plan.md` (milestones 1-2) + `docs/OPENCODE_TASK.md` acceptance criteria
**Plan:** `tasks/plan.md` - the milestones this ledger was cut from; it supersedes `docs/IMPLEMENTATION_PLAN.md`, kept in `docs/` as the dated source record.
**Project gate** (from `AGENTS.md` Commands and `NOW.md` Gates, not per feature): `npm ci` -> `npx tsc --noEmit` -> `npm run lint` -> `npm run build` -> `npm run format:check`, then a browser pass on `next start` at 1440 and 360.

**Closed records:** 24 closed tasks live in `HISTORY.md` as `M-01`–`M-24`; the 2026-11-15 migration exception for F-01–F-09 (`Verify: -`) is preserved there. This ledger keeps open tasks and one-line pointers.

- [x] **F-01** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-01

- [x] **F-02** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-02

- [x] **F-03** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-03

- [x] **F-04** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-04

- [x] **F-05** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-05

- [x] **F-06** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-06

- [x] **F-07** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-07

- [x] **F-08** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-08

- [x] **F-09** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-09

- [x] **F-10** — closed 2026-11-15; closure date UNVERIFIED — ledger migration date (no commit recorded) — record: HISTORY M-10

- [x] **F-11** — closed 2026-11-19 (no commit recorded) — record: HISTORY M-11

- [x] **F-13** — closed 2026-11-20; date from F-15/F-17 same-day record (no commit recorded) — record: HISTORY M-12

- [x] **F-14** — closed 2026-11-20; date from F-15/F-17 same-day record (no commit recorded) — record: HISTORY M-13

- [x] **F-15** — closed 2026-11-20 (`192cbe4`) — record: HISTORY M-14

- [x] **F-16** — closed 2026-11-20 (`0bb9a09`) — record: HISTORY M-15

- [x] **F-17** — closed 2026-11-20 (`a4dfd8e`) — record: HISTORY M-16

- [x] **F-18** — closed 2026-11-20 (`ca5395f` then `f0113ad`) — record: HISTORY M-17

- [x] **F-19** — closed 2026-11-20 (`33db0c2`) — record: HISTORY M-18

- [x] **F-20** — closed 2026-11-20 (`9be2cd1`) — record: HISTORY M-19

- [x] **F-21** — closed 2026-11-20 (`058bd39`) — record: HISTORY M-20

- [x] **F-23** — closed 2026-11-20 (no commit recorded) — record: HISTORY M-21

- [ ] **F-12** - Custom domain `danielosman.com` on the Vercel project
    - Acceptance: apex `A 76.76.21.21` and `www` `CNAME cname.vercel-dns.com` added at Cloudflare with the proxy off, domain verified in Vercel, certificate issued, `https://danielosman.com` returns 200, MX / SPF / `mail` records untouched.
    - Open (2026-11-20): the domain is live — 200 on five routes, `ssl_verify_result=0`, `www` 308 → apex, aliased in Vercel — so what remains is the MX / SPF / `mail` record re-check; the DNS table in `NOW.md` is still the 2026-11-19 measurement.
    - Verify: `vercel domains inspect danielosman.com`
    - Files: -

- [x] **F-22** — closed 2026-11-20 (no commit recorded) — record: HISTORY M-22

- [x] **F-24** — closed 2026-11-20 (no commit recorded) — record: HISTORY M-23

- [x] **F-25** - closed 2026-11-21 (no commit recorded) - record: HISTORY M-24

- [x] **F-26** - fit-cv portfolio entry with live front door link - closed 2026-12-20 (browser-passed before tick; this commit carries the entry)
    - Acceptance: one appended `fit-cv` entry (index 08, existing 01-07 untouched, not featured, no `page` so the card links out) with `link` = verified live Pages URL https://daniel-osman.github.io/fit-cv/ (fit-cv run 50640599154 success; live 200 + title in the fit-cv ledger); new "Open source" status + exhaustive statusNotes entry (every existing note denies public release, so none fitted a shipped PyPI project); visibly labelled placeholder thumb; /projects card href is the Pages URL.
    - Verify: `npx tsc --noEmit` 0 → `npm run lint` 0 → `npm run build` 0 → browser pass on `next start` (`link "fit-cv"` /url: https://daniel-osman.github.io/fit-cv/). `npm run format:check` 1 on pre-existing untouched HISTORY/m20-m01.md + HISTORY/m24-m21.md only (touched files prettier-check 0) - recorded in evidence, not repaired here. Evidence: docs/evidence.md F-26 section.
    - Files: src/app/data/projects.ts, src/app/data/status.ts, src/app/components/projects-view.tsx (link fallback + external click pass-through; the link field rendered nowhere before), public/projects/fit-cv/preview.svg, docs/evidence.md, tasks/todo.md, NOW.md.
    - Harness note: PowerShell execution policy blocks npm.ps1/npx.ps1 shims on this box → npm.cmd/npx.cmd used throughout; the portfolio writer lock lapsed during the 11-minute npm ci and was re-taken, never forced.
