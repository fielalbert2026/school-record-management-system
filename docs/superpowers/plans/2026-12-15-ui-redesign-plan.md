# UI Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix light mode contrast, remove AI-sounding taglines/definitions from all pages, enable real frosted glassmorphism (backdrop-filter) on panels/cards, clean up header hierarchy — across 9 HTML pages + shared CSS.

**Architecture:** Surgical token + component updates in shared CSS, then per-page HTML cleanup (remove taglines, add glass classes). No JS changes. Dark mode stays identical.

**Tech Stack:** Vanilla HTML/CSS/JS. Shared tokens in `shared/design-tokens.css`, components in `shared/components.css`, 9 page-specific `<style>` blocks.

**Spec:** `docs/superpowers/specs/2026-12-15-ui-redesign-design.md`

---

## Global Constraints

- Light mode: all text WCAG AA on all backgrounds (exact values from spec)
- Glass tokens: `--color-surface-glass`, `--color-glass-border`, `--backdrop-blur` (3 sizes)
- No new dependencies, no JS behavior changes, no new color palette
- Dark mode must remain visually identical
- `backdrop-filter` requires HTTPS/localhost — acceptable for deployed Vercel
- Taglines removed entirely from DOM (not hidden)

## Review Focus

| Input / Condition | Expected Behavior |
|-------------------|-------------------|
| Light mode on any page | All body text, labels, borders meet AA contrast |
| Dark mode on any page | Visually identical to before (no regression) |
| Glass panel on light mode | Frosted white with visible blur, text readable |
| Glass panel on dark mode | Frosted near-black with visible blur, text readable |
| Page header/masthead | No `.brand-eyebrow` or `.tagline` elements; tighter spacing |
| `file://` local open | Graceful fallback — glass degrades to solid (no blur) |

---

## File Map

| File | Responsibility |
|------|----------------|
| `shared/design-tokens.css` | Light mode color fixes, glassmorphism tokens |
| `shared/components.css` | Glass utility classes, panel/card/table-shell glass variants |
| `index.html` | Masthead cleanup, module cards glass, sidebar glass, note panel glass |
| `subject_scheduler_dashboard.html` | Header cleanup, hero/connect/token/form panels glass, tabs glass |
| `flashcards.html` | Header cleanup, connect/token/panels glass, deck browser glass |
| `card_drafter.html` | Header cleanup, all panels glass, dropzone/cards glass |
| `audit_log.html` | Header cleanup, load panel glass, table shell glass |
| `active_users.html` | Header cleanup, load panel glass, role cards glass, table shells glass |
| `generate_master.html` | Header cleanup (keep functional copy), hero/panels/output glass |
| `offline.html` | Main card glass |
| `maintenance.html` | (If exists) same pattern |

---

## Tasks

### Task 1: Update Design Tokens — Light Mode Contrast + Glass Primitives

**Files:**
- Modify: `shared/design-tokens.css:98-255` (light theme block)
- Modify: `shared/design-tokens.css:329-403` (extended tokens + legacy aliases)

**Interfaces:**
- Produces: Updated CSS custom properties consumed by all pages + components.css

- [ ] **Step 1.1: Write visual regression test** (manual checklist)
```
Open each page in light mode → verify:
- Body text (#343940 on #F4F4F1) = AA
- Secondary text (#4A5158 on #F4F4F1) = AA  
- Tertiary text (#6C737A on #F4F4F1) = AA
- Borders visible (18%/30% opacity)
- Volt brand (#A8E000) on white = AA
```

- [ ] **Step 1.2: Update light mode color values** in `design-tokens.css:191-255`

```css
[data-theme="light"] {
  --color-bg: #F4F4F1;
  --color-bg-elevated: #FFFFFF;
  --color-bg-hover: #EBEBE7;
  --color-bg-active: #E0E0DB;
  --color-border: rgb(12 14 12 / 0.18);        /* was 0.10 */
  --color-border-strong: rgb(12 14 12 / 0.30); /* was 0.20 */
  --color-border-input: rgb(12 14 12 / 0.30);
  --color-border-focus: var(--color-brand-700);
  --color-border-error: var(--color-error-600);

  --color-text-primary: #14171A;
  --color-text-secondary: #343940;   /* was #4A5158 */
  --color-text-tertiary: #4A5158;    /* was #6C737A */
  --color-text-inverse: #FFFFFF;
  --color-text-link: var(--color-brand-800);
  --color-text-link-hover: #3D5A00;

  --color-brand: #A8E000;            /* was #B7EC2E */
  --color-brand-hover: #B4E532;
  --color-brand-active: #98CC00;
  --color-brand-subtle: rgb(160 224 0 / 0.14);
  --color-brand-text: #4E7300;
  --color-brand-on: #141703;
  /* ... rest unchanged ... */
}
```

- [ ] **Step 1.3: Add real glassmorphism tokens** in `design-tokens.css:329-403` (replace flat equivalents)

```css
/* ---- Frosted glassmorphism (replaces flat equivalents) ---- */
:root {
  --color-surface-glass: rgba(255,255,255,0.72);
  --color-glass-border: rgba(255,255,255,0.24);
  --color-glass-border-strong: rgba(255,255,255,0.36);
  --backdrop-blur: blur(16px) saturate(180%);
  --backdrop-blur-sm: blur(8px) saturate(150%);
  --backdrop-blur-lg: blur(24px) saturate(200%);
}
[data-theme="light"] {
  --color-surface-glass: rgba(255,255,255,0.72);
  --color-glass-border: rgba(12,14,12,0.18);
  --color-glass-border-strong: rgba(12,14,12,0.28);
}
[data-theme="dark"] {
  --color-surface-glass: rgba(16,18,22,0.72);
  --color-glass-border: rgba(255,255,255,0.12);
  --color-glass-border-strong: rgba(255,255,255,0.20);
}
```

- [ ] **Step 1.4: Update legacy aliases** to point to glass tokens

```css
:root {
  --color-surface-glass: var(--color-surface-glass);   /* now real */
  --color-glass-border: var(--color-glass-border);     /* now real */
  --color-glass-border-strong: var(--color-glass-border-strong);
  --backdrop-blur: var(--backdrop-blur);
  --backdrop-blur-sm: var(--backdrop-blur-sm);
  --backdrop-blur-lg: var(--backdrop-blur-lg);
}
```

- [ ] **Step 1.5: Verify** — open index.html in both themes, check devtools computed values

- [ ] **Step 1.6: Commit**

```bash
git add shared/design-tokens.css
git commit -m "design-tokens: fix light mode contrast + add real glassmorphism tokens"
```

---

### Task 2: Update Shared Components — Glass Variants

**Files:**
- Modify: `shared/components.css:1-503` (add glass panel/card/table classes)

**Interfaces:**
- Consumes: glass tokens from Task 1
- Produces: `.glass-panel`, `.glass-card`, `.glass-table`, `.glass-input` classes used by all pages

- [ ] **Step 2.1: Add glass utility classes** after line 13 (`.glass`)

```css
/* ---- Frosted glass panel (elevated surface with blur) ---- */
.glass-panel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  box-shadow: var(--shadow-md);
}
.glass-panel-sm {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-md);
  backdrop-filter: var(--backdrop-blur-sm);
  -webkit-backdrop-filter: var(--backdrop-blur-sm);
  box-shadow: var(--shadow-sm);
}
.glass-panel-lg {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border-strong);
  border-radius: var(--radius-xl);
  backdrop-filter: var(--backdrop-blur-lg);
  -webkit-backdrop-filter: var(--backdrop-blur-lg);
  box-shadow: var(--shadow-lg);
}

/* ---- Glass card (interactive, hover lift) ---- */
.glass-card {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast), transform var(--transition-fast);
}
.glass-card:hover {
  border-color: var(--color-glass-border-strong);
  box-shadow: var(--shadow-lg);
  transform: translateY(-2px);
}

/* ---- Glass table shell ---- */
.glass-table {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  overflow: hidden;
}
.glass-table table { background: transparent; }
.glass-table thead th { background: transparent; }
.glass-table tbody tr:nth-child(even) td { background: rgba(255,255,255,0.08); }
[data-theme="light"] .glass-table tbody tr:nth-child(even) td { background: rgba(12,14,12,0.04); }

/* ---- Glass input (for forms on glass panels) ---- */
.glass-input {
  background: rgba(255,255,255,0.5);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-sm);
  backdrop-filter: var(--backdrop-blur-sm);
  -webkit-backdrop-filter: var(--backdrop-blur-sm);
}
[data-theme="dark"] .glass-input {
  background: rgba(16,18,22,0.5);
}
.glass-input:focus {
  border-color: var(--color-brand);
  box-shadow: var(--focus-ring);
}

/* ---- Reduce motion: disable blur transitions ---- */
@media (prefers-reduced-motion: reduce) {
  .glass-panel, .glass-card, .glass-table {
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
    background: var(--color-bg-elevated);
    border-color: var(--color-border);
  }
}
```

- [ ] **Step 2.2: Update existing `.panel` to use glass by default** (line 104-112)

```css
.panel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-md);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  box-shadow: var(--shadow-sm);
  padding: var(--space-5) var(--space-6);
  margin-top: var(--space-4);
}
```

- [ ] **Step 2.3: Update `.table-shell` to glass** (line 37-48)

```css
.table-shell {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  overflow: hidden;
}
```

- [ ] **Step 2.4: Verify** — open index.html, check panels have blur in devtools

- [ ] **Step 2.5: Commit**

```bash
git add shared/components.css
git commit -m "components: add glass panel/card/table/input variants + update panel/table-shell"
```

---

### Task 3: index.html — Masthead Cleanup + Glass Application

**Files:**
- Modify: `index.html:1-532` (remove taglines, add glass classes)

**Interfaces:**
- Consumes: glass tokens/classes from Tasks 1-2
- Produces: Cleaned masthead, glass module cards, glass sidebar panels

- [ ] **Step 3.1: Remove masthead taglines** (lines 55-84, 339-345)

Delete from HTML:
```html
<!-- REMOVE these lines from .masthead -->
<p class="brand-eyebrow">DFCAMCLP · Personal · Accessible · Yours</p>
<p class="tagline">One home base for the school year — your class schedule and your reviewers, synced and shared with everyone signed in.</p>
```
Keep: `h1`, `.id-strip`, `.session-strip`

- [ ] **Step 3.2: Tighten masthead CSS** (lines 55-84 in `<style>`)

```css
.masthead {
  text-align: left; margin-bottom: 24px;  /* was 30px */
  padding: 28px clamp(22px, 4.5vw, 56px);  /* was 34px */
  border: 1px solid var(--color-glass-border);
  border-top: 3px solid var(--color-brand);  /* was 4px */
  border-radius: var(--radius-lg);
  background: var(--color-surface-glass);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  position: relative; overflow: hidden;
}
h1 {
  font-family: var(--font-display); font-weight: 800; font-size: clamp(28px, 4.5vw, 42px);  /* was clamp(30px,4.5vw,46px) */
  margin: 0 0 12px;  /* was 14px */
  color: var(--color-text-primary); line-height: 1.05; letter-spacing: -0.025em;
}
.id-strip { margin-top: 16px; }  /* was 20px */
```

- [ ] **Step 3.3: Module cards → glass** (lines 85-130, 391-412)

```css
.mod-card {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  padding: 0; display: flex; flex-direction: column;
  text-decoration: none; color: inherit; position: relative; overflow: hidden;
  transition: border-color .15s ease, box-shadow .15s ease, transform .15s ease;
}
.mod-card.live:hover {
  border-color: var(--color-brand);
  box-shadow: var(--glow-brand), var(--shadow-lg);
  transform: translateY(-3px);
}
.mod-plaque {
  background: rgba(255,255,255,0.06);  /* subtle inner */
  border-bottom: 1px solid var(--color-glass-border);
  /* dark mode handled by glass tokens */
}
[data-theme="light"] .mod-plaque { background: rgba(12,14,12,0.04); }
```

- [ ] **Step 3.4: Sidebar panels → glass** (announcements, reminders)

```css
.ann-panel, .rem-list {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.section-toolbar {
  background: var(--color-surface-glass);
  border-bottom: 2px solid var(--color-brand);
  backdrop-filter: var(--backdrop-blur-sm);
  -webkit-backdrop-filter: var(--backdrop-blur-sm);
}
```

- [ ] **Step 3.5: Note panel → glass**

```css
.note-panel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-left: 4px solid var(--color-brand);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  padding: 18px 22px;
}
```

- [ ] **Step 3.6: Sign-in panel → glass**

```css
#signinPanel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  padding: 28px 26px;
}
#tokenPanel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-left: 4px solid var(--color-brand);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
```

- [ ] **Step 3.7: Verify** — open index.html in both themes, check all panels have blur, no taglines

- [ ] **Step 3.8: Commit**

```bash
git add index.html
git commit -m "index: remove AI taglines, add glass masthead/cards/panels"
```

---

### Task 4: subject_scheduler_dashboard.html — Header Cleanup + Glass Panels

**Files:**
- Modify: `subject_scheduler_dashboard.html:1-1159`

- [ ] **Step 4.1: Remove header eyebrow** (lines 61-64, 281-282)

Delete:
```html
<p class="brand-eyebrow">Module 01 · Academic Schedule</p>
```
Keep: back-link, `h1`, session-strip

- [ ] **Step 4.2: Tighten header CSS** (lines 51-68)

```css
header { margin-bottom: 18px; }  /* was 22px */
.brand-eyebrow { display: none; }  /* hide if any remain */
h1 { font-size: clamp(24px, 4vw, 36px); margin: 4px 0 0; }  /* was clamp(26px,4vw,38px) */
```

- [ ] **Step 4.3: Apply glass to panels** — `#connectPanel`, `#tokenPanel`, `#accessLockedPanel`, `.panel`, `#todayHero`, `.day-panel`, `.tabs .tab`

```css
#connectPanel, #tokenPanel, #accessLockedPanel, .panel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
#todayHero {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-left: 4px solid var(--color-brand);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.day-panel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: 0 10px 10px 10px;
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.tab {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-bottom: none;
  border-radius: 8px 8px 0 0;
  backdrop-filter: var(--backdrop-blur-sm);
  -webkit-backdrop-filter: var(--backdrop-blur-sm);
}
.tab.active {
  background: var(--color-brand);
  color: var(--color-brand-on);
}
.row-card {
  background: var(--color-surface-glass);
  border-bottom: 1px dashed var(--color-glass-border);
  backdrop-filter: var(--backdrop-blur-sm);
  -webkit-backdrop-filter: var(--backdrop-blur-sm);
}
```

- [ ] **Step 4.4: Verify** — open page in both themes

- [ ] **Step 4.5: Commit**

```bash
git add subject_scheduler_dashboard.html
git commit -m "scheduler: remove header eyebrow, add glass panels/tabs/cards"
```

---

### Task 5: flashcards.html — Header Cleanup + Glass Panels

**Files:**
- Modify: `flashcards.html:1-1860`

- [ ] **Step 5.1: Remove header eyebrow** (lines 32-33, 247-249)

Delete:
```html
<p class="brand-eyebrow">Module 02 · Study Hub</p>
```

- [ ] **Step 5.2: Tighten header CSS** (lines 30-34)

```css
header { margin-bottom: 20px; padding: 22px 26px; }
.brand-eyebrow { display: none; }
h1 { font-size: clamp(24px, 4vw, 36px); margin: 6px 0 0; }
```

- [ ] **Step 5.3: Apply glass to all panels** — `#connectPanel`, `#tokenPanel`, `#accessLockedPanel`, `.panel`, `.review-wrap`, `.deck-browser-all`, `.dnode.d0`, `.coll-section > .section-toolbar`, `#customPanel`, `#deckFormPanel`, `#cardFormPanel`

```css
#connectPanel, #tokenPanel, #accessLockedPanel, .panel, .review-wrap,
.deck-browser-all, .dnode.d0, .coll-section > .section-toolbar,
#customPanel, #deckFormPanel, #cardFormPanel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.review-wrap { border-left: 4px solid var(--color-brand); }
.deck-browser-all { border-left: 4px solid var(--color-brand); }
```

- [ ] **Step 5.4: Glass inputs in forms** (rich-text editors on glass)

```css
.rt-area { background: rgba(255,255,255,0.06); }
[data-theme="light"] .rt-area { background: rgba(12,14,12,0.04); }
```

- [ ] **Step 5.5: Verify** — open page in both themes

- [ ] **Step 5.6: Commit**

```bash
git add flashcards.html
git commit -m "flashcards: remove header eyebrow, add glass panels/forms"
```

---

### Task 6: card_drafter.html — Header Cleanup + Glass Panels

**Files:**
- Modify: `card_drafter.html:1-1648`

- [ ] **Step 6.1: Remove header eyebrow** (lines 60-61, 135-136)

Delete:
```html
<p class="brand-eyebrow">Module 03 · Card Drafter</p>
```

- [ ] **Step 6.2: Tighten header CSS** (lines 59-62)

```css
header { margin-bottom: 20px; }
.brand-eyebrow { display: none; }
h1 { font-size: clamp(24px, 4vw, 36px); margin: 6px 0 0; }
```

- [ ] **Step 6.3: Apply glass to all `.panel` sections + dropzone + card items**

```css
section.panel, #accessLockedPanel, #connectPanel, #tokenPanel,
.dropzone, .card-item, details.preview, .filepill {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.dropzone { border-style: dashed; }
.dropzone.drag { border-color: var(--color-brand); background: var(--color-brand-subtle); }
.card-item { transition: border-color .12s ease, box-shadow .12s ease; }
.card-item:hover { border-color: var(--color-glass-border-strong); box-shadow: var(--shadow-md); }
```

- [ ] **Step 6.3: Verify** — open page in both themes

- [ ] **Step 6.4: Commit**

```bash
git add card_drafter.html
git commit -m "card_drafter: remove header eyebrow, add glass panels/dropzone/cards"
```

---

### Task 7: audit_log.html — Header Cleanup + Glass Panels

**Files:**
- Modify: `audit_log.html:1-240`

- [ ] **Step 7.1: Remove header eyebrow** (lines 28-29, 87-88)

Delete:
```html
<p class="brand-eyebrow">Module 04 · Master Only</p>
```

- [ ] **Step 7.2: Tighten header CSS** (lines 27-30)

```css
header { margin-bottom: 18px; }
.brand-eyebrow { display: none; }
h1 { font-size: clamp(24px, 4vw, 36px); margin: 6px 0 0; }
```

- [ ] **Step 7.3: Apply glass to panels + table**

```css
#accessLockedPanel, #loadPanel, .toolbar, .table-shell {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.table-shell table { background: transparent; }
.table-shell thead th { background: transparent; }
.table-shell tbody tr:nth-child(even) td { background: rgba(255,255,255,0.06); }
[data-theme="light"] .table-shell tbody tr:nth-child(even) td { background: rgba(12,14,12,0.03); }
```

- [ ] **Step 7.4: Verify** — open page in both themes

- [ ] **Step 7.5: Commit**

```bash
git add audit_log.html
git commit -m "audit_log: remove header eyebrow, add glass panels/table"
```

---

### Task 8: active_users.html — Header Cleanup + Glass Panels

**Files:**
- Modify: `active_users.html:1-399`

- [ ] **Step 8.1: Remove header eyebrow** (lines 26-27, 122-123)

Delete:
```html
<p class="brand-eyebrow">Module · Master Only</p>
```

- [ ] **Step 8.2: Tighten header CSS** (lines 25-28)

```css
header { margin-bottom: 18px; }
.brand-eyebrow { display: none; }
h1 { font-size: clamp(24px, 4vw, 36px); margin: 6px 0 0; }
```

- [ ] **Step 8.3: Apply glass to panels + role cards + tables**

```css
#accessLockedPanel, #loadPanel, .toolbar, .role-card, .table-shell, .user-list li {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.role-card.master { border-color: var(--color-brand); box-shadow: var(--glow-brand); }
.role-card.guest { border-color: var(--color-accent); }
.user-list li { border-radius: var(--radius-md); }
```

- [ ] **Step 8.4: Verify** — open page in both themes

- [ ] **Step 8.5: Commit**

```bash
git add active_users.html
git commit -m "active_users: remove header eyebrow, add glass panels/cards/tables"
```

---

### Task 9: generate_master.html — Header Cleanup (Keep Functional Copy) + Glass Panels

**Files:**
- Modify: `generate_master.html:1-1185`

- [ ] **Step 9.1: Remove subtitle paragraph** (lines 68-74, 582-583)

Keep: `h1` (line 582), remove `.subtitle` paragraph (lines 68-74, 583)
```html
<!-- REMOVE this paragraph, keep h1 -->
<p class="subtitle">Derive a new <code>Valid_Users</code> row for a Master account...</p>
```
The hero text (lines 616-618) is functional documentation — KEEP.

- [ ] **Step 9.2: Tighten header CSS** (lines 58-75)

```css
.page-header { margin-bottom: 24px; }
.page-header h1 { font-size: clamp(26px, 4.5vw, 40px); margin: 8px 0 4px; }
.subtitle { display: none; }  /* hide the paragraph */
.owner-chip { margin: 8px 0 0; }
```

- [ ] **Step 9.3: Apply glass to hero + all panels + output**

```css
.hero, section.panel, #outputPanel, #accessLockedPanel {
  background: var(--color-surface-glass);
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
}
.hero { border-left: 4px solid var(--color-brand); }
#outputPanel { border-color: var(--color-brand); box-shadow: var(--glow-brand); }
section.panel .panel-head { background: transparent; border-bottom: 1px solid var(--color-glass-border); }
#outputPanel .panel-head { background: var(--color-brand-subtle); border-bottom-color: var(--color-glass-border); }
```

- [ ] **Step 9.4: Glass inputs + textareas**

```css
input[type="text"], input[type="password"], textarea.out {
  background: rgba(255,255,255,0.5);
  border: 1px solid var(--color-glass-border);
  backdrop-filter: var(--backdrop-blur-sm);
  -webkit-backdrop-filter: var(--backdrop-blur-sm);
}
[data-theme="dark"] input[type="text"], [data-theme="dark"] input[type="password"], [data-theme="dark"] textarea.out {
  background: rgba(16,18,22,0.5);
}
```

- [ ] **Step 9.5: Verify** — open page in both themes, verify hero text remains

- [ ] **Step 9.6: Commit**

```bash
git add generate_master.html
git commit -m "generate_master: remove subtitle paragraph, add glass hero/panels/inputs"
```

---

### Task 10: offline.html — Glass Main Card

**Files:**
- Modify: `offline.html:1-31`

- [ ] **Step 10.1: Apply glass to main card**

```css
main {
  max-width: 560px;
  padding: 30px;
  border: 1px solid var(--color-glass-border);
  border-radius: var(--radius-lg);
  background: var(--color-surface-glass);
  backdrop-filter: var(--backdrop-blur);
  -webkit-backdrop-filter: var(--backdrop-blur);
  box-shadow: var(--shadow-sm);
}
```

- [ ] **Step 10.2: Verify** — open offline.html in both themes

- [ ] **Step 10.3: Commit**

```bash
git add offline.html
git commit -m "offline: add glass main card"
```

---

### Task 11: Cross-Page Verification + Polish

**Files:**
- All 9 HTML files + shared CSS

- [ ] **Step 11.1: Light mode contrast audit** — open each page in light mode, verify:
  - [ ] Body text readable
  - [ ] Secondary text readable  
  - [ ] Tertiary text readable
  - [ ] Form labels readable
  - [ ] Borders visible
  - [ ] Buttons have contrast
  - [ ] Focus rings visible

- [ ] **Step 11.2: Dark mode regression check** — open each page in dark mode, verify:
  - [ ] Visually identical to before
  - [ ] Glass panels have dark frosted look
  - [ ] No unintended color shifts

- [ ] **Step 11.3: Glass blur visibility** — verify backdrop-filter works:
  - [ ] Panels show blur behind them when scrolling
  - [ ] Cards show blur on hover
  - [ ] Tables show zebra through glass

- [ ] **Step 11.4: Reduced motion** — enable OS "reduce motion", verify:
  - [ ] Glass falls back to solid (no blur)
  - [ ] No layout shift

- [ ] **Step 11.5: Mobile viewport** — test at 375px, 768px:
  - [ ] Glass panels don't overflow
  - [ ] Text wraps correctly
  - [ ] Touch targets 44px+

- [ ] **Step 11.6: Commit polish**

```bash
git add .
git commit -m "ui-redesign: cross-page verification + polish"
```

---

## Execution Order

Tasks 1-2 (shared CSS) → Tasks 3-10 (pages, can run in parallel) → Task 11 (verify)

## Done Definition

All 9 pages:
- ✅ No `.brand-eyebrow` or `.tagline` AI taglines in DOM
- ✅ Light mode text meets WCAG AA
- ✅ Glass panels/cards/tables have visible frosted blur
- ✅ Dark mode visually unchanged
- ✅ No JS changes
- ✅ No new dependencies