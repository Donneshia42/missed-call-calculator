# Missed Call Money Calculator

Free lead magnet for **Donneshia Legacy AI** — a single static page that shows local business owners how much missed calls may be costing them.

**Live URL:** https://donneshia42.github.io/missed-call-calculator/

## Formula

Dollars lost per month =

`missed calls per week × 4.33 × (close rate ÷ 100) × average job value`

Dollars lost per year = monthly × 12

`4.33` is average weeks per month (`52 ÷ 12`). Defaults: 10 missed calls/week, $250 average job, 30% close rate.

This is an estimate, not a guarantee of results.

## CTA links

Both buttons are set in one `CTA` constant near the top of `index.html` (in the `<head>`):

- `CTA.trialUrl` — https://donneshia42.github.io/missed-call-text-back/#contact
- `CTA.bookUrl` — https://donneshia42.github.io/missed-call-text-back/#contact

Those URLs open the request form on the Donneshia Legacy AI sales page (`#contact` section, which wraps `form#trial-form`).

## Hosting

GitHub Pages, `main` branch, root. No build step, no paid services, no tracking scripts.
