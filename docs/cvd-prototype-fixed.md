# CVD Prototype (Multi-Swing & Subchart Edition) V2.0

**Marketplace:** [CVD Prototype (Multi-Swing & Subchart Edition) V2.0](https://my.deepcharts.com/checkout/marketplace/package/814) (`immortaltrades`, Free for the community)  
**SDK Reference:** [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)

## Overview

**CVD Prototype (Multi-Swing & Subchart Edition) V2.0** (internally `CVD Prototype Fixed`) is built for active order-flow traders who want full control over signal precision and multi-pane plotting. It scans up to 32 recent swing pivots within each isolated trading session and supports plotting on the Price Chart, protected CVD Subchart (with optional live CVD line), or Both.

## Key Capabilities

- **Multi-Pane Plotting (`TargetPanelEnum`):**
  - `PriceChart` — Zero per-tick overhead (`OnTick` disabled unless plotting live subchart CVD).
  - `CvdSubchart` — Protected CVD subchart mode with optional live CVD line.
  - `Both` — Simultaneous price-chart signals and live CVD subchart plotting.
- **Multi-Swing Session-Isolated Scanning:**
  - Scans up to 32 recent asymmetric, non-repainting swing pivots within each isolated trading session.
- **Setup Scoring & Intrabar Delta-Rejection:**
  - Scores `[A+]` / `[A]` / `B` setups with COT Trapped Traders (`⚡TRAP`), intrabar delta-rejection checks, signal cooldowns, and active-zone deduplication.
- **Configurable COT Polarity (`CotPolarityEnum`):**
  - `StandardExtreme` (`CotLow <= -Min` / `CotHigh >= +Min`)
  - `DeepStatsReverse` (`CotHigh <= -Min` / `CotLow >= +Min`)
  - `EitherExtremeAbs` (`|COT| >= Min`)
- **Defense-Ray Invalidation (`DefenseBreakModeEnum`) & Live Alerts:**
  - Retroactive and live absorption defense-ray invalidation via `BarClose` or `WickHighLow`, plus live alerts.
