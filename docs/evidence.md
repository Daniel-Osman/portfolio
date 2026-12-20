# Evidence — portfolio

Recorded 2026-10-27 on the staged tree. Windows, Node v24.18.0, npm 11.16.0. `helm/reviewer` has not signed the current tree, so nothing below claims a PASS it did not issue. Each `Index:` is `git write-tree` at the moment of recording; later edits move the hash on, and the handoff hash is the one quoted in the review brief.

## M-01 — PASS (provisional, 2026-10-27)

**Acceptance** (`docs/IMPLEMENTATION_PLAN.md` M1 + `docs/OPENCODE_TASK.md`): Daniel's identity, positioning and navigation replace the reference author's; koi scene and borrowed motifs absent; nav is Home/Projects/About with no unfinished routes; no `daoho.dev`, `Dao-Ho`, original email/social handles or logos in public UI or metadata.

**Changed:** `src/app/{layout,page,not-found}.tsx`, `src/app/about/page.tsx`, `src/app/components/*`, `src/app/data/{profile,projects,status}.ts`, `src/app/globals.css`, `public/projects/*/preview.svg`, app shell (`package.json`, `tsconfig.json`, `next.config.ts`, `eslint.config.mjs`, `.prettierrc.json`), `README.md`, `docs/REFERENCE.md`, `docs/evidence/*.png`.

**Gates** (run on the staged tree, output seen):

- `npx tsc --noEmit` → exit 0, no diagnostics
- `npm run lint` → exit 0, `eslint .` clean
- `npm run build` → exit 0, 13/13 static pages; `/`, `/about`, `/projects`, `/icon.svg`, `/_not-found`, 7 SSG paths under `/projects/[slug]`
- `npm run format:check` → exit 0

**Behavior** (production `next start` on :3001, Chromium 1248, 1440×900 and 360×740, after the taste pass):

- 10 routes → 200 (`/`, `/projects`, seven `/projects/<slug>`, `/about`); `/projects/does-not-exist` → 404 with one `h1`
- Status labels measured visible (non-zero box, `visibility: visible`, `opacity: 1`): home 3/3, `/projects` 7/7, each detail page 2/2 (meta row + current status) — same at 360
- No horizontal overflow on any route at either width; one `h1` per route; zero dead links (`href` missing or `#`), zero external links
- Fonts: only `/_next/static/media/*.woff2` — Geist Sans, Geist Mono, Instrument Serif (normal + italic). **Zero** requests to `fonts.googleapis.com` or `gstatic`.
- Keyboard at 1440: skip link → wordmark → Home → Projects → About → Selected work → About me → All 7 → each project row; `outline: solid 2px` at every stop
- Mobile menu: `aria-expanded` false→true with 3 links, Escape closes and returns focus to the toggle
- `prefers-reduced-motion`: baseline `.page-enter` `animation-name: page-in`, with the preference forced `none` — both directions measured on the same build
- Console: no errors, no hydration mismatch in a clean Chromium profile. (A mismatch does appear in Daniel's own Chrome — `data-darkreader-*` on `<html>` and `clickup-chrome-ext_installed` on `<body>` are injected by browser extensions, not by app code.)

**Negative:** two real failures earlier in the build, not edited assertions. The build failed on `src/app/projects/[slug]/page.tsx:9` (`Cannot find module '@/app/lib/layout'` after the shell moved to `src/lib/layout.ts`, plus stale `.next/types`) — tsc exit 2 until both were fixed. `src/app/data/projects.ts` was also double-encoded (U+00E2 in all seven descriptions, BOM), so the shipped copy was mojibake; the rendered-text check was red on it and green after the rewrite.

**Review:** `helm/reviewer` pass 3 — **provisional PASS**, withheld only because that pass ran out of steps before finishing its browser sweep. Behaviour re-measured here on the post-taste tree.

**Open:** screen-reader announcement pass and JS-disabled rendering `UNVERIFIED`; deploy not attempted.

## M-02 — PASS (content scope), artwork still open

**Acceptance** (M2 + `OPENCODE_TASK`): the seven supplied projects from `docs/BRAND_AND_CONTENT.md`; status visible on both breakpoints and on detail pages; detail pages render context/role/approach/artifacts/outcome/status from data; placeholder media explicitly labelled; no unverified launches, metrics, demo links or invented screenshots.

**Changed:** `src/app/data/{projects,status}.ts`, `src/app/components/{project-row,project-preview,status-label,prose}.tsx`, `src/app/projects/page.tsx`, `src/app/projects/[slug]/page.tsx`.

**Corrective pass after review:**

- Invented specifics removed — Americorp's polymer grade list, "technical sales materials" and "LinkedIn" claims; StreamLnk's guessed `Next.js` stack and "packaging, customs, agent" scope; ISR's "Google Ads". Copy now traces to the brand doc's safe descriptions.
- Guessed years `2026` replaced with `Ongoing` (NFD, Helm, MyWiki); the other four stay `TBD`. No start year asserted anywhere.
- Authoring notes that had leaked into reader-facing prose ("Do not publish…", "Verify…", "Only include…", "Add the…", "What to document") rewritten as honest "Where it stands" copy.
- `Prose` / `StoryBlock` declarations rewritten as `TextRun` / `RichText` / `CaseStudyBlock`, so no type code is copied from the unlicensed reference.
- `README.md` replaced; footer year derived instead of hardcoded; "Seven projects" reads from `projects.length`.

**Behavior:** `Ongoing` on three rows and `TBD` on four; every preview carries a "Placeholder artwork — not a screenshot" caption, and the artwork itself says `PLACEHOLDER`; detail pages state that no real screenshots, diagrams or metrics are published; prev/next walks all seven; unknown slug 404s.

**Negative:** the rendered-text assertion was red against the pre-fix data (`HDPE, LDPE, LLDPE, PP and PVC`, `technical sales materials`, `LinkedIn marketing calendars`, `year: "2026"`) and green after. Real defect, not an edited test.

**Review:** `helm/reviewer` pass 3 — **UNPROVEN** at the time, because M2's "replace temporary SVGs with real evidence" clause depends on Daniel's artwork and dates, not on code. The code and copy scope is met; that clause stays open and cannot be closed here.

**Open:** real media, verified dates, live URLs, client permissions.

## Taste pass — 2026-10-27 (post-review redesign)

Daniel rejected the first build: "I told you to inspire by Dao-Ho/portfolio … it's elegant, it's simple, it's smart." This pass rebuilds the visual system around that read, without borrowing anything from the unlicensed reference.

**Changed:** `src/app/globals.css` (tokens `#f4f2ec` paper / `#161917` ink / `#4f7d71` accent / `#dcd6c9` rule, `.display`/`.display-italic`, `.annotation`, `.row-rule`, reduced-motion killswitch), `src/app/layout.tsx` (Instrument Serif via `next/font/local` from `@fontsource/instrument-serif`), `page.tsx` (two-column hero), `components/node-field.tsx` (new canvas), `site-header.tsx`, `site-footer.tsx`, `status-label.tsx`, `project-row.tsx`, `project-preview.tsx`, `projects/page.tsx`, `projects/[slug]/page.tsx`, `about/page.tsx`, `not-found.tsx`, all seven `public/projects/*/preview.svg`.

**Design decisions:** one committed idea per screen (a drifting node field on the hero, ink-only, accent lines to the pointer, static and animation-free under reduced motion); self-hosted Instrument Serif for display, Geist for body, Geist Mono for annotations; hairline rules as the only chrome; placeholders re-drawn as light plates so no fake artwork is the loudest thing on a page.

**Gates:** identical, on the post-taste tree — `npx tsc --noEmit` 0, `npm run lint` 0, `npm run build` 0, `npm run format:check` 0.

**Behavior:** the sweep above was run after this pass (routes, chips, overflow, keyboard, mobile menu, reduced motion, fonts). Screenshots in `docs/evidence/` are from this build at 1440 and 360.

**Open:** `helm/reviewer` has not seen the post-taste tree — its PASS covers the earlier layout.

## Test classes — honest accounting

No automated test suite exists in this repo. Proof is gate commands plus a scripted browser E2E over the production build (integration/E2E class). Config-only assertions are not counted as behaviour. Nothing outside the walked routes is covered.

## Review record (2026-10-27)

Three read-only `helm/reviewer` passes ran; two exhausted their step budget before the behavioural sweep, so their findings are recorded without a verdict.

- Pass 1 found the real content defects: invented ISR "Google Ads", Americorp polymer grades and "LinkedIn calendars", a guessed StreamLnk stack, three guessed `2026` years, and `Prose`/`StoryBlock` declarations copied verbatim from the unlicensed reference. All fixed.
- Pass 2 found authoring notes leaking into reader-facing copy and a hardcoded "Seven projects". All fixed.
- Pass 3 reached the browser: 11 routes × 2 widths, titles correct, one `h1` each, zero overflow, zero console errors, self-hosted fonts only, no authoring-voice strings, keyboard order and mobile-nav/Escape correct. Verdict: **M-01 provisional PASS**, **M-02 UNPROVEN** on the artwork clause.

Open and deliberately not closed: screen-reader announcement pass, JS-disabled rendering, real media, verified dates, domain and OG image.

## Phase 0 launch — repo and Vercel (2026-11-19)

**Scope:** no feature work. The existing tree to a live site: ledger migration committed, `metadataBase` set, repo pushed, Vercel production deploy, live verification. Custom domain not attached (blocked, see below).

**Changed:** `src/app/layout.tsx` (`metadataBase: new URL("https://danielosman.com")`, the only source edit), `AGENTS.md` / `NOW.md` / `README.md` / `docs/OPENCODE_TASK.md` (ledger now `tasks/todo.md`), `feature_list.json` deleted, `tasks/plan.md` + `tasks/todo.md` added, `NOW.md` + `INDEX.md` refreshed. `npm run format` realigned the README table and both task files.

**Commits:** `080665f` ledger migration, `77cdb51` metadataBase. A push to `Daniel-Osman/portfolio` `main` created the repo (`gh repo create --public --source=. --remote=origin --push`).

**Gates** (this tree, output seen; Windows, Node 24.18.0):

- `npx tsc --noEmit` -> exit 0
- `npm run lint` -> exit 0
- `npm run build` -> exit 0, 13/13 static pages: `/`, `/_not-found`, `/about`, `/icon.svg`, `/projects`, 7 SSG paths under `/projects/[slug]`. The first invocation printed the same table then exited 1 with `SecurityFatalError` (Next 16.4.3 security advisory, retry prompt); the retry exited 0. Re-run on the `metadataBase` tree: exit 0.
- `npm run format:check` -> exit 0 (was exit 1 on three files before `npm run format`)

**Deploy:** Vercel CLI 59.9.1, account `daniel-osman`, team `daniel-osmans-projects`, project `portfolio` created from this directory and connected to the GitHub repo. `vercel deploy --prod` -> `readyState: READY`, `dpl_2hnEow6CMaCkT79E6MpPoydHvhXC`, production alias `https://portfolio-seven-orpin-35j0cxyw5s.vercel.app`.

**Live checks** (production alias, 2026-11-19):

- `/`, `/projects`, `/about`, `/projects/helm` -> 200; `/projects/does-not-exist`, `/nope` -> 404 with one `h1`
- TLS: `curl ssl_verify_result=0`, HSTS present
- Clean Chromium (Playwright, `channel=chrome`, no extensions), each of the five routes in its own context: request origins = the site only, no `fonts.googleapis.com` or `gstatic`; console empty, page errors empty, failed requests empty. The 404 route logs one network error, which is Chrome reporting the intentional 404 status.
- Daniel's own Chrome showed three `fonts.googleapis.com/css2` requests (Inter, Roboto, Roboto Mono) that are absent from the served HTML and from the clean profile — injected by a browser extension, as with the `data-darkreader` note above.

**Domain, blocked:** `vercel domains add danielosman.com portfolio` -> `domain_not_owned` (403); the CLI only adds domains already owned or proven by DNS. No Cloudflare credential exists on this machine, so no zone record was changed. Measured state: apex A/AAAA none, `www` none, MX `route1/2/3.mx.cloudflare.net`, apex TXT `v=spf1 include:_spf.mx.cloudflare.net ~all`, `mail.danielosman.com` none, no `_vercel` or `_dmarc`. The Vercel dashboard path could not be used either: `https://vercel.com/api/stream/internal` returns `ERR_BLOCKED_BY_CLIENT` in Daniel's Chrome, so the Domains page stays on its skeleton.

**Open:** the custom domain and its certificate, the real-domain re-check, contact URLs, OG image, real media, and a review of the current (pond) tree.

## Contact Phase 1 — page, form and send path (2026-11-20)

**Spec:** `docs/CONTACT_SPEC.md`. **Ledger:** F-13…F-15.

**Changed:** `src/lib/contact-rules.ts` (limits, `isEmail`, `validateContact`, `buildEmail`), `src/lib/contact-send.ts` (`sendWithResend`, injectable `fetch`), `src/app/api/contact/route.ts` (Node, JSON + form-encoded, honeypot, 2.5 s gate, per-IP throttle, 400/429/503/502/504), `src/app/contact/page.tsx` (server page, `force-dynamic`), `src/app/components/{site-nav,contact-form}.tsx`, `top-nav.tsx` + `mobile-nav.tsx` (fourth item), `.env.example`, `.gitignore` (`!.env.example`), `docs/CONTACT_SPEC.md`, ledgers.

**Gates** (Windows, Node 24.22.3, production build; output seen):

- `npx tsc --noEmit` → exit 0
- `npm run lint` → exit 0
- `npm run build` → exit 0 on the retry (the first invocation printed the route table then exited 1 with the known `SecurityFatalError`; retry exited 0). Route table: 15 pages, `/contact` **ƒ** and `/api/contact` **ƒ**.
- `npm run format:check` → exit 0
- Payload/rules script (`.next/contact-send-check.mjs`, throwaway, fake `fetch`, no dependency): 38 checks, `ALL CHECKS PASSED` — subject `New enquiry — … — …`, `reply_to` = visitor, `to` array, labelled text, escaped HTML, `rejected` on 422, `unconfirmed` on transport error and abort.

**API, `next start`, key deliberately absent** (`x-real-ip` set per case):

| Case                                           | Result                                                             |
| ---------------------------------------------- | ------------------------------------------------------------------ |
| valid JSON                                     | `503 not_configured`                                               |
| valid form-encoded                             | `503 not_configured`                                               |
| message 9 chars                                | `400` + `errors.message`                                           |
| honeypot filled                                | `200 {"ok":true}` — no send (a fall-through would have 503'd)      |
| `elapsedMs` 100                                | `200 {"ok":true}`                                                  |
| `elapsedMs` 2500                               | `503` — boundary is inclusive, as specified                        |
| malformed JSON / non-object JSON / array field | `400 bad_request`                                                  |
| six valid calls, one IP                        | five answered, sixth `429 rate_limited`                            |
| valid call with a deliberately wrong key       | `502 send_failed` from a real `https://api.resend.com/emails` call |

**Browser, production `next start` at 1440×900 and 360×740** (Playwright, fresh profile):
Focus order: skip link → pond → projects → about → contact → theme → name → email → phone → topic → 3 radios → message → send. Honeypot `tabIndex -1`, inside `aria-hidden`. One `h1` per page; `scrollWidth - innerWidth = 0` at both widths.
Empty submit: 5 inline errors, `aria-invalid` on 4 controls + `aria-describedby` on all 5 groups, `role="status"` announces "5 fields need attention.", focus lands on `#name`.
Layout stability: submit button `top` 964 → 964 at 1440 (doc 1166 → 1166); 1060 → 1060 at 360 (doc 1291 → 1291); every reserved error line measures 18 px, one line, at 360.
Failure with `CONTACT_TO` set: 502 → "The message did not send. Your text is still here. Email inbox@danielosman.com and I will reply from there.", `href="mailto:inbox@danielosman.com"`, all typed values preserved. Failure with `CONTACT_TO` unset: same copy without the address or the link.
Throttle: after five calls from the browser's own bucket, submit → "Too many messages just now. Try again in a few minutes. Email inbox@danielosman.com and I will reply from there."

The address in those quoted strings is the value set locally for that run. Production sets `CONTACT_TO` to `daniel@danielosman.com`, so production renders that address instead.
Mobile nav at 360: menu lists pond / projects / about / contact, `contact` marked "here".
Console: 0 messages on load; the only entry after a failed submit is Chrome's own record of the intentional 502, as with the 404 note above. Reduced motion: `main` animation `none`. Light and dark both rendered.

**Negative:** `/contact` was prerendered at build, so `fallbackAddress()` baked in the build-time (empty) env and the `mailto:` never rendered in production even with `CONTACT_TO` set. Fixed with `export const dynamic = "force-dynamic"` and re-verified (`/"copy":true,"mailto":"mailto:inbox@danielosman.com"`). Also: `validateContact` judged untrimmed input, so a name of spaces passed — the script caught it, and validation now trims first.

**Open / unproven at the time:** no key existed on this box, so no real email had been sent from a local run and the success state was only exercised through the fake `fetch` script. (Superseded on 2026-11-20: see **Delivery, proven** below.) The 504 "could not confirm" copy is still not exercised live — it needs a hung Resend. Preview deployment only at this point; nothing promoted.

**Deploy (preview only, 2026-11-20):** branch `contact/phase-1` pushed; `vercel deploy --yes` → `dpl_d8g8mmvbg`, `target: preview`, state Ready, https://portfolio-d8g8mmvbg-daniel-osmans-projects.vercel.app. Preview URLs are protected (`all_except_custom_domains`): anonymous `GET /contact` → 302 to `vercel.com/sso-api`, anonymous `POST /api/contact` → 401. Through `vercel curl --deployment …`: `GET /contact` → 200 with the full form and `fallbackAddress: null`; `POST /api/contact` (valid body) → `503 {"ok":false,"error":"not_configured"}`, exactly as expected with no env set. `main` was **not** pushed at this point, because the Vercel Git integration turns a `main` push into a production deployment.

**Delivery, proven (2026-11-20, `a4dfd8e` on `main`, production):** the branch was merged to `main` as `a4dfd8e` and deployed; `https://danielosman.com/contact` is live and `/api/contact` runs dynamic. The three server-only env vars are set in Vercel for **Production and Preview**: `RESEND_API_KEY`, `CONTACT_FROM` (`Daniel Osman <hello@danielosman.com>`) and `CONTACT_TO` (`daniel@danielosman.com`), the last of which also renders as the public `mailto:` fallback. One real enquiry was sent through the live form on 2026-11-20 and the handler answered `{"ok":true}`; the message reached the inbox, so the send path is proven end to end. Resend separately accepted a sender test for `hello@danielosman.com`, so the from-address is verified at the provider, not just configured. The `503 not_configured` path is now the failure mode for a **missing** var only; the earlier "no real email has been sent" and "delivery unproven" statements are superseded by this record.

## R-01 - page loop removed (2026-11-20, `0bb9a09`)

**Scope:** bounded revert of the UI half of `332671a`. `PageNav` (a shared page loop) left the four top-level pages; project detail pages keep the `Project navigation` they already had.

**Changed:** `src/app/components/page-nav.tsx` **deleted**; `src/app/page.tsx`, `src/app/components/about-view.tsx`, `src/app/contact/page.tsx` lost the `PageNav` block and its import; `src/app/components/projects-view.tsx` lost it from both branches and got its desktop layout back - `main` `flex h-full flex-col justify-center pt-12`, `DesktopStrip` rendered directly (no `flex flex-1` wrapper, no `max-w-[56rem]`/`pb-8` block), strip tile back to `h-[min(62vh,42rem)]` with the `[@media(max-height:820px)]` override dropped. Kept on purpose: the home hero `contact` link that replaced "contact pending", and the about sentence pointing at `/contact`. `projects-view.tsx` and `contact/page.tsx` are byte-identical to their pre-`332671a` blobs; `git diff a4dfd8e` shows only the two kept copy changes, in `page.tsx` and `about-view.tsx`. 5 files, +4 / -80.

**Gates** (Windows, Node 24.22.3, final tree):

- `npx tsc --noEmit` -> exit 0
- `npm run lint` -> exit 0
- `npm run build` -> exit **1**, then exit **0** on the retry. The first run compiled, type-checked, generated 14/14 static pages and printed the route table (17 entries; `/contact` and `/api/contact` dynamic), then hit `SecurityFatalError: Your version of Next.js is affected by a known security vulnerability` - the standing Next 16.4.3 advisory documented in `NOW.md` Gates, not this change. The retry printed the same table and exited 0.
- `npm run format:check` -> exit 0

**Production `next start` on :3111** (3001 was already held by another process on this box; Daniel's Chrome over `browse`, DOM measured after hydration - the top-level pages render nothing in the pre-hydration HTML because they wait on `useGlobal`):

| Route            | `aria-label="Page navigation"` | Other                                                                                        |
| ---------------- | ------------------------------ | -------------------------------------------------------------------------------------------- |
| `/`              | 0                              | hero line `projects/about/contact`, `contact` -> `/contact`; no "contact pending"            |
| `/projects`      | 0                              | desktop `main` `flex h-full flex-col justify-center pt-12`; tile 558 px = `62vh` at 1440x900 |
| `/about`         | 0                              | "The contact form comes straight to me...", `contact form` -> `/contact`                     |
| `/contact`       | 0                              | form renders, no nav block below it                                                          |
| `/projects/helm` | 0                              | `Project navigation` present: `<- Americorp International` and `NFD Express ->`              |

Layout: 1440x900 - `scrollWidth` 1440 = `clientWidth`, no horizontal overflow, tile left 272 / width 837, tile centre 424 px against a 450 px viewport centre (the `pt-12` offset, the same geometry as before `332671a`). 360x800 - `scrollWidth` 360 = `clientWidth` on all four routes, zero overflowing node in `main` (`/contact` reports only the honeypot parked at `-9999px`). Console, errors only, across all five routes: 5 entries, every one from Daniel's own extension (`chrome-extension://mbnbe.../inspector.b9415ea5.js`, "Permissions policy violation: unload is not allowed in this document"); zero page-origin errors.

**Deploy:** committed `0bb9a09` on `main`, pushed; the Vercel Git integration built production. `dpl_ERucsag7BMvVwsPVV1Lj5AuwrDs7`, `target: production`, status **Ready** at 01:44:08 +0200, build log line `Cloning github.com/Daniel-Osman/portfolio (Branch: main, Commit: 0bb9a09)`, aliases `https://danielosman.com`, `https://www.danielosman.com`, `portfolio-seven-orpin-35j0cxyw5s`, `portfolio-daniel-osmans-projects`, `portfolio-git-main-daniel-osmans-projects`. Live `curl` on `https://danielosman.com`: `/`, `/projects`, `/about`, `/contact`, `/projects/helm` -> **200**; `ssl_verify_result=0`; `www.danielosman.com` -> 308 to the apex; the `portfolio-daniel-osmans-projects.vercel.app` alias answers 302 (it redirects to the domain). The same DOM checks were repeated live: `/projects` 0 page navs, tile 558 px = `62vh`, no overflow; `/projects/helm` project nav with both neighbours; `/` hero `projects/about/contact`. The ledgers were then committed as `897b5bd` (docs only), which rebuilt the same code tree as `dpl_6QBV4JbUXBoFMv7n8pwRHMSh8DVY` (production, Ready, build log `Commit: 897b5bd`); the five routes answered 200 again. Production serves `main`, and `main`'s code is `0bb9a09`.

**Honest note:** the Next 16.4.3 security advisory still made the **first** `npm run build` exit non-zero at this point; the retry is what exits 0. The pinned version is Daniel's call and was not touched here. Nothing else is unproven.

## R-02 - round fish pixels (2026-11-20, `ca5395f`)

**Scope:** one visual change to the pond, through the `small:` path. `paint()` drew a `fillRect` per lattice cell; it now draws one arc per cell, radius `cell * 0.72`, centred on `Math.round(x - cell / 2) + cell / 2` so the snap is unchanged. Pellets stay square. 1 file, +12 / -1.

**Radius rationale:** a square lattice of circles only closes when the radius reaches half the diagonal, `cell/√2 ≈ 0.707`; below that the diagonal gaps between neighbours show as pinholes inside the fish body. Enclosed-pinhole counts at 1440, one measurement per radius:

| radius | enclosed pinholes |
| ------ | ----------------- |
| 0.58   | 9102              |
| 0.64   | 1191              |
| 0.68   | 102               |
| 0.70   | 39                |
| 0.71   | 23                |
| 0.72   | 12                |

0.72 is the first value clear of the 0.707 threshold: 12 pinholes, against 23 at 0.71 and 39 at 0.70. It was chosen over the larger values because the body must not fatten past the cell the layout already reserves.

**Follow-up, radius 0.62 (`f0113ad`, 2026-11-20):** the shipped radius is now `cell * 0.62`, below the closing threshold. 0.72 was the solid setting; 0.62 opens the lattice on purpose, so the diagonal gaps stay visible. Fish bodies now read as finer beaded dots rather than solid shapes; the clay patch and the eyes still read, and the type dimming is unchanged. No enclosed-pinhole count was taken at 0.62 — the table above measures the closed end of the range and is kept as the record behind 0.72. Reduced motion still draws one frame, and that frame goes through the same `paint()`, so it carries the 0.62 dots too. Gates on `f0113ad`: `npx tsc --noEmit` exit 0, `npm run lint` exit 0, `npm run build` exit 0 on the first run, `npm run format:check` exit 0. Deployment `f0113ad` (`dpl_56JTFsEJD3LXWoFjwaDDrryaWg74`): production, state **Ready**, build log `Commit: f0113ad`, aliased to `https://danielosman.com`. Live home checked at 1440 and 360: pond runs, zero page errors. The served chunk `/_next/static/immutable/chunks/1p7gw89zef51r.js` carries `Math.round(e-c/2)+c/2,Math.round(n-c/2)+c/2,.62*c,0,2*Math.PI`, so production runs the 0.62 radius. Screenshots of the 0.62 tree: `docs/evidence/pond-062-1440.png` (2160x1350 device px at 1440x900) and `docs/evidence/pond-062-crop.png` (one fish, 456x396 device px) - the crop shows dots about 11 CSS px across on a 9 px cell, with the diagonal gaps open. Frame sample, 5 s in a focused tab: 73 frames, gap p50 33.4 ms, p90 66.7 ms, 4 gaps over 100 ms, max 617 ms; painted pixels 170,942 -> 151,919 over six one-second reads, never zero, so no blank frame. The 30 fps p50 is this Chrome, not the radius - no arc count changed. A background tab gave 1.2 fps (Chrome throttling), so the numbers come from a tab opened with `keepVisible`. Reduced motion: one frame only, canvas hash `29b5361` with 180,956 painted pixels, identical at 0 ms, 1.8 s and after a further 1 s.

**Follow-up, gap-derived radius (`0333fd5`, 2026-11-20):** the fraction-of-a-cell radius is gone. `measure()` now computes `radius = (cell - 1 / dpr) / 2` right after `cell = width < 700 ? 7 : 9`, and `paint()` uses it. Adjacent lattice points are one `cell` apart, so the circle edges end `1 / dpr` CSS units apart, which is exactly one device pixel at any `dpr`; diagonal neighbours are `cell * sqrt(2)` apart and can never meet. The snapped centre is unchanged, so the spacing survives rotation and sway.

Measured on the built tree, not inferred: minimum background gap between two painted circles **1 device pixel**, at `dpr` 1 in a fresh Chromium and at `dpr` 1.1 in Daniel's Chrome; the strict `alpha > 0` and the soft `alpha > 8` histograms agree, so no pair touches. At 1440 the school is 14 connected dot components, largest 11,615 px - separate dots, no merged blob. Motion over 5.005 s in a focused tab: 301 frames at 60 fps, painted pixels 69,916-70,402, zero blank frames. Reduced motion: one frame, hash unchanged across reads. 360 at `cell` 7 keeps the 1 px gap with `scrollWidth` = `clientWidth`. Gates on the final tree: `npx tsc --noEmit` 0, `npm run lint` 0, `npm run build` 0 on the first run, `npm run format:check` 0. Deployment for `0333fd5`: production, Ready, aliased to `https://danielosman.com`. Visual record: `docs/evidence/pond-gap-1440.png` (1440x900) and `docs/evidence/pond-gap-crop.png` (tight crop of one fish, 2800x1600 device px), plus `pond-gap-360.png`.

**Cost** (direct draw timing, per frame): 0.603 ms with squares → 0.634 ms with circles at 1440; the difference is inside noise at 360. About 1.2k arcs a frame across the school.

**Gates** (Windows, Node 24.22.3, final tree, output seen):

- `npx tsc --noEmit` → exit 0
- `npm run lint` → exit 0
- `npm run build` → exit **0** on the first run. The standing Next 16.4.3 `SecurityFatalError` did not reproduce this run; the retry it usually demands never happened.
- `npm run format:check` → exit 0

**Deploy:** `ca5395f` on `main`, pushed; the Vercel Git integration built production. State **Ready**, `target: production`, aliased to `https://danielosman.com`.

**Live check:** home loaded in Daniel's Chrome at 1440 and 360 — the pond animates, the fish bodies read as solid, zero page errors. No regression in the pellets, the `[data-pond-avoid]` avoidance or the reduced-motion still frame, which were not touched.

**Open:** the fish now cost ~0.03 ms more a frame at 1440. That is recorded, not optimised away; a batched path would be the next step if the frame budget ever matters. The empty-SSR defect in `project-view.tsx` (F-19) is unrelated and still open.

## R-03 - case studies render on the server (2026-11-20, `33db0c2`)

**Scope:** F-19. `src/app/components/project-view.tsx` returned `null` while `isMobile` was `null` - every server render - so all seven `/projects/[slug]` pages shipped a `<body>` holding only the skip link, while their metadata rendered normally and hid the gap from a title check. 1 file, +7 / -4.

**Changed:** the `isMobile === null` half of the guard is gone; `!project?.page` still returns `null`. The nav switch is untouched: the server and the first client render both read a null `isMobile`, so `TopNav` ships in the HTML and a phone swaps to `MobileNav` on hydration. Both navs are `position: fixed`, so the swap moves nothing below them. A second defect surfaced in the new browser pass and was fixed in the same commit: the about paragraph was `<p class="... mt-8"><p>` - nested paragraphs, which the HTML parser closes early, so the first build of the fix threw React error #418 (hydration mismatch) on all seven pages. `ProseText` already accepted a `className`, so it now takes the classes and renders one `<p>`.

**Before** (`next start` of `0333fd5`, `curl -s /projects/helm`): 10,274 bytes, `<h1>` count **0**, body text `Skip to content` plus the RSC payload.

**After** (production `next start` of the fixed tree, `curl -s /projects/<slug>`):

| slug        | bytes | `<h1>`                        | `<h2>` | project nav                                             | chars in `main` |
| ----------- | ----- | ----------------------------- | ------ | ------------------------------------------------------- | --------------- |
| helm        | 15806 | Helm                          | 4      | Americorp International / NFD Express                   | 1481            |
| nfd-express | 16062 | NFD Express                   | 4      | Helm / Tasteology                                       | 1600            |
| americorp   | 15442 | Americorp International       | 3      | StreamLnk / Helm                                        | 1146            |
| isr         | 15287 | International Skills Resource | 3      | MyWiki / First Mate / StreamLnk                         | 1145            |
| mywiki      | 15405 | MyWiki / First Mate           | 3      | Tasteology / International Skills Resource              | 1161            |
| streamlnk   | 15747 | StreamLnk                     | 4      | International Skills Resource / Americorp International | 1453            |
| tasteology  | 14657 | Tasteology                    | 2      | NFD Express / MyWiki / First Mate                       | 823             |

`helm` also carries its tagline `A control layer for agent-assisted work.` and the four headings `Why it exists` / `The system` / `Where it stands` / `where it stands`.

**No visible change**, measured in Daniel's Chrome against production `0333fd5` at 1440x900 and 360x740 (emulated device viewport, `document.body.innerText.length` / `document.body.scrollHeight`):

| slug        | 1440 prod   | 1440 new    | 360 prod    | 360 new     |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| helm        | 1522 / 2116 | 1522 / 2116 | 1507 / 2354 | 1507 / 2354 |
| nfd-express | 1646 / 2187 | 1646 / 2187 | 1631 / 2429 | 1631 / 2429 |
| americorp   | 1180 / 1962 | 1180 / 1962 | 1165 / 2013 | 1165 / 2013 |
| isr         | 1179 / 1980 | 1179 / 1980 | 1164 / 2020 | 1164 / 2020 |
| mywiki      | 1205 / 1989 | 1205 / 1989 | 1190 / 2042 | 1190 / 2042 |
| streamlnk   | 1499 / 2125 | 1499 / 2125 | 1484 / 2314 | 1484 / 2314 |
| tasteology  | 855 / 1771  | 855 / 1771  | 840 / 1714  | 840 / 1714  |

Full-page screenshot diff of `/projects/helm` against production: **0 changed pixels** of 1,354,560 at 1440 and 0 of 376,560 at 360. `document.documentElement.scrollWidth` equals `clientWidth` on every page at both widths.

**Console:** all seven pages at 1440 and 360, hydration errors **0**, the only entry Daniel's own Chrome extension (`Permissions policy violation: unload is not allowed in this document.`). The first build of the fix logged React #418 on all seven at both widths - that is the failure this pass exists to catch, and it is fixed in the commit.

**Gates** (Windows, Node 24.22.3, final tree, output seen):

- `npx tsc --noEmit` -> exit 0
- `npm run lint` -> exit 0
- `npm run build` -> exit **0** on the first run (17 route entries, 14/14 static pages; the standing 16.4.3 advisory did not trip this time)
- `npm run format:check` -> exit **1**, then exit 0 on the same tree: the first run flagged `NOW.md` for CRLF line endings from the checkout, `prettier --write` normalised them, and `git diff --numstat` reports no content change for the file.

**Deploy:** `33db0c2` was pushed together with `9be2cd1`, so the Vercel Git integration built one production deployment for the head, `dpl_6Ejo5xyCiv9dpqyWyVKasWgQGPR5` (state **Ready**, build log `Commit: 9be2cd1`, aliased to `https://danielosman.com`) - which contains both commits.

## R-04 - social preview image (2026-11-20, `9be2cd1`)

**Scope:** F-20. No `og:image` existed, so a shared link showed no picture. New `src/app/opengraph-image.tsx`, plus `layout.tsx` (`twitter: { card: "summary_large_image" }`) and one line in `projects/[slug]/page.tsx`.

**Design:** 1200x630, `ImageResponse` from `next/og`, `runtime = "nodejs"`. Ground `#1a1917` and text `#fff7f0` are the real `--color-dark-background` / `--color-dark-foreground` tokens from `globals.css`; clay `#d95f2b` appears once, as a 52x3 mark above the name; a 1px rule at 16% of the foreground separates the name block from the footer. "Daniel Osman" at 108 px Geist Sans Medium, the role line from `profile.role` at 34 px in 62% foreground, `danielosman.com` at 22 px Geist Mono in 55% foreground, bottom-left. No gradient, no shadow, no stock shape. Fonts are read once at module scope with `fs.readFileSync` from `node_modules/geist/dist/fonts/` - `Geist-Regular.ttf`, `Geist-Medium.ttf`, `GeistMono-Regular.ttf` - and passed to `fonts`, so nothing is fetched over the network at build or request time. Exports: `alt` = "Daniel Osman - full-stack developer and AI systems builder", `contentType` = `image/png`, `size` = 1200x630, `runtime` = `nodejs`.

**Why `[slug]/page.tsx` is touched:** that page returns its own `openGraph` object, which replaces the root one instead of merging with it, so without `images: ["/opengraph-image"]` the detail pages shipped no `og:image` at all. Named explicitly there; the root pages inherit the file convention automatically.

**Route:** `/opengraph-image` appears in the build's route table as `○ (Static)` - generated once at build time, not per request.

**Local `next start`:**

- `curl -sI /opengraph-image` -> `HTTP/1.1 200`, `content-type: image/png`; body 40,788 bytes, PNG header `1200x630`. No `content-length` header - the response is chunked, so the byte count is the measured body.
- `<head>` on `/` and `/projects/helm`: `og:image` and `twitter:image` absolute (`https://danielosman.com/opengraph-image?5fa09980fc348326` on the root pages, `https://danielosman.com/opengraph-image` on the detail pages), `twitter:card summary_large_image`, `og:image:type image/png`, `1200x630`, and the `alt` text. `/projects`, `/about` and `/contact` carry the same pair.
- The PNG was saved to `docs/evidence/og-image.png` and inspected by eye: name, role line, clay tick, hairline rule and mono domain are sharp, on-token, and nothing is clipped or overlapping.

**Gates** (Windows, Node 24.22.3, final tree, output seen):

- `npx tsc --noEmit` -> exit 0
- `npm run lint` -> exit 0
- `npm run build` -> exit **0** on the first run (17 route entries, 15/15 static pages, `/opengraph-image` static)
- `npm run format:check` -> exit **1** on the first attempt, flagging the new file (prettier wants different JSX indentation around `new ImageResponse(`); `prettier --write src/app/opengraph-image.tsx`, then all four gates re-run on the formatted tree -> 0, 0, 0, 0.

**Deploy:** commit `9be2cd1` on `main`, pushed; the Vercel Git integration built production. `dpl_6Ejo5xyCiv9dpqyWyVKasWgQGPR5`, `target: production`, state **Ready**, build log `Cloning github.com/Daniel-Osman/portfolio (Branch: main, Commit: 9be2cd1)`, aliased to `https://danielosman.com` and `https://www.danielosman.com`.

**Live check on `https://danielosman.com`:**

| Route                   | Result                                                                           |
| ----------------------- | -------------------------------------------------------------------------------- |
| `/`                     | 200, `text/html`, 11,862 bytes                                                   |
| `/projects`             | 200, 12,264 bytes                                                                |
| `/about`                | 200, 12,029 bytes                                                                |
| `/contact`              | 200, 19,199 bytes                                                                |
| `/projects/helm`        | 200, 16,795 bytes: `<h1>Helm</h1>`, tagline, four headings, `Project navigation` |
| `/projects/nfd-express` | 200, 17,051 bytes                                                                |
| `/opengraph-image`      | 200, `image/png`, 40,788 bytes                                                   |

Live `<head>`: `og:image` + `twitter:image` absolute on both `/` and `/projects/helm`, `twitter:card summary_large_image`. The live PNG is 40,788 bytes, the same as the committed `docs/evidence/og-image.png` - SHA-256 `70155a1d…0f3efb70c89c4` for both.

The ledger commit `ac816c4` (docs only) rebuilt the same code tree as `dpl_Nk8waCALeyCAHxnwKma5jFwyzjtg` (production, state **Ready**, build log `Commit: ac816c4`, aliased to `https://danielosman.com`); the seven routes above answered 200 again after it, so production serves `main` and `main`'s code is `9be2cd1`. Later ledger-only commits rebuild the same tree and are not recorded again.

**Open:** the card is type-only by design (no media, no stock shape). A photographic or drawn card would need Daniel's own asset; the mechanism is in place.

## R-05 - voice agent entry on `/contact` (2026-11-20)

**Scope:** one client component, `src/app/components/voice-agent.tsx`, rendered after `<ContactForm>` on `/contact`; one line in `.env.example`. No dependency, no gateway change, no other page, no form or API change.

**Config gate.** The address is `process.env.NEXT_PUBLIC_VOICE_GATEWAY_URL`, which Next inlines into the client bundle at build time. If it is missing, or does not parse as an `http`/`https` URL, the component returns `null` before rendering anything: no label, no button, no shell. Production has no such var yet, so the live page must stay unchanged. Verified by building with `.env.local` moved aside and no shell value: `/contact` answered 200 at **20,093 bytes** with **0** occurrences of `voice-label`, `start voice`, `3101` or `open in a new tab`; `document.body.innerText` length and `scrollHeight` matched live production exactly at both widths - 391 / 1166 at 1440 and 376 / 1291 at 360. With the var set at `http://127.0.0.1:3101`, the value appears once in the client chunk (`.next/static/chunks/0…js`) and nowhere in the server HTML, because the frame only mounts on click.

**Copy and shape.** A `voice` label in mono 12 px lowercase, a two-line paragraph ("Ask by voice instead. The agent answers out loud. It runs on my own machine and may be offline."), and a `start voice` pill button using the same `.focus-ring`, size and fill as the form's `send`. Clicking mounts the frame: `title="Voice agent"`, `allow="microphone; camera; autoplay"`, `referrerPolicy="no-referrer"`, `border border-foreground/15` on the wrapper, no rounding, `h-[560px] lg:h-[min(78vh,720px)]`. Nothing animates - `getComputedStyle(section).animationName` is `none`, so there is nothing to suppress under reduced motion.

**Measured in Chromium at 1440x900 and 360x740, `next start` on :3121, gateway live on `127.0.0.1:3101`:**

| Check               | 1440                                                                  | 360                                                    |
| ------------------- | --------------------------------------------------------------------- | ------------------------------------------------------ |
| `main` box          | x 272, w 896 (56rem)                                                  | x 0, w 360                                             |
| panel box           | x 296, w 848                                                          | x 24, w 312                                            |
| iframe box          | x 297, w 846, h 702 = `min(78vh,720)`                                 | x 25, w 310, h 560                                     |
| horizontal overflow | `scrollWidth` 1440 = `clientWidth`                                    | `scrollWidth` 360 = `clientWidth`, no overflowing node |
| frame document      | heading `You speak, I orchestrate.` x1, button `Enable microphone` x1 | same                                                   |

Frame text read from inside the document, not assumed: `qwen-audio-agent`, `REALTIME VOICE · LIVE`, `Gemini 3.8 Live`, `Library`, `New session`, `Enable microphone`, `Enable video`, `You speak, I orchestrate.`, `Try saying …`, `Send`. Status line shows `starting…` while the frame loads and is **empty** after the `load` event. Tab reaches `start voice` with a `solid 1px` outline at `6px` offset - the same ring as the submit button. `stop` unmounts: `iframe` count 0, `window.frames.length` 0, and `start voice` returns.

**Failure path - one measurement changed the design.** With `NEXT_PUBLIC_VOICE_GATEWAY_URL=http://127.0.0.1:3999` (nothing listening) the first build of this component reached the ready state: Chrome fires `load` on an iframe after painting its own "connection refused" page, so `onLoad` cannot tell a dead gateway from a live one, and the cross-origin document cannot be read either. A `fetch(url, { mode: "no-cors", cache: "no-store" })` probe can: measured inside the page, the dead port rejected with `TypeError: fetch failed` in **9 ms** and the live gateway resolved in **8 ms**. The component now runs that probe alongside the frame and keeps the 12-second timer as the backstop for a connection that hangs. Re-measured on the dead port: `iframe` count 0, the polite live region reads `the agent is not reachable.`, the panel shows "The agent is not reachable. It runs on my own machine, so it may be offline right now." with `try again` and `open in a new tab`; `try again` logged two fresh failed requests (frame + probe) and returned to the same state. On the live gateway the probe never rejected: 0 failed requests to `3101`, frame mounted, heading and mic button present.

**One honest gap in the agent's own layout:** inside the 310 px frame at 360 the agent document has `scrollWidth` 320, so its `Enable microphone` button (x 210 to 331) is clipped by 21 px on a phone. That is the gateway's own layout at that width, and the gateway repo is out of scope here. The page states it: the line under the panel says some browsers refuse the microphone inside a frame and a phone leaves the panel narrow, and the `open in a new tab` link is present in every state, with `rel="noopener noreferrer"`.

**Screenshots:** `docs/evidence/voice-entry-1440.png` (221,041 bytes) and `docs/evidence/voice-entry-360.png` (130,181 bytes), both inspected by eye: hairline, label, copy, panel and the two hint lines read correctly, the panel is inset inside the 56rem column, and the frame renders the agent's own UI. The fixed top nav paints mid-page in a full-page screenshot at both widths; that is fixed chrome, not layout.

**Deploy:** commit `058bd39` on `main`, pushed; the Vercel Git integration built production. `dpl_bGni98weDbrnKFnjnxaxntur679J`, `target: production`, state **Ready**, build log `Cloning github.com/Daniel-Osman/portfolio (Branch: main, Commit: 058bd39)`, aliased to `https://danielosman.com` and `https://www.danielosman.com`.

**Live check on `https://danielosman.com`:** `/contact` -> 200, 20,557 bytes, with **0** occurrences of `voice-label`, `start voice`, `open in a new tab`, `3101` and the var name; `document.body.innerText.length` 391 / `scrollHeight` 1166 at 1440 and 376 / 1291 at 360 - the same numbers the pre-deploy site and the local unset-var build produced, so the page is unchanged. `scrollWidth` equals `clientWidth` at both widths and the console is empty. `/`, `/projects`, `/about`, `/projects/helm` -> 200 (23,240 / 14,751 / 17,666 / 16,795 bytes).

**Gates** (Windows, Node 24.22.3, final tree, output seen):

- `npx tsc --noEmit` -> exit 0
- `npm run lint` -> exit 0
- `npm run build` -> exit **1** on the first run with the Next 16.4.3 advisory, exit **0** on the retry (the known `SecurityFatalError`; it also hit the two throwaway builds for the dead port and for the unset var, and each retried to 0)
- `npm run format:check` -> exit **1** twice earlier in the work (`src/app/components/voice-agent.tsx` both times, `prettier --write` then green), and exit **1** once on the final tree flagging this entry (`docs/evidence.md`); `prettier --write docs/evidence.md`, then the check on the final tree -> **0**

**Console:** zero messages on `/contact` in a fresh Chromium, with the frame mounted and after `stop`.

**Open:** the microphone itself is still unproven inside the frame. The `allow="microphone"` attribute and the hint are in place, the gateway's app page sets no `X-Frame-Options` and no CSP, and `127.0.0.1` is a secure context, but no one has spoken into it. Also unproven: the same panel over `https` (a live gateway would have to be `https`, or the browser blocks the frame as mixed content).

## R-06 - floating assistant: text chat plus a voice handoff (2026-11-20, working tree)

**Scope:** F-22. This replaces the framed `/contact` voice entry recorded in R-05, and that component is deleted. The replacement was forced by measurement, not taste: the voice agent's own web UI clips inside any chat-sized panel - at 400 px wide the `Enable microphone` button is cut off, and at 360 the whole right edge is cut. It is a voice-first page, not a messenger. So text is answered by this site, and voice is handed off at full size.

**What ships.** `src/app/api/assistant/route.ts` answers text: shape check to 400, roles filtered to user and assistant, last 12 kept, 20 s abort, reply capped at 1200 characters, and one status-only log line per failure. `src/app/api/assistant/facts.ts` holds the only system prompt: Daniel's real work, projects, contact route and limits, plus the rule that a formatting request is never an off-topic question. `src/app/components/agent-widget.tsx` is the floating shell, mounted in the root layout. `.env.example` lists five names with no values.

**The widget.** Gated on `NEXT_PUBLIC_ASSISTANT === "1"` at build time, so with the var unset it returns `null` before rendering anything. Nothing is in the DOM for the first 10 s; then a mono `ask` launcher fades in bottom-right over 200 ms, instantly under reduced motion. Opening it mounts a `role="dialog"` panel with a header, a message list and a composer; `Escape` or `close` unmounts it and returns focus to the launcher. A `talk` button appears only when `NEXT_PUBLIC_AGENT_URL` parses, and opens the voice agent full size with `allow="microphone; autoplay; camera"`; its frame is unmounted on close, which is the designed end of the session and the stream; the microphone release itself was not measured. One `livez` wake ping fires per load, only when that URL is set.

**Why a route and not the gateway.** The gateway speaks WebSocket only; there is no text HTTP path, so a native chat would mean reimplementing its protocol. The route keeps the assistant a portfolio feature, not a second copy of someone else's app.

**Model.** `qwen/qwen3.8-27b` through Groq's OpenAI-compatible endpoint, chosen by Daniel. Measured: 420 ms, 63 tokens for a one-sentence reply, no reasoning burn. The `reasoning_effort` field the previous model needed is removed. Every part of the call is env-driven: `ASSISTANT_API_KEY`, `ASSISTANT_MODEL`, `ASSISTANT_BASE_URL`.

**Two `429`s, two timeouts, four different stories.** Groq's free tier answered `429` after roughly a dozen calls in a burst, and the route used to report that as `503 unavailable`, which told a visitor the assistant was broken. The causes are kept apart in the log and in the status, because they are not the same failure. A **local** `429` comes from this route's own limiter: the 11th message for one address in an hour, or the 301st anywhere in an hour, is refused before the body is read, as `429 {ok:false,error:"slow_down"}` with the log line `slow_down local`. An **upstream** `429` comes from Groq: the route answers the same `429 {ok:false,error:"slow_down"}`, because the visitor's right move is identical, but the log line is `slow_down 429`. An upstream `5xx` is an outage, not throttling, and stays `503 unavailable`. The two timeouts split the same way: a client that stalls mid-upload is cut at ten seconds and answered `408 {error:"timeout"}` with log `timeout body`, while the model call's own 20 s abort is answered `503 {error:"unavailable"}` with log `unavailable timeout`. So `408` never means the model was slow, and `503` never means the visitor's upload failed. The widget shows `the assistant is busy right now, try again in a moment.` for either `429` and `the assistant is not available right now` for a `503`. The in-route limit is 10 messages per address per hour and 300 per hour globally, best effort in module memory - a speed bump, not a quota.

**One prompt defect, found by eval and fixed.** `list daniel's projects as markdown bullets` was refused as off-topic, because the formatting rule named `lists` as forbidden and the model read that as a subject ban. After the fix the same question returns the seven projects in prose, and `who won the world cup?` still refuses.

**Measured in the browser** (`next start`, fresh Chromium, real key): at 2.0 s zero launcher, zero iframe, zero dialog at both widths. At 11.3 s the launcher sat at x1368 y840 (48x36) at 1440 and x296 y748 at 360, inside the viewport, `scrollWidth` equal to `clientWidth`, zero console messages. The panel is 400x560 at (1016,268) on desktop and 328x518 at 360; focus lands on `close`; `Escape` closes and `document.activeElement` becomes the launcher again. The `talk` overlay at 360 filled 360x641 with the mic permission attribute present.

**Live replies, verbatim.** `what does daniel build?` -> "Daniel builds full-stack applications using Next.js, React, TypeScript, Tailwind, WordPress, Supabase, and PostgreSQL. He also creates AI automation systems with OpenCode, n8n, and Python, and handles technical writing and SEO." `who won the world cup?` -> "I can only talk about Daniel's work, so please use the contact form for other questions." `list daniel's projects as markdown bullets` -> "The projects are NFD Express, Helm, Americorp International, StreamLnk, International Skills Resource, MyWiki / First Mate and Tasteology." Twenty-one cases are recorded in `docs/ASSISTANT_EVAL.md`.

**Production safety.** A build with `NEXT_PUBLIC_ASSISTANT` unset served `/` at 14,305 bytes, `/contact` at 20,086 bytes and `/projects` at 22,807 bytes with zero `Ask about Daniel` and zero `agent-panel` occurrences. The gate stops the render; the widget chunk still ships in the bundle.

**Gates** (Windows, Node 24.22.3, the tree of that build, output seen): `npx tsc --noEmit` exit 0, `npm run lint` exit 0, `npm run build` exit 0 on the first run this time (15 routes, `f /api/assistant`), `npx prettier --check .` exit 0.

**Open.** The microphone inside the `talk` overlay is unproven until someone speaks into it, and the overlay needs an https host: Chrome blocks a cross-origin frame from an https page to an http one as mixed content. Nothing is enabled in production: both public vars and the server key are unset in Vercel.

**Review, 2026-11-20 - first verdict FAIL, and it was right.** A fresh-context reviewer rejected the slice on two high findings. (1) The off switch only hid the widget: with `ASSISTANT_API_KEY` present and `NEXT_PUBLIC_ASSISTANT` unset, the route still answered anyone, so a disabled deploy could still be made to spend. `POST` now returns `404 not_found` before the limiter and before reading the body unless `NEXT_PUBLIC_ASSISTANT === "1"`, and it logs `not_found off`. Measured: a build with the flag off answered `404 {"ok":false,"error":"not_found"}` for a valid body and for a 40 KB body alike. (2) The body was unbounded: `request.json()` read everything before any check. The route now rejects a `content-length` above 32 KB with `413 too_large` before a byte is read, then streams `request.body` through a reader that cancels the moment the running total passes 32 KB, and decodes only what stayed under the cap. Measured on an enabled build: a 40,043-byte body returned `413`, logged `too_large`, and never reached the upstream. Three medium findings were also fixed: an abort while reading the body now logs `timeout` (measured: a fake upstream that sent `200` then stalled returned `503` after 20.1 s with `[assistant] unavailable timeout`, not `empty`); an upstream `5xx` now returns `503 unavailable` while only `429` returns `429 slow_down`; and the voice overlay now sets `inert` on the chat panel so the page behind a modal overlay is not keyboard-reachable. The reviewer's honest gap - that the disabled-build marker check used `agent-panel` rather than the real `assistant-panel` - is corrected here: the disabled build was checked for `Ask about Daniel` and for the launcher label, which is the string the widget actually renders. A re-review is still owed; F-22 stays conditional until it passes.

**Holdout, second review (2026-11-20).** Two independent checks, both run before this line was written. A chunked POST of 200,043 bytes with no `content-length` returned `413 too_large`, logged `too_large`, and the fake upstream recorded zero hits; the same 66-byte body sent in 7-byte chunks answered `200`, so the bounded reader decodes a normal stream. In Chromium, `Shift+Tab` from the overlay's `close` landed on the frame, eight further `Tab` presses never left the overlay, and the chat panel behind it carried `inert`; `Escape` from `close` closed the overlay and returned focus to the `ask` launcher.

**Two accepted limits at the cross-origin frame boundary.** Both are documented, not fixed, because both live inside the gateway's document and fixing either needs that repo. (1) `Escape` pressed while focus is inside the voice frame is the agent's own business; the always-present host `close` button is the keyboard way out. (2) The `Tab` that ends the frame's own tab chain is handled inside the frame, so Chrome parks focus on `document.body` here and **that one press is dead** - it moves nothing. `inert` on every sibling leaves nowhere on the page for it to land, and the next `Tab` resumes at the overlay's `close`. A dead press is the accepted cost; focus leaving the modal is not, and it no longer does.

**The switch is build-time, in both places.** `NEXT_PUBLIC_ASSISTANT` is inlined by Next at build time for the server bundle as well as the client, so a running build cannot be switched off from the dashboard: turning the assistant off means changing the value and rebuilding. The route checks the inlined value, so a build made with the flag off answers `404` even when a key is present at runtime. Recorded here because a reader could otherwise assume a runtime env var toggles it.

**Fix round, 2026-11-20 - a modal that outlived its page, and a paste that broke chat.** Two defects were reproduced in Chromium and fixed in `src/app/components/agent-widget.tsx`; both numbers below were produced on a production build of this tree.

_Navigation._ Open `/about`, go to `/contact`, open the voice overlay, press browser Back. The overlay stayed open over the new `/about` document, and its `inert` flags still marked the new page, so the page behind the modal was unreachable. The widget lives in the root layout, so a client navigation swaps the page under it and never unmounts it. One effect now watches `usePathname`: on any change after the first render it runs the same close path as the buttons - `closeVoice()` then `setOpen(false)` - so the frame unmounts, the focus guard stands down, the inert cleanup clears exactly the nodes it set, and focus returns to the launcher when it is still mounted. The first render closes nothing, and the trap and the inert effect are unchanged.

Measured: overlay opened on `/contact` with **9** `inert` nodes; browser Back to `/about`; `#assistant-voice` count **0**, panel count **0**, `[inert]` count **0**, `document.querySelector("main")` has **no** inert ancestor, and four `Tab` presses reached the page nav again instead of staying trapped.

_Paste._ The composer accepted 2,001 characters, the route rejects any message over 2,000, so Send returned `400 bad_request`; the turn stayed in history, and `try again` repeated it byte for byte. The input now carries `maxLength={2000}`, so a paste clips at the field, and `send` refuses anything still over the limit before it appends a turn, showing one line instead. A `400` reply now drops the newest visitor turn rather than leaving it to poison every later send, and `retry` re-checks the per-message limit and the 12,000-byte budget before it posts. One asymmetry is known and not fixed: when a single message alone is larger than the budget, Send keeps that newest turn and posts over 12,000 bytes, while Retry refuses it.

Measured on the built tree with the live model: the composer declares `maxLength` **2000**; a field forced to **2,001** characters (programmatically, past the clip) and sent showed `that message is too long; keep it under 2000 characters.` and appended no turn; a normal `what is helm?` immediately afterwards answered with a live reply, and the composer cleared. The clipped-paste path itself rests on the browser enforcing `maxLength`, not on a test that bypassed it. A mocked `400` left **0** visitor turns for that text in the panel, showed `that message was refused; shorten it and try again.`, offered no `try again`, and the next normal message posted a history of one turn and answered **200**.

**Fix-round gates** (Windows, Node 24.22.3, this tree, output seen): `npx tsc --noEmit` exit 0, `npm run lint` exit 0, `npm run build` exit **1** then **0** on the retry (the known Next 16.4.3 advisory), `npx prettier --check .` exit **1** on this file then **0** after `prettier --write`.

**Disclosure copy.** The composer footer reads `messages are sent to a hosted model; please keep anything private out of them.` It is visible at 1440 and at 360 in both screenshots.

**Review closed, 2026-11-20.** Six rounds of fresh-context review, five of them FAIL, each finding fixed and re-measured: the off switch now gates the route itself (`404 not_found`), the body is capped by a streaming reader at 32 KB, an unfinished upload gets `408 timeout body` after 10 s, only an upstream `429` is `429 slow_down`, the voice overlay keeps the keyboard inside itself and marks the page `inert` while open, navigation closes the surfaces without stealing focus, and a long paste is refused before it can poison the history. The sixth round returned **PASS**. Gates on the final tree: `npx tsc --noEmit` 0, `npm run lint` 0, `npm run build` 1 then 0 (the advisory), `npx prettier --check .` 0.

**Deployed and live, 2026-11-20.** Env in Vercel for Production and Preview: `NEXT_PUBLIC_ASSISTANT=1`, `ASSISTANT_MODEL=qwen/qwen3.8-27b`, `ASSISTANT_API_KEY` (secret, Groq). `NEXT_PUBLIC_AGENT_URL` stays unset, so no `talk` button. Deploy `4db9367`: production, state **Ready**, aliased to `https://danielosman.com`. Live checks: `/` served 14,810 bytes with no launcher in the HTML (it mounts after 10 s by design); in Chromium the launcher count was **0 at 3 s** and **1 at 12 s**; opening the panel and sending `what does daniel build?` returned, verbatim: "Daniel builds software using Next.js, React, TypeScript, Tailwind, WordPress, Supabase, and PostgreSQL. He also creates AI automation systems with OpenCode, n8n, Python, and Docker, and works on UX, technical writing, and SEO." A direct `POST /api/assistant` on the live domain answered `200`.

## R-07 - Next 16.4.3 security upgrade to 16.4.6 (2026-11-20, working tree)

**Scope:** F-23, approved by Daniel as a patch-level security upgrade. Dependency and lockfile only: no application code changed, because none was needed. Nothing committed, pushed or deployed, so production still runs 16.4.3 until Daniel ships it.

**The advisory, verbatim, before the bump.** `npm run build` exited **1** on `▲ Next.js 16.4.3 (Turbopack)` with:

```
Error [SecurityFatalError]: Your version of Next.js is affected by a known security vulnerability.
**We strongly recommend you upgrade Next.js.**
...
Reference: https://registry.npmjs.org/-/npm/v1/security/advisories/bulk
```

It was intermittent in practice - some runs on the same tree exited 0 - which is why earlier ledgers record "1 then 0 (the known advisory)". The retry was a workaround; this is the fix.

**What moved.** `npm install next@16.4.6 eslint-config-next@16.4.6` (no `--force`, no `npm audit fix`, nothing else on the command line) reported `changed 5 packages, and audited 361 packages`. The manifest needed a second pass: the first install wrote `^16.4.6`, so `npm install --save-exact next@16.4.6 eslint-config-next@16.4.6` restored the repo's exact-pin style. `git diff package.json` is two lines - `next` and `eslint-config-next`, `16.4.3` -> `16.4.6`, both in their existing sections. The lockfile moves **12 entries**, all Next-family, and nothing else: `node_modules/next`, `eslint-config-next`, `@next/eslint-plugin-next`, `@next/env`, and the eight `@next/swc-*` prebuilds (`darwin-arm64`, `darwin-x64`, `linux-arm64-gnu`, `linux-arm64-musl`, `linux-x64-gnu`, `linux-x64-musl`, `win32-arm64-msvc`, `win32-x64-msvc`), each `16.4.3` -> `16.4.6`. A path-by-path parse of both lockfiles: **441 entries on each side**, zero packages added, zero removed; the only dependency-edge changes are the two internal pins (`next` -> `@next/env@16.4.6`, `eslint-config-next` -> `@next/eslint-plugin-next@16.4.6`). No other package, direct or transitive, changed version.

**Gates** (Windows, Node 24.22.3, fresh `.next`, all on the **first** run, output seen): `npx tsc --noEmit` **0**, `npm run lint` **0**, `npm run build` **0** (`▲ Next.js 16.4.6 (Turbopack)`, 15 pages, `/api/assistant` and `/api/contact` dynamic), `npx prettier --check .` **0**. The advisory is gone, not retried: a pattern scan of the whole build log for `SecurityFatalError`, `security vulnerability`, `upgrade Next.js` and the advisories URL returned **0 matches**. No application file was edited to get there.

**Audit before and after.** `npm audit` totals: **8 moderate -> 7 moderate** (`info 0, low 0, high 0, critical 0`). The `next 16.0.0 - 16.4.4` entry is the one the upgrade removed. What remains is the `typescript-eslint` chain and `minimatch` under `eslint-config-next` (`@typescript-eslint/eslint-plugin|parser|type-utils|typescript-estree|utils` at `6.16.0 - 8.72.2`, `typescript-eslint <=8.72.2`, `minimatch 7.0.0 - 11.0.0`); clearing it needs a new major of that chain, which is outside a patch-level security bump and was not attempted.

**Behaviour on `next start -p 3145`**, fresh production build, `ASSISTANT_API_KEY` copied from `GROQ_API_KEY` in the server process only, fresh Chromium through `playwright-cli --browser=chrome` (not Daniel's Chrome), 1440x900 and 360x800. Four pages - `/`, `/projects`, `/about`, `/contact` - each: **0 console messages** (0 errors, 0 warnings, so no hydration error), `document.documentElement.scrollWidth` **equal** to `clientWidth` (1440/1440 and 360/360), one `h1` each. The pond renders: one `canvas` at **1440x900** backing store, CSS **1440x900**, **60,647** painted pixels of 1,296,000, and at 360 a **360x800** canvas with no horizontal overflow (widest node right edge exactly 360). Assistant: launcher count **0** at ~2 s, **1** at ~11 s, label `ask`, at x1368 y840, 48x36 in the viewport; clicking it mounts one `role="dialog"` with focus on `close`; the composer `input[aria-label="Message"]` took `what does daniel build?` typed and sent with `Enter`, and the reply was, verbatim: "Daniel builds software using Next.js, React, TypeScript, Tailwind, WordPress, Supabase, PostgreSQL and integrations. He also creates AI automation with OpenCode, n8n, Python and Docker, and handles technical writing and UX." API routes: `POST /api/assistant {}` -> **400** `{"ok":false,"error":"bad_request"}` in 169 ms; a valid body -> **200** with a live reply in 526 ms; `POST /api/contact {}` -> **200** `{"ok":true}` in 548 ms, which is the route's documented silent drop (`elapsedMs` missing, so it returns before Resend - no enquiry was sent), and `POST /api/contact []` -> **400** `bad_request`. Both contact answers match the 16.4.3 baseline measured before the bump (200 in 334 ms, 400 in 5 ms), so the "4xx on `{}`" expectation does not hold on either version: the route answers 200 on a drop by design.

**Teardown.** Server tree killed, port 3145 free, browser session closed, scratch directory and logs deleted, no `.playwright-cli/` in the repo. `git status` shows only `package.json`, `package-lock.json`, `NOW.md`, `tasks/todo.md`, `docs/evidence.md`.

## F-26 - fit-cv portfolio entry with live front door link (2026-12-20)

**Scope.** One appended entry in `src/app/data/projects.ts`: `fit-cv`, index `08` (existing 01-07 untouched, not featured), `link` set to the verified live GitHub Pages front door `https://daniel-osman.github.io/fit-cv/` (fit-cv `b284339`, Pages run `50640599154` success, live `HTTP/1.1 200 OK` with title `<title>fit-cv — Compiled from evidence, never invented</title>`). No `page`: the card links out to the live front door instead of a case-study page, so `/projects/fit-cv` answers 404 by design (the slug route `notFound()`s page-less entries). Facts only from fit-cv README/CHANGELOG/docs/benchmark.md: local-first Python CLI compiling a one-page resume from a YAML profile + job description, every claim traceable to evidence, v0.1.1 on PyPI, offline eval 5/5. Year `2026`, role "Design, implementation and evaluation", tech Python/Typst/Typer.

**Status choice.** New `ProjectStatus` member `"Open source"` plus its exhaustive `statusNotes` entry in `src/app/data/status.ts` ("Publicly released open-source software. Claims are limited to what the repository, releases and evaluation results show."). Every existing note denies public release in terms ("No public release...", "It is not a public product..."), so no existing value could label a shipped PyPI project truthfully. `tsc` proves the Record<ProjectStatus, string> map stays exhaustive; `statusNotes[project.status]` is the only consumer map.

**Link wiring (smallest enabling change).** The typed `link` field previously rendered nowhere: `projects-view.tsx` had a local `projectHref` returning `null` for page-less entries, and the desktop strip intercepted every click through the router transition. The local helper now falls back to `project.link`, and the desktop click handler passes external hrefs through natively (no preventDefault, no router push); the mobile branch already rendered a plain Link. No redesign, no other project touched.

**Thumb.** `public/projects/fit-cv/preview.svg` modelled on the existing preview.svg placeholders (1600x1067, same chrome): index 08, OPEN SOURCE, and "PLACEHOLDER - REAL MEDIA PENDING" legible in the file; `thumbIsPlaceholder: true`. No screenshots, no reference-clone assets.

**Gates** (Windows, this tree, output seen, serial): `npx tsc --noEmit` exit **0**, `npm run lint` exit **0**, `npm run build` exit **0** (Next.js 16.4.6, 16 static pages, `/projects/[slug]` 8 paths), `npm run format:check` exit **1** — on `HISTORY/m20-m01.md` and `HISTORY/m24-m21.md` only, both pre-existing at HEAD `3b5bb83` and untouched by this slice (`git diff HEAD -- HISTORY/` empty); the four touched files pass `npx prettier --check` exit **0**. The HISTORY formatting was not repaired here (out of scope for this entry) — it is recorded, not hidden.

**Browser pass.** `next start -p 3145` on the production build, fresh Chrome via `playwright-cli --browser=chrome`, `/projects`: `find fit-cv` returned 3 matches; the tile is `link "fit-cv"` with `/url: https://daniel-osman.github.io/fit-cv/`, year `2026`, the full card description, and `placeholder artwork — not a screenshot`. Server HTML agrees: hrefs mentioning fit-cv are exactly `["/projects/fit-cv/preview.svg", "https://daniel-osman.github.io/fit-cv/"]`; `/projects/fit-cv/preview.svg` serves **200**; `/projects/fit-cv` serves **404** (page-less by design).

**Teardown.** Browser session closed; `next start` server tree killed (port 3145 free, re-checked after kill); `.playwright-cli/` scratch moved out of the repo to TEMP (the careful guard refuses recursive delete in-tree) and TEMP logs/scratch left in TEMP. Working tree at record time: only the F-26 files listed in tasks/todo.md.
