# Deepchart Indicators — Documentation

Public architecture and feature documentation for two custom institutional order-flow and market-structure indicators built for **Volumetrica Deepchart**.

> **Note:** This repository contains **documentation and architecture notes only**. Proprietary indicator source code (`.cs`) and compiled assemblies (`.dll`) are not published here.
>
> - **Marketplace:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)
> - **SDK / API Reference:** [VolumetricaTrading/deepchart-indicators-api](https://github.com/VolumetricaTrading/deepchart-indicators-api)

---

## Indicators

| Indicator | Category | Summary | Documentation |
| :--- | :--- | :--- | :--- |
| **CVD Prototype Fixed** | Order Flow / Divergence | Price-chart & subchart CVD divergence with COT Extreme Delta trapped traders, A+/A/B setup scoring, and absorption defense rays. | [docs/cvd-prototype-fixed.md](./docs/cvd-prototype-fixed.md) |
| **HTF Power of Three (PO3)** | Market Structure / HTF | Pure-overlay higher-timeframe AMD (Accumulation, Manipulation, Distribution) synthetic candle projection, OHLC liquidity levels, and realtime countdown HUD. | [docs/htf-power-of-three.md](./docs/htf-power-of-three.md) |

---

## Platform & API Alignment

Both indicators target **.NET 10** using the official Volumetrica Deepchart indicator contracts (`VolSysAPI`, `VolumetricaAPI.Chart`, `VolumetricaCore`) documented in [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api).

See [docs/architecture.md](./docs/architecture.md) for how they integrate with the Deepchart indicator lifecycle, panel scaling, and realtime execution model.
