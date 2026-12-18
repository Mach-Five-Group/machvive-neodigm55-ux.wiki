# Auth flow: `<neodigm-legit>`

`<neodigm-legit>` runs the self-serve sign-in flow of a single-page app: splash, sign
up, verify, sign in, forgot password, home. It is the original library's `mvvLegit`,
as a web component.

It draws nothing. It keeps track of whether the visitor is signed in, decides which
page they should be on, and tells you which pages they may visit. **Your router does
the navigating.** Navigo is used below; any router works.

The routes are built in, so every SaaS app gets the same flow without designing it
again. An app maps each route to a page, and that is all.

```html
<neodigm-legit base="https://api.example.com"></neodigm-legit>

<script type="module">
  import '@machfivetechchicago/machvive-neodigm55-ux/legit';
  import Navigo from 'navigo';

  const router = new Navigo('/', { hash: true });
  const legit = document.querySelector('neodigm-legit');

  // 1. Let it navigate.
  legit.addEventListener('neodigm-legit-navigate', (e) => router.navigate(e.detail.path));

  // 2. Let it guard.
  router.hooks({ before: (done, match) => done(legit.isRouteAllowed(match.url)) });

  router
    .on('splash', showSplash)
    .on('signin', showSignin)
    .on('home', showHome)
    // …one handler per route below
    .resolve();
</script>
```

Then, when your sign-in form's request succeeds:

```js
legit.doSignin(response.accessToken);   // signed in, saved, and on to home
```

---

## The routes

Eleven, fixed. Each route has a **token** (`verf_link_route`) and a **path**
(`verf-link`): drop `_route` and turn `_` into `-`. Anywhere a route is taken, either
spelling works, with or without a leading `/` or `#/`.

| Path | Token | Who may visit |
| --- | --- | --- |
| `splash` | `splash_route` | everyone |
| `error` | `error_route` | everyone |
| `offline` | `offline_route` | everyone |
| `signin` | `signin_route` | UNAUTH, UNVERF, FORGOT |
| `signup` | `signup_route` | UNAUTH |
| `forgot` | `forgot_route` | UNAUTH |
| `verf-link` | `verf_link_route` | UNAUTH, UNVERF, UNKYC |
| `home` | `home_route` | AUTH |
| `resethash` | `resethash_route` | AUTH |
| `signout` | `signout_route` | AUTH |
| `resetforgot` | `resetforgot_route` | FORGOT |

The root path, `''` or `/`, is splash.

**A route not in the table is allowed.** The table guards the auth flow, not your
whole app. For your own pages that need a signed-in user, check them as `home`:

```js
router.hooks({
  before: (done, match) => done(legit.isRouteAllowed(isAppPage(match.url) ? 'home' : match.url))
});
```

**The guard only decides what to show.** Anyone can change what runs in their
browser. Your API must still refuse requests without a valid token.

## The states

| Name | Code | Meaning |
| --- | --- | --- |
| `UNKNOWN` | 0 | Not decided yet: the first moment after the page loads |
| `UNAUTH` | 1 | Not signed in |
| `UNVERF` | 2 | Signed up, email not verified |
| `UNKYC` | 3 | Verified, identity checks incomplete |
| `AUTH` | 4 | Signed in |
| `FORGOT` | 5 | Resetting a forgotten password |

`legit.state` is the code and `legit.stateName` the name. The element's `state`
attribute carries the name too, so CSS can follow it:

```css
body:has(neodigm-legit[state="AUTH"]) .signin-link { display: none; }
```

---

## The element

| Attribute | Meaning |
| --- | --- |
| `base` | Your API's address. Requests there carry the bearer token. Without it, none does, and it says so in the console |
| `splash-delay` | How long to show splash before landing, in ms. Default 3200 |
| `stay-on-splash` | A visitor with no session stays on splash instead of going to sign-in |
| `storage-key` | Where the session is saved in `localStorage`. Default `mvv` |

| Method | What it does |
| --- | --- |
| `doSignin(token)` | Signed in (AUTH), the token saved, on to `home` |
| `doSignout()` | Signed out (UNAUTH), the session removed, on to `splash` |
| `doUNVERF()` | After sign-up: on to `verf-link` |
| `isRouteAllowed(route)` | Whether the visitor may visit a route right now |

`doUNVERF()` sets **UNAUTH, not UNVERF**. That is deliberate: if the visitor reloads
before verifying, they land on sign-in.

| Event | `detail` |
| --- | --- |
| `neodigm-legit-navigate` | `{ token, path }`. Cancelable |
| `neodigm-legit-state` | `{ state, name }`, every time the state is set |

### Keeping a visitor where they are

The navigate event is cancelable. An invite link, for example, lands an UNAUTH
visitor on a set-password page, and the element would otherwise send them to sign-in:

```js
legit.addEventListener('neodigm-legit-navigate', (e) => {
  const onInvite = location.hash.startsWith('#/accept-invite');
  if (onInvite && (e.detail.path === 'splash' || e.detail.path === 'signin')) e.preventDefault();
});
```

---

## What happens when the page loads

A moment after the element connects (so listeners added after the import are
ready), it:

1. sets UNKNOWN and navigates to `splash`;
2. reads the saved session and restores its state;
3. after `splash-delay`, navigates to where that state belongs:

| Saved state | Lands on |
| --- | --- |
| AUTH | `home` |
| UNVERF or UNKYC | `resethash` |
| FORGOT | `resetforgot` |
| UNAUTH | `signin` |
| no session | `signin`, after setting UNAUTH (`splash` with `stay-on-splash`) |

A `?route=` in the page's address (`?route=signup`) replaces `signin` as the landing,
for a visitor who is not signed in. It never overrides a signed-in session.

If `doSignin` or another method runs during the splash, the landing is cancelled: the
method wins.

---

## Requests to your API

While the element is on the page, every `fetch` to `base` gets:

| Header | Value |
| --- | --- |
| `Authorization` | `Bearer <token>`, when signed in |
| `machvive` | `Neodigm` |
| `x-m5t-brand` | the value of `localStorage.mvvBrand`, when set |

Your own code calls `fetch` as normal and never handles the token. A `Request` or
`URL` object works as well as a string, and headers you set yourself are kept.

**Only your API gets the token.** A request counts as going to `base` when it has the
same origin (scheme, host and port) and, if `base` has a path, sits under it. A URL
that merely mentions your API, such as `https://elsewhere/?next=https://api.example.com`,
gets nothing.

**A 401 or 403 from your API while signed in signs the visitor out**, to `splash`. The
server is the one that knows a token has expired.

Removing the element from the page puts `fetch` back as it was.

---

## Two mistakes that cost a long debugging session

**1. Navigating twice.** The `do*` methods already navigate. If your sign-up handler
*also* goes to `verf-link` after `doUNVERF()`, or your own guards redirect as well as
the navigate event, the two fight. You see flicker, or a `verf-link ↔ signup` loop
that locks the tab. Let the element decide, and keep your handlers to showing pages.

**2. A pubsub command topic that is a prefix of an event.** `pubsub-js` delivers
hierarchically: publishing `AUTH.SIGNUP.SUCCESS` also notifies subscribers of
`AUTH.SIGNUP`. If `AUTH.SIGNUP` means "go to the sign-up page", every success event
sends the visitor back. Name commands as leaves (`AUTH.SIGNUP.GO`), never as a
parent of an event. It looks like a routing bug; it is not.

---

## Without a page

The rules are also exported from `/conductor`, which has no DOM, so a server, a test
or a build step can check against the same table:

```js
import { LEGIT_STATES, LEGIT_ROUTES, isRouteAllowed, routeToken, routePath }
  from '@machfivetechchicago/machvive-neodigm55-ux/conductor';

isRouteAllowed('home', LEGIT_STATES.AUTH);   // true
routePath('verf_link_route');                // 'verf-link'
```

---

## Coming from `mvvLegit`

| `mvvLegit` | `<neodigm-legit>` |
| --- | --- |
| `mvvLegit.setNavConroller(fn)` | listen for `neodigm-legit-navigate`; `fn(token)` becomes `e.detail.token` |
| `mvvLegit.setOnState(fn)` | listen for `neodigm-legit-state`; the state is `e.detail.state` |
| `mvvLegit.init({ BASE })` | the `base` attribute. It starts on its own |
| `neodigmOptCustom.MVV_SPLASH_DELAY` | `splash-delay` |
| `neodigmOptCustom.MVV_SPLASH_2_SIGNIN: false` | `stay-on-splash` |
| `doSignin`, `doSignout`, `doUNVERF`, `isRouteAllowed` | the same, as methods on the element |
| your token ↔ path conversion | `e.detail.path`, and `isRouteAllowed` takes paths |
| `getConf()`, `showTJO()` | gone |

- **Everyone signs in once after the switch.** The session is now plain JSON;
  sessions saved by the original, which were compressed, are not read.
- **The token goes only to your API's origin.** The original attached it to any URL
  containing `BASE`.
- **`fetch(new Request(…))` and `fetch(new URL(…))` work.** The original threw on
  both, which failed every fetch on the page.
- **A sign-in during the splash stays signed in.** The original's landing overwrote
  it.
- **No Carousel needed.** The original's first use drove `neodigmCarousel`; any router
  works now.

See also: [[Home]] · the [README](https://github.com/Mach-Five-Group/machvive-neodigm55-ux#the-auth-flow-neodigm-legit)
