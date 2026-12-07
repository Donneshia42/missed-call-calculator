# Missed Call Money Calculator

Free lead magnet for **Donneshia Legacy AI** — a single static page that shows local business owners how much missed calls may be costing them.

**Live URL:** https://donneshia42.github.io/missed-call-calculator/

## Formula

Dollars lost per month =

`missed calls per week × 4.33 × (close rate ÷ 100) × average job value`

Dollars lost per year = monthly × 12

`4.33` is average weeks per month (`52 ÷ 12`). Defaults: 10 missed calls/week, $250 average job, 30% close rate.

This is an estimate, not a guarantee of results.

## CTA placeholders

The trial and booking links are **placeholders**. Both live in one `CTA` constant near the top of `index.html` (in the `<head>`):

- `CTA.trialUrl` — currently a `mailto:` placeholder
- `CTA.bookUrl` — currently `#book`

Swap those two values for GoHighLevel calendar or form URLs when they are ready. Do not leave the placeholders in place once real links exist.

## Hosting

GitHub Pages, `main` branch, root. No build step, no paid services, no tracking scripts.
