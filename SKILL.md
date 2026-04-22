---
name: doc-to-presentation
description: Convert any document into an interactive HTML presentation with speaker notes, slide navigation, fullscreen, and dual-screen presenter view.
---

# Slidesmith

## Overview

Convert any document into a fully interactive single-file HTML presentation that behaves like Keynote/PowerPoint. The output is a self-contained `.html` file with the presentation engine built-in — no external dependencies.

## Input Formats

- **URL** → fetch via web
- **File path** (`.md`, `.txt`, `.pdf`, etc.) → read file system
- **Pasted text** → use directly

## Phase 1: Read & Analyze Content

1. Read the full document
2. Identify: title, author, sections/chapters, key concepts, data/tables, code snippets
3. Plan slide structure: aim for **1 section = 1–3 slides**, total **12–20 slides**
4. Note content that needs speaker notes (all slides should have notes)

**Slide types to consider:**
- Cover slide (title + author + subtitle)
- Chapter divider (big section number + title)
- Content slide (text + bullet points)
- Two-column slide (concept left, code/table right)
- Data/table slide
- Summary/conclusion slide
- Q&A closing slide

## Phase 2: Generate HTML Slides

### File structure

Write a single `.html` file. Structure:

```
<head>
  <style> /* slide content styles */ </style>
  <style id="ppt-engine-style"> /* PPT engine styles — copy from template */ </style>
</head>
<body>
  <!-- SLIDE n -->
  <div class="slide bg-[color]"> ... </div>
  <div class="speech"> [speaker notes] </div>
  ...
  <!-- PPT ENGINE HTML + EDIT BAR -->
  <script>/* original HTML capture */</script>
  <div id="edit-bar">...</div>
  <script> /* PPT engine + edit system */ </script>
</body>
```

### Slide design rules

**Color themes** (pick per-slide based on content mood):
- `bg-dark`: default dark (`#0d1117` → `#161b22`)
- `bg-blue`: information/technical (`#0d2137` → `#0d3b5e`)
- `bg-purple`: architecture/system (`#1a0d2e` → `#2d1b5e`)
- `bg-teal`: success/process (`#0d2b2b` → `#0d4040`)
- `bg-orange`: warning/memory/important (`#2b1a0d` → `#3d2a0d`)
- `bg-red`: danger/security/critical (`#2d0d0d` → `#4a1010`)

**Required elements per slide:**
- `.tag` chip (chapter label, e.g. `<div class="tag tag-blue">Chapter 1</div>`)
- `<h2>` title
- `.divider` bar
- `.slide-number` (e.g. `3 / 17`) at bottom-right
- `.section-num` large decorative chapter number (absolute, top-right, low opacity)

**Content components available:**
- `.two-col` / `.three-col` — CSS grid layouts
- `.card` — bordered card box
- `.code-block` — monospace code (use `.code-comment`, `.code-keyword`, `.code-string`, `.code-var` spans)
- `.flow-box` + `.flow-item` + `.flow-arrow` — horizontal flow diagram
- `.warning-box` / `.success-box` / `.info-box` — colored callout boxes
- `.big-number` — large metric display
- `<table>` — data tables (styled automatically)
- `.highlight` / `.highlight-blue` / `.highlight-green` / `.highlight-red` — inline emphasis

### Speaker notes rules

Every `.speech` div must:
- Start with `<strong>【Speech Text】</strong>`
- Contain **only content from the source document** — never invent facts
- Be 3–6 sentences per slide
- Use `<br><br>` for paragraph breaks
- Include natural transitions ("Next, let's look at...", "Here's a key point...")

### Slide dimensions

Always `1280×720px` (16:9). The PPT engine scales to fit any viewport.

## Phase 3: Inject PPT Engine

Copy the complete PPT engine from `ppt-engine.html`. The engine includes:

### Engine CSS block (`id="ppt-engine-style"`)

Controls: stage layout, slide show/hide, scaling, control bar, overview grid, overlay, presenter mode, edit mode.

Key rules the engine adds:
- `.slide` → `display: none` by default; `.slide.active` → `display: flex`
- `.speech` → `visibility: hidden` (moved to control bar by JS)
- `body` → `overflow: hidden; display: flex; flex-direction: column`
- `#ppt-stage` → flex:1, centers the `#ppt-slide-viewport`
- `#ppt-slide-viewport` → fixed `1280×720`, scaled via `transform: scale()`

### Engine JS block

| Feature | Keys / UI |
|---------|-----------|
| Navigate | `→` `←` `Space` `PageUp/Down` / buttons / scroll wheel |
| Fullscreen | `F` / button (control bar + edit bar hide in fullscreen) |
| 16:9 scale | auto on load + window resize |
| Speaker notes | shown in control bar, updates per slide |
| Timer | `T` start/pause, `R` reset, click timer |
| Blackout/whiteout | `B` / `W`, click to dismiss |
| Overview | `G` — 4-col thumbnail grid, click to jump |
| URL hash | `#3` → restore slide on refresh |
| Dual-screen | `P` → opens `?mode=presenter` window; syncs via `BroadcastChannel('ppt-sync')` |
| Audience mode | `?mode=audience` → hides controls, receives broadcast only |
| Number keys | `1`–`9` direct jump |
| Edit mode | `E` — enter/exit edit mode |

### Dual-screen architecture

```
Presenter window (?mode=presenter)     Audience window (default)
┌─────────────────────────────┐        ┌──────────────────────────┐
│  Current slide (large)      │        │                          │
│  Next slide preview (small) │  ────► │   Clean slide (fullscreen)│
│  Speaker notes              │        │                          │
│  Timer + nav buttons        │        └──────────────────────────┘
└─────────────────────────────┘
       BroadcastChannel('ppt-sync') { type:'slide', index:n }
```

## Phase 4: Output

- Save as `<topic-slug>-presentation.html` in the same directory as input, or current working directory
- Confirm total slide count and list slide titles to user
- Remind user of key shortcuts: `→/←` navigate, `F` fullscreen, `G` overview, `P` presenter view, `B/W` blackout, `E` edit mode

## Edit Mode Features

### 1. Edit entry
- Button `#edit-toggle-btn` or press `E` key
- Editing blocks all presentation shortcuts except `E`

### 2. Editable areas
- All `.slide` content directly clickable/editable
- Speech panel `#ctrl-speech-text` editable
- Uses `contenteditable="true"`

### 3. Draft storage
```javascript
// Auto-save to localStorage
const STORAGE_KEY = 'ppt-edit-content';
localStorage.setItem(STORAGE_KEY, JSON.stringify({
  slides: { 0: '...', 1: '...' },
  speeches: { 0: '...', 1: '...' }
}));

// Auto-restore on page load
window.addEventListener('load', loadDraft);
```

### 4. Export HTML
- Export uses original HTML template, replaces content only
- Don't use `innerHTML` concatenation (causes structure errors)
- Removes edit artifacts (`contenteditable`, `edit-mode` class)

## Quality Checklist

- [ ] All content comes from source document (no invented facts)
- [ ] Every slide has a `.speech` div with speaker notes
- [ ] Slide count is 12–20
- [ ] Cover slide + Q&A closing slide present
- [ ] No slide is text-only wall-of-text (use cards, two-col, bullets)
- [ ] Code blocks use syntax-coloring spans
- [ ] PPT engine injected and unmodified
- [ ] Original HTML captured in `window._originalHTML`
- [ ] Edit bar HTML and JS included
- [ ] File is self-contained (no external dependencies)

## Reference: PPT Engine Code

The complete engine code is in `ppt-engine.html` in this skill directory.
Copy these sections verbatim:
1. `<style id="ppt-engine-style">` block into `<head>`
2. `window._originalHTML = ...` script before edit bar
3. `<!-- PPT ENGINE HTML -->` section + edit bar HTML
4. Final `<script>` block with engine + edit system

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Inventing content not in source | Only use source document text |
| Forgetting `.speech` divs | Every slide needs one |
| Missing `id="ppt-slide-viewport"` wrapper | JS won't find slides to scale |
| Modifying engine JS | Copy verbatim, don't edit |
| Too many slides (>25) | Merge sections, aim for 15–18 |
| All slides same color | Vary theme by chapter/mood |
| No speaker notes content | Extract from doc body text |
| Missing original HTML capture | Needed for clean export |
| Edit mode blocks all keys | Allow `E` to exit |
