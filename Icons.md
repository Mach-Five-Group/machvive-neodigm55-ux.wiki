# Icons

Neodigm 55 ships 45 icons, Google's Material Symbols (Outlined, 24dp, weight 400,
unfilled, Apache-2.0). There are two ways to use them:

- **Pure CSS, with `icons.css`.** No JavaScript and no component. Put an icon on any
  element you already have: a button, a `::before`, a list marker, an empty state.
- **The `<neodigm-icon>` component**, and `<neodigm-acticon>`, the round themed icon
  button built on it.

Both draw the same icons from the same CSS custom properties, so an icon you replace
or add reaches both.

---

## Pure CSS: `icons.css`

### Load it

With a bundler (Vite, webpack, Parcel, esbuild):

```css
@import "@machfivetechchicago/machvive-neodigm55-ux/icons.css";
```

```js
import '@machfivetechchicago/machvive-neodigm55-ux/icons.css';
```

Without one, link the file from `node_modules`, or from a CDN that serves npm packages.
Pin the version on a CDN, so a release never changes your page unannounced:

```html
<link rel="stylesheet" href="/node_modules/@machfivetechchicago/machvive-neodigm55-ux/src/icons.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@machfivetechchicago/machvive-neodigm55-ux@0.1.9/src/icons.css">
```

The stylesheet is about 20 kB (about 5 kB compressed). Each icon is defined once,
however many places use it.

### What it defines

One custom property per icon on `:root`, holding the icon as a data-URI SVG:

```css
--n55-icon-search: url("data:image/svg+xml,…");
```

Plus two kinds of class, for when you would rather not write CSS: `.n55-icon` and
`.n55-icon-<name>`.

### Use it three ways

**1. As a mask, which takes the element's colour.** This is the usual way. The icon is
only a shape, filled with `background-color`, so one icon works in any colour, on
light or dark, themed or not.

```css
.search-field::before {
  content: "";
  display: inline-block;
  inline-size: 20px;
  block-size: 20px;
  background-color: currentColor;      /* the icon takes the text colour */
  -webkit-mask: var(--n55-icon-search) center / contain no-repeat;
  mask: var(--n55-icon-search) center / contain no-repeat;
}

.error .search-field { color: var(--n55-danger); }   /* recolour by setting color */
```

Keep the `-webkit-mask` line: older Safari needs it.

**2. As a background image, exactly as drawn.** The icons are black and have no colour
of their own, so `background-image` always shows them black. Use this only where
black is what you want; to colour an icon, use the mask.

```css
.empty-state {
  background: var(--n55-icon-folder-open) no-repeat center / 64px;
}
```

**3. With the classes.** `.n55-icon` does the drawing and needs one `.n55-icon-<name>`
beside it to choose the icon; on its own it draws nothing.

```html
<span class="n55-icon n55-icon-search"></span>

<button class="primary">
  <span class="n55-icon n55-icon-send" style="--n55-icon-size: 18px"></span>
  Send
</button>
```

A `.n55-icon` is an inline block, `--n55-icon-size` square (default `24px`), and takes
`currentColor`.

### A two-state caret

`arrow-drop-down` ▾ and `arrow-drop-up` ▴ are a pair, for a disclosure, a dropdown or
a sortable column. Let the state the page already keeps choose between them:

```css
/* A two-state caret: down while closed, up while open. No JavaScript beyond
   whatever already sets aria-expanded on the button. */
.disclosure::after {
  content: "";
  display: inline-block;
  inline-size: 24px;
  block-size: 24px;
  background-color: currentColor;
  -webkit-mask: var(--n55-icon-arrow-drop-down) center / contain no-repeat;
  mask: var(--n55-icon-arrow-drop-down) center / contain no-repeat;
}
.disclosure[aria-expanded="true"]::after {
  -webkit-mask-image: var(--n55-icon-arrow-drop-up);
  mask-image: var(--n55-icon-arrow-drop-up);
}
```

With the classes, switch the glyph instead:

```html
<button class="disclosure" aria-expanded="false">
  Details <span class="n55-icon n55-icon-arrow-drop-down"></span>
</button>
```

```css
.disclosure[aria-expanded="true"] .n55-icon { --n55-glyph: var(--n55-icon-arrow-drop-up); }
```

### Accessibility

An icon drawn by CSS is invisible to a screen reader. That is right for decoration,
and wrong when the icon is the only label. Name the control, not the icon:

```html
<button aria-label="Search"><span class="n55-icon n55-icon-search"></span></button>
```

### Replace an icon, or add one

Define the property after `icons.css` loads. Your definition wins, everywhere: in your
own CSS, in the classes and in `<neodigm-icon>`.

```css
:root {
  --n55-icon-search: url("data:image/svg+xml,…");   /* replace */
  --n55-icon-rocket: url("data:image/svg+xml,…");   /* add */
}
```

A new icon has no class of its own; point the base class at it:

```html
<span class="n55-icon" style="--n55-glyph: var(--n55-icon-rocket)"></span>
```

```css
.n55-icon-rocket { --n55-glyph: var(--n55-icon-rocket); }  /* or give it a class */
```

To turn an SVG file into a property, URL-encode it. `#` in particular must become
`%23`, or the image ends early and draws nothing. Google Fonts' Material Symbols page
offers each icon as SVG; the built-in set uses the 24dp, weight 400, unfilled variant.

You can also build your own set into a stylesheet in Node, with no DOM:

```js
import { writeFileSync } from 'node:fs';
import { iconCss } from '@machfivetechchicago/machvive-neodigm55-ux/conductor';
writeFileSync('my-icons.css', iconCss({ rocket: 'url("data:image/svg+xml,…")' }));
```

---

## `<neodigm-icon>`

```html
<neodigm-icon name="search"></neodigm-icon>
<neodigm-icon name="send" label="Send"></neodigm-icon>
<neodigm-icon name="notifications" data-n55-theme="danger"></neodigm-icon>
```

```js
import '@machfivetechchicago/machvive-neodigm55-ux/icon';
```

- It takes the colour of its surroundings. With a `data-n55-theme` of its own it takes
  that theme's colour, and `robinTheme()` sweeps across it.
- Size is `--n55-icon-size` (default `24px`).
- It is decorative unless it has a `label`, which makes it an image with that name.
- It does not need `icons.css`: without it, the component uses its own copies of the
  same shapes.
- A name that is neither built in nor defined in your CSS draws nothing, and logs one
  console warning naming it.

**Coming from the original library?** Markup written for the Material Symbols font
works unchanged; stop loading the font. The text inside is read as the name, in
either spelling:

```html
<neodigm-icon class="material-symbols-outlined">dark_mode</neodigm-icon>
```

The font has thousands of icons and this set has 45, so check the names you use
against the list below.

## `<neodigm-acticon>`

The original's round, themed icon button.

```html
<neodigm-acticon data-n55-theme="brand" data-n55-size="small" icon="settings"
  label="Settings" data-n55-poptart-click="js-settings"></neodigm-acticon>
```

| Attribute | Values |
| --- | --- |
| `data-n55-size` | `pico` 14px, `micro` 18, `milli` and `xsmall` (default) 24, `small` 29, `medium` 35, `large` 42, `xlarge` 50 |
| `data-n55-theme` | any theme. `ghost` is an outline; `disabled` is greyed and cannot be focused |
| `icon` | the icon's name, instead of a `<neodigm-icon>` child |
| `label` | its accessible name. Without one, the icon's name is used |

It is a real button: it can be focused, and Enter or Space click it, so the Tulip,
Poptart and Toast triggers on it work from the keyboard. The glyph is drawn in the
theme's ink colour, which stays readable on every theme.

---

## The icons

| | | | |
| --- | --- | --- | --- |
| `arrow-drop-down` | `emergency-home` | `mic` | `settings` |
| `arrow-drop-up` | `file-export` | `mic-off` | `stars` |
| `cached` | `file-open` | `more-horiz` | `stop-circle` |
| `casino` | `file-present` | `more-vert` | `toggle-off` |
| `chat` | `files` | `near-me` | `toggle-on` |
| `chat-bubble` | `flash-on` | `no-sound` | `tune` |
| `close` | `folder-open` | `note-stack` | `upload` |
| `close-small` | `fullscreen` | `notifications` | `wifi` |
| `dark-mode` | `fullscreen-exit` | `notifications-unread` | `wifi-off` |
| `delete` | `history` | `play-circle` |  |
| `document-search` | `keep` | `search` |  |
| `download` | `light-mode` | `send` |  |

Underscores work too (`dark_mode`), so the original's markup needs no edits. Material names
an icon by its use, not its look, so the dice is `casino`.

The set is kept identical to the one in `machvive-chat-syncopation`, where new icons
are added. To ask for one, [open an issue](https://github.com/Mach-Five-Group/machvive-neodigm55-ux/issues).
