# HB Layout Utilities

A lightweight, classname-driven CSS utility library for building layouts with CSS Grid, Flexbox, CSS multi-column, and logical spacing properties. No build step, no dependencies — drop in the stylesheet and go.

I like to namespace my work, so feel free to swap out the “hb-” prefix and make it your own.

## Files

| File | Purpose |
|------|---------|
| `hb-layout-utilities.css` | The utility stylesheet — link this in your project |
| `hb-layout-guide.html` | Reference guide — open in a browser |

## What's included

### Grid (`hb-grid`)

```html
<div class="hb-grid hb-grid--3 hb-grid__gap--2">
  <div>One</div>
  <div>Two</div>
  <div>Three</div>
</div>
```

- **Column templates** — `.hb-grid--2` through `.hb-grid--12` (equal-width `1fr` columns)
- **Explicit placement** — `.hb-grid__col--{start}-{end}` for exact grid-line positioning
- **Span utilities** — `.hb-grid__col-span--{1-12}`, `.hb-grid__col-span--full`, `.hb-grid__row-span--{1-12}`
- **Auto flow** — `.hb-grid__flow-row-dense`, `.hb-grid__flow-col-dense`
- **Gap** — `.hb-grid__gap--N`, `.hb-grid__col-gap--N`, `.hb-grid__row-gap--N`
- **Alignment** — `place-items`, `place-content`, and `align-items` modifiers

### Flexbox (`hb-flex`)

```html
<div class="hb-flex hb-flex__wrap hb-flex__gap--2 hb-flex__align--center">
  <div class="hb-flex__6">Half</div>
  <div class="hb-flex__6">Half</div>
</div>
```

- **Direction & wrap** — `.hb-flex__row`, `.hb-flex__column`, `.hb-flex__row--reverse`, `.hb-flex__column--reverse`, `.hb-flex__wrap`, `.hb-flex__nowrap`
- **Item sizing** — `.hb-flex__item--1` (grow+shrink), `.hb-flex__item--none`, `.hb-flex__grow`, `.hb-flex__shrink--0`
- **12-column widths** — `.hb-flex__1` through `.hb-flex__12` (percentage-based flex-basis)
- **Gap** — `.hb-flex__gap--N`
- **Alignment** — `justify-content` and `align-items` modifiers shared with Grid

### Multi-column (`hb-columns`)

```html
<div class="hb-columns--3 hb-columns__gap--3">
  Long article text flows automatically into three columns…
</div>
```

- `.hb-columns--2`, `--3`, `--4` with a `2rem` default gap
- Gap overrides: `.hb-columns__gap--1` through `--4`

### Spacing

All spacing utilities use **CSS logical properties** so they respect writing direction.

```html
<div class="hb-pbs--3 hb-pbe--2 hb-mi--auto">…</div>
```

**Prefixes:**

| Prefix | Property | Sides |
|--------|----------|-------|
| `hb-m` | `margin` | all 4 |
| `hb-mi` | `margin-inline` | left + right |
| `hb-mb` | `margin-block` | top + bottom |
| `hb-mis` | `margin-inline-start` | left (ltr) |
| `hb-mie` | `margin-inline-end` | right (ltr) |
| `hb-mbs` | `margin-block-start` | top |
| `hb-mbe` | `margin-block-end` | bottom |
| `hb-p` | `padding` | all 4 |
| `hb-pi` | `padding-inline` | left + right |
| `hb-pb` | `padding-block` | top + bottom |
| `hb-pis` | `padding-inline-start` | left (ltr) |
| `hb-pie` | `padding-inline-end` | right (ltr) |
| `hb-pbs` | `padding-block-start` | top |
| `hb-pbe` | `padding-block-end` | bottom |

**Scale** (in `rem`): `0`, `0-5` (0.5), `1`, `1-5`, `2` … `10`

Special: `.hb-mi--auto`, `.hb-mis--auto`, `.hb-mie--auto` for centering and push patterns.

## Responsive behavior

At `≤768px`, layouts collapse to a single-column stack by default.

| Class | Mobile default | Override |
|-------|---------------|----------|
| `.hb-grid`, `.hb-grid--*` | `display: block` | `.hb-grid--keep-mobile` |
| `.hb-flex` | `flex-direction: column` | `.hb-flex--keep-mobile` |
| `.hb-columns--*` | `column-count: 1` | Custom media query |

## Usage

Link the stylesheet directly — no npm, no build step required:

```html
<link rel="stylesheet" href="hb-layout-utilities.css">
```

Open `hb-layout-guide.html` in a browser for the full class reference with descriptions and examples.
