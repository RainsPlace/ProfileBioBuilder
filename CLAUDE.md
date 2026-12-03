# ProfileBioBuilder — CLAUDE.md

## What This Is
A pure static GitHub Pages single-file web app. Any Replay Poker player can build a styled profile bio using a block-based editor with live preview and "Copy HTML" output.

## Locations
| Item | Path / URL |
|------|-----------|
| Local file | `C:\Users\woodp\GitRepos\ProfileBioBuilder\index.html` |
| GitHub repo | `RainsPlace/ProfileBioBuilder` |
| Live URL | `https://rainsplace.github.io/ProfileBioBuilder/` |

**Single file only — all CSS, HTML, and JS in `index.html`.**  
No GAS, no clasp. Deploy is just: `git add index.html && git commit -m "..." && git push`

---

## Architecture

### Block Types (`BT` object)
7 block types, each with `label`, `icon`, `desc`, `def` (default field values):

| Key | Label | Icon | Key Fields |
|-----|-------|------|-----------|
| `banner` | Banner | 📢 | eyebrow, body, footer, accent, bg, textColor |
| `card` | Card | 🃏 | label, imageUrl, imageAlt, title, subtitle, body, footerLabel, footerText, accent, bg, titleColor, textColor |
| `divider` | Divider | ━ | text, accent, bg |
| `avatar` | Avatar | 👤 | imageUrl, imageAlt, eyebrow, headline, body, size, accent, headlineColor, textColor |
| `image` | Image | 🖼 | imageUrl, imageAlt, caption, size, shape (rounded/square/circle/wide), align, accent, captionColor |
| `quote` | Quote | 💬 | header, quote, attribution, accent, bg, textColor |
| `text` | Text | ¶ | text, size, color, align, bold, italic, uppercase, letterSpacing |

### State Variables
```javascript
let blocks = [];           // array of block objects
let nid = 1;               // next block ID (auto-increment)
let expanded = new Set();  // IDs of expanded block cards
let activeTab = 'preview'; // 'preview' | 'html'
// Tour state
let _preTourBlocks = null;      // snapshot before tour starts
let _preTourNid = 1;            // snapshot of nid before tour
let _userEditedDuringTour = false; // true if user manually edited during tour pause
let TOUR_ACTIVE = false;
let TOUR_PAUSED = false;
let TOUR_CUR = 0;
let TOUR_TIMER = null;
let TOUR_PANEL_TIMER = null;
let TOUR_VOICES = [];
```

### Key Functions
| Function | Purpose |
|----------|---------|
| `mkBlock(type)` | Creates a block from BT def with TEXT_FIELDS cleared to '' |
| `renderEditor()` | Re-renders all block cards in `#editor-blocks` |
| `renderPreview()` | Calls `genHTML()` and writes to `#bio-frame` and `#html-out` |
| `genHTML()` | Maps `blocks[]` → `htmlBlock(b)` → joined output |
| `htmlBanner/Card/Divider/Avatar/Image/Quote/Text(b)` | Per-type HTML generators (inline styles only) |
| `addBlock(type)` | Creates block, pushes to blocks[], adds to expanded, renders |
| `upd(id, field, val)` | Updates a field on a block, triggers preview re-render |
| `applyPreset(id, pi)` | Applies PRESETS[pi] colors to block; text blocks only get `color` |
| `loadExample()` | Loads a 6-block demo bio |
| `clearAll()` | Clears all blocks after confirm |
| `copyHTML()` | Copies `genHTML()` output to clipboard |
| `demoAdd(type)` | Tour-only: adds an expanded block without rendering |
| `demoAddCollapsed(type)` | Tour-only: adds a collapsed block without rendering |

### `TEXT_FIELDS` Set
Fields that are cleared to `''` when a block is created from `mkBlock()`:
```javascript
const TEXT_FIELDS = new Set(['eyebrow','body','footer','label','title','subtitle',
  'footerLabel','footerText','text','header','quote','attribution','headline',
  'imageAlt','caption']);
```

### `CLB` Object (color label map)
```javascript
const CLB = { accent:'Accent / Border', bg:'Background', textColor:'Body Text',
  titleColor:'Title', headlineColor:'Headline', color:'Text Color', captionColor:'Caption Text' };
```

### Color Presets
12 presets in the `PRESETS` array: Gold Navy, Dusty Blue, Warm Tan, Peach Dark, Deep Amber, Deep Plum, Rose Dark, Gold Black, Pale Blue, Olive, Soft Lilac, Dusty Mauve. Each has fields: `n` (name), `a` (accent), `bg`, `t` (textColor), `ti` (titleColor), `h` (headlineColor).

### Swatch Picker
Four swatch arrays: `SW_WARM`, `SW_COOL`, `SW_LIGHT`, `SW_DARK`. All colors confirmed to pass Replay Poker's color filter (see below).

---

## Audio Tour System

### Tour Steps
21 steps total (`TOUR_STEPS` array, indices 0–20):

| # | Title | Action |
|---|-------|--------|
| 1 | Welcome | Loads a 4-block demo (banner + divider + card + quote) |
| 2 | The Two Panels | Delayed pointer switch to #bio-frame at 13s |
| 3 | How Blocks Work | null |
| 4 | Reordering Blocks | null |
| 5 | Color Presets | Expands first block |
| 6 | Banner Block | Clears, adds expanded banner |
| 7 | Card Block | Clears, adds expanded card |
| 8 | Divider Block | Clears, adds expanded divider |
| 9 | Avatar Block | Clears, adds expanded avatar |
| 10 | Image Block | Clears, adds expanded image |
| 11 | Quote Block | Clears, adds expanded quote |
| 12 | Text Block | Clears, adds expanded text |
| 13 | Demo — Starting Fresh | Clears all |
| 14–20 | Demo — [block name] | Adds one block per step, collapsed except current |
| 21 | Your Bio is Ready | null — tourNext() calls tourClose() at this step |

### `TOUR_TARGETS` lookup
Maps step title → CSS selector for the arrow pointer. Most block demo steps point to `.block-card:first-child` or `.block-card:last-child`.

### Tour State Machine
- `startTour()` — saves `_preTourBlocks`/`_preTourNid`, sets `TOUR_ACTIVE = true`, calls `tourGo(0)`
- `tourGo(idx)` — resets `_userEditedDuringTour = false`, cancels speech/timers, runs step action, calls `tourSpeak()` + `tourPoint()`
- `tourSpeak(idx)` — SpeechSynthesis, rate 0.91, pitch 1.0; `onend` auto-advances after 2200ms
- `tourStop()` — pauses tour, shows `#tour-mini` strip for navigation without audio
- `tourClose()` — ends tour; restores `_preTourBlocks` UNLESS `_userEditedDuringTour` is true
- `tourResume()` / `tourReplay()` / `tourMiniNav(dir)` — navigation helpers
- `tourPoint(selector)` — positions gold animated arrow; for elements taller than 160px, anchors at `Math.min(80, rect.height * 0.25)` from top instead of midpoint
- `_userEditedDuringTour` is set to `true` in: `addBlock`, `removeBlock`, `moveBlock`, `upd`, `applyPreset`

### Key Bug Fixes (do not revert)
- `#tour-mini` HTML element has `style="display:none"` inline — if only CSS hides it, `startTour()` sees `style.display === ''` (not `'none'`) and incorrectly calls `tourResume()` on first open, leaving editor blank
- `tourNext()` at last step calls `tourClose()`, not `tourStop()`
- Tour step count is exactly 21 — hardcoded display is `TOUR_STEPS.length` (dynamic)

---

## Visit Counter

**Current service:** `visitor-badge.laobi.icu`

```html
<span style="overflow:hidden;border-radius:20px;display:inline-flex;margin-right:8px">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=RainsPlace.ProfileBioBuilder&left_color=%23c9a84c&right_color=%231a2a4a&left_text=Visits&style=flat"
       alt="Visits" style="height:22px;display:block">
</span>
```

**⚠ Do NOT switch to hitscounter.dev for this project.** hitscounter.dev returns HTTP 500 for the ProfileBioBuilder URL — this is a bug on their server. It works for Avatars and ImageSpace repos but not this one.

---

## Replay Poker Color Filter
Replay's bio system silently strips CSS color/border declarations where the **red channel is below 170** (`#AA` / 170 decimal). When stripped, the entire declaration disappears — borders lose their width, text becomes invisible. All swatch colors in the picker have been individually tested and confirmed to pass this filter.

---

## Image URL Guidance (3 places in the app)
Reliable sources: Replay Poker forums → "Copy Image Address", GitHub raw links (must start with `raw.githubusercontent.com`), Imgur (`i.imgur.com`).  
Google Images: right-click → **Copy Image Address** (not "Open in new tab"). URL must end in `.jpg` or `.png`. Results unpredictable.  
Social media images almost always block hotlinking.

---

## Modals
| ID | Trigger | Purpose |
|----|---------|---------|
| `#add-modal` | `openAddModal()` | Block type picker grid |
| `#inst-modal` | `openInst()` | "How to Use" instructions |
| `#sw-picker` | `openSwPicker()` | Swatch color picker popup (fixed position) |

---

## Drag and Drop
`dragSrcId` global tracks the dragged block ID. `onDragStart/Over/Drop/End` handlers on `.block-card` elements. `.dragging` and `.drag-over` CSS classes applied during drag.

---

## Color Scheme
- Header background: `#0d1428`
- Gold accent: `#c9a84c`
- Dark body: `#111` / `#1a1a1a`
- Preview area: `#0a0a0f`
- Header buttons: pill-shaped, 20px border-radius

---

## Deployment
```bash
cd "C:\Users\woodp\GitRepos\ProfileBioBuilder"
git add index.html
git commit -m "Description"
git push
```
GitHub Pages serves from `main` branch automatically. No clasp, no deploy step needed.
