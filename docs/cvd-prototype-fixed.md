# CVD Prototype Fixed

**Tags:** `CVD`, `Prototype`, `Absorption`, `Exhaustion`, `Trapped Traders`, `A+ Setup`, `Order Flow`  
**Marketplace:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)  
**SDK Reference:** [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)

## Overview

**CVD Prototype Fixed** is a high-speed institutional order-flow and Cumulative Volume Delta (CVD) divergence indicator for Volumetrica Deepchart. It combines price-vs-CVD divergence detection, Commitment of Traders (COT) extreme delta trapped-trader identification, multi-factor setup scoring, and absorption defense rays.

## Key Capabilities

- **Flexible Panel Modes (`TargetPanelEnum`):**
  - `PriceChart` — High-speed price-chart overlay with zero per-tick overhead (`OnTick` disabled when not plotting live subchart CVD).
  - `CvdSubchart` — Dedicated protected CVD subchart mode.
  - `Both` — Combined price-chart signals and live CVD subchart plotting.
- **Session-Isolated CVD & Non-Repainting Pivots:**
  - Tracks CVD within isolated trading sessions and identifies asymmetric, non-repainting swing pivots.
- **COT Extreme Delta Trapped Traders (`CotPolarityEnum`):**
  - Configurable polarity modes:
    - `StandardExtreme` (`CotLow <= -Min` / `CotHigh >= +Min`)
    - `DeepStatsReverse` (`CotHigh <= -Min` / `CotLow >= +Min`)
    - `EitherExtremeAbs` (`|COT| >= Min`)
- **Multi-Factor Setup Quality Scoring Engine:**
  - Classifies setups into `A+`, `A`, and `B` tiers with built-in cooldown and zone deduplication to filter noisy signals.
- **Institutional Absorption Defense Rays (`DefenseBreakModeEnum`):**
  - Projects defense rays from absorption zones with retroactive and live invalidation modes (`BarClose` or `WickHighLow`).
