# UI Redesign — Design Doc

**Date:** 2026-12-15  
**Scope:** All 9 HTML pages + shared CSS tokens/components

---

## Intent & Why

The current "Dark Studio" theme works in dark mode but fails in light mode (low contrast, washed-out text). Every page has AI-sounding taglines under headers ("One home base for the school year...", "Your weekly class schedule..."). Glassmorphism tokens exist but are flat — no actual backdrop blur. The request: fix light mode contrast, strip taglines, add real frosted glassmorphism, refresh layouts minimally.

---

## Goals

- Light mode: all text meets WCAG AA contrast on all backgrounds
- Remove all explanatory taglines/definitions under headers across 9 pages
- Enable real frosted glassmorphism (backdrop-filter blur) on panels, cards, modals
- Clean up header/masthead hierarchy — tighter, less redundant
- Keep dark mode as-is (it works)
- Minimal diff — reuse existing shared CSS primitives

## Non-Goals

- No new color palette or brand change
- No new components beyond what `components.css` already provides
- No JavaScript behavior changes
- No layout reorganization beyond header/masthead cleanup

## Anti-Goals

- Don't make glassmorphism heavy/opaque — keep it frosted/subtle
- Don't add new dependencies
- Don't touch the sign-in/auth logic or data flows

---

## Approach Chosen: B (Surgical + Layout Refresh)

**Why not A:** Layout refresh is needed — current headers have redundant eyebrows + taglines that feel AI-generated  
**Why not C:** Full redesign is overkill; shared CSS already has 90% of what we need

---

## Token Changes (`shared/design-tokens.css`)

### Light mode fixes
- `--color-text-secondary`: `#4A5158` → `#343940` (darker, AA on white)
- `--color-text-tertiary`: `#6C737A` → `#4A5158` (readable on white)
- `--color-border`: `rgb(12 14 12 / 0.10)` → `rgb(12 14 12 / 0.18)` (stronger borders)
- `--color-border-strong`: `rgb(12 14 12 / 0.20)` → `rgb(12 14 12 / 0.30)`
- `--color-bg-elevated`: `#FFFFFF` (keep) but panels get glass overlay
- `--color-brand`: `#B7EC2E` → `#A8E000` (darker volt for AA on white)

### Glassmorphism tokens (enable real ones)
- `--color-surface-glass`: `rgba(255,255,255,0.72)` (light) / `rgba(16,18,22,0.72)` (dark)
- `--color-glass-border`: `rgba(255,255,255,0.24)` (light) / `rgba(255,255,255,0.12)` (dark)
- `--backdrop-blur`: `blur(16px) saturate(180%)`
- `--backdrop-blur-sm`: `blur(8px) saturate(150%)`
- `--backdrop-blur-lg`: `blur(24px) saturate(200%)`

---

## Component Updates (`shared/components.css`)

- `.panel`, `.glass`, `.mod-card`, `.ann-card`, `.review-wrap`, `.hero`, `#tokenPanel`, `#connectPanel`, `#accessLockedPanel`, `.deck-browser-all`, `.dnode.d0`, `.table-shell` → use glass tokens + backdrop-filter
- Buttons: keep current, ensure focus rings work on glass
- Inputs: glass background variant for forms on glass panels

---

## Per-Page Changes (9 files)

### index.html
- Masthead: remove `.brand-eyebrow` + `.tagline`, keep only `h1` + `.id-strip`
- Module cards (`.mod-card`): glass surface, tighter padding
- Sidebar panels (announcements/reminders): glass cards
- Note panel: glass

### subject_scheduler_dashboard.html
- Header: remove `.brand-eyebrow`, tighten `h1`
- `#todayHero`, `#connectPanel`, `#tokenPanel`, `.panel`: glass
- Day tabs: glass background
- Row cards: glass

### flashcards.html
- Header: remove `.brand-eyebrow`, tighten `h1`
- `#connectPanel`, `#tokenPanel`, `.panel`, `.review-wrap`: glass
- Deck browser nodes: glass `.dnode.d0`
- Custom review panel: glass

### card_drafter.html
- Header: remove `.brand-eyebrow`, tighten `h1`
- All `.panel` sections: glass
- Dropzone, preview, card items: glass

### audit_log.html
- Header: remove `.brand-eyebrow`, tighten `h1`
- `#loadPanel`, `.table-shell`: glass
- Toolbar: glass

### active_users.html
- Header: remove `.brand-eyebrow`, tighten `h1`
- `#loadPanel`, `.role-card`, `.table-shell`, `.toolbar`: glass
- User list items: glass

### generate_master.html
- Header: remove `.subtitle` paragraph (keep `h1` only)
- `.hero`, all `.panel`, `#outputPanel`: glass
- Keep security-focused copy (it's functional, not AI tagline)

### offline.html
- Main card: glass

### maintenance.html (if exists — not in glob but referenced)
- Same pattern

---

## Risk / Constraints

- `backdrop-filter` needs HTTPS or localhost — works on deployed Vercel, may not on `file://` (acceptable)
- Glass panels on light mode need sufficient contrast — test each
- No JS changes — only CSS + HTML tagline removal
- Dark mode must stay visually identical

---

## Builder Decisions (my calls)

- Glass opacity: 72% white / 72% near-black — subtle but visible
- Blur: 16px base, 8px sm, 24px lg — standard frosted feel
- Tagline removal: delete the `<p class="tagline">` and `.brand-eyebrow` elements entirely, not just hide
- Header spacing: reduce vertical padding by ~20% after tagline removal

---

## Approval

**Human partner:** Please confirm this design covers what you want. Reply "approved" to proceed to implementation plan.