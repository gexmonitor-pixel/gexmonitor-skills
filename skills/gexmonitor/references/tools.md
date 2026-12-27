# GEX Monitor Research Tools Reference

GEX Monitor publishes **16 canonical Research Tools** via its Remote MCP server across four domains: 10 Options & Strategy tools and 6 Perpetual Futures, Orderflow, Liquidation & On-Chain Smart Money tools.

> [!NOTE]
> MCP tool schema is authoritative at runtime. Tool execution is strictly read-only and analytical. No trade execution capabilities exist.

---

## 1. `get_market_snapshot`

### Purpose
Reads the current canonical spot price and core Gamma market structure for an asset. Serves as the primary orientation tool.

### Inputs
```json
{
  "asset": "BTC" // "BTC" | "ETH" | "SOL" (required)
}
```

### Outputs
- `spot_price`: Current underlying reference spot price.
- `gamma_flip`: Price level separating positive and negative gamma regimes.
- `call_wall`: Strike with highest call gamma concentration.
- `put_wall`: Strike with highest put gamma concentration.
- `net_gex`: Total aggregate dollar gamma exposure.
- `gamma_regime`: Descriptive regime tag (e.g., `"positive_gamma"`, `"negative_gamma"`).
- `distance_to_flip_pct`: Spot-relative percentage distance: `((spot - gamma_flip) / spot) * 100`.
- `distance_to_call_wall_pct`: Percentage distance from spot to Call Wall.
- `distance_to_put_wall_pct`: Percentage distance from spot to Put Wall.

### Typical User Questions
- "What is BTC doing right now?"
- "Where is the Gamma Flip on ETH?"
- "How close is BTC to its Call Wall?"

### Relation to Other Tools
The foundational starting point for almost every workflow. Precedes `get_gamma_snapshot` for strike-level details or `get_futures_market_stats` for perpetual leverage context.

### Interpretation Caveats
Walls are sensitivity zones and hedging inflection points, not guaranteed support or resistance. Distances are signed percentages from current spot.

---

## 2. `get_gamma_snapshot`

### Purpose
Delivers a deep structural breakdown of dealer Gamma exposure across strikes, including the top major gamma levels and volatility indicators.

### Inputs
```json
{
  "asset": "BTC" // "BTC" | "ETH" | "SOL" (required)
}
```

### Outputs
- `spot`: Reference spot price.
- `gamma_flip`: Gamma flip strike.
- `gamma_zone`: Descriptive zone categorization.
- `net_gex`, `call_gex`, `put_gex`: Aggregate dollar Greek exposures.
- `call_wall`, `put_wall`: Wall structures containing strike, value, and distance percentage.
- `vol_trigger`: Volatility acceleration trigger price.
- `dvol`: Deribit Volatility Index level.
- `iv_percentile`: Trailing IV percentile ranking (0–100 scale).
- `major_gamma_levels`: Array of up to 8 top strikes with individual `strike`, `net_gex`, `call_gex`, `put_gex`, and `distance_pct`.

### Typical User Questions
- "Where are the major gamma concentrations for BTC?"
- "What happens to dealer hedging if BTC drops below $92,000?"
- "Show me the strike-by-strike GEX distribution."

### Relation to Other Tools
Expands upon `get_market_snapshot` with granular strike clusters. Pairs naturally with `get_liquidation_structure` to check whether dealer walls align with futures liquidation clusters.

### Interpretation Caveats
In a positive gamma regime, dealer rebalancing dampens market volatility (buying dips, selling rallies). In a negative gamma regime, dealer hedging amplifies spot momentum (selling breaks, buying rips).

---

## 3. `get_volatility_snapshot`

### Purpose
Supplies current implied volatility, realized volatility, volatility risk premium (VRP), and skew metrics.

### Inputs
```json
{
  "asset": "BTC" // "BTC" | "ETH" | "SOL" (required)
}
```

### Outputs
- `atm_iv`: At-the-money implied volatility level.
- `iv_percentile`: Percentile rank of current IV against historical window (0–100).
- `iv_rank`: Relative rank within the 52-week IV range.
- `rv`: Trailing 30-day realized volatility.
- `vrp`: Volatility Risk Premium ($\text{VRP} = \text{IV} - \text{RV}_{30\text{d}}$).
- `dvol`: 30-day constant-maturity options-implied volatility index.
- `skew_25d`: 25-delta Risk Reversal skew ($\text{IV}_{\text{Call}} - \text{IV}_{\text{Put}}$).
- `skew_10d`: 10-delta Risk Reversal skew for tail-risk analysis.

### Typical User Questions
- "Is BTC options IV expensive right now?"
- "What is the current VRP on ETH?"
- "Is the market pricing upside skew or downside tail protection?"

### Relation to Other Tools
Critical companion to `get_gamma_snapshot`. Must be consulted prior to `analyze_option_strategy` to determine whether volatility environment favors net long or net short option structures.

### Interpretation Caveats
A high IV percentile does not automatically warrant selling premium if imminent macro catalysts are pending. Elevated negative skew signifies pronounced demand for out-of-the-money put protection.

---

## 4. `get_options_flow`

### Purpose
Aggregates recent options taker execution activity and volume turnover across 1h, 4h, or 24h rolling windows for BTC or ETH.

### Inputs
```json
{
  "asset": "BTC", // "BTC" | "ETH" (required)
  "time_range": "24h" // "1h" | "4h" | "24h" (required)
}
```

### Outputs
- `asset`: Target asset.
- `time_range`: Filter window (`"1h"`, `"4h"`, `"24h"`).
- `summary`: Aggregate metrics including total trade count, turnover premium (USD), notional volume (USD), call/put volume ratios, and aggressor side breakdown (buy vs. sell).
- `top_concentrations`: Strikes and expirations attracting the highest turnover and trade counts.

### Typical User Questions
- "Are options traders buying calls or puts today?"
- "What does the 4-hour options flow look like for ETH?"
- "Where is the largest options volume landing?"

### Relation to Other Tools
Pairs directly with `get_whale_activity` to distinguish broad market retail/algo flow from institutional block prints.

### Interpretation Caveats
High flow volume alone does not indicate directional conviction. It frequently reflects delta-neutral spreads, calendar rolls, or closing existing positions. Always inspect trade side and strike concentration.

---

## 5. `get_whale_activity`

### Purpose
Retrieves large institutional prints, block trades, and smart-money options positioning for BTC or ETH over 1h, 4h, or 24h windows.

### Inputs
```json
{
  "asset": "BTC", // "BTC" | "ETH" (required)
  "timeframe": "24h", // "1h" | "4h" | "24h" (required)
  "limit": 5 // Optional integer between 1 and 50 (default: 5)
}
```

### Outputs
- `timeframe`: Query window (`"1h"`, `"4h"`, `"24h"`).
- `pipeline_status`: Data pipeline health (`"healthy"`, `"degraded"`, `"fail_close"`).
- `activity_status`: State indicator (`"WHALE_ACTIVITY_AVAILABLE"`, `"NO_WHALE_ACTIVITY"`, `"WHALE_DATA_STALE"`).
- `summary`: Premium turnover, notional volume, call/put count, largest single print, and Open Interest action breakdown (`confirmed_open`, `confirmed_close`, `inferred_open`, `inferred_close`).
- `trades`: Array of individual transactions with timestamp, instrument, strike, expiry, trade side (buy/sell), is_block, premium, notional, and Greeks.

### Typical User Questions
- "What are whales doing in BTC options?"
- "Were there any massive block trades in the last 4 hours?"
- "Are institutional players opening new calls or closing puts?"

### Relation to Other Tools
Validates whether gamma accumulation at key walls is driven by institutional opening orders or retail distribution. Compare against `get_hl_smart_money` to see whether on-chain perpetual whales share the same directional lean.

### Interpretation Caveats
Large trades are frequently delta-hedged against perpetuals or spot. An `activity_status: "NO_WHALE_ACTIVITY"` indicates no qualifying prints occurred during the window—not a pipeline failure.

---

## 6. `get_expiry_attribution`

### Purpose
Attributes total market Gamma exposure across calendar expiration dates, revealing maturity concentration and upcoming roll/pin risks.

### Inputs
```json
{
  "asset": "BTC" // "BTC" | "ETH" | "SOL" (required)
}
```

### Outputs
- Expiry list sorted by structural weight:
  - `expiry`: Calendar date (`"YYYY-MM-DD"`).
  - `expiry_label`: Formatted label (e.g., `"27-MAR-26"`).
  - `dte`: Days to expiration.
  - `net_gex`, `call_gex`, `put_gex`, `absolute_gex`: Greek attribution.
  - `structural_weight_pct`: Percentage share of total market absolute gamma.
  - `rank`: Relative maturity weight rank.
  - `dominant_strikes`: Top strike levels anchoring gamma for this specific expiry.

### Typical User Questions
- "Which options expiry holds the most gamma?"
- "How much dealer gamma expires this Friday?"
- "What is the structural weight of the quarterly expiry?"

### Relation to Other Tools
Explains shifts in `get_market_snapshot` and `get_gamma_snapshot` as major expiries approach or roll off.

### Interpretation Caveats
Gamma concentration accelerates dramatically near 0 DTE due to rapid Gamma expansion, but aggregate dollar risk may quickly transfer to subsequent expiries as institutional desks roll positions.

---

## 7. `get_daily_observation`

### Purpose
Fetches the editorial market-structure commentary and publication-time snapshot published daily by GEX Monitor research analysts.

### Inputs
```json
{
  "asset": "BTC", // "BTC" | "ETH" (required)
  "locale": "en" // "en" | "zh-CN" | "zh-TW" (required)
}
```

### Outputs
- `report_date`: Observation date.
- `edition`: Edition tag (`"main"`).
- `published_at`: Publication UTC timestamp.
- `content`: Full editorial synthesis written by market analysts.
- `snapshot`: Publication-time benchmark values: spot, gamma flip, net GEX, DVOL, put/call ratio, Call Wall, Put Wall.

### Typical User Questions
- "What was today's daily observation for BTC?"
- "Summarize the morning market brief."
- "How did analysts view the market structure at daily open?"

### Relation to Other Tools
Ideal orientation tool when a user seeks an overarching narrative before drilling into live real-time metrics.

### Interpretation Caveats
Represents conditions at the time of morning publication. Market structure may have evolved since release; verify against `get_market_snapshot` for live conditions.

---

## 8. `compare_market_structure`

### Purpose
Performs a factual, multi-dimensional comparison of market structure between BTC and ETH across spot, gamma, volatility, flow, and whale metrics.

### Inputs
```json
{
  "assets": ["BTC", "ETH"] // Strict two-asset array containing exactly "BTC" and "ETH"
}
```

### Outputs
- Side-by-side comparison object contrasting:
  - Spot prices and distances to Gamma Flip and Walls.
  - Net GEX regimes and absolute exposures.
  - Implied volatility, Realized volatility, and VRP spreads.
  - 24h Options Flow volume and call/put ratios.
  - Whale trade counts and institutional turnover.

### Typical User Questions
- "How does BTC market structure compare to ETH?"
- "Is ETH volatility trading at a steeper premium than BTC?"
- "Which asset shows stronger call flow today?"

### Relation to Other Tools
Orchestrates and compares outputs from `get_market_snapshot`, `get_volatility_snapshot`, `get_options_flow`, and `get_whale_activity`.

### Interpretation Caveats
Maintains strict neutrality: does not rank assets, generate conviction scores, or recommend pair trades.

---

## 9. `analyze_option_strategy`

### Purpose
Evaluates deterministic economics, Greek exposures, and scenario payoffs for standard single-leg and two-leg option structures using live canonical quotes.

### Inputs
```json
{
  "asset": "BTC", // "BTC" | "ETH" | "SOL" (required)
  "expiry": "30OCT26", // Expiry in DMMMYY or DDMMMYY format (required)
  "strategy_type": "bull_call_spread", // Supported strategy enum (required)
  "legs": [
    { "strike": 95000, "option_type": "call", "side": "buy" },
    { "strike": 105000, "option_type": "call", "side": "sell" }
  ],
  "user_target_price": 102000 // Optional hypothetical spot target
}
```

#### Supported Strategy Types
- Single Leg: `long_call`, `long_put`, `short_call`, `short_put`
- Vertical Spreads: `bull_call_spread`, `bear_put_spread`, `bull_put_spread`, `bear_call_spread`
- Combinations: `long_straddle`, `long_strangle`, `short_straddle`, `short_strangle`

### Outputs
- Entry pricing: Net debit or credit, quote timestamps, bid/ask spreads.
- Boundary metrics: Maximum theoretical profit, maximum theoretical loss, risk/reward ratio.
- Breakevens: Strike-derived zero-profit underlying prices at expiration.
- Aggregate Greeks: Position Delta, Gamma, Vega, and Theta.
- Scenarios: Payoff matrix across varying underlying spot movements and DTE steps.

### Typical User Questions
- "Analyze a BTC 95k/105k bull call spread for next month."
- "What is the breakeven and max loss on this ETH straddle?"
- "How does time decay affect this spread if spot stays flat?"

### Relation to Other Tools
Should follow `get_volatility_snapshot` and `get_gamma_snapshot` to ensure the strategy matches the prevailing volatility regime and dealer positioning.

### Interpretation Caveats
Purely deterministic quote-based calculation. Returns factual scenario models, not trade recommendations or probabilistic assurances.

---

## 10. `get_futures_market_stats`

### Purpose
Aggregates perpetual futures Open Interest (OI), 24h volume, OI-weighted funding rate, per-exchange breakdown (Binance, Bybit, OKX, Hyperliquid), retail long/short ratio, top coins by OI, and optional downsampled historical series.

### Inputs
```json
{
  "coin": "BTC",          // Optional ticker (default: "BTC", e.g. "BTC", "ETH", "SOL")
  "include_history": false, // Optional boolean (default: false; up to 48 downsampled points)
  "range": "24h"          // Optional: "24h" | "7d" | "30d" (default: "24h")
}
```

### Outputs
- `coin`, `bucket_ts`, `mark_px`: Target coin, snapshot timestamp, and reference mark price.
- `total_oi_usd`, `total_volume_24h_usd`: Four-venue aggregated OI and 24h futures turnover.
- `oi_change_24h_usd`, `oi_change_24h_pct`: 24-hour OI expansion or contraction.
- `weighted_funding_rate`, `weighted_funding_rate_pct`: OI-weighted perpetual funding rate.
- `by_exchange`: Per-venue breakdown (`open_interest_usd`, `oi_share_pct`, `volume_24h_usd`, `funding_rate`, `funding_rate_8h`, `mark_px`, `availability`).
- `retail_long_short`: Account-level `long_short_ratio`, `long_account_pct`, `short_account_pct`.
- `top_coins`: Top 10 coins ranked by aggregated OI.
- `history` (when `include_history: true`): Downsampled time-series buckets (`bucket_ts`, `total_oi_usd`, `weighted_funding_rate_pct`, `mark_px`, `long_short_ratio`).

### Typical User Questions
- "How crowded are BTC perpetual funding rates and OI across exchanges?"
- "Is futures OI expanding or unwinding over the last 7 days?"
- "What is the current retail long/short ratio on ETH?"

### Relation to Other Tools
Primary perpetual-futures orientation tool. Pair with `get_cross_market_oi` for options vs. futures leverage comparison and `get_liquidation_structure` to see where crowded leverage sits.

### Interpretation Caveats
Elevated positive funding with rising OI signals crowded long leverage, not guaranteed reversal. Always verify whether price action is confirming or diverging from OI growth.

---

## 11. `get_hl_smart_money`

### Purpose
Inspects Hyperliquid on-chain whale and smart-money perpetual positioning, including net exposure, 24h net delta, liquidation proximity within 5%/10%, recent whale behavior events, and Top 30 real on-chain liquidation walls (derived from the Top 250 clearinghouse wall pool).

### Inputs
```json
{
  "coin": "BTC",          // Optional ticker (default: "BTC")
  "scope": "all",         // Optional: "all" | "smart" (default: "all")
  "include_events": true, // Optional boolean (default: true)
  "events_limit": 20,     // Optional integer 1–50 (default: 20)
  "min_notional": 100000, // Optional minimum notional filter (USD)
  "include_walls": true   // Optional boolean (default: true)
}
```

### Outputs
- `current_exposure`: `long_notional`, `short_notional`, `net_notional`, `long_count`, `short_count`, `total_margin`, `long_upnl`, `short_upnl`, `tracked_wallets`, and liquidation exposure within 5%/10% (`liq_long_5pct`, `liq_short_5pct`, `liq_long_10pct`, `liq_short_10pct`).
- `net_delta_24h`: 24-hour change in `net_notional`, `long_notional`, and `short_notional`.
- `liquidation_proximity`: Summary of notional exposed within ±5% and ±10% of current price.
- `events`: Recent on-chain whale actions (`event_id`, `ts`, `address`, `display_name`, `tier`, `side`, `prev_side`, `behavior_kind`, `prev_notional`, `next_notional`, `delta_notional`, `entry_px`, `liquidation_px`).
- `liquidation_walls`: Top 30 real on-chain liquidation walls with exact clearinghouse liquidation price levels and notional exposure.

### Typical User Questions
- "Are Hyperliquid smart-money whales net long or net short BTC right now?"
- "Where are the largest real on-chain liquidation walls on Hyperliquid?"
- "Have Hyperliquid whales been flipping or reducing positions in the last 24h?"

### Relation to Other Tools
Complements `get_whale_activity` (options block trades) and `get_liquidation_structure` (modeled multi-venue hotspots) with verifiable on-chain perpetual positioning and real clearinghouse liquidation prices.

### Interpretation Caveats
On-chain Hyperliquid positions may represent one leg of a cross-venue basis or delta-hedged book. Treat real liquidation walls as verifiable forced-flow sensitivity zones, not guaranteed price magnets.

---

## 12. `get_liquidation_structure`

### Purpose
Returns modeled perpetual futures liquidation hotspots (Top 20 price bands), maximum long/short liquidation intensity levels, critical liquidation levels, and recent observed forced liquidation totals across venues.

### Inputs
```json
{
  "symbol": "BTCUSDT", // Optional symbol (default: "BTCUSDT", e.g. "ETHUSDT", "SOLUSDT")
  "interval": "1h",    // Optional: "15m" | "1h" | "4h" | "1d" (default: "1h")
  "range": "7d"        // Optional: "24h" | "3d" | "7d" | "30d" (default: "7d")
}
```

### Outputs
- `symbol`, `interval`, `range`, `current_price`: Query parameters and reference price.
- `model`: `"estimated_oi_leverage_v1"`; `unit`: `"relative_intensity"`.
- `max_long_liq`, `max_short_liq`: Peak estimated long and short liquidation price and relative intensity.
- `critical_levels`: Up to 20 high-intensity price levels tagged by `side` (`"long"` | `"short"`).
- `hotspots`: Top 20 price zones with `long_intensity`, `short_intensity`, and `total_intensity` (`hotspots_total`, `hotspots_truncated`).
- `recent_liquidations`: Realized forced liquidation stream summary (`total_long_notional`, `total_short_notional`, `total_notional`, `long_count`, `short_count`, `total_count`, `max_single_notional`, `exchanges`, `coverage`, `is_complete`).
- `venues_included`: List of contributing exchanges.

### Typical User Questions
- "Where are the main BTC futures liquidation clusters above and below spot?"
- "How much long vs. short forced liquidation actually occurred recently?"
- "Do futures liquidation hotspots overlap with the options Call Wall or Put Wall?"

### Relation to Other Tools
Directly pairs with `get_gamma_snapshot` (options hedging walls) and `get_hl_smart_money` (real Hyperliquid liquidation walls) to construct a unified cross-market key-level map.

### Interpretation Caveats
`hotspots` and `critical_levels` are **estimated relative intensity** (`estimated_oi_leverage_v1`), whereas `recent_liquidations` reflects **observed realized forced liquidations**. Always keep modeled estimates clearly separated from realized prints.

---

## 13. `get_cross_market_oi`

### Purpose
Compares Options Open Interest vs. Perpetual Futures Open Interest to measure cross-market leverage structure, paired with perpetual derivatives positioning regime (`long_build_up`, `short_build_up`, `long_unwinding`, `short_covering`), cross-exchange funding rates, and funding Z-scores.

### Inputs
```json
{
  "asset": "BTC",    // Optional: "BTC" | "ETH" | "SOL" (default: "BTC")
  "range": "latest"  // Optional: "latest" | "30d" (default: "latest")
}
```

### Outputs
- `oi_snapshot`: `timestamp`, `spot_price`, `options_oi_usd`, `futures_oi_usd`, `ratio` (Options OI / Futures OI), `change_24h_pct`, `regime` (`"minimal"` | `"noticeable"` | `"elevated"`), `options_coverage_pct`, `futures_coverage_pct`.
- `oi_history` (when `range: "30d"`): Up to 48 downsampled cross-market OI ratio data points.
- `derivatives`:
  - `regime`: `state` (`"long_build_up"` | `"short_build_up"` | `"long_unwinding"` | `"short_covering"`), `price_change_pct`, `oi_change_pct`, `funding_bias` (`"longs_paying"` | `"shorts_paying"` | `"neutral"`), `positioning_bias` (`"retail_more_long"` | `"whales_more_long"` | `"balanced"`).
  - `funding`: `current_rate_pct`, `apr_pct`, `mean_pct`, `median_pct`, `std_pct`, `z_score`, `positive_pct`, `mark_price`, plus `cross_exchange` breakdown across Binance, Bybit, OKX, and Hyperliquid.

### Typical User Questions
- "Is options OI currently dominating futures OI for BTC?"
- "What positioning regime is BTC perpetual in — long build-up or short covering?"
- "How extreme is current funding rate relative to its historical Z-score?"

### Relation to Other Tools
Bridges the options domain (`get_market_snapshot`, `get_gamma_snapshot`) and the perpetual futures domain (`get_futures_market_stats`, `get_liquidation_structure`) in a single call.

### Interpretation Caveats
A higher Options/Futures OI ratio increases the likelihood that dealer options hedging (Gamma/Vanna/Charm) meaningfully influences spot behavior relative to pure perpetual leverage flows.

---

## 14. `get_orderflow_cvd`

### Purpose
Measures active taker buying vs. selling pressure in perpetual futures via Cumulative Volume Delta (CVD) over a bounded rolling window, allowing agents to distinguish aggressive opening flow from passive liquidations or stalled price moves.

### Inputs
```json
{
  "symbol": "BTCUSDT",   // Optional: "BTCUSDT" | "ETHUSDT" | "SOLUSDT" (accepts "BTC"/"ETH"/"SOL"; default: "BTCUSDT")
  "exchange": "binance", // Optional venue (default: "binance")
  "interval": "1h",      // Optional: "15m" | "1h" | "4h" | "1d" (default: "1h")
  "window_bars": 24      // Optional integer 1–48 (default: 24)
}
```

### Outputs
- `delta_usdt`: Net taker delta (buy minus sell) across the active continuous window.
- `buy_notional_usdt`, `sell_notional_usdt`, `buy_ratio`: Aggressive buy/sell notional totals and buy share when provided by the upstream feed (strictly `null` when unavailable — never zero-filled).
- `cvd_end`: Ending cumulative volume delta level.
- `aggressor_bias`: `"buy_dominant"` | `"sell_dominant"` | `"balanced"`.
- Compact recent summary points.

### Typical User Questions
- "Is BTC active CVD orderflow showing aggressive buying or selling?"
- "Are sellers actively hitting bids while OI rises, or is this passive unwinding?"

### Relation to Other Tools
Pairs directly with `get_futures_market_stats` (stock leverage: OI & funding) and `get_major_order_walls` (resting liquidity) to separate active aggressor flow from passive positioning.

### Interpretation Caveats
If the upstream stream restarts mid-window, only the latest continuous segment is aggregated and `meta.availability` is marked `partial`. Never fabricate missing buy/sell splits.

---

## 15. `get_major_order_walls`

### Purpose
Returns ranked resting bid and ask major order walls aggregated across **6 live sources** (Binance/OKX/Bybit Perp + Binance/Coinbase Spot + Hyperliquid on-chain) for BTC, ETH, and SOL.

### Inputs
```json
{
  "symbol": "BTCUSDT", // Optional: "BTCUSDT" | "ETHUSDT" | "SOLUSDT" (accepts "BTC"/"ETH"/"SOL"; default: "BTCUSDT")
  "side": "all",       // Optional: "all" | "bid" | "ask" (default: "all")
  "top_n": 10          // Optional integer 1–20 per side (default: 10)
}
```

### Outputs
- Ranked `ask_walls` and `bid_walls`: price, USD notional, source exchange / market type, and percentage distance from spot.
- Nearest strong support / resistance summary.
- `sources_coverage` and `missing_sources`: Explicit per-venue availability across the 6 order-book sources.

### Typical User Questions
- "Where are the largest resting BTC bid and ask walls across major exchanges?"
- "Do the 6-source major order walls line up with the options Call/Put Wall or liquidation clusters?"

### Relation to Other Tools
Core pillar of the **4D Confluence** workflow: combine with `get_gamma_snapshot` (dealer hedging walls), `get_liquidation_structure` / `get_hl_smart_money` (liquidation walls), and `get_orderflow_cvd` (active taker pressure).

### Interpretation Caveats
Resting order book walls can be pulled before execution. Treat overlapping walls as sensitivity zones, never guaranteed fills or immutable support/resistance.

---

## 16. `get_option_contract`

### Purpose
Performs exact single-leg or multi-leg option contract lookup (never clamped to an ATM strike window) returning dual-denomination live quotes, implied volatility, Greeks, OI, and 24h volume.

### Inputs
```json
{
  "asset": "BTC",          // "BTC" | "ETH" | "SOL" (required)
  "expiry": "30OCT26",     // ISO or Deribit expiry format (required)
  "strike": 95000,         // Target strike price (required)
  "option_type": "call",   // "call" | "put" (required)
  "contracts": []          // Optional batch array of up to 8 legs
}
```

### Outputs
- Exact canonical instrument name.
- Dual-denomination quotes (`bid`, `ask`, `mark` in both `*_asset` and `*_usd` fields).
- `mark_iv`, Greeks (`delta`, `gamma`, `vega`, `theta`), `oi`, and 24h volume.
- `resolution_status`: `"CONTRACT_FOUND"` | `"QUOTE_UNAVAILABLE"` | `"CONTRACT_NOT_LISTED"` | `"CONTRACT_LOOKUP_FAILED"`.

### Typical User Questions
- "Look up the exact live quote and Greeks for BTC 30OCT26 95000 Call."
- "Check bid/ask and IV for these 4 option legs before modeling a spread."

### Relation to Other Tools
Supplies exact live contract inputs directly ahead of `analyze_option_strategy` when evaluating far-OTM or multi-leg structures.

### Interpretation Caveats
Always inspect `resolution_status`; never substitute estimated prices when a contract returns `QUOTE_UNAVAILABLE` or `CONTRACT_NOT_LISTED`.
