# 🎨 UI Polish Steroid

**Interfaces that look designed, not defaulted.**

Built for builders shipping web interfaces with AI help: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Screen board** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![UI Polish Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Contrast ratio guide: Text luminance = 0.05, Background luminance = 0.85 → **9.00 ratio**
- Spacing scale step: Base px = 8, Step multiplier = 3 → **24.00 px**
- Type scale heading: Body px = 16, Scale ratio = 1.333 → **37.90 px**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/ui-polish-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Screen board board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Contrast ratio guide** (ratio)
- **Spacing scale step** (px)
- **Type scale heading** (px)
- **Touch target area** (px²)
- **Grid columns fit** (columns)
- **Card padding** (px)
- **Hero height share** (%)
- **Icon size ratio** (ratio)
- **Colour shades needed** (shades)
- **Mobile font floor** (px)
- **Whitespace share** (%)
- **Polish checklist score** (%)

## Honest limits

- Contrast and spacing maths help; always check with real users and devices.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
