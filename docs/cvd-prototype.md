# CVD Prototype (Advanced Order Flow) V1.0

**Marketplace:** [CVD Prototype (Advanced Order Flow) V1.0](https://my.deepcharts.com/checkout/marketplace/package/788) (`immortaltrades`, Free for the community)  
**SDK Reference:** [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)

## Overview

**CVD Prototype (Advanced Order Flow) V1.0** spots institutional exhaustion and absorption directly on your price chart without cluttering your scale. It tracks Cumulative Volume Delta (CVD) swings to flag regular exhaustion and hidden absorption divergences, scores setups (`[A+]`, `[A]`), and plots horizontal Absorption Defense Rays that invalidate when broken.

## Key Capabilities

- **Pure Price-Chart Overlay & Optional Subchart:**
  - Runs on `PriceChart` or `CvdSubchart` without distorting the main price axis.
  - Uses lightweight close-bar execution for minimal runtime overhead.
- **Divergence Detection (`DivergenceType`):**
  - `BearishExhaustion` — Regular Bearish (Price HH, CVD LH)
  - `BearishAbsorption` — Hidden Bearish (Price LH/EH, CVD HH)
  - `BullishExhaustion` — Regular Bullish (Price LL, CVD HL)
  - `BullishAbsorption` — Hidden Bullish (Price HL/EL, CVD LL)
- **Setup Quality Scoring (`[A+]`, `[A]`, `B`):**
  - Scores setups using delta strength, wick rejection, volume expansion, and COT extreme trapped traders (`⚡TRAP`), with configurable filtering (`ShowAll`, `Only_A_and_APlus`, `Only_APlus`).
- **Absorption Defense Rays & Alerts:**
  - Plots horizontal Absorption Defense Rays that invalidate when broken, plus customizable labels, colors, and live popup/sound alerts.
