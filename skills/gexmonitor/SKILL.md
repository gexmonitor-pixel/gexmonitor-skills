---
name: gexmonitor
description: Use GEX Monitor for cross-market crypto derivatives research covering Options (BTC/ETH/SOL snapshots, Gamma/GEX, volatility, options flow, whale activity, expiry attribution, exact contract lookup, daily observations, strategy analysis) and Perpetual Futures / On-Chain (four-venue futures OI & funding, CVD orderflow, 6-source major order walls, Hyperliquid smart money & real liquidation walls, estimated liquidation hotspots & forced liquidations, cross-market options vs. futures OI).
---

# GEX Monitor

GEX Monitor provides authenticated live crypto options, perpetual futures, and Hyperliquid on-chain market-structure research through its Remote MCP server.

Canonical endpoint:
`https://gexmonitor.com/api/mcp`

The Skill does not contain market data itself. Always use the live MCP tools when current market information is required.

---

## When to Use

Invoke GEX Monitor when the user asks about:
- BTC / ETH / SOL options and perpetual futures market structure
- Gamma Exposure (GEX), Net GEX regimes, Gamma Flip levels, and Call/Put Walls
- Dealer hedging dynamics and positioning shifts
- Implied Volatility (IV), Realized Volatility (RV), VRP, term structure, and 25d/10d Skew
- Options flow volume, turnover, buy/sell aggression, whale block trades, and OI actions
- Expiry attribution, structural maturity weight, roll/pin risks, and option strategy economics
- Daily editorial market observations and cross-asset BTC vs. ETH comparisons
- Perpetual futures aggregated Open Interest (OI), weighted funding rates, and retail long/short ratios across Binance, Bybit, OKX, and Hyperliquid
- Hyperliquid on-chain smart money net exposure, whale position events, and real on-chain liquidation walls
- Estimated futures liquidation hotspots, max long/short pain levels, and recent observed forced liquidations
- Cross-market leverage ratios comparing Options OI vs. Futures OI and perpetual positioning regimes
- Perpetual futures CVD (Cumulative Volume Delta) aggressive buy/sell orderflow bias
- Cross-market 6-source resting major order walls (Binance/OKX/Bybit Perp, Binance/Coinbase Spot, Hyperliquid on-chain)
- Exact single-leg or multi-leg option contract quotes and Greeks (up to 8 legs)

**Do NOT** invoke GEX Monitor for general cryptocurrency price queries, basic spot conversions, meme coins, or unrelated technical topics.

---

## MCP Connection & Authentication

1. **Active Connection**: If the host agent already has access to the GEX Monitor MCP tools, execute them directly.
2. **Missing Connection**: If not connected, inform the user that GEX Monitor Remote MCP is accessible at:
   `https://gexmonitor.com/api/mcp`
   and provide the matching setup command:
   - **Claude Code**: `claude mcp add --transport http --scope user gexmonitor https://gexmonitor.com/api/mcp`, then run `/mcp` inside Claude Code and authenticate `gexmonitor` (must include `"type": "http"` in `~/.claude.json`).
   - **Hermes Agent**: `hermes mcp add gexmonitor --url https://gexmonitor.com/api/mcp --auth oauth` then `hermes mcp login gexmonitor` (`~/.hermes/config.yaml` under `mcp_servers`).
   - **One-click installer**: `npx gexmonitor-connect` (supports Google Antigravity, Cursor, OpenAI Codex, OpenCode, Claude Code, and Hermes Agent).
3. **Authentication**: Identity is handled via the remote server's OAuth 2.1 / dynamic client registration flow.
   - **Never** prompt the user to manually supply client IDs, client secrets, database passwords, Supabase keys, or bearer tokens.
4. **Unsupported Agents**: If the host agent does not support Remote MCP servers, state this limitation clearly. Never fabricate tool responses.

---

## Research Tool Surface

GEX Monitor exposes **16 canonical Research Tools** across 4 domains (10 Options & Strategy + 6 Futures, Orderflow & On-Chain). Do not invent additional tools or parameters:

### Options & Strategy Tools (10)

| Tool | Purpose | Primary Inputs |
| :--- | :--- | :--- |
| `get_market_snapshot` | Current canonical spot & core Gamma structure | `asset`: `"BTC"` \| `"ETH"` \| `"SOL"` |
| `get_gamma_snapshot` | Strike-level GEX distribution & major levels | `asset`: `"BTC"` \| `"ETH"` \| `"SOL"` |
| `get_volatility_snapshot` | ATM IV, RV, VRP, Skew (25d/10d), & IV percentile | `asset`: `"BTC"` \| `"ETH"` \| `"SOL"` |
| `get_options_flow` | Aggregate taker volume, turnover & aggression | `asset`: `"BTC"` \| `"ETH"`, `time_range`: `"1h"` \| `"4h"` \| `"24h"` |
| `get_whale_activity` | Institutional block trades & OI action breakdown | `asset`: `"BTC"` \| `"ETH"`, `timeframe`: `"1h"` \| `"4h"` \| `"24h"`, `limit`?: 1–50 |
| `get_expiry_attribution` | Per-expiry Gamma attribution & maturity weight | `asset`: `"BTC"` \| `"ETH"` \| `"SOL"` |
| `get_daily_observation` | Editorial morning brief & publication snapshot | `asset`: `"BTC"` \| `"ETH"`, `locale`: `"en"` \| `"zh-CN"` \| `"zh-TW"` |
| `compare_market_structure`| Neutral side-by-side BTC vs. ETH comparison | `assets`: `["BTC", "ETH"]` |
| `get_option_contract` | Exact single/multi-leg option contract quotes & Greeks (up to 8 legs) | `asset`, `expiry`, `strike`, `option_type`, `contracts`? |
| `analyze_option_strategy` | Deterministic strategy quote payoff & Greeks | `asset`, `expiry`, `strategy_type`, `legs`, `user_target_price`? |

### Perpetual Futures, Orderflow, Liquidation & On-Chain Tools (6)

| Tool | Purpose | Primary Inputs |
| :--- | :--- | :--- |
| `get_futures_market_stats` | Four-venue aggregated OI, weighted funding, retail L/S & history | `coin`?: string (`"BTC"`), `include_history`?: boolean, `range`?: `"24h"` \| `"7d"` \| `"30d"` |
| `get_orderflow_cvd` | Taker CVD delta, buy/sell ratio & aggressor bias | `symbol` (`"BTCUSDT"`), `exchange`?: `"binance"`, `interval`?: `"15m"` \| `"1h"` \| `"4h"` \| `"1d"`, `window_bars`?: 1–48 |
| `get_major_order_walls` | 6-source resting bid/ask major order walls & coverage | `symbol` (`"BTCUSDT"`), `side`?: `"all"` \| `"bid"` \| `"ask"`, `top_n`?: 1–20 |
| `get_hl_smart_money` | Hyperliquid smart-money net exposure, events & Top 30 real liq walls | `coin`?: string (`"BTC"`), `scope`?: `"all"` \| `"smart"`, `include_events`?: boolean, `events_limit`?: 1–50, `min_notional`?: number, `include_walls`?: boolean |
| `get_liquidation_structure` | Top 20 estimated liquidation hotspots & observed forced liquidations | `symbol`?: string (`"BTCUSDT"`), `interval`?: `"15m"` \| `"1h"` \| `"4h"` \| `"1d"`, `range`?: `"24h"` \| `"3d"` \| `"7d"` \| `"30d"` |
| `get_cross_market_oi` | Options OI vs. Futures OI ratio & perpetual derivatives regime | `asset`?: `"BTC"` \| `"ETH"` \| `"SOL"`, `range`?: `"latest"` \| `"30d"` |

Detailed schemas, input parameters, and output contracts are documented in [references/tools.md](references/tools.md). The runtime MCP schema remains authoritative.

---

## Efficient Tool Routing

Always select the smallest sufficient tool set for the user's inquiry:

- *"What is BTC doing right now?"* → `get_market_snapshot` (+ `get_futures_market_stats` for cross-market view)
- *"Where are the critical Gamma levels?"* → `get_gamma_snapshot`
- *"Is volatility expensive or cheap?"* → `get_volatility_snapshot`
- *"Are options traders buying calls or puts?"* → `get_options_flow`
- *"What are whales doing in options?"* → `get_whale_activity`
- *"Which expiry controls the market?"* → `get_expiry_attribution`
- *"Show me today's full market brief"* → `get_daily_observation`
- *"How is BTC structure different from ETH?"* → `compare_market_structure`
- *"Look up the exact quote and Greeks for a specific option contract"* → `get_option_contract`
- *"Analyze a BTC 95k/105k bull call spread"* → `analyze_option_strategy` (+ `get_option_contract` if checking exact legs)
- *"How crowded are futures funding rates and OI?"* → `get_futures_market_stats`
- *"Is active taker flow buying or selling right now (CVD)?"* → `get_orderflow_cvd`
- *"Where are the largest resting bid/ask order walls across exchanges?"* → `get_major_order_walls`
- *"What is Hyperliquid smart money doing / where are their liquidation walls?"* → `get_hl_smart_money`
- *"Where are the main futures liquidation clusters / recent forced liquidations?"* → `get_liquidation_structure`
- *"Compare options OI vs. futures OI leverage"* → `get_cross_market_oi`
- *"4D confluence: Gamma walls + liquidation walls + major order walls + CVD"* → `get_gamma_snapshot` + `get_liquidation_structure` + `get_major_order_walls` + `get_orderflow_cvd`

For multi-step and cross-market inquiries, follow the structured sequences documented in [references/workflows.md](references/workflows.md).

---

## Core Interpretation Principles

When synthesizing research, adhere strictly to GEX Monitor methodology:

1. **Price Action Has Priority**: Market price movement supersedes model assumptions. If spot breaches a Wall or liquidation cluster, report the breakout rather than asserting the model is flawed.
2. **Positive Gamma $\neq$ Bullish**: Positive Gamma dampens volatility and induces mean-reverting dealer hedging; it is never an unconditionally bullish directional signal. Negative Gamma amplifies moves in either direction.
3. **Walls & Liquidation Clusters Are Sensitivity Zones**: Call Walls, Put Walls, Gamma Flip, and liquidation hotspots mark hedging or forced-flow sensitivity zones, never guaranteed support/resistance.
4. **Distinguish Estimated Hotspots vs. Real On-Chain Walls vs. Observed Liquidations**: Never conflate modeled `get_liquidation_structure` hotspots (`estimated_oi_leverage_v1`) with actual Hyperliquid clearinghouse liquidation walls (`get_hl_smart_money`) or realized forced liquidation prints (`recent_liquidations`).
5. **Aggression $\neq$ Open Interest Growth**: Taker buying must be distinguished from net open interest (OI) growth. High volume frequently reflects delta-neutral rebalancing or position liquidation.
6. **Preserve Multi-Leg & Open/Close Evidence**: Multi-leg spread executions and open vs. close flags must be preserved. Never claim to know institutional "whale" intent or sentiment.
7. **No Win-Rate Promises**: Never promise trading win-rates or profitability without complete live quotes, execution slippage models, and historical backtests.
8. **Separate Analytical Layers**:
   - **Observed Data**: Factual trade prints, exchange OI/funding, on-chain positions, and realized liquidations.
   - **Calculated Results**: Model-derived Net GEX, Greeks, volatility surfaces, and estimated liquidation intensity.
   - **Conditional Inference**: Analytical scenarios contingent on specific mechanism triggers.
9. **Timestamp Attribution**: Always disclose data observation time (`as_of`), quoting both UTC and Beijing Time (UTC+8), primary sources, and degradation flags (`partial` / `stale`).
10. **Terminology Precision**: Use the term **"path"** (or in Chinese: **"路径"**). Never use the Chinese term **"剧本"**.

See [references/data-contract.md](references/data-contract.md) for full interpretation principles and freshness contracts.

---

## Data Freshness & Degradation

Inspect response metadata on every call:
- **`meta.availability`**:
  - `ready`: Full data integrity.
  - `partial`: Usable, but specific peripheral fields are degraded; disclose missing items to the user.
  - `missing`: Source unavailable; acknowledge missing data truthfully without inventing numbers.
- **`meta.stale`**: When `true`, explicitly qualify findings with the `stale_reason` and quote timestamp.
- **Recency vs. Freshness**: Do not confuse `pipeline_status` with `activity_status`. If `activity_status="NO_WHALE_ACTIVITY"`, this reflects an absence of large trades in that window, not an infrastructure outage.

---

## Output Structuring

For broad, multi-tool market-structure requests, format responses into this standard research structure:

1. **One-Sentence Conclusion**: High-level cross-market structural stance.
2. **Current Structural Bias**: Dealer gamma regime, volatility state, and perpetual leverage/funding posture.
3. **What Changed**: Shifts in levels, flow, OI, funding, or smart-money net delta.
4. **Key Levels / Zones**: Spot, Gamma Flip, Call/Put Walls, estimated liquidation hotspots, and real Hyperliquid liquidation walls.
5. **Evidence**: Concrete supporting metrics from tools (flow turnover, VRP, OI/funding, whale events).
6. **What to Watch Next**: Catalysts, upcoming expiries, or leverage squeeze zones.
7. **Invalidation Criteria**: Specific price levels or flow/OI divergences that invalidate the structural view.

*Do not force this structured format onto simple, single-metric factual questions.*

### Language Policy
- **English**: Respond in professional financial English.
- **Chinese**: When queried in Chinese, respond primarily in Chinese while preserving standard industry terms in English (`Delta`, `Gamma`, `Vega`, `Theta`, `IV`, `RV`, `VRP`, `Skew`, `RR25`, `GEX`, `Net GEX`, `Call Wall`, `Put Wall`, `Max Pain`, `DTE`, `OI`, `Funding Rate`).
- Standard definitions are available in [references/terminology.md](references/terminology.md).

---

## Entitlement & Auth Failures

If an MCP tool returns `UNAUTHORIZED` or `FORBIDDEN`:
- Inform the user succinctly that GEX Monitor PRO entitlement or authentication is required.
- Do not make repeated automated retry attempts.
- Do not attempt to bypass access restrictions or prompt the user for secret tokens.

---

## Security Guardrails

Agents utilizing this skill must strictly observe these operational boundaries:
- **Prohibited**: Logging, requesting, or transmitting OAuth tokens, authorization codes, Supabase keys, or API secrets.
- **Prohibited**: Bypassing entitlement checks, attempting direct database (SQL) connections, accessing Redis caches, or scraping private web paths.
- **Prohibited**: Inventing unsupported MCP methods or fabricating analytical numbers.
- **Prohibited**: Attempting order placement or trading execution. GEX Monitor is exclusively a research and analytical intelligence tool.
