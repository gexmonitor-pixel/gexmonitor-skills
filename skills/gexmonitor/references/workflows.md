# GEX Monitor Multi-Tool Research Workflows

To conduct rigorous cross-market derivatives research, agents should combine individual tools into structured analytical sequences. Avoid executing arbitrary tool combinations; use the smallest sufficient tool set for the user's objective.

---

## 1. Full Cross-Market Structure Analysis (Options + Perpetual Futures)

Comprehensive analysis of an asset's complete options, perpetual futures, and on-chain positioning posture.

### Sequence
```
1. get_market_snapshot
   └── Establish baseline: Spot, Net GEX regime, distance to Flip and Call/Put Walls
2. get_gamma_snapshot
   └── Map options strike concentrations: Major gamma clusters, wall thicknesses
3. get_cross_market_oi
   └── Compare Options OI vs. Futures OI weight and perpetual positioning regime
4. get_liquidation_structure
   └── Map estimated futures liquidation hotspots and observed forced liquidation totals
5. get_major_order_walls
   └── Map 6-source resting bid/ask order book walls (Perp + Spot + Hyperliquid)
6. get_orderflow_cvd
   └── Check active taker delta and aggressor bias (buy_dominant / sell_dominant / balanced)
7. get_hl_smart_money
   └── Inspect Hyperliquid smart-money net exposure, 24h net delta, and real on-chain liq walls
8. get_volatility_snapshot (optional/when vol pricing matters)
   └── Assess IV percentile, RV, VRP, 25d/10d Skew
9. get_options_flow / get_whale_activity (conditional: when checking active flow catalysts)
   └── Inspect taker options aggression and institutional block prints
```

### Synthesis Guide
- Run **4D Confluence**: check whether Options Call/Put Walls (`get_gamma_snapshot`), estimated futures liquidation hotspots (`get_liquidation_structure`) / real Hyperliquid walls (`get_hl_smart_money`), and 6-source resting major order walls (`get_major_order_walls`) cluster in the same price bands, then confirm with active taker flow (`get_orderflow_cvd`).
- Check whether options dealer positioning (Positive vs. Negative Gamma) reinforces or dampens perpetual futures leverage risk.
- Check whether perpetual price action is driven by `long_build_up` / `short_build_up` vs. `short_covering` / `long_unwinding` (`get_cross_market_oi`).
- Identify the primary invalidation level (typically Gamma Flip, closest major Wall, or dominant liquidation boundary).

---

## 2. Perpetual Futures Leverage & Squeeze Risk Research

Evaluate whether futures positioning is crowded and vulnerable to a long or short liquidation cascade.

### Sequence
```
1. get_futures_market_stats (include_history: true, range: "7d")
   └── Inspect 4-venue OI expansion, OI-weighted funding rate, and retail long/short bias
2. get_cross_market_oi (range: "latest" or "30d")
   └── Check funding Z-score, positioning regime, and Options vs. Futures OI balance
3. get_liquidation_structure (range: "7d")
   └── Locate peak estimated long/short liquidation zones and recent forced liquidations
4. get_hl_smart_money (scope: "smart", include_walls: true)
   └── Verify whether Hyperliquid smart money is leaning with or against retail, and locate real liq walls
```

### Analytical Objective
- **Crowded Long Squeeze Vulnerability**: Rising OI + elevated positive funding Z-score + retail heavily long + dense downside liquidation hotspots beneath spot, especially if options dealers are in Negative Gamma (`get_market_snapshot`).
- **Short Squeeze Vulnerability**: Negative funding + `short_build_up` + dense upside short liquidation clusters + Hyperliquid smart money net long or covering shorts.
- **Rule**: Clearly separate **modeled liquidation intensity** (`get_liquidation_structure`) from **verifiable on-chain clearinghouse walls** (`get_hl_smart_money`) and **realized forced liquidations**.

---

## 3. Breakout / Breakdown Research

Evaluate whether an impending or active price move through a key level has structural backing across options and futures.

### Sequence
```
1. get_market_snapshot
   └── Identify distance from spot to Call Wall or Put Wall
2. get_gamma_snapshot
   └── Quantify the gamma concentration at the breached level
3. get_liquidation_structure
   └── Check whether breaking the wall triggers a dense futures liquidation pocket
4. get_options_flow (1h or 4h)
   └── Determine whether options flow is actively chasing the move or fading it
5. get_volatility_snapshot
   └── Inspect skew and IV: Is volatility expanding (momentum breakout) or compressing?
```

### Analytical Objective
Determine whether price action is supported by structural positioning, volatility repricing, and forced-flow fuel:
- **True Structural Breakout Profile**: Spot moves through a Wall into a futures liquidation pocket while short-term options flow shows aggressive taker buying and IV expands.
- **Exhaustion / Reversal Setup**: Spot touches a Wall while flow weakens, IV fails to expand, and dealer positive gamma dampens acceleration.
- **Rule**: Never assert certainty. State conditional paths: *"If flow continues to absorb the Call Wall and triggers upside short liquidations while IV expands, the structure favors continuation toward [next major level]. If spot drops back below [wall], the move degrades into a failed test."*

---

## 4. Event & Expiry Research

Analyze market vulnerability and dealer positioning heading into major macro releases (CPI, FOMC) or monthly/quarterly contract settlement.

### Sequence
```
1. get_market_snapshot
   └── Establish current spot and baseline gamma boundaries
2. get_volatility_snapshot
   └── Evaluate event risk premium: Is VRP elevated? Is term structure inverted?
3. get_expiry_attribution
   └── Identify the dominant expiry holding the bulk of total market gamma
4. get_gamma_snapshot
   └── Locate strike clusters and the volatility trigger level
5. get_options_flow (4h or 24h)
   └── Track pre-event hedging activity or defensive put accumulation
```

### Analytical Objective
- Identify upcoming **Gamma Cliffs**: When a large expiry holds >40% of total market gamma, its expiration removes substantial dealer hedging pressure, frequently unlocking higher spot volatility in subsequent sessions.
- Pin Risk: If spot trades near major strikes of the expiring cycle with heavy positive gamma, dealers are incentivized to keep spot pinned to minimize hedge slippage.

---

## 5. Option Strategy Research

Evaluate a proposed trading structure against live market quotes and prevailing market regime.

### Sequence
```
1. get_market_snapshot
   └── Locate where the strategy's strikes sit relative to the Gamma Flip and Walls
2. get_volatility_snapshot
   └── Check IV percentile and VRP to assess whether options pricing favors debit or credit structures
3. get_option_contract (when inspecting exact legs or far-OTM strikes)
   └── Fetch exact dual-denomination quotes, mark IV, Greeks, OI, and resolution_status (up to 8 legs)
4. get_gamma_snapshot (optional/contextual)
   └── Confirm dealer hedging dynamics around the strategy strikes
5. analyze_option_strategy
   └── Compute exact bid/ask entry cost, maximum profit/loss, breakevens, Greeks, and scenario payoffs
```

### Analytical Objective
- **Debit Strategies** (e.g., Bull Call Spreads, Long Calls): Favor low IV percentile, compressed VRP, and spots positioned to benefit from negative gamma momentum.
- **Credit Strategies** (e.g., Bull Put Spreads, Short Strangles): Favor high IV percentile, rich positive VRP, and spot contained within thick positive gamma walls.
- Synthesize the mathematical results from `analyze_option_strategy` with the prevailing volatility and gamma environment without providing personalized investment advice.

---

## 6. "Why Is Today Different?" & Cross-Asset Analysis

Explain recent structural shifts or divergences between BTC and ETH.

### Sequence
```
1. get_daily_observation
   └── Read published morning baseline and recorded publication-time snapshot
2. compare_market_structure
   └── Directly align BTC and ETH across spot, gamma, IV, VRP, and flow metrics
3. get_market_snapshot (for asset of interest)
   └── Measure exact intraday drift relative to the morning observation snapshot
4. get_futures_market_stats / get_hl_smart_money (selective drilldown)
   └── Check whether perpetual OI, funding, or Hyperliquid smart-money delta drove the intraday shift
```

### Analytical Objective
- Pinpoint exactly what changed between the morning baseline and current live conditions:
  - Did spot cross the Gamma Flip?
  - Did the Call Wall shift higher or lower?
  - Did futures OI or Hyperliquid smart-money net delta shift sharply?
  - Did VRP collapse or spike?
