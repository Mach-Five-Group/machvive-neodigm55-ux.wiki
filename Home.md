# Neodigm 55 UX — Web Components

> **Remember when the Web was fun?** The UX for those that think for themselves.

`@machfivetechchicago/machvive-neodigm55-ux` is [Neodigm 55](https://thescottkrause.com/emerging_tech/neodigm55_ux_library/)
rebuilt as dependency-free Web Components. No framework, no build step, no runtime
dependencies — standards-based custom elements that work anywhere `customElements` does.

```bash
npm i @machfivetechchicago/machvive-neodigm55-ux
```

---

## What makes it different

Most component libraries give you parts. Neodigm does something else: **it is aware
of every themed element on the page** and can move colour and attention across all of
them at once — to pull a visitor toward a call to action, to acknowledge that
something happened, to make a page feel alive.

```js
import { robinTheme } from '@machfivetechchicago/machvive-neodigm55-ux/conductor';

await robinTheme('brand');   // a wave of colour crosses the page, then recedes
```

That is the product. The components are instruments it conducts.

## Two layers, one contract

**The conductor** owns the palette, the motion gate, placement maths and the
choreography. It has no custom elements and never touches `HTMLElement`, so it
imports in bare Node — a build step, a CI contrast audit or a theme builder can use
it with no DOM at all.

**The components** opt in by carrying `data-n55-theme` on their host. That attribute
is the entire contract, which is why anything can participate:

```html
<button data-n55-theme="brand">          <!-- plain HTML     -->
<neodigm-toast data-n55-theme="brand">   <!-- a component     -->
<my-lit-card data-n55-theme="brand">     <!-- Lit             -->
<div data-n55-theme="brand">             <!-- React output    -->
```

One sweep moves across all four. Adopting Neodigm never means adopting a framework.

## The components

| Tag | What it is |
| --- | --- |
| `<neodigm-toast>` | A queued notification from the bottom of the screen |
| `<neodigm-marquee>` | Scrolling text that rotates character by character, with coloured runs |
| `<neodigm-tulip>` | One tooltip serving every trigger on the page |
| `<neodigm-buffet>` | A full-width, two-level menu driven by metadata |
| `<neodigm-sodapop>` | Popups from `<template>` elements, modal or not |
| `<neodigm-side-dish>` | A scrollable panel that slides in over its container |
| `<neodigm-poptart>` | A floating surface beside the element that opened it |
| `<neodigm-icon>` | An icon drawn from CSS, with no icon font |
| `<neodigm-acticon>` | A round, themed icon button |
| `<neodigm-conductor>` | Draws nothing: wires the shake, type-on and notify triggers. See [[Conductor Effects\|Conductor-Effects]] |
| `<neodigm-legit>` | Draws nothing: runs sign-up, sign-in and route guards for any router. See [[Auth Flow\|Auth-Flow]] |

**Icons without any component:** `icons.css` puts the same 45 icons on any element
with CSS alone. See [[Icons]].

**Effects on any element:** shake it, count a number up, type text on, or show a
system notification, from markup or JavaScript. See [[Conductor Effects|Conductor-Effects]].

**Self-serve sign-in for a SaaS app:** splash, sign up, verify, sign in, forgot
password and home, with the routes built in, driving Navigo or any router. See
[[Auth Flow|Auth-Flow]].

Each has its own import subpath, so you can take one without the rest. The
[README](https://github.com/Mach-Five-Group/machvive-neodigm55-ux#readme) carries the
full API for every component.

## The palette

Thirteen themes — `brand`, `primary`, `secondary`, `success`, `white`, `ghost`,
`danger`, `warning`, `info`, `disabled`, `night`, `marcom`, `party` — installed as CSS
custom properties rather than hex values in JavaScript.

That difference is what makes a theme builder possible: override `--n55-brand` on the
page and every component follows, with no rebuild and no component aware it happened.
Text uses `--n55-<name>-ink`, computed so a custom palette stays readable, and
`--n55-<name>-legible` names whichever shade reaches WCAG AA.

Light and dark resolve per instance through `color-scheme`, with no JavaScript and no
listener.

## Using it with Claude Code

A companion skill teaches Claude to use these components correctly:

```
/plugin marketplace add Mach-Five-Group/machvive-neodigm55-ux
/plugin install machvive-neodigm55@machvive-neodigm55
```

It ships from the repository rather than inside the npm package, because Claude Code
does not scan `node_modules` — a bundled skill would reach every consumer and be
discovered by none.

## Coming from the original library?

The original is still here, and still works:

- [Neodigm 55](https://thescottkrause.com/emerging_tech/neodigm55_ux_library/) — the library and its story
- [Declarative Attributes API](https://github.com/arcanus55/neodigm55/wiki/Neodigm-55-Declarative-Attributes-API) and the [Cheat Sheet](https://github.com/arcanus55/neodigm55/wiki/Cheat-Sheet) — **the original's API**, for the IIFE build
- [Marketing Dashboard demo](https://arcanus55.github.io/neodigm55/demo/neodigm55_demo_martech_dashboard.html) · [Pet Supplies eCommerce SPA](https://arcanus55.github.io/neodigm55/demo/neodigm55_demo_ecom_spa.html)
- [CodePen](https://codepen.io/neodigm24/pen/oNGqzyO)

**The declarative spirit carried over.** `data-n55-toast`, `data-n55-tulip`,
`data-n55-sodapop-id`, the Poptart triggers and `data-n55-typeon-click`/`-hover` all work as they did (the typeon triggers need one `<neodigm-conductor>` on the page) — add a tag to
your HTML, no JavaScript required.

What changed, and why, is documented per component in the README. The short version:
the components render their own markup instead of requiring it on the page, styling
is scoped to a shadow root instead of global classes, the callbacks became cancelable
events, and several long-standing defects were fixed rather than carried across.

`mvvLegit` is now `<neodigm-legit>`; [[Auth Flow|Auth-Flow]] ends with a table from
each old call to its replacement.

---

<p align="center">
  <a target="_blank" href="https://thescottkrause.com/emerging_tech/neodigm55_ux_library/">
    <img src="https://neodigm.github.io/brand_logo_graphic_design/fantastic/discerning/25.webp" title="Infographics, UX, PWA, Typescript, Svelte, ThreeJS, Vue, and WASM" alt="TypeScript ⚡ WASM ✨ Svelte">
  </a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@machfivetechchicago/machvive-neodigm55-ux">npm</a> ·
  <a href="https://npmx.dev/~machfivetech">All MachFiveTech packages</a> ·
  <a href="https://github.com/Mach-Five-Group/machvive-neodigm55-ux">Repository</a> ·
  Apache-2.0 © MachFiveTech Chicago
</p>
