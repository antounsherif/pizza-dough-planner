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

## Structure
- Four tabs: My Kitchen (K, `pdKitchen`; owns oven choice via default oven), Dough Plan (S, `pdPlan`; no oven picker, Kitchen today = Summer/Winter/Proofing box only), Bake Day (ticks `pdDone`, timers `pdTimers`), Tips & Log (💡; view id `journal`; oven bake tips + bake log `pdLog`).
- Keep Bake Day free of extra sections; anything that isn't the current step goes in Tips & Log.
- Don't put a `data-v` attribute on body/containers: `[data-v]` is the tab-switch click selector.
