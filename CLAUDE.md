# CLAUDE.md — zeroclass-site

context brief for claude code. read fully before touching code.
this repo is the hub for **zeroclass.net**. migrated from the claude.ai project "zeroclass.net" (apr–dec 2026) so the context lives with the code.

## what this is

personal dev-tools hub. one person, real tools that scratch real itches. no vc. no roadmap. ships when ready.
tagline: **zero noise. all class.**

- domain: `zeroclass.net`, registered + dns on cloudflare
- github: `sigamore/zeroclass-site` (this repo)
- live: `zeroclass.pages.dev` (cloudflare pages, **manual drag-and-drop deploy**)

## owner + how to work with her

- sharon: 25+ yrs it quality & compliance (gxp, 21 cfr part 11). advanced homelab user. works in the claude desktop app (code section), not usually the raw cli.
- options before building when a choice is genuinely open; otherwise just build.
- step-by-step guidance for deploy / infra, paste-ready commands.
- **complete files, never "replace line 40".**
- shares screenshots for visual issues — check at 390px and 1100px.
- ask before anything irreversible: production deploys, dns changes, tunnel config, deleting anything, pushing to `main`.

## ⚠️ first thing: the repo is stale

`index.html` here (and in the old claude.ai project) is the **apr 22 upload**. the live site on cloudflare pages is newer — it has the mobile readability fix (a `@media (max-width: 520px)` block pushing dimmed text to ~full opacity: hero desc, card descs, about text → `1.0` / `.95`; pipeline + marquee bumped too).

before editing the landing page:
1. get the live version: cloudflare dashboard → pages → zeroclass → latest deployment → download, or save the source of `https://zeroclass.pages.dev` from a browser.
2. replace `index.html`, diff against this one, commit as `sync: live version from pages`.
3. if the live copy can't be recovered, re-apply the mobile fix described above.

## architecture — hybrid hosting

| type | runs on | served via |
|---|---|---|
| static / frontend-only | cloudflare pages | git push (or drag-and-drop) |
| dynamic / server-side | proxmox lxc | cloudflare tunnel → public path |
| internal tools | proxmox lxc | tailscale only, never public |

- dev machine: mac mini m4 pro (48gb), runs ollama (gemma / qwen). projects live in `~/Projects` before migration.
- proxmox host: minisforum ms-01 (96gb). storage: truenas + synology ds920+.
- network: pfsense (prod router), tailscale mesh, adguard home for lan dns.
- personal lxcs (verify ips before wiring anything):
  - `weatherman` (151) — weather dashboard. tunnel target noted as `192.168.199.65`
  - `zero-class` (152, `192.168.199.70`) — original zero class app: express proxying anthropic api, systemd
  - `earthday` (154) — green board, node/express + cloudflared. tunnel target noted as `192.168.199.46`
  - `ollama` (150, redundant with the mac mini), `agent-runner` (153)
- deployment pattern for dynamic tools (since mar 2026): app on its own lxc, express, systemd for persistence, cloudflared for exposure.

## tools

| tool | path | status | where |
|---|---|---|---|
| weather | `/weather` | live, lan-only | lxc `weatherman` |
| green board | `/green` | live (temp trycloudflare url) — earth day ideas app for lilly israel, internal | lxc `earthday` |
| srt translator | `/srt` | planned — drop a .srt, get it back in hebrew. local models via ollama | `~/Projects/zero-class-srt-converter`, `~/Projects/Hebrew-Subs-Translator` |
| flight-watch | tbd | built, not deployed — multi-trip flight deal watcher (cf worker + serpapi + d1, invite codes) | `~/Projects/flight-watch` (has its own CLAUDE.md — that's the source of truth) |

related: `~/Projects/videos/zeroclass-launch` — hyperframes launch video, brand-matched.

## pending (in order)

1. sync live `index.html` into this repo (see above)
2. connect `zeroclass.net` custom domain to the pages project
3. retry pages ↔ github integration for auto-deploys (failed before despite correct github app permissions; drag-and-drop is the fallback)
4. named cloudflare tunnel: `/weather` → `192.168.199.65`, `/green` → `192.168.199.46` (replaces the trycloudflare url)
5. update tool card `href`s on the landing page
6. build the srt translator
7. keep migrating mac projects into the hub

## migrating a project into the hub

1. pick a project in `~/Projects`
2. decide: static → pages, dynamic → lxc + tunnel, internal → lxc + tailscale
3. refactor to brand + code conventions
4. wire routing (pages config or tunnel ingress)
5. add a card to the `index.html` tool grid — **only when sharon asks**

## brand (non-negotiable — full rules in `BRAND.md`)

- logo: `$ zeroclass█` — prompt + wordmark + block cursor, jetbrains mono 500. `$` is framing, never replaces the z.
- colors: ink `#0B0B0C` · paper `#F7F5F0` · lime `#C6F24E` · amber `#F5A623` · dk-lime `#6FA800` (lime on paper for small text, wcag aa)
  - lime = primary accent, scarce. amber = secondary accent (added in landing v3, after BRAND.md was written — sanctioned).
  - no gradients. no other colors.
- type: jetbrains mono (brand / code / labels / numbers) + inter tight (body / ui).
- cursor blink: ~0.95hz hard 2-step cut, web only. never animated in static contexts.
- voice: terse, lowercase, dev-literate, self-aware (the joke is on us). no "solutions / synergy / empower / seamless". no exclamation marks. never snarky at users.
- easter egg: `RTFM` tooltip on the landing page. keep it.

## code conventions (match `index.html`)

- vanilla html/css/js. no frameworks, no build step unless there's a real reason.
- css custom properties for all tokens (`--ink --paper --lime --amber --mono --sans`).
- mobile-first, breakpoints `520px` and `860px`.
- scroll reveals: `data-r` + intersectionobserver (`data-delay` for stagger).
- eyebrows: mono, 11px, letter-spacing 3px, uppercase.
- **no low-opacity text on mobile** — dark theme + dim text is unreadable on iphone. use solid muted colors (e.g. `#A9A79F`) or a 520px override.
- every animated intro needs a js failsafe (page shows after 4s no matter what — black-screen bug on mobile).
- check at 390px: no horizontal scroll.

## landing page (`index.html`)

dark terminal aesthetic: boot sequence, hero wordmark, `zero noise.` (lime) `all class.` (amber), 3 tool cards, custom terminal cursor with trailing dots + click-to-type chars, rtfm tooltip, marquee, about/stack section, footer.
**do not modify unless sharon explicitly asks.**

## learnings

- pages git integration can fail even with correct permissions → drag-and-drop folder upload works.
- svg files can't go into claude.ai project knowledge (irrelevant here, but that's why brand svgs never made it in).
- post-power-cut outage once came from a bad vpn gateway rule in pfsense policy routing — check that first if tunnels die after an outage.

## don't

- don't touch the landing page unless asked.
- don't change dns, tunnel ingress, or pages settings without saying so first.
- don't add frameworks / npm runtime deps to the hub.
- don't expose internal tools publicly — tailscale only.
