Index: Personal portfolio site. **Live.** Next: real media; voice panel needs `NEXT_PUBLIC_AGENT_URL`.

# NOW — portfolio

**Status:** built, merged to `main`, deployed (Next 16.4.6 + React 19 + Tailwind 4): Home (the
pond) / `/projects` / seven `/projects/[slug]` case studies plus fit-cv (index 08) linking out to
its live GitHub Pages front door / `/about` / `/contact` / 404. Contact Phase 1 is merged
(`a4dfd8e`) and live; `/api/contact` is dynamic. Env set in Vercel (Production + Preview):
`RESEND_API_KEY`, `CONTACT_FROM`, `CONTACT_TO` (also the public `mailto:` fallback); delivery
**proven end to end** 2026-11-20 (`{"ok":true}`). Pond fish are round pixels, gap-derived radius
`radius = (cell - 1 / dpr) / 2` (`0333fd5`, replacing `cell * 0.62` `f0113ad`; 0.72 solid at
`ca5395f`). Repo `github.com/Daniel-Osman/portfolio`, Vercel project `portfolio`; `f0113ad` is
production, **Ready**, aliased to `https://danielosman.com` (`metadataBase` same). Shared page loop
(`332671a`) is **gone** (`0bb9a09`, production); detail pages keep `Project navigation`. Domain
answers: 200 on all five routes 2026-11-20, cert valid, `www` 308 → apex (DNS table is the
2026-11-19 measurement in `HISTORY.md`, not re-measured). F-19 closed (`33db0c2`): case studies
render in server HTML. Social preview ships at deploy time (`9be2cd1`). Every page carries a
floating **assistant** (`ask` launcher, absent from DOM 10 s, then text chat via `/api/assistant`,
`qwen/qwen3.8-27b` on Groq, no tools, 10 msgs/address/hour module-memory best effort). **Live:**
`NEXT_PUBLIC_ASSISTANT=1`, `ASSISTANT_MODEL`, `ASSISTANT_API_KEY` set in Vercel; `4db9367` is
production. `talk` (voice panel over `wss://<host>/api/realtime`, `#voice=` token stripped in a
mount effect) stays hidden until `NEXT_PUBLIC_AGENT_URL` is set with an https host. F-25 made the
panel one surface (socket before mic, one hidden greeting, transcript by `turnId` + role, one
mute drives mic + playback). 32 tests pass. Full pre-trim Status text: `HISTORY.md`.

**Next:** no blockers. (1) Real project media + permissions (M-02 artwork clause) — nothing
invented. (2) `talk` panel built but hidden: set `NEXT_PUBLIC_AGENT_URL` in Vercel + rebuild; first
add `https://danielosman.com` to `QWEN_AUDIO_AGENT_ALLOWED_ORIGINS` on Render. (3) Unproven: live
invite/mic, deployed gateway behaviour, audible playback, live context across mute/unmute.
F-12 owes only the MX/SPF/`mail` re-check.

**Verified:** five routes 200 + cert + `www` 308 (2026-11-20); contact delivery end to end
(2026-11-20); assistant live on `4db9367`; `next build` 16.4.6 exit 0 (HISTORY M-21). Gates,
counters, hashes, review rounds: `HISTORY.md`.

**Closed records (citations):** F-26 → evidence F-26 section (fit-cv entry, no HISTORY record);
F-25 → HISTORY M-24; F-24 → M-23; F-23 → M-21; F-22 → M-22; F-21 → M-20; F-20 → M-19; F-19 →
M-18; F-18 → M-17; F-16 → M-15; F-13/F-14/F-15 (contact Phase 1) → M-12–M-14; F-11 → M-11.

## Gates

`npm ci` → `npx tsc --noEmit` → `npm run lint` → `npm run build` → `npm run format:check`, then
`npm run dev` on **:3001** (3000 belongs to the reference clone). Pin 16.4.6: patch moves only.

## Deploy

- Repo `github.com/Daniel-Osman/portfolio` (push to `main` builds production); Vercel account
  `daniel-osman`, team `daniel-osmans-projects`, project `portfolio`, CLI 59.9.1.
- Protection `ssoProtection.deploymentType = all_except_custom_domains`: production aliases
  public, per-deployment URLs need team login. `.env.local` (git-ignored) holds `VERCEL_OIDC_TOKEN`.
- Contact env (server-only): `RESEND_API_KEY`, `CONTACT_FROM`, `CONTACT_TO` (publishable — it is
  the `mailto:` fallback). Local: copy `.env.example`; no key locally, so no local send.
- Assistant env: public/build-time `NEXT_PUBLIC_ASSISTANT`, `NEXT_PUBLIC_AGENT_URL`; server-only
  `ASSISTANT_API_KEY` (required), `ASSISTANT_MODEL` (default `qwen/qwen3.8-27b`),
  `ASSISTANT_BASE_URL` (default `https://api.groq.com/openai/v1`). Build-time changes need rebuild.

## DNS

Measured 2026-11-19 table + add-instructions moved to `HISTORY.md` (trim). Live result above
(200s, cert, `www` 308) supersedes it; F-12 re-check still owed.

## Shape

Full path table moved to `HISTORY.md` (trim). Key paths: `src/app/page.tsx` (pond home),
`src/app/components/pond/pond.tsx`, `agent-widget.tsx`, `voice-panel.tsx` (+ `voice/` protocol,
audio, session), `src/app/api/assistant/route.ts`, `src/app/api/contact/route.ts`,
`src/app/projects/` (index 8 rows + `[slug]`), `src/app/data/`, `tasks/todo.md` (F-01…F-25).

## Open facts still needed from Daniel

GitHub/LinkedIn handles, portrait, client permission for names/logos, real screenshots/metrics,
true status per project. Address pair settled (`hello@` sends, `daniel@` receives + `mailto:`).
Nothing invented to fill the rest; full text pre-trim in `HISTORY.md`.

## Review

`helm/reviewer` provisional PASS on the pre-redesign shell; current tree (pond + theme toggle +
view transitions) not reviewed. M-02 artwork clause open until Daniel supplies media/dates/permissions.

## Reference

`docs/REFERENCE.md` → study clone at `shipwright/open-source/design/dao-ho-portfolio/`. Ideas
borrowed only; no code/CSS/assets taken — upstream declares no licence.
