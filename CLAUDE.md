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
| `banner` | Banner | 📢 | eyebrow, body, footer, accent, bg, textColor, bodySize, bodyBold, bodyItalic |
| `card` | Card | 🃏 | label, imageUrl, imageAlt, title, subtitle, body, footerLabel, footerText, accent, bg, titleColor, textColor, titleSize, titleBold, titleItalic, bodySize, bodyBold, bodyItalic |
| `divider` | Divider | ━ | text, accent, bg, textSize, textBold, textItalic |
| `avatar` | Avatar | 👤 | imageUrl, imageAlt, eyebrow, headline, body, size, accent, headlineColor, textColor, headlineSize, headlineBold, headlineItalic, bodySize, bodyBold, bodyItalic |
| `image` | Image | 🖼 | imageUrl, imageAlt, caption, size, shape, align, accent, captionColor, captionSize, captionBold, captionItalic |
| `quote` | Quote | 💬 | header, quote, attribution, accent, bg, textColor, quoteSize, quoteBold, quoteItalic |
| `text` | Text | ¶ | text, size, color, align, bold, italic, uppercase, letterSpacing |

### Text Style Fields
All blocks except Text have `Size`/`Bold`/`Italic` fields for their main text elements. These are **not** in `TEXT_FIELDS` — they keep def values when a block is created. The `textStyleBox(b, rows)` helper renders the "Text Style" section in `blockForm()`. HTML generators use null-safe fallbacks (`b.bodySize||'15'`, `b.titleBold==null||b.titleBold ? 'bold':'normal'`) so existing bios render identically.

### State Variables
```javascript
let blocks = [];           // array of block objects
let nid = 1;               // next block ID (auto-increment)
let expanded = new Set();  // IDs of expanded block cards
let activeTab = 'preview'; // 'preview' | 'html'
let _htmlEditMode = false; // true while textarea is being edited
let _customHTML = null;    // string when custom HTML applied; null = use genHTML()
// Tour state
let _preTourBlocks = null;
let _preTourNid = 1;
let _userEditedDuringTour = false;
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
| `renderPreview()` | Updates `#bio-frame` and `#html-out`; respects `_htmlEditMode` and `_customHTML` |
| `genHTML()` | Maps `blocks[]` → `htmlBlock(b)` → joined output (no state comment) |
| `htmlBanner/Card/Divider/Avatar/Image/Quote/Text(b)` | Per-type HTML generators (inline styles only) |
| `textStyleBox(b, rows)` | Renders Text Style section (size select + B/I checkboxes) for a block |
| `addBlock(type)` | Creates block, pushes to blocks[], adds to expanded, renders |
| `upd(id, field, val)` | Updates a field on a block, triggers preview re-render |
| `applyPreset(id, pi)` | Applies PRESETS[pi] colors to block |
| `loadExample()` | Loads a 6-block demo bio; calls `_clearCustomHTML()` |
| `clearAll()` | Clears all blocks after confirm; calls `_clearCustomHTML()` |
| `copyHTML()` | Copies HTML to clipboard; appends block state comment when copying from live blocks |
| `enterHtmlEdit()` | Makes `#html-out` editable; shows Apply/Cancel |
| `applyHtmlEdit()` | Checks for block state comment → restores blocks; else applies as custom HTML |
| `cancelHtmlEdit()` | Discards edits, restores previous state |
| `resetCustomHTML()` | Clears `_customHTML`, returns to block-generated output |
| `_clearCustomHTML()` | No-op if no custom HTML; otherwise calls `resetCustomHTML()` |
| `demoAdd(type)` | Tour-only: adds an expanded block without rendering |
| `demoAddCollapsed(type)` | Tour-only: adds a collapsed block without rendering |

### `TEXT_FIELDS` Set
Fields cleared to `''` when `mkBlock()` creates a block:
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
Four swatch arrays: `SW_WARM`, `SW_COOL`, `SW_LIGHT`, `SW_DARK`. All colors confirmed to pass Replay Poker's color filter.

---

## HTML Edit Mode

Activated from the HTML preview tab. Toolbar buttons (HTML tab only):
- **✏ Edit** — makes `#html-out` textarea editable
- **✓ Apply** — if pasted HTML contains a `ProfileBioBuilder` state comment, restores blocks; otherwise locks in as custom HTML
- **✕ Cancel** — discards edits
- **⟳ Reset** — clears custom HTML, returns to block output

`#html-edit-banner` appears below the toolbar when custom HTML is active.

`renderPreview()` guards: returns early if `_htmlEditMode`; uses `_customHTML` for `#bio-frame` if set.

Escape key cancels edit mode. `clearAll()` and `loadExample()` reset custom HTML state.

---

## Block State Round-Trip (Save / Restore)

`copyHTML()` appends `<!-- ProfileBioBuilder:BASE64 -->` to the clipboard content when copying from live blocks. BASE64 encodes `{v:1, blocks, nid}` as JSON via `btoa(unescape(encodeURIComponent(...)))`.

`applyHtmlEdit()` checks for this comment first:
- **Found + valid** → restores `blocks` + `nid`, clears custom HTML state, calls `renderEditor()` + `renderPreview()` + `switchTab('preview')`.
- **Not found** → falls through to custom HTML mode (preview shows the pasted HTML).

This lets users save work mid-session by copying HTML, and restore it later by pasting back.

---

## Audio Tour System

### Guide Character
**River** — introduced in the Welcome step. References "my friend Rain" who built the app.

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
Maps step title → CSS selector for the arrow pointer.

### Tour State Machine
- `startTour()` — saves `_preTourBlocks`/`_preTourNid`, primes TTS with silent utterance, calls `tourGo(0)`
- `tourGo(idx)` — resets `_userEditedDuringTour = false`, cancels speech/timers, runs step action, calls `tourSpeak()` + `tourPoint()`
- `tourSpeak(idx)` — SpeechSynthesis, rate 0.91, pitch 1.0; `onend` auto-advances after 2200ms
- `tourStop()` — pauses tour, shows `#tour-mini` strip
- `tourClose()` — ends tour; restores `_preTourBlocks` UNLESS `_userEditedDuringTour` is true
- `tourResume()` / `tourReplay()` / `tourMiniNav(dir)` — navigation helpers
- `tourPoint(selector)` — positions gold animated arrow; clamps at `Math.min(80, rect.height * 0.25)` for elements taller than 160px

### Key Bug Fixes (do not revert)
- `#tour-mini` must have `style="display:none"` inline — CSS-only hiding leaves `style.display === ''`, incorrectly triggering `tourResume()` on first open → blank editor
- `tourNext()` at last step calls `tourClose()`, not `tourStop()`
- Tour step count is `TOUR_STEPS.length` (dynamic, not hardcoded)
- TTS choppy start: `startTour()` speaks a `volume:0` primer utterance before `tourGo(0)` to warm up the engine

---

## Visit Counter

**Current service:** `visitor-badge.laobi.icu`

```html
<span style="overflow:hidden;border-radius:20px;display:inline-flex;margin-right:8px">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=RainsPlace.ProfileBioBuilder&left_color=%23c9a84c&right_color=%231a2a4a&left_text=Visits&style=flat"
       alt="Visits" style="height:22px;display:block">
</span>
```

**⚠ Do NOT switch to hitscounter.dev for this project.** Returns HTTP 500 for this URL — server-side bug.

---

## Replay Poker Color Filter
Replay's bio system silently strips CSS color/border declarations where the **red channel is below 170** (`#AA` / 170 decimal). All swatch colors confirmed to pass this filter. Do not add colors with low red channels.

---

## Image URL Guidance
Reliable: Replay Poker forums → "Copy Image Address", GitHub raw links (`raw.githubusercontent.com`), Imgur (`i.imgur.com`).  
Google Images: right-click → **Copy Image Address**. URL must end in `.jpg` or `.png`. Results unpredictable.  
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
