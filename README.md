# Deepchart Indicators — Documentation

Public architecture and feature documentation for two custom institutional order-flow CVD indicators built for **Volumetrica Deepchart**.

> **Note:** This repository contains **documentation and architecture notes only**. Proprietary indicator source code (`.cs`) and compiled assemblies (`.dll`) are not published here.
>
> - **Marketplace:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)
> - **SDK / API Reference:** [VolumetricaTrading/deepchart-indicators-api](https://github.com/VolumetricaTrading/deepchart-indicators-api)

---

## Indicators (2 Versions)

| Version | Marketplace Name | Summary | Documentation |
| :--- | :--- | :--- | :--- |
| **V1.0** | **[CVD Prototype (Advanced Order Flow) V1.0](https://my.deepcharts.com/checkout/marketplace/package/788)** | Pure price-chart overlay without scale clutter: tracks CVD swings for regular exhaustion & hidden absorption divergences, scores `[A+]`/`[A]` setups with COT trapped traders (`⚡TRAP`), and plots Absorption Defense Rays with lightweight close-bar execution. | [docs/cvd-prototype.md](./docs/cvd-prototype.md) |
| **V2.0** | **[CVD Prototype (Multi-Swing & Subchart Edition) V2.0](https://my.deepcharts.com/checkout/marketplace/package/814)** | Multi-pane edition (`PriceChart`, protected `CvdSubchart`, or `Both`): scans up to 32 recent swing pivots per isolated session, adds intrabar delta-rejection checks, configurable COT polarity, bar-close or wick defense-ray invalidation, signal cooldowns, and active-zone deduplication. | [docs/cvd-prototype-fixed.md](./docs/cvd-prototype-fixed.md) |

---

## Platform & API Alignment

Both versions target **.NET 10** using the official Volumetrica Deepchart indicator contracts (`VolSysAPI`, `VolumetricaAPI.Chart`, `VolumetricaCore`) documented in [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api).

See [docs/architecture.md](./docs/architecture.md) for how they integrate with the Deepchart indicator lifecycle, panel scaling, and realtime execution model.

---

## Questions & Feedback

- **Try the indicators:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)
- **Docs unclear or a feature request?** [Open an issue](https://github.com/itsjobangrewal/deepchart-indicators-docs/issues) — setup questions and documentation fixes are welcome.
- If these docs help your order-flow workflow, a star helps other Deepchart users find them.

## License

Documentation in this repository is available under the [MIT License](LICENSE). The indicator software itself is distributed through the Deepcharts Marketplace.
