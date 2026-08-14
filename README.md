# Bäckerei Sonntag: Sales Forecasting

Interactive forecasting application for MSBX 5415 Mini-Project 3.

Daily demand for bakery item 1032943 across 10 stores. Two models are compared on 2017,
a year neither model saw during fitting:

- **Management's current promotion-only model**: sales regressed on promotion alone.
- **Recommended model**: `log(sales) ~ promotion + day of week + store type + bad weather`,
  fitted on 2013 to 2016.

On the 3,650 held-out store-days of 2017 the recommended model cuts RMSE from 79.3 to 44.3
(44% lower) and MAE from 61.2 to 32.6 (47% lower).

`index.html` is fully self-contained. No server, no build step, no internet connection required.
