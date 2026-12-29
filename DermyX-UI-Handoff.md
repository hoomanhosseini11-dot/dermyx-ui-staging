# DermyX UI handoff (base file: DermyX-R12_8.html)

## Task
Polish the **visual design only**. Do not change features, logic, data, routes or texts
unless listed here. Ask before removing anything. Save the result as `DermyX-R12_9.html`
and report what you changed.

## What DermyX is
A Persian-first (RTL) skincare platform, also in English. Mobile first (about 390px wide,
Android). It is a demo: one self-contained HTML file, no backend yet.

## File structure
- Main shell: identity module (`XBId`), login wiring, partner pages (`#shell`).
- `<script type="application/json" id="...">` blocks each hold a whole HTML page as one
  JSON string: `xb-login-document` (intro, login, sign-up, reset, code, new password) and
  `xb-panel-user`, `xb-panel-admin`, `xb-panel-center`, `xb-panel-doctor`,
  `xb-panel-marketer`.
- To edit one: parse the JSON, edit the HTML, serialize again, and write every `</` as `<\/`.
  Never hand-edit the escaped string.
- `<style id="dx-coop">` styles the partner pages. `<script id="xb-mem">` keeps the app
  working in viewers that block storage.
- The images and video are base64 inside the file. Do not re-encode or drop them.

## Design language (from the approved login screen)
- Warm cream `#f8f4ee`, ink `#0a0f1d`, sage button `#8aad94`, link `#14556e`,
  blush/pink waves in the header.
- Neumorphic fields and buttons (inset highlights, soft outer shadow, pill shape).
- Fonts: Playfair Display for English headings, Inter for English body, a clean Persian
  font with fallbacks (Vazirmatn).
- Black cat mascot with a tilted head; its eyes blink on a -27deg axis.

## Where to improve
1. The user home is black while intro, login and partner pages are warm cream. Propose one
   consistent light theme (and a matching dark one) and show it before applying it everywhere.
2. Spacing, type sizes, card radius and icon style differ between panels. Unify them.
3. The "DermyX" title in the language/country popup is nearly invisible.
4. Old inner pages (maroon accent) look unlike the new screens. Align colors and buttons.

## Must keep
- Home header: menu on the right, DERMYX centered, favorites + notifications + profile on
  the left. Bottom navigation centered and fully on screen.
- Home: expandable health/cycle card (signed-in users only) and the interactions tile.
- Login: password, one-time code, forgot password, sign up, guest, partner with us.
- Cat animations, intro video, compact layout while the keyboard is open.
- Login iframe talks to the shell by `postMessage`; keep element ids, `name` and `data-*`
  attributes, and the sandbox settings.
- No new external libraries or network requests.

## Test before delivering
- Demo code `12345`. Accounts: `sa_demo`, `ra_demo`, `user_demo`, `mk_demo`, `dr_demo`,
  `ct_demo`, `multi_demo` (no passwords set; use the one-time code).
- Check: sign up, password login, code login, password reset, guest, partner page and back,
  each role's panel, 360px and 390px widths.
- Also open it inside an iframe with `sandbox="allow-scripts allow-forms"`: the guest and
  signed-in panels must not be blank.

## Known, not part of this task
- Console error `prods is not defined` (older than the recent changes; report, don't guess).
- No real database, SMS, Apple/Google sign-in or Terms text yet. Demo accounts must be
  removed before release.
