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

## repo ↔ live sync

`index.html` was synced from `zeroclass.pages.dev` on dec 12 2026 (commit `4ad5402`) — includes the 520px mobile readability block. repo = live as of then.
since deploys are drag-and-drop, they can drift again: before editing, `curl -s https://zeroclass.pages.dev/ | diff index.html -` and sync first if it differs.

## architecture — hybrid hosting

| type | runs on | served via |
|---|---|---|
| static / frontend-only | cloudflare pages | git push (or drag-and-drop) |
| dynamic / server-side | proxmox lxc | cloudflare tunnel → public path |
| internal tools | proxmox lxc | tailscale only, never public |
| dynamic, small + scheduled (cron, light storage) | cloudflare worker (free plan) + d1 | own subdomain (`<tool>.zeroclass.net`, worker custom domain) |

- worker tools live in their own repo with their own csp; the hub only links to them. first one: flight-watch.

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
| flight-watch | `flights.zeroclass.net` (subdomain, not a path) | live since dec 12 2026 (v1) — multi-trip flight deal watcher, invite-code only, email + telegram alerts (cf worker + serpapi + d1). old `flight-watch.sigamore.workers.dev` still served | `~/Projects/flight-watch` (own repo + CLAUDE.md — source of truth; local only, no github remote yet). stays separate from this repo |

related: `~/Projects/videos/zeroclass-launch` — hyperframes launch video, brand-matched.

## pending (in order)

1. connect `zeroclass.net` custom domain to the pages project
2. retry pages ↔ github integration for auto-deploys (failed before despite correct github app permissions; drag-and-drop is the fallback)
3. named cloudflare tunnel: `/weather` → `192.168.199.65`, `/green` → `192.168.199.46` (replaces the trycloudflare url)
4. update tool card `href`s on the landing page
5. flight-watch on the landing page (it's live on `flights.zeroclass.net` since dec 12 2026): add `flight-watch` to the pipeline strip; after a week of a real watch running clean (earliest ~dec 19 2026), add a 4th tool card (amber badge, "invite only", links to `https://flights.zeroclass.net`) and bump hero stats to 3 live. only when sharon asks.
6. build the srt translator
7. keep migrating mac projects into the hub

done: live `index.html` synced into the repo (dec 12 2026).

## migrating a project into the hub

1. pick a project in `~/Projects`
2. decide: static → pages, dynamic → lxc + tunnel (or a worker + d1 on a subdomain if it's small and scheduled), internal → lxc + tailscale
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
- a new subdomain can fail to resolve on the lan while it works publicly: adguard home (`192.168.199.5`) caches the earlier nxdomain. check with `dig <host> @1.1.1.1`; clear adguard's dns cache or wait it out.

## don't

- don't touch the landing page unless asked.
- don't change dns, tunnel ingress, or pages settings without saying so first.
- don't add frameworks / npm runtime deps to the hub.
- don't expose internal tools publicly — tailscale only.
