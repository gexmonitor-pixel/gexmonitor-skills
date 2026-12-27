# GEX Monitor Data Freshness & Interpretation Contract

This document details how AI agents must parse GEX Monitor response envelopes, evaluate data freshness, handle degraded states, and adhere to core cross-market interpretation principles.

---

## 1. Response Envelope Structure

Every GEX Monitor research tool response is structured in a standardized envelope:

```json
{
  "tool": "get_market_snapshot",
  "data": { ... },
  "meta": {
    "asset": "BTC",
    "as_of": "2026-09-30T10:45:00.000Z",
    "generated_at": "2026-09-30T10:47:12.345Z",
    "stale": false,
    "stale_reason": null,
    "sources": ["gex_profile_snapshot"],
    "availability": "ready"
  },
  "errors": []
}
```

### Core Envelope Fields

- **`meta.availability`**: The canonical indicator of data completeness. Permitted values:
  - `ready`: All required data sources loaded successfully with full integrity.
  - `partial`: Primary computation succeeded, but one or more peripheral metrics (e.g., secondary exchange venue, IV metric, or historical series) are missing or degraded. The agent may use the available fields but must disclose degraded metrics.
  - `missing`: The requested dataset could not be produced (e.g., upstream calculation failure or unpopulated cache). `data` will be `null`.
- **`meta.stale`** (`boolean`): True if computation age exceeds canonical cache freshness thresholds.
- **`meta.as_of`** / **`meta.data_timestamp`**: Timestamp of the latest underlying market quote, trade, or bucket included in the calculation.
- **`meta.generated_at`** / **`meta.computed_at`**: Timestamp when the server calculated or packaged the snapshot.
- **`meta.stale_reason`**: Explicit description of why the payload is marked stale when `stale: true`.
- **`errors`**: Array of structured issues (`ResearchToolIssue`):
  - `code`: `UNAUTHORIZED`, `FORBIDDEN`, `INVALID_INPUT`, `DATA_UNAVAILABLE`, `DATA_STALE`, `UPSTREAM_ERROR`, `INTERNAL_ERROR`.
  - `severity`: `warning` vs. `error`.
  - `field`: The specific field that failed or is degraded, if applicable.

---

## 2. Freshness vs. Market-Event Recency

Agents must maintain a strict conceptual distinction between **computation freshness** and **market-event recency**:

| Dimension | Metric / Flag | Meaning | Interpretation |
| :--- | :--- | :--- | :--- |
| **Pipeline Freshness** | `stale: false`<br>`pipeline_status: "healthy"`<br>`pipeline_heartbeat_at` | The backend calculation engine and data ingestion pipelines are operating normally. | System is healthy and operating within SLA. |
| **Event Recency** | `event_stale: true`<br>`activity_status: "NO_WHALE_ACTIVITY"`<br>`latest_trade_at` | No trade or qualifying market action occurred within the queried window. | **Natural market condition**, not a technical failure. During quiet market hours, whale prints or large forced liquidations may legitimately not occur for hours. |

> [!IMPORTANT]
> If `event_stale=true` or `activity_status="NO_WHALE_ACTIVITY"`, do **not** report an infrastructure outage. Explain truthfully that market participants have executed no qualifying transactions during the observed period.

---

## 3. Degradation Rules

1. **Explicit Degradation**: When `availability: "partial"`, state clearly which fields or venues are missing or degraded. Never silently replace missing values with assumed numbers or zeroes.
2. **Explicit Failure**: When `availability: "missing"` or `data: null`, acknowledge that current data is unavailable. Never manufacture artificial Gamma levels, spot prices, OI figures, or liquidation walls.
3. **Stale Handling**: When `stale: true`, present the data with an explicit qualification: "Note: Data as of [as_of] is stale ([stale_reason]). Market conditions may have shifted."

---

## 4. GEX Monitor Interpretation Principles

When synthesizing research outputs from tool data, agents must strictly follow these analytical principles:

1. **Price Behavior Has Priority Over Model Interpretation**  
   Market price action is primary. Models, Greek exposures, Walls, and liquidation clusters describe structural conditions and sensitivities, not immutable barriers. If price cleanly trades through a Wall, observe the breakout rather than asserting the model was "wrong" or the market "must reverse."

2. **Walls & Liquidation Clusters Are Sensitivity Areas, Not Guaranteed Support/Resistance**  
   Call Walls, Put Walls, estimated liquidation hotspots, and on-chain liquidation walls mark zones where dealer hedging or forced liquidations accelerate. They represent pivot zones and sensitivity areas, never guaranteed floors or ceilings.

3. **Separate Estimated Liquidations, Real On-Chain Walls, Realized Forced Liquidations, and Resting Order Walls**  
   - `get_liquidation_structure.hotspots` uses an OI/leverage estimation model (`estimated_oi_leverage_v1`, unit `relative_intensity`).
   - `get_hl_smart_money.liquidation_walls` reflects real Hyperliquid clearinghouse liquidation prices from tracked wallets.
   - `get_liquidation_structure.recent_liquidations` reflects realized forced liquidation prints.
   - `get_major_order_walls` reflects resting limit order book liquidity across 6 exchanges (can be pulled prior to fill).  
   Never blend these four categories as if they were identical measurements.

4. **Volume Does Not Equal Trade Direction; High Activity Does Not Imply Directional Conviction**  
   Surges in options turnover or futures OI frequently reflect delta-neutral hedging, basis trades, calendar rolls, or spread legs rather than pure directional speculation. Cross-reference trade aggressor side, funding bias, and OI changes.

5. **Strictly Distinguish the Three Analytical Layers**:
   - **Observed Data**: Factual trade prints, exchange OI/funding, on-chain positions, and realized liquidations.
   - **Structural Interpretation**: Mechanism-based deduction (e.g., "Dealers are in a negative gamma regime below \$96,000 while long leverage is elevated").
   - **Conditional Inference**: Scenarios contingent on triggers (e.g., "If spot breaks below the Gamma Flip into the downside liquidation pocket, forced long liquidations and short-gamma hedging may compound downside momentum").

6. **Never Present Market Structure as Certainty**  
   Avoid deterministic phrasing such as "BTC will definitely rally", "the Put Wall will hold", or "shorts must get squeezed."

7. **Focus on Five Structural Drivers**:
   - Where positioning can alter dealer hedging behavior (Gamma Flip and major Wall boundaries).
   - Where volatility is being repriced (IV shifts, Skew steepening, VRP expansions/compressions).
   - Where perpetual leverage is crowded (4-venue OI, funding Z-score, retail vs. smart-money divergence).
   - Where forced-flow triggers sit (estimated liquidation hotspots and real Hyperliquid liquidation walls).
   - What critical levels would invalidate the current structural interpretation.

8. **Terminology Precision**:
   - Use the word **"path"** (or in Chinese: **"路径"**).
   - **Never** use the Chinese term **"剧本"**. Market dynamics unfold along probabilistic paths, not scripted theatrics.

9. **Avoid Deterministic Predictions**  
   Never issue target price guarantees, buy/sell recommendations, or promises of wall integrity.

10. **Use Conditional, Evidence-Backed Phrasing**:
    - *"If spot sustains above [level], the structure favors..."*
    - *"The current cross-market distribution is consistent with..."*
    - *"This interpretation weakens if flow/OI diverges or price breaks below [invalidation level]..."*
