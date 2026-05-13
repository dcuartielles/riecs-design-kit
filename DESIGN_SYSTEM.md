# RIECS Design System — Agent Briefing Kit

This kit contains everything needed to build a new web application that matches the look and feel of the RIECS Label Validation application. All source files are included: CSS, framework-agnostic HTML templates, and graphical assets.

---

## 1. Brand Palette

All colours are defined as CSS custom properties in `style.css`. Always use the variables, not raw hex values.

| Token       | Hex       | Role                                              |
|-------------|-----------|---------------------------------------------------|
| `--navy`    | `#2c324c` | Primary dark: "RIECS" lettering, headings, text  |
| `--steel`   | `#648a9e` | Secondary blue: accents, muted labels, borders   |
| `--sage`    | `#85ab86` | Green: confirms, success, active badges          |
| `--teal`    | `#376782` | Action blue: primary buttons, links, highlights  |
| `--cream`   | `#f5f2ea` | Page background                                   |
| `--white`   | `#ffffff` | Card / panel backgrounds                          |
| `--text`    | `#2c324c` | Body text (same as navy)                          |
| `--muted`   | `#7a8a9a` | Placeholder / de-emphasised text                  |
| `--border`  | `#dde4ea` | Dividers, input borders, default button borders   |

### Status / decision colours (not tokenised — use these classes)

| Class / context    | Background | Text      | Use                             |
|--------------------|------------|-----------|----------------------------------|
| confirm / success  | `#d4ead5`  | `#1a5c2a` | Confirmed label rows, ✓ buttons |
| reject / error     | `#fde8e8`  | `#7a2020` | Rejected rows, ✗ buttons        |
| abstain / neutral  | `#dde4ea`  | `#7a8a9a` | Abstained / default             |
| warning / amber    | `#fef6e8`  | `#7a4a10` | Required fields, EuroVoc notices |
| purple (accent)    | CSS `#8e44ad` | white | "Labels created" stat card      |

---

## 2. Typography

- **Font stack:** `system-ui, -apple-system, sans-serif` — no web font dependency.
- **Body text:** 1 rem / line-height 1.6.
- **Small labels / meta:** 0.75–0.85 rem, `text-transform: uppercase`, `letter-spacing: 0.06em`, colour `--steel`.
- **Large stat numbers:** 1.75 rem, `font-weight: 700`, colour `--navy`.
- **Headings (`h1`):** `color: var(--navy)`, `margin-bottom: 1.5rem`.
- **Links (`a`):** `color: var(--teal)`, underline on hover only.

---

## 3. Layout

### Page shell
```
<body>
  <header>          ← sticky, navy background, 4.2 rem tall
    <nav>
      [logo glyph]  ← 3.2 rem tall PNG
      [subtitle]    ← small uppercase, --steel
      [user info]   ← right side
      [nav links]   ← right side
    </nav>
  </header>
  <main>            ← max-width 860 px (1160 px on wide review page), centred, 2 rem padding
    [page content]
  </main>
</body>
```

### Two-column layout (review / detail pages)
```
.review-columns          flex, gap 1.5 rem
  .review-left           flex 1.6, scrollable content
  .review-right          flex 1, max-width 360 px, position sticky, top 5 rem
```

### Stats layout (sidebar + main)
```
.stats-layout            flex, gap 1.5 rem
  .session-sidebar       210 px wide, sticky, white card
  .stats-main            flex 1
```

### Stats grid (KPI cards)
```
.stats-grid              CSS grid, 5 columns, gap 0.6 rem
  .stat-card             centred flex column, white, border-radius 10 px
```

---

## 4. Core Components

### 4.1 Navigation header
```html
<header>
  <nav>
    <img src="assets/riecs-glyph.png" alt="RIECS" class="nav-logo">
    <span class="nav-subtitle">Application subtitle</span>
    <span class="user-info">Username · Group</span>
    <div class="nav-links">
      <a href="/page1">Page 1</a>
      <a href="/page2">Page 2</a>
      <a href="/logout">Log out</a>
    </div>
  </nav>
</header>
```

### 4.2 Buttons

All buttons share the `.btn` base class. Layer a modifier class for colour:

| Class          | Appearance                          | Use                          |
|----------------|-------------------------------------|------------------------------|
| `.btn`         | Light grey, bordered                | Generic / secondary          |
| `.btn-add`     | Teal bg, white text                 | Primary action / add         |
| `.btn-next`    | Teal bg, white text                 | Advance / next               |
| `.btn-finish`  | Sage (green) bg, white text         | Complete / final action      |
| `.btn-nav`     | White bg, border                    | Navigation (prev / next)     |
| `.btn-reject`  | Light red bg, dark red text/border  | Destructive / reject         |
| `.btn-google`  | White, full-width, border           | OAuth login                  |
| `.btn-decision`| 36×36 px circle                     | Confirm ✓ / Reject ✗ / Abstain |
| `.btn-remove`  | Transparent, red border             | Inline remove / delete       |

```html
<button class="btn btn-add">Add label</button>
<button class="btn btn-next">Next →</button>
<button class="btn btn-decision btn-confirm active">✓</button>
<button class="btn btn-decision btn-reject">✗</button>
```

### 4.3 Cards

White panel with soft shadow and optional coloured top border:
```html
<div class="story-card">         <!-- 4 px teal top border -->
<div class="labels-section">     <!-- plain white card -->
<div class="ops-card">           <!-- sidebar card, slightly smaller padding -->
<div class="mandatory-section">  <!-- amber border when unfilled, sage when filled -->
<div class="teammate-section">   <!-- 4 px steel left border -->
```

All cards: `background: var(--white)`, `border-radius: 12 px`, `box-shadow: 0 2px 8px rgba(44,50,76,0.07)`, `padding: 1.5 rem`.

### 4.4 Badges

```html
<span class="badge">Normal badge</span>
<span class="badge muted">Muted badge</span>
<span class="badge-new">NEW</span>
<span class="required-badge">required</span>

<!-- Source labels -->
<span class="source-badge source-human">human</span>
<span class="source-badge source-ai">AI</span>

<!-- Label quality status pills -->
<span class="status-pill status-exact-match">Exact match</span>
<span class="status-pill status-near-miss">Near miss</span>
<span class="status-pill status-fragmented">Fragmented</span>
<span class="status-pill status-non-canonical">Non-canonical</span>
<span class="status-pill status-no-human-labels">No human labels</span>

<!-- Session state -->
<span class="session-live-badge">live</span>
<span class="session-ended-badge">ended</span>
<span class="session-badge">active</span>
```

### 4.5 Progress bar

```html
<div class="progress-bar-wrap">
  <div class="progress-bar" style="width: 42%"></div>
  <span class="progress-label">5 / 12</span>
</div>
```

### 4.6 Label rows

```html
<div class="label-list">
  <div class="label-row decided-confirm">
    <div class="label-info">
      <span class="label-text">Category › Subcategory</span>
      <span class="source-badge source-human">human</span>
    </div>
    <div class="label-actions">
      <form method="post">
        <button class="btn btn-decision btn-confirm active">✓</button>
        <button class="btn btn-decision btn-reject">✗</button>
      </form>
    </div>
  </div>
</div>
```

Decision state classes on `.label-row`: `.decided-confirm` (green bg/border), `.decided-reject` (red bg/border), `.decided-abstain` (grey, dimmed).

### 4.7 Tooltips

CSS-only tooltip via `data-tooltip` attribute:
```html
<span class="label-text has-tooltip" data-tooltip="Definition text here">Label name</span>
<span class="status-pill status-near-miss" data-tooltip="Human label is close but not canonical">Near miss</span>
```

### 4.8 Form inputs

```html
<input type="text" class="note-input" placeholder="Enter value">
<select> ... </select>
<textarea class="note-input" style="min-height:60px; resize:vertical"></textarea>
```

Both `select` and `.note-input` share the same style: `padding: 0.45rem 0.7rem`, `border: 2px solid var(--border)`, `border-radius: 6px`, `font-size: 0.9rem`.

### 4.9 Tables

```html
<!-- Standard admin table -->
<table class="admin-table">
  <thead>
    <tr><th>Column A</th><th>Column B</th></tr>
  </thead>
  <tbody>
    <tr><td>Value A</td><td>Value B</td></tr>
  </tbody>
</table>

<!-- Labelbook table (zebra-striped, bordered) -->
<table class="labelbook-table">
  <thead><tr><th>Label</th><th>Sublabel</th><th>Description</th></tr></thead>
  <tbody>
    <tr class="labelbook-row">
      <td class="labelbook-col-label">Category</td>
      <td class="labelbook-col-sub">Sublabel</td>
      <td class="labelbook-col-desc">Definition text</td>
    </tr>
  </tbody>
</table>
```

### 4.10 Stats KPI cards

```html
<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-number">42</span>
    <span class="stat-label">Stories labelled</span>
    <span class="stat-sub">of 100 assigned</span>
  </div>
  <div class="stat-card added">    <!-- teal top border -->
    <span class="stat-number">187</span>
    <span class="stat-label">Labels added</span>
  </div>
  <div class="stat-card confirm">  <!-- sage top border -->
    <span class="stat-number">63</span>
    <span class="stat-label">Confirms</span>
  </div>
  <div class="stat-card reject">   <!-- red top border -->
    <span class="stat-number">14</span>
    <span class="stat-label">Rejects</span>
  </div>
</div>
```

### 4.11 Session sidebar list

```html
<aside class="session-sidebar">
  <h3>Sessions</h3>
  <ul class="session-list">
    <li class="session-item active">
      <a href="/stats?session_id=2">
        <span class="session-group">Session 2</span>
        <span class="session-date">13 May 2026</span>
        <span class="session-time">09:30 <span class="session-live">live</span></span>
        <span class="session-badge">active</span>
      </a>
    </li>
    <li class="session-item">
      <a href="/stats?session_id=1">
        <span class="session-group">Session 1</span>
        <span class="session-date">06 May 2026</span>
        <span class="session-time">14:00 – 16:45</span>
      </a>
    </li>
  </ul>
</aside>
```

### 4.12 Login box

```html
<div class="login-box">
  <img src="assets/riecs-logo.png" alt="RIECS concept" class="login-logo">
  <p>Sign in with your account to continue.</p>
  <a href="/auth" class="btn btn-google">Sign in with Google</a>
</div>
```

### 4.13 Radio / checkbox groups (mandatory classification panels)

```html
<div class="mandatory-section">  <!-- add class "filled" when complete -->
  <h3>Target user in story
    <span class="required-badge">required</span>
  </h3>
  <form method="post">
    <div class="radio-group">
      <label><input type="radio" name="target_user" value="Citizen"> Citizen</label>
      <label><input type="radio" name="target_user" value="Researcher"> Researcher</label>
    </div>
    <button type="submit" class="btn btn-add" style="width:100%">Save</button>
  </form>
</div>
```

### 4.14 Relevance pill options

```html
<div class="relevance-options">
  <label><input type="radio" name="score" value="Normal" checked> Normal</label>
  <label class="high"><input type="radio" name="score" value="High"> High</label>
  <label class="very-high"><input type="radio" name="score" value="VeryHigh"> Very high</label>
</div>
```

### 4.15 Label description hint box

```html
<div class="label-description">
  Definition text shown when a label is selected. Uses a steel left border and light blue background.
</div>
```

---

## 5. Page Templates

See the `templates/` folder for standalone HTML files:

| File                    | Description                                  |
|-------------------------|----------------------------------------------|
| `base.html`             | Page shell (header + main wrapper)           |
| `login.html`            | Centred login box with logo                  |
| `waiting.html`          | Waiting / info screen                        |
| `two-column.html`       | Review-style: story content + sticky sidebar |
| `dashboard.html`        | Stats layout: session sidebar + KPI grid     |
| `admin.html`            | Admin panel with tables and forms            |

All templates are plain HTML (no templating engine). Replace placeholder text with real content or adapt to your chosen framework.

---

## 6. Graphical Assets

| File                        | Use                                              |
|-----------------------------|--------------------------------------------------|
| `assets/riecs-glyph.png`    | Nav bar logo (3.2 rem height)                   |
| `assets/riecs-logo.png`     | Login screen logo (140 px width)                |
| `assets/favicon.ico`        | Browser favicon                                  |
| `assets/favicon-16.png`     | 16×16 favicon                                   |
| `assets/favicon-32.png`     | 32×32 favicon                                   |
| `assets/favicon-64.png`     | 64×64 favicon                                   |
| `assets/badge-exact-match.svg`  | Label quality status badge                   |
| `assets/badge-near-miss.svg`    | Label quality status badge                   |
| `assets/badge-fragmented.svg`   | Label quality status badge                   |
| `assets/badge-non-canonical.svg`| Label quality status badge                  |
| `assets/btn-confirm.svg`    | Confirm button icon                              |
| `assets/btn-reject.svg`     | Reject button icon                               |
| `assets/btn-abstain.svg`    | Abstain button icon                              |

---

## 7. JavaScript Patterns

`app.js` is minimal — only the taxonomy search/select sync is shared. The rest of the JS is page-inline. Key patterns used:

- **CSS-only tooltips** via `::after` pseudo-element on `[data-tooltip]`.
- **Form auto-submit** on `<select onchange="this.form.submit()">` for inline group/admin assignment.
- **Confirmation dialogs** via `onsubmit="return confirm('…')"` for destructive actions.
- **Fetch-based API calls** for EuroVoc term lookup (`/api/eurovoc?term=…`).
- **Progressive disclosure** — `display:none` toggled with inline `style=` via small script blocks.
- **Datalist autocomplete** populated dynamically from a JSON blob embedded in the page.

---

## 8. Spacing & Border-radius Conventions

| Element              | Border-radius |
|----------------------|---------------|
| Cards (large)        | 12 px         |
| Cards (login box)    | 16 px         |
| Buttons (standard)   | 6 px          |
| Buttons (decision)   | 50% (circle)  |
| Badges / pills       | 99 px         |
| Progress bar         | 99 px         |
| Tables               | 8 px (overflow hidden) |
| Inputs / selects     | 6 px          |
| Stat cards           | 10 px         |

Box-shadow throughout: `0 2px 8px rgba(44,50,76,0.07)` (cards) · `0 4px 24px rgba(44,50,76,0.10)` (login/modals).

---

## 9. Responsive Notes

The app is primarily desktop (1024 px+). The main content column is capped at `max-width: 860px` (1160 px on the review page). Forms use `flex-wrap: wrap` and `min-width` on inputs so they reflow on narrower viewports. No media queries are currently used — adding a single breakpoint at ~640 px to stack the two-column layouts is recommended for mobile support.
