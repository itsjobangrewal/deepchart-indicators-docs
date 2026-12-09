# CVD Prototype (Advanced Order Flow) — v1

**Tags:** `CVD`, `Prototype`, `Absorption`, `Exhaustion`, `Trapped Traders`, `A+ Setup`, `Order Flow`  
**Marketplace:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)  
**SDK Reference:** [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)

## Overview

**CVD Prototype (Advanced Order Flow)** is the initial pure-overlay institutional order-flow and Cumulative Volume Delta (CVD) divergence indicator for Volumetrica Deepchart, designed for zero price-scale distortion.

## Key Capabilities

- **Panel Modes (`TargetPanelEnum`):**
  - `PriceChart` — Operates directly on the main price chart.
  - `CvdSubchart` — Operates on the dedicated CVD subchart.
- **Divergence Classification (`DivergenceType`):**
  - `BearishExhaustion` — Regular Bearish (Price HH, CVD LH)
  - `BearishAbsorption` — Hidden Bearish (Price LH/EH, CVD HH)
  - `BullishExhaustion` — Regular Bullish (Price LL, CVD HL)
  - `BullishAbsorption` — Hidden Bullish (Price HL/EL, CVD LL)
- **COT Extreme Delta & Trapped Traders Detection:**
  - Identifies trapped-trader extremes at key price/CVD swing points.
- **Setup Quality Scoring Engine (`QualityGrade` / `QualityFilterEnum`):**
  - Grades setups as `APlus` (`A+`), `A`, or `B`, with configurable filtering (`ShowAll`, `Only_A_and_APlus`, `Only_APlus`).
- **Institutional Absorption Defense Rays:**
  - Projects absorption defense levels from qualifying order-flow zones.
