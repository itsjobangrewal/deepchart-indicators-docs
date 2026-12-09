# HTF Power of Three (PO3)

**Tags:** `ICT`, `PO3`, `Order Flow`, `HTF`, `Price Action`, `AMD`  
**Marketplace:** [Deepcharts Marketplace — `immortaltrades`](https://my.deepcharts.com/checkout/marketplace/immortaltrades)  
**SDK Reference:** [`VolumetricaTrading/deepchart-indicators-api`](https://github.com/VolumetricaTrading/deepchart-indicators-api)

## Overview

**HTF Power of Three (PO3)** is a Higher Timeframe Accumulation, Manipulation, Distribution (AMD) indicator for Volumetrica Deepchart. It projects synthetic higher-timeframe candles into future chart whitespace alongside persistent OHLC liquidity levels and a realtime countdown/range HUD.

## Key Capabilities

- **Pure-Overlay Architecture:**
  - Uses zero `ChartSeriesDefinition` objects so the main chart's price axis and auto-scaling are never distorted.
- **Multi-Session Persistence:**
  - Each HTF session maintains its own persistent chart visuals across history, ensuring panning, zooming, or scrolling never drops historical levels.
  - Memory-bounded via `MaxSessions` with automatic eviction of the oldest sessions.
- **Supported Higher Timeframes (`HtfTimeframeEnum`):**
  - `15 Minutes` (`Min15`), `30 Minutes` (`Min30`), `1 Hour` (`Hour1`), `4 Hours` (`Hour4`), `1 Day` (`Day1`), and `1 Week` (`Week1`).
- **Live Forward Projection & Liquidity Levels:**
  - Projects the currently forming HTF candle into future whitespace (`Offset` bars).
  - Draws horizontal Open, High, and Low liquidity lines spanning from HTF inception to the projected candle.
- **Realtime HUD Table:**
  - Displays a live countdown timer to the HTF candle close and dynamic price/tick range measurements.
