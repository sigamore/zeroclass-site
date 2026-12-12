# history — how we got here

decisions log carried over from the claude.ai project "zeroclass.net". newest last.

## apr 2026
- **domain:** `zeroclass.com` was taken. evaluated `.net`, `.org`, `zero-class.com`, `0class.net`, `0-class.net` → picked `zeroclass.net` (technical credibility, no hyphen, no 0/o ambiguity). `.org` = optional defensive buy, `zero-class.com` = redirect-only if ever.
- **brand package:** logo system, palette, type, voice → `BRAND.md`.
- **architecture:** hybrid — static on cloudflare pages, dynamic on proxmox lxc via tunnel, internal via tailscale.
- **landing v1:** clean dark card grid.
- **landing v2:** boot sequence, scroll reveals, oversized hero wordmark, custom cursor with trail, marquee. refs: itsoffbrand.com, niccolomiranda.com, chronothreads.webflow.io.
- **landing v3:** single-line hero, amber added as secondary accent, terminal-block cursor (click → random char, amber on hover), footer `zero noise. all class.`, RTFM tooltip easter egg.
- **mobile pass:** breakpoints, 4s js failsafe (black-screen fix), tap-to-show RTFM.
- **apr 22:** pushed to `sigamore/zeroclass-site`. pages git integration failed → deployed via drag-and-drop → live at `zeroclass.pages.dev`. then fixed low-opacity text on iphone with a 520px override block — **this fix went live but was never pushed to github.**
- **apr 24:** wrote a context brief for claude code to start migrating mac projects into the hub.

## nov 2026
- **flight-watch:** tokyo flight-deal watcher for a friend → grew into a multi-trip, invite-code tool (cf worker + serpapi + d1, proxmox lxc fallback). moved to claude code at `~/Projects/flight-watch`.

## dec 2026
- **dec 12:** migrated the claude.ai project into this repo as `CLAUDE.md` + `BRAND.md` + `docs/`.
