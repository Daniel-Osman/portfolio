# History — portfolio

History, not truth: what exists today lives in `NOW.md`, the plan in `tasks/plan.md`, and the live evidence in `docs/evidence.md`; where a record here disagrees with those, the live sources win. `tasks/todo.md` is the open ledger and points here for closed records.

One record per closed ledger task (24 tasks among `F-01`…`F-25`; `F-12` stays open in the ledger), numbered `M-01`…`M-24` in chronological order of closure, newest first. Each record is extracted from the ledger text and rewritten into the milestone-gate template; a template line the ledger could not support reads `UNVERIFIED`. These `M-` ids are HISTORY record ids — `docs/evidence.md` also labels its earlier phase reviews `M-01`/`M-02`, and `NOW.md`'s artwork clause refers to that older numbering.

## Overflow from NOW.md - 2026-12-21 budget trim

Moved verbatim from NOW.md on 2026-12-21 (weight budget trim). Not M- records;

Full Status paragraph (NOW.md now carries a condensed live summary):

**Status:** built, merged to `main` and deployed. Next 16.4.6 + React 19 + Tailwind 4: Home (the pond) / `/projects` / seven `/projects/[slug]` case studies plus fit-cv (index 08) linking out to its live GitHub Pages front door / `/about` / `/contact` / 404. Contact Phase 1 is merged to `main` (`a4dfd8e`) and live at https://danielosman.com/contact; `/api/contact` is dynamic. The three env vars are set in Vercel for Production and Preview — `RESEND_API_KEY`, `CONTACT_FROM` (`Daniel Osman <hello@danielosman.com>`) and `CONTACT_TO` (`daniel@danielosman.com`), which doubles as the public `mailto:` fallback. Delivery is **proven end to end**: one real enquiry went through the live form on 2026-11-20 and returned `{"ok":true}`, and Resend accepted a separate sender test for `hello@danielosman.com`. The pond draws its fish as round pixels: one arc per cell, centre still snapped with `Math.round`, pellets square. The radius is gap-derived (`0333fd5`): `radius = (cell - 1 / dpr) / 2`, so neighbouring cells leave exactly one device pixel of untouched canvas; that replaced `cell * 0.62` (`f0113ad`). 0.72 was the solid setting measured at `ca5395f`; 0.62 sits below the `cell/√2 ≈ 0.707` closing threshold, so the lattice opens into a beaded dot look on purpose. Repo `github.com/Daniel-Osman/portfolio`, Vercel project `portfolio` under `daniel-osmans-projects`; the `f0113ad` deployment is production, state **Ready**, aliased to `https://danielosman.com`. `metadataBase` is `https://danielosman.com`. The shared page loop that `332671a` added to four top-level pages is **gone** (`0bb9a09`), shipped to production; only the project detail pages keep their `Project navigation`. `https://danielosman.com` **does answer** now: 200 on all five routes on 2026-11-20, certificate valid, `www` 308 → apex. The DNS table below is the 2026-11-19 measurement and was not re-measured. F-19 is closed (`33db0c2`): every `/projects/[slug]` case study now renders in the server HTML, so crawlers and no-JS visitors get the copy. The site also ships a paper-and-ink social preview, built at deploy time as a static route from local Geist files (`9be2cd1`). Every page can carry a floating **assistant**: a mono `ask` launcher bottom-right, absent from the DOM for the first 10 s, then opening a compact text chat. Text answers come from `/api/assistant`, a server route that calls an OpenAI-compatible endpoint with a fixed system prompt about Daniel's work (`qwen/qwen3.8-27b` on Groq today, no tools, 10 messages per address per hour, best effort in module memory, so not a deployment-wide cap). A `talk` button opens the voice panel full size from `NEXT_PUBLIC_AGENT_URL`: no iframe, our own client on `wss://<host>/api/realtime`, the invite token read from `#voice=` and stripped from the URL after hydration (a strip made during render was overwritten by Next's own history write, so it now runs in a mount effect). The earlier framed `/contact` voice entry is **gone**. It is **live**: `NEXT_PUBLIC_ASSISTANT=1`, `ASSISTANT_MODEL` and the server-only `ASSISTANT_API_KEY` are set in Vercel for Production and Preview, and `4db9367` is the production deployment. `NEXT_PUBLIC_AGENT_URL` is still unset, so `talk` stays hidden until the voice agent has an https host. F-25 made that panel one surface: the socket opens before the mic, `voice.ready` sends one hidden greeting turn, the transcript keeps both sides by `turnId` + role, and one `mute` / `unmute` drives mic and playback while typed turns keep the session context. 32 tests pass.

Closed-records line (full):

**Closed records (citations):** F-26 → evidence F-26 section (fit-cv entry, no HISTORY record); F-25 → HISTORY M-24; F-24 → M-23; F-23 → M-21; F-22 → M-22; F-21 → M-20; F-20 → M-19; F-19 → M-18; F-18 → M-17; F-16 → M-15; F-13/F-14/F-15 (contact Phase 1) → M-12–M-14; F-11 → M-11. Gates, counters, hashes, review rounds and holdouts live in HISTORY.md. Unproven still open: a live invite and microphone, the deployed gateway's behaviour, audible playback and live context retention across mute and unmute; the framed voice entry's `Enable microphone` button clipped by 21 px inside the 310 px frame at 360 (the gateway's layout, not this page's).

DNS section (full):

## DNS — the blocker (Cloudflare, zone `danielosman.com`)

Nameservers `cameron.ns.cloudflare.com` + `collins.ns.cloudflare.com`. Measured 2026-11-19 against 1.1.1.1:

| Record                 | State today                                           |
| ---------------------- | ----------------------------------------------------- |
| apex `A` / `AAAA`      | **none** (SOA only)                                   |
| `www`                  | **none** (NXDOMAIN)                                   |
| `MX`                   | `route1/2/3.mx.cloudflare.net` (Email Routing) — keep |
| apex `TXT`             | `v=spf1 include:_spf.mx.cloudflare.net ~all` — keep   |
| `mail.danielosman.com` | **none published** (Brevo) — keep, do not touch       |
| `_dmarc`, `_vercel`    | none                                                  |

To add, proxy **off** (DNS only) on both: apex `A 76.76.21.21`, `www` `CNAME cname.vercel-dns.com`. Vercel then verifies the domain on its own and issues the certificate; a `_vercel` `TXT vc-domain-verify=...` is only needed when the domain is claimed without pointing DNS at Vercel. No Cloudflare API token is available on this machine (`cf` is not installed, no `CLOUDFLARE_API_TOKEN`), so nothing in the zone was changed.

Shape table (full):

## Shape

| Path                                  | What                                                                                                                                                                                                                          |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/app/page.tsx`                    | Home: the pond fills the viewport, mono standfirst pinned to the base                                                                                                                                                         |
| `src/app/components/pond/pond.tsx`    | The one moving idea: canvas fish in four colourways drawn as round pixels (radius `cell * 0.62`), click feeds pellets, avoids `[data-pond-avoid]`, one still frame under reduced motion, paused when the tab is hidden        |
| `src/app/components/agent-widget.tsx` | Floating assistant: silent for 10 s, then a mono `ask` launcher opens a compact text chat; `talk` opens the voice panel full size, gated on `NEXT_PUBLIC_AGENT_URL`; one `livez` wake ping per load                           |
| `src/app/components/voice-panel.tsx`  | The voice conversation surface: one hidden greeting turn, live transcript keyed by `turnId` + role, one `mute` / `unmute` for mic and playback, a text composer on the same socket                                            |
| `src/app/components/voice/`           | `voice-protocol.ts` (hello, `text.message`, `applyVoiceLine`), `voice-audio.ts` (worklet mic, scheduled playback), `voice-session.ts` (socket first, greeting on `voice.ready`, mute state)                                   |
| `src/app/api/assistant/route.ts`      | Text answers: system prompt in `facts.ts`, 400 `max_tokens`, 10 messages per address per hour, `404` when the build-time flag is off; only an upstream 429 answered as `429 slow_down`; 5xx and timeouts as `503 unavailable` |
| `src/app/components/top-nav.tsx`      | `pond` / `projects` / `about` / `contact` + theme toggle, `aria-current`, fixed top chrome                                                                                                                                    |
| `src/app/components/mobile-nav.tsx`   | Under 1024px: menu button with `aria-expanded`, Escape close, focus return; same four items                                                                                                                                   |
| `src/app/providers.tsx`               | One definition of "mobile" (`max-width: 1023px`) and the theme, read from `<html class="light">`                                                                                                                              |
| `src/app/projects/`                   | Index (8 rows, labelled plates; fit-cv links externally, no case-study page) + `[slug]` case study (context, role, approach, artifacts, outcome, status)                                                                                                                   |
| `src/app/about/`                      | Three-paragraph draft + Build · Automate · Communicate · Explore                                                                                                                                                              |
| `src/app/contact/page.tsx`            | Server page, `force-dynamic` so `CONTACT_TO` is read per request; passes only the fallback address to the form                                                                                                                |
| `src/app/components/contact-form.tsx` | The one client island: rules from `contact-rules`, 2.5 s gate, inline errors, `role="status"`, mailto fallback                                                                                                                |
| `src/app/api/contact/route.ts`        | Node handler: JSON + form-encoded, honeypot, fill-time gate, per-IP throttle, Resend REST via `fetch`, 400/429/503/502/504                                                                                                    |
| `src/lib/contact-rules.ts`            | Limits, `isEmail`, `validateContact`, `buildEmail` — one definition for both sides                                                                                                                                            |
| `src/lib/contact-send.ts`             | `sendWithResend` with an injectable `fetch`; `sent` / `rejected` / `unconfirmed`                                                                                                                                              |
| `src/app/data/`                       | `profile.ts` (copy), `projects.ts` (typed, 8 entries), `status.ts` (honest status notes)                                                                                                                                      |
| `src/app/globals.css`                 | Design tokens, mono chrome, hairline rules, focus ring, motion + reduced-motion                                                                                                                                               |
| `src/app/opengraph-image.tsx`         | Static 1200x630 social preview at `/opengraph-image`, drawn with `next/og` from the local Geist TTFs: ink ground, clay tick, hairline rule, mono domain                                                                       |
| `src/lib/view-transition.ts`          | View-transition helper (kept out of `src/app/` so Next does not treat it as a route)                                                                                                                                          |
| `tasks/todo.md`                       | F-01…F-25                                                                                                                                                                                                                     |

Open facts (full):

## Open facts still needed from Daniel

GitHub / LinkedIn handles, portrait, client permission for names and logos, real project screenshots and metrics, and the true status of each project. The address pair is settled: `hello@danielosman.com` sends, `daniel@danielosman.com` receives and is the published `mailto:` fallback. The social preview is a type-only card drawn from the site's own tokens (`9be2cd1`), so nothing is waiting on artwork; a photographic or drawn card would need Daniel's own asset. Nothing was invented to fill the rest.


## Records

- `HISTORY/m24-m21.md` — M-24…M-21: F-25 (2026-11-21), F-24, F-22, F-23 (2026-11-20)
- `HISTORY/m20-m01.md` — M-20…M-01: F-21, F-20, F-19, F-18, F-17, F-16, F-15, F-14, F-13, F-11, F-10…F-01 (2026-11-20 to 2026-11-15)
