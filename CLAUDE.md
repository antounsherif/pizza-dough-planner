# Pizzeria da Antoun — notes for Claude

Single-file iPhone home-screen web app (`index.html`), served by GitHub Pages from `main`.
Owner: Sherif. Pushing to `main` publishes it.

## Every release (required)
1. Bump `APP_VERSION` in `index.html` and `VERSION` in `sw.js` to the same new value (2.0 → 2.1 …; sw.js uses 'v' + it, e.g. `v2.1`).
2. Add an entry at the TOP of `RELEASES` in `index.html`: `{v, date:'D Mon YYYY', title, notes:[[emoji,'one short line'], …]}`.
   Keep it short and friendly; no paragraphs. This drives the "What's new" splash shown once after updating.
3. Test with Playwright (Chrome at /usr/bin/google-chrome, 390×844 touch viewport), then commit and push.

## Style rules from Sherif
- No explanatory paragraphs or hint text; the UI should be self-explanatory.
- Bake Day must fit one iPhone screen without scrolling (step card above the bottom tab bar).
- No permanent bars cluttering the screen.
- Bake Day (iPhone): prev/next arrows and the See all steps / Add to Calendar / ↺ row are pinned just above the bottom menu and must never move between steps (fixed, using --tabH). Keep that button row on one line.
- What's new lists every release newest first: unseen versions expanded at the top, older ones collapsed (<details>).
- Add to Calendar exports only the 'Take the dough out' step (k:'tp', cold method); the button is hidden otherwise.
- Any tip that fits a particular step goes on that step as `tip:` (💡 toggle on the card), not in a general list. Tips & Log shows the oven quick reference plus every step tip.
- Work on `main` only; don't leave changes on side branches.

## Structure
- Four tabs: My Kitchen (K, `pdKitchen`; owns oven choice via default oven), Dough Plan (S, `pdPlan`; no oven picker, Kitchen today = Summer/Winter/Proofing box only), Bake Day (ticks `pdDone`, timers `pdTimers`), Tips & Log (💡; view id `journal`; oven bake tips + bake log `pdLog`).
- Keep Bake Day free of extra sections; anything that isn't the current step goes in Tips & Log.
- iOS gap fix: `html` height is `calc(100% + env(safe-area-inset-top))`; without it the bottom menu floats one status-bar height above the bottom.
- App shell: `html` never scrolls, `body` is the scroller (stops iOS shifting the fixed bottom menu). Scroll with `document.body.scrollTo`, not `window.scrollTo`.
- Temperatures: compute and write text in °C only; `cF()` + a MutationObserver convert displayed text to °F when K.unit==='F' (copy text and .ics go through cF too).
- Small changes (a tip, wording, a quiet bug fix) don't need a version bump unless Sherif asks.
- Don't put a `data-v` attribute on body/containers: `[data-v]` is the tab-switch click selector.
