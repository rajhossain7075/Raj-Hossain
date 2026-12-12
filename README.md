# Ad Metrics Calculator

A free, single-page calculator that tells you whether a Meta Ads campaign makes money. Enter spend, revenue, impressions, clicks, purchases and profit margin to get CTR, CPC, CPM, conversion rate, CPA, ROAS, break-even ROAS and profit after ads.

**Live tool:** https://rajhossain7075.github.io/Raj-Hossain/

## Free JSON API

All formulas are available as static JSON:

```
https://rajhossain7075.github.io/Raj-Hossain/formulas.json
```

```js
const res = await fetch("https://rajhossain7075.github.io/Raj-Hossain/formulas.json");
const { metrics } = await res.json();
```

Each metric has an `id`, `name`, `formula`, `unit`, `meaning` and a worked `example`.

## Run it yourself

No build step. Open `index.html` in a browser.

## Contribute

Ideas welcome: more metrics (frequency, LTV), more currencies, Bangla translation. Open an issue or a pull request.
