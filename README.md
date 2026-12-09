# Deepchart Indicators — Documentation

Public architecture and feature documentation for two versions of a custom institutional order-flow CVD indicator built for **Volumetrica Deepchart**.

> **Note:** This repository contains **documentation and architecture notes only**. Proprietary indicator source code (`.cs`) and compiled assemblies (`.dll`) are not published here.
>
> - **Marketplace:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)
> - **SDK / API Reference:** [VolumetricaTrading/deepchart-indicators-api](https://github.com/VolumetricaTrading/deepchart-indicators-api)

---

## Indicators (2 Versions)

| Version | Indicator | Summary | Documentation |
| :--- | :--- | :--- | :--- |
| **v1** | **CVD Prototype (Advanced Order Flow)** | Pure-overlay CVD divergence (Exhaustion & Absorption), COT Extreme Delta trapped traders, A+/A/B setup quality scoring, and absorption defense rays across `PriceChart` and `CvdSubchart` modes. | [docs/cvd-prototype.md](./docs/cvd-prototype.md) |
| **v2** | **CVD Prototype Fixed** | High-speed price-chart overlay with optional protected CVD subchart (`PriceChart`, `CvdSubchart`, `Both`), zero per-tick overhead in `PriceChart` mode, session-isolated CVD tracking, configurable COT polarity, cooldown/zone deduplication, and retroactive/live defense ray invalidation. | [docs/cvd-prototype-fixed.md](./docs/cvd-prototype-fixed.md) |

---

## Platform & API Alignment

Both versions target **.NET 10** using the official Volumetrica Deepchart indicator contracts (`VolSysAPI`, `VolumetricaAPI.Chart`, `VolumetricaCore`) documented in [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api).

See [docs/architecture.md](./docs/architecture.md) for how they integrate with the Deepchart indicator lifecycle, panel scaling, and realtime execution model.
