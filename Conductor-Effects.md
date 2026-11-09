# Conductor effects: shake, count, type, notify

Neodigm 55 can shake an element, count a number up or down, type text on and off, and
show a system notification. These are the original library's `neodigmUtils` effects,
rebuilt.

You can use them two ways:

- **From markup**, with trigger attributes and one `<neodigm-conductor>` element on the
  page. No JavaScript.
- **From JavaScript**, as functions on the `/conductor` subpath.

```html
<script type="module">
  import '@machfivetechchicago/machvive-neodigm55-ux/conductor-element';
</script>

<neodigm-conductor></neodigm-conductor>

<button data-n55-shake="#logo">Shake the logo</button>
<button data-n55-typeon-click='{"q1st": "#tagline", "msg": "Fast|Small|Yours", "mode": "LOOP"}'>Type</button>
<button data-n55-notify="Your export is ready" data-n55-notify-title="Exports">Notify me</button>
```

---

## The `<neodigm-conductor>` element

The element draws nothing and holds no logic of its own. While it is on the page, the
trigger attributes below work; take it off the page and they stop. Put it anywhere,
once. A second one does no harm.

Its methods are the same functions as the JavaScript API, so a page that already has
the element can call `document.querySelector('neodigm-conductor').shake('#logo')`.

> **The most common mistake:** writing the trigger attributes without the element.
> Importing the package does not wire them. Clicks do nothing, and nothing is logged.

### Trigger attributes

| Attribute | On click (or hover) it… |
| --- | --- |
| `data-n55-shake="#a, .b"` | shakes every element the selector matches |
| `data-n55-shake` (empty) | shakes the trigger itself |
| `data-n55-typeon-click='{…}'` | types a message (JSON below) |
| `data-n55-typeon-hover='{…}'` | the same, on hover **or keyboard focus** |
| `data-n55-notify="message"` | shows a system notification |
| `data-n55-notify-title` | the notification's title (default: the date and time) |
| `data-n55-notify-icon` | the notification's icon URL (default: none) |

A trigger themed `data-n55-theme="disabled"` does nothing, as everywhere in Neodigm.
Triggers inside another component's shadow root work too.

The typeOn attributes take the original library's JSON unchanged:

| Key | Meaning |
| --- | --- |
| `msg` | The text. `\|` separates phrases |
| `q1st` | Selector for the element to type into. Without it, the trigger itself |
| `uniqueDelay` | ms per letter (default 80) |
| `mode` | `once` (default), `LOOP`, `RANDOM` or `OFF`, in any case |
| `hold` | ms a finished phrase stays before it is erased (default 1500). New |

A value that is not JSON is the message itself: `data-n55-typeon-hover="Hello"` types
"Hello" into the trigger.

Hover does not restart text that is still typing, so moving the pointer across the
trigger's children does not start it over and over.

---

## The JavaScript API

```js
import { shake, countTo, typeOn, typeOff, notify }
  from '@machfivetechchicago/machvive-neodigm55-ux/conductor';
```

Every effect returns a promise, so you can wait for it to finish. A `target` is a
selector, an element, or a list of elements.

### `shake(target)`

```js
await shake('#logo');           // resolves with how many elements shook
```

Four 0.2-second shakes, the original's keyframes. Every match shakes. A second shake on
the same element restarts it rather than stacking.

The element shakes **from where it stands**. The original replaced the element's own
`transform` while it shook, so anything positioned with one (a centred logo, say)
jumped 31px for the length of the shake. That no longer happens.

An inline element, such as a link in a sentence, cannot be transformed. Give it
`display: inline-block` and it shakes.

### `countTo(target, value, options)`

```js
await countTo('#spend', 4609, { format: new Intl.NumberFormat().format });
```

| Option | Default | Meaning |
| --- | --- | --- |
| `steps` | `16` | How many steps to take |
| `interval` | `116` | ms between steps |
| `format` | `String` | Writes each number: use it for thousands separators, currency, units |

It counts from whatever number the element shows, in whole-number steps, and lands on
`value` exactly. A second count on the same element takes over from wherever the first
had reached. It reads its own numbers back, never the formatted text, so `format` can
write anything.

The original moved a fixed `round(difference ÷ 16)` per step and snapped at the end:
a difference under 8 stood still and then jumped. Every step here is a true sixteenth.

### `typeOn(target, message, options)` and `typeOff(target, options)`

```js
await typeOn('#tagline', 'Fast|Small|Yours', { mode: 'loop', delay: 80, hold: 1500 });
await typeOff('#tagline');
```

| Option | Default | Meaning |
| --- | --- | --- |
| `mode` | `once` | `once`: every phrase in turn, the last stays. `loop`: forever. `random`: one phrase, at random. `off`: erase |
| `delay` | `80` | ms per letter. Erasing runs four times as fast |
| `hold` | `1500` | ms a finished phrase stays before it is erased |

Unlike shake and countTo, these act on the **first** match only, as the original's
`q1st` did. Anything already in the element is erased first. Each phrase is typed,
held, erased, and the next one typed.

`typeOn` resolves `true` when it finishes and `false` if something stopped it: another
`typeOn` or `typeOff` on the same element, or the element leaving the page. A `loop`
only ever resolves `false`.

**Styling each phrase.** The element's `data-n55-typeon` attribute is the index of the
phrase showing, starting at 0:

```css
#tagline[data-n55-typeon="1"] { color: var(--n55-danger-legible); }
```

**Keep its height.** An element collapses when its text is erased. Give it a
`min-block-size`. The original fixed the element's `height` inline instead, and the
pinned height outlived the text it was measured for.

**Screen readers hear each phrase once, whole.** Text typed a letter at a time is read
out letter by letter, or not at all. While typing, the element holds the phrase in a
visually hidden span and the letters in an `aria-hidden` one. When it finishes, it is
plain text again.

### `notify(message, options)`

```js
button.addEventListener('click', async () => {
  const result = await notify('Your export is ready', { title: 'Exports', icon: '/icon.png' });
});
```

Shows a system notification, outside the page. If the visitor has never been asked, it
asks first. Browsers only ask in response to a click or a key press, so call it from
one. The `data-n55-notify` trigger always does.

It resolves with what happened:

| Result | Meaning |
| --- | --- |
| `'shown'` | It was shown |
| `'denied'` | The visitor has blocked notifications. It will not ask again |
| `'default'` | The visitor closed the prompt without answering |
| `'unsupported'` | No Notification API, or one that only notifies from a service worker (Chrome on Android) |

Any other option, such as `tag` or `silent`, is passed to the browser's
Notification. There is no default icon: the original loaded a GitHub avatar for every
notification that did not name one.

---

## Reduced motion

Every effect asks the motion gate first: the visitor's `prefers-reduced-motion`
setting, or the page's own `setMotionAllowed()`. Suppressed motion still gives the
same information, without the movement:

| Effect | Under reduced motion |
| --- | --- |
| shake | does nothing; it has no end state |
| countTo | shows the final number at once |
| typeOn | shows the phrase that would end up showing, whole. A loop shows its first phrase and does not cycle |
| typeOff | empties at once |
| notify | unchanged; it is not motion |

---

## Coming from the original

| Original | Here |
| --- | --- |
| `neodigmUtils.shake(q)` | `shake(q)`, or `data-n55-shake="q"` |
| `neodigmUtils.countTo(q, n, t)` | `countTo(q, n, { interval: t })` |
| `neodigmUtils.typeOn({q1st, msg, uniqueDelay, mode})` | `typeOn(q1st, msg, { delay: uniqueDelay, mode })` |
| `data-n55-typeon-click` / `-hover` JSON | unchanged; add `<neodigm-conductor>` to the page |
| `neodigmUtils.messageNotification(msg, icon, title)` | `notify(msg, { icon, title })` |

- The `shake__an` class and its global CSS are gone. If your own CSS used it, use
  `shake()` instead.
- Shake no longer vibrates the device or plays a sound. Neither is wired by default.
- The other utils are not ported, because the platform now covers each:
  `isMobile` (a media query), `genHash`, `capFirst`, `prettyTime`
  (`Intl.DateTimeFormat`), `isJSON`, `data2prop` (`dataset`), `fAsyncJS` and
  `fAsyncCSS` (`import()` and `<link>`).

See also: [[Home]] · the [README](https://github.com/Mach-Five-Group/machvive-neodigm55-ux#the-conductor-element-shake-count-type-notify)
