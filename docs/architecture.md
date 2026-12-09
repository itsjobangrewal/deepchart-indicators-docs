# Deepchart Indicator Architecture

Both CVD indicator versions are built against the **Volumetrica Deepchart Indicators API** ([`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)) targeting `.NET 10` and referencing `VolSysAPI` and `VolumetricaCore`.

## Design Principles

1. **Non-Intrusive Chart Scaling**
   - Overlay visuals do not pollute the main price axis.
   - **CVD Prototype (v1)** uses a pure-overlay architecture on either `PriceChart` or `CvdSubchart`.
   - **CVD Prototype Fixed (v2)** adds a `Both` mode and disables `OnTick` when running in `PriceChart` mode for zero per-tick overhead.

2. **Lifecycle & Performance Discipline**
   - Follows the Deepchart `Indicator` lifecycle (`Register`, `OnSet`, `OnOpen`, `OnClose`, `OnEnd`, `OnTick`) from [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api).
   - **CVD Prototype Fixed (v2)** adds session-isolated CVD tracking, cooldowns, and zone deduplication.

3. **Non-Repainting Signals**
   - Divergence and swing-pivot evaluations (`BearishExhaustion`, `BearishAbsorption`, `BullishExhaustion`, `BullishAbsorption`) are anchored to confirmed bar boundaries rather than speculative intrabar spikes.

## References

- **Upstream SDK & Examples:** https://github.com/VolumetricaTrading/deepchart-indicators-api
- **Deepcharts Marketplace (`immortaltrades`):** https://my.deepcharts.com/checkout/marketplace/immortaltrades
