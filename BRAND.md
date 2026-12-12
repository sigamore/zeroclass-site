# zeroclass — Brand Guide

> Source of truth for the zeroclass brand. Claude Code reads this via CLAUDE.md.
> Update since v1 of this file: **amber `#F5A623` is a sanctioned secondary accent** (added with landing page v3). Lime stays primary and scarce.

## About
**zeroclass** — developer tools for people who RTFM. Domain: `zeroclass.net`.
The name plays on two readings:
- **zero-class** — the CS/math primitive (base class, null set, origin)
- **no class** — the self-aware wink ("we have zero class")

The brand lives on that tension: engineering-credible on the surface, quietly irreverent underneath.

---

## Logo System

### Primary mark
A **shell-prompt wordmark**: `$ zeroclass` + block cursor.
- The `$` is a terminal prompt glyph (signals "type a command here"). **It is decorative framing, not a substitute for the zero in the name.**
- Construction: prompt · wordmark · cursor block. All set in JetBrains Mono, weight 500, letter-spacing -2.
- Primary surface is **dark** (ink #0B0B0C); the mark is designed ink-first.

### Animated variant
The cursor blinks at ~0.95 Hz with a hard 2-step cut (no easing — it's a terminal, not a glow).
**Use only on web:** hero sections, loading states, video intros.
**Never on:** favicons, app icons, print, OG images, social avatars, embroidery. Every static context uses the static mark.

### Alternates (sanctioned, use sparingly)
- **alt-A · `0`-prompt** — `0 zeroclass` instead of `$ zeroclass`. Leans into the wordplay. Use for swag, playful launch copy.
- **alt-B · no-prompt** — `zeroclass_` with just the cursor. Most neutral. Use when the `$` feels too loud (press, legal, formal decks).
- **alt-C · `0/` tile** — square monogram + wordmark. Compact horizontal lockup. Use for email signatures, business cards, footers.

### Square mark
Distilled to `$` + cursor in a square. For favicons, app icons, social avatars. Readable at 16px.

### Monogram (for tight spaces like slide footers)
**`0C`** is the canonical short-form — it echoes the zero-wink. `ZC` is acceptable as a fallback.

---

## Color

| Token | Hex | Role |
|---|---|---|
| **ink** | `#0B0B0C` | Primary surface, body type, icons |
| **paper** | `#F7F5F0` | Light surface, body type on dark |
| **lime** | `#C6F24E` | Primary accent — prompt, cursor, CTAs |
| **amber** | `#F5A623` | Secondary accent — "all class.", secondary status, warnings, hover cursor |
| **dk-lime** | `#6FA800` | Lime substitute on paper bg when small type needs WCAG AA |

**Rules:**
- No gradients.
- No additional colors without a brand update.
- Lime is the primary accent. Use it scarcely — it's a highlight, not a fill. Amber is secondary and even rarer.

---

## Typography

**Brand / code / wordmark:** JetBrains Mono (free, open source) — weights 500, 600, 700.
**Body / UI:** Inter Tight (free) — regular and bold. (Tighter metrics than plain Inter, pairs better with the mono wordmark.)

**Scales:**
- Wordmark: 32–56px, letter-spacing -0.5 to -2
- Body: 15–16px, line-height 1.5
- Small caps / eyebrows: 11–12px, letter-spacing 2–3px, all-caps, mono

**Optional paid upgrades:**
- Berkeley Mono — tighter, more characterful
- iA Writer Mono — slightly warmer

---

## Clear space & min size
- Clear space around the logo: **1× cursor-width** on all sides.
- Minimum size for the wordmark: **14px** type height. Below that, switch to the square mark or monogram.

---

## Don'ts
- Don't stretch, squish, or rotate the mark.
- Don't place on busy or gradient backgrounds.
- Don't recolor (no red, no pink, no corporate blue).
- Don't animate the cursor in static contexts.
- Don't use the `$` in place of the `z` — the wordmark always reads "zeroclass".

---

## Voice

**We sound like:**
- Direct, terse, low-ceremony
- Dev-literate (RTFM, ship it, rm -rf)
- Self-aware — the joke is on us
- Lowercase by default

**We don't sound like:**
- Corporate ("solutions", "synergy", "empower")
- Snarky at users' expense
- Gatekeeping ("real devs use…")
- Exclamation-heavy

**Tagline (chosen):** zero noise. all class.

**Other options that were on deck:**
- the classless class.
- tools with zero class.
- built for people who RTFM.
- ship first, polish later.

---

## Logo files

The original brand package has an `exports/` folder (SVG + 3× PNG: primary dark/light, transparent wordmark, square marks, favicon, alt-0prompt, alt-0slash tile, 0C/ZC footer monograms). It never made it into the claude.ai project (SVGs can't be uploaded there). **Drop it into `brand/exports/` in this repo** so it's versioned with everything else.
