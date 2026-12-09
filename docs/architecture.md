# Deepchart Indicator Architecture

Both indicators are built against the **Volumetrica Deepchart Indicators API** ([`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)) targeting `.NET 10` and referencing `VolSysAPI` and `VolumetricaCore`.

## Design Principles

1. **Non-Intrusive Chart Scaling**
   - Overlay visuals do not pollute the main price axis.
   - `HTF Power of Three (PO3)` uses a pure-overlay model with zero `ChartSeriesDefinition` declarations so main-chart auto-scaling remains exact.
   - `CVD Prototype Fixed` supports running directly on `PriceChart` (zero `OnTick` overhead), in a dedicated `CvdSubchart`, or in `Both` modes.

2. **Lifecycle & Performance Discipline**
   - Follows the Deepchart `Indicator` lifecycle (`Register`, `OnSet`, `OnOpen`, `OnClose`, `OnEnd`, `OnTick`) from [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api).
   - Session-isolated state and bounded history retention (`MaxSessions`) prevent unbounded memory growth and keep panning/scrolling responsive.

3. **Non-Repainting Signals**
   - Swing pivots and setup evaluations are anchored to closed/confirmed bar boundaries rather than speculative intrabar spikes.

## References

- **Upstream SDK & Examples:** https://github.com/VolumetricaTrading/deepchart-indicators-api
- **Deepcharts Marketplace (`immortaltrades`):** https://my.deepcharts.com/checkout/marketplace/immortaltrades
