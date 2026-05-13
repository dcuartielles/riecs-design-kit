# RIECS Design Kit

<p align="center">
  <img src="assets/riecs-logo.png" alt="RIECS concept" height="80">
</p>

A self-contained design system extracted from the **RIECS Label Validation** web application. Drop in the CSS, copy a template, and your new app will look and feel exactly like the original — same colour palette, typography, spacing, components, and graphical assets.

---

## Quick start

```
riecs-design-kit/
├── style.css          ← link this in every page
├── app.js             ← optional JS utilities
├── components.html    ← open in a browser to see every component live
├── assets/            ← logos, favicons, badge SVGs
├── templates/         ← ready-to-copy HTML page templates
├── screenshots/       ← annotated reference screenshots
└── DESIGN_SYSTEM.md   ← full component reference with HTML snippets
```

1. Link `style.css` in your `<head>`.
2. Open `components.html` in a browser — every component is rendered live.
3. Copy a template from `templates/` as the starting point for each page type.
4. Refer to `DESIGN_SYSTEM.md` for the complete spec: colour tokens, spacing rules, component markup, and JS patterns.

---

## Brand & colour palette

<p align="center">
  <img src="assets/riecs-glyph.png" alt="RIECS glyph" height="60">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/glyph_raw.png" alt="RIECS glyph raw" height="60">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/glyph_on_dark.png" alt="RIECS glyph on dark" height="60">
</p>

All colours are CSS custom properties declared in `style.css`. **Always use the variables**, not raw hex values.

| Variable    | Hex       | Role                                        |
|-------------|-----------|---------------------------------------------|
| `--navy`    | `#2c324c` | Headings, body text, nav background         |
| `--steel`   | `#648a9e` | Accents, muted labels, field captions       |
| `--sage`    | `#85ab86` | Confirms, success states, active badges     |
| `--teal`    | `#376782` | Primary buttons, links, card top-borders    |
| `--cream`   | `#f5f2ea` | Page background                             |
| `--white`   | `#ffffff` | Card and panel backgrounds                  |
| `--muted`   | `#7a8a9a` | De-emphasised text, placeholders            |
| `--border`  | `#dde4ea` | Dividers, input borders, default buttons    |

The full brand guidelines (logo construction, colour rationale, typography) are in [`assets/RIECS-BrandBook-v0.1.pdf`](assets/RIECS-BrandBook-v0.1.pdf).

---

## Page templates

### Login page — `templates/login.html`

Centred white card on the cream background, logo at top, single OAuth button.

<p align="center">
  <img src="screenshots/01-login.png" alt="Login page" width="700">
</p>

**Key elements:** `.login-box` (max 420 px, 16 px radius, soft shadow) · `.login-logo` (140 px wide) · `.btn-google` (full-width, bordered).

---

### Waiting screen — `templates/waiting.html`

Shown to participants before a session starts. Same centred card layout as login.

<p align="center">
  <img src="screenshots/02-waiting.png" alt="Waiting screen" width="700">
</p>

**Key elements:** `.centered` utility class · same white card pattern · `.btn-nav` for the refresh button.

---

### Two-column review — `templates/two-column.html`

The main working screen. Left column holds scrollable content; right column sticks to the viewport top as the user scrolls.

<p align="center">
  <img src="screenshots/03-review.png" alt="Review page" width="700">
</p>

```
main (max-width 1160 px)
└── .review-columns  (flex, gap 1.5 rem)
    ├── .review-left   flex 1.6 — story card, teammate labels, create-label form
    └── .review-right  flex 1, max-width 360 px, position sticky
```

#### Story card

White card with a 4 px teal top border. Story ID, badges, and structured fields (Task, Goal, Notes) with steel uppercase captions.

<p align="center">
  <img src="screenshots/review-02-story-card.png" alt="Story card" width="560">
</p>

#### Teammate label rows

Left-bordered section showing labels contributed by colleagues. Confirm ✓ / Reject ✗ circle buttons change the row background (green / red).

<p align="center">
  <img src="screenshots/review-03-teammate.png" alt="Teammate labels" width="560">
</p>

**Label row states:** `.decided-confirm` (sage border + green bg) · `.decided-reject` (red border + pink bg) · default (grey).

#### Mandatory classification panels

Amber-bordered cards (`.mandatory-section`) for required fields. Border turns sage and badge reads "✓ saved" when the form is submitted. Add the `filled` class to trigger the completed state.

<table align="center"><tr>
<td><img src="screenshots/review-05-target-user.png" alt="Target user panel" width="280"></td>
<td><img src="screenshots/review-06-concepts.png" alt="Concepts panel" width="280"></td>
</tr></table>

#### Story assessment (rejection + relevance)

Compact `.ops-card` combining an out-of-scope toggle and colour-coded relevance pill options.

<p align="center">
  <img src="screenshots/review-07-assessment.png" alt="Story assessment" width="320">
</p>

**Relevance states:** default (teal border when selected) · `.high` (amber) · `.very-high` (red).

#### Add-label sidebar card

Grouped `<select>` with live search and description hint box. "My labels" list with remove buttons below.

<p align="center">
  <img src="screenshots/review-08-add-label.png" alt="Add label card" width="320">
</p>

#### Navigation card & progress bar

<table align="center"><tr>
<td><img src="screenshots/review-01-progress.png" alt="Progress bar" width="360"></td>
<td><img src="screenshots/review-09-navigation.png" alt="Navigation buttons" width="280"></td>
</tr></table>

---

### Statistics dashboard — `templates/dashboard.html`

Sticky session history sidebar on the left; per-group KPI grid on the right.

<p align="center">
  <img src="screenshots/04-stats.png" alt="Statistics page" width="700">
</p>

```
.stats-layout  (flex, gap 1.5 rem)
├── .session-sidebar  210 px, sticky — session history list
└── .stats-main       flex 1 — h1 with live/ended badge, then per-group sections
```

#### Session sidebar

<p align="center">
  <img src="screenshots/stats-01-sidebar.png" alt="Session sidebar" width="240">
</p>

Items use `.session-item` with an `.active` variant (blue background + steel border). Live sessions show a sage `.session-badge`.

#### Group KPI cards

Five-column grid. Each `.stat-card` has a coloured top border: teal (`added`), purple (`created`), sage (`confirm`), red (`reject`). The plain card (no modifier) is used for counts and percentages.

<p align="center">
  <img src="screenshots/stats-03-group-cards.png" alt="KPI stat cards" width="660">
</p>

#### Download buttons & cross-group overlap

<table align="center"><tr>
<td><img src="screenshots/stats-04-downloads.png" alt="Download buttons" width="360"></td>
<td><img src="screenshots/stats-05-overlap.png" alt="Overlap section" width="320"></td>
</tr></table>

---

### Admin panel — `templates/admin.html`

Session control, per-group progress table, user management, and cross-group overlap table.

<p align="center">
  <img src="screenshots/06-admin.png" alt="Admin panel" width="700">
</p>

#### Session control

<p align="center">
  <img src="screenshots/admin-01-session.png" alt="Session control" width="560">
</p>

Live state shows a `.session-live-badge` and a `.btn-reject` "End session" button. The start-session form uses a range slider for overlap % and a number input for chart refresh interval.

#### Group progress table

<p align="center">
  <img src="screenshots/admin-02-progress.png" alt="Group progress" width="560">
</p>

Standard `.admin-table`: light header row, 1 px row dividers, `border-radius: 8px` with `overflow: hidden`.

#### User management

<p align="center">
  <img src="screenshots/admin-03-users.png" alt="User management" width="560">
</p>

Inline `<select onchange="this.form.submit()">` for group assignment. Checkbox auto-submits for admin toggle. Remove button uses `.btn-reject` (small variant).

#### Cross-group overlap

<p align="center">
  <img src="screenshots/admin-04-overlap.png" alt="Cross-group overlap" width="560">
</p>

---

### Labelbook — `screenshots/07-labels.png`

Searchable, bordered, zebra-striped table. Newly created labels get a yellow row background (`.is-new`) and a `.badge-new` chip.

<p align="center">
  <img src="screenshots/07-labels.png" alt="Labelbook" width="700">
</p>

**Table classes:** `.labelbook-table` · `.labelbook-row` · `.labelbook-col-label` (bold italic, navy) · `.labelbook-col-sub` (body) · `.labelbook-col-desc` (muted).

---

## Component reference

Open [`components.html`](components.html) in any browser for a live rendering of every component. Below is a summary.

### Buttons

| Class | Appearance | Use |
|---|---|---|
| `.btn` | Light grey, bordered | Generic / secondary |
| `.btn-add` | Teal, white text | Primary action |
| `.btn-next` | Teal, white text | Advance / next |
| `.btn-finish` | Sage, white text | Complete / final step |
| `.btn-nav` | White, bordered | Navigation |
| `.btn-reject` | Light red | Destructive |
| `.btn-google` | White, full-width | OAuth login |
| `.btn-decision` + `.btn-confirm` | 36×36 px circle, green | Confirm ✓ |
| `.btn-decision` + `.btn-reject` | 36×36 px circle, red | Reject ✗ |
| `.btn-decision` + `.btn-abstain` | 36×36 px circle, grey | Abstain — |
| `.btn-remove` | Transparent, red border | Inline remove |

Add `.active` to a `.btn-decision` to show the filled / selected state.

### Badges & status pills

| Class | Colour | Use |
|---|---|---|
| `.badge` | Blue-grey | Metadata tags |
| `.badge.muted` | Light grey | Secondary tags |
| `.badge-new` | Amber | Newly created taxonomy labels |
| `.required-badge` | Amber / sage when filled | Mandatory field indicator |
| `.source-badge.source-human` | Teal | Human-authored label |
| `.source-badge.source-ai` | Navy | AI-generated label |
| `.status-pill.status-exact-match` | White, bordered | Canonical match |
| `.status-pill.status-near-miss` | Green | Close but not exact |
| `.status-pill.status-fragmented` | Amber | Partial coverage |
| `.status-pill.status-non-canonical` | Red | Not in taxonomy |
| `.session-live-badge` | Sage | Active session indicator |
| `.session-ended-badge` | Grey | Closed session indicator |

SVG assets for the four label-quality statuses are in `assets/`:

<p>
  <img src="assets/badge-exact-match.svg" alt="exact match" height="24">
  &nbsp;
  <img src="assets/badge-near-miss.svg" alt="near miss" height="24">
  &nbsp;
  <img src="assets/badge-fragmented.svg" alt="fragmented" height="24">
  &nbsp;
  <img src="assets/badge-non-canonical.svg" alt="non-canonical" height="24">
</p>

SVG assets for the three decision buttons:

<p>
  <img src="assets/btn-confirm.svg" alt="confirm" height="36">
  &nbsp;
  <img src="assets/btn-reject.svg" alt="reject" height="36">
  &nbsp;
  <img src="assets/btn-abstain.svg" alt="abstain" height="36">
</p>

### Cards

| Class | Border accent | Use |
|---|---|---|
| `.story-card` | 4 px teal top | Primary content card |
| `.labels-section` | none | Label list container |
| `.add-label-section` | none | Create-label form |
| `.ops-card` | none | Compact sidebar card |
| `.mandatory-section` | 2 px amber | Required-field panel (unfilled) |
| `.mandatory-section.filled` | 2 px sage | Required-field panel (complete) |
| `.teammate-section` | 4 px steel left | Peer-sourced content |

All cards: `background: var(--white)` · `border-radius: 12px` · `box-shadow: 0 2px 8px rgba(44,50,76,0.07)`.

### Forms

```html
<input   type="text"  class="note-input" placeholder="Text input">
<select> ... </select>
<textarea class="note-input" style="min-height:80px; resize:vertical"></textarea>
```

Both `select` and `.note-input` share the same height, border, and radius so they sit naturally in the same flex row.

**Radio / checkbox groups** — wrap labels in `.radio-group` or `.checkbox-group` for consistent hover highlighting.

**Relevance pills** — `.relevance-options` with `.high` and `.very-high` modifier classes:

```html
<div class="relevance-options">
  <label><input type="radio" name="score" value="Normal" checked> Normal</label>
  <label class="high"><input type="radio" name="score" value="High"> High</label>
  <label class="very-high"><input type="radio" name="score" value="VeryHigh"> Very high</label>
</div>
```

**Label description hint box** — shown below a `<select>` when a selected option has a definition:

```html
<div class="label-description">Definition text here.</div>
```

**CSS-only tooltips** — add `data-tooltip="…"` to any `.has-tooltip`, `.status-pill[data-tooltip]`, or other elements that carry the pseudo-element rule:

```html
<span class="label-text has-tooltip" data-tooltip="Full definition…">Label name</span>
```

---

## File & folder reference

```
riecs-design-kit/
│
├── README.md                ← this file
├── DESIGN_SYSTEM.md         ← full spec: tokens, layouts, every component with HTML
│
├── style.css                ← complete stylesheet — the single CSS file to link
├── app.js                   ← taxonomy search / select-sync utility (optional)
│
├── components.html          ← live browser demo of every UI component
│
├── templates/
│   ├── base.html            ← page shell: sticky nav header + <main> wrapper
│   ├── login.html           ← centred login card with logo + OAuth button
│   ├── waiting.html         ← "session not started" holding screen
│   ├── two-column.html      ← review layout: scrollable content + sticky sidebar
│   ├── dashboard.html       ← stats layout: session sidebar + KPI grid
│   └── admin.html           ← admin panel: session control, tables, user forms
│
├── assets/
│   ├── riecs-logo.png       ← full RIECS concept logo (use on login screen, 140 px)
│   ├── riecs-glyph.png      ← glyph-only mark (use in nav bar, 3.2 rem height)
│   ├── glyph_raw.png        ← glyph without background (for compositing)
│   ├── glyph_on_dark.png    ← glyph variant for dark backgrounds
│   ├── favicon.ico          ← browser favicon
│   ├── favicon-16.png       ← 16×16 PNG favicon
│   ├── favicon-32.png       ← 32×32 PNG favicon
│   ├── favicon-64.png       ← 64×64 PNG favicon
│   ├── badge-exact-match.svg    ← label quality badge SVG
│   ├── badge-near-miss.svg      ← label quality badge SVG
│   ├── badge-fragmented.svg     ← label quality badge SVG
│   ├── badge-non-canonical.svg  ← label quality badge SVG
│   ├── btn-confirm.svg      ← confirm button icon SVG
│   ├── btn-reject.svg       ← reject button icon SVG
│   ├── btn-abstain.svg      ← abstain button icon SVG
│   └── RIECS-BrandBook-v0.1.pdf ← full brand guidelines PDF
│
└── screenshots/
    ├── 01-login.png             ← full page: login
    ├── 02-waiting.png           ← full page: waiting screen
    ├── 03-review.png            ← full page: two-column review
    ├── 04-stats.png             ← full page: statistics dashboard
    ├── 05-infograph.png         ← full page: infographics
    ├── 06-admin.png             ← full page: admin panel
    ├── 07-labels.png            ← full page: labelbook
    ├── review-01-progress.png   ← component: progress bar
    ├── review-02-story-card.png ← component: story card
    ├── review-03-teammate.png   ← component: teammate label rows
    ├── review-04-create-label.png ← component: create taxonomy label form
    ├── review-05-target-user.png  ← component: mandatory target-user panel
    ├── review-06-concepts.png     ← component: mandatory concepts panel
    ├── review-07-assessment.png   ← component: story assessment (rejection + relevance)
    ├── review-08-add-label.png    ← component: add-label sidebar card
    ├── review-09-navigation.png   ← component: prev/next navigation card
    ├── stats-01-sidebar.png       ← component: session history sidebar
    ├── stats-02-header.png        ← component: session title + live/ended badge
    ├── stats-03-group-cards.png   ← component: KPI stat card grid
    ├── stats-04-downloads.png     ← component: export download buttons
    ├── stats-05-overlap.png       ← component: cross-group overlap section
    ├── admin-01-session.png       ← component: session control block
    ├── admin-02-progress.png      ← component: group progress table
    ├── admin-03-users.png         ← component: user management table
    └── admin-04-overlap.png       ← component: cross-group overlap table
```

---

## Adapting for your framework

All templates are plain HTML with no templating engine. To use them with Jinja2, Django, or any other framework:

- Replace static text with template variables: `Story 1 of 10` → `{{ pos + 1 }} / {{ total }}`
- Wrap repeated blocks with `{% for %}` loops
- Replace `href` values with your router's `url_for()` equivalent
- The `style.css` file has zero framework dependencies — link it as-is

The original app is built with **FastAPI + Jinja2**. If you are working in that stack, the Jinja2 templates from the source application are the closest starting point.
