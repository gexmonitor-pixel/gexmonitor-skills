# GEX Monitor Agent Skills

Agent Skills for GEX Monitor — Cross-Market Crypto Options, Perpetual Futures, Liquidation Structure & Hyperliquid On-Chain Smart Money Research.

---

## Installation

### 1. Install Skill & Configure Remote MCP (Recommended)

```bash
npx gexmonitor-connect
```

Or install the skill package directly via the official [Skills CLI](https://skills.sh):

```bash
npx skills add gexmonitor-pixel/gexmonitor-skills --skill gexmonitor
```

### 2. Client-Specific MCP Setup (Claude Code / Hermes Agent)

**Claude Code** (user scope, Streamable HTTP + OAuth 2.1):

```bash
claude mcp add --transport http --scope user gexmonitor https://gexmonitor.com/api/mcp
```

Then start `claude`, run `/mcp`, select `gexmonitor`, and choose **Authenticate** to complete browser OAuth 2.1 sign-in.

**Hermes Agent** (`~/.hermes/config.yaml`, Streamable HTTP + OAuth 2.1):

```bash
hermes mcp add gexmonitor --url https://gexmonitor.com/api/mcp --auth oauth
hermes mcp login gexmonitor
```

---

## What It Gives Your Agent

This skill equips AI agents (including Google Antigravity, Cursor, OpenAI Codex, OpenCode, Claude Code, and Hermes Agent) with specialized methodology, tool routing, and multi-step research workflows across **13 canonical read-only tools**:

- **Market Structure & Snapshots**: Real-time reference spot, Gamma regimes, and distance metrics for BTC, ETH, and SOL.
- **Gamma Exposure (GEX)**: Granular strike-level gamma distribution, Gamma Flip pivots, and Call/Put Wall identification.
- **Volatility Analytics**: ATM Implied Volatility (IV), Realized Volatility (RV), Volatility Risk Premium (VRP), and 25d/10d Risk Reversal Skew.
- **Options Flow & Whale Activity**: Rolling taker volume, buy/sell aggression, institutional block trades, and Open Interest (OI) actions.
- **Expiry Attribution & Option Strategy Analysis**: Per-expiry Gamma concentration, pin risk, and deterministic quote-based Greeks/payoff modeling.
- **Perpetual Futures Market Stats**: Four-venue (Binance, Bybit, OKX, Hyperliquid) aggregated futures OI, weighted funding rate, retail long/short ratio, and 24h–30d history.
- **Hyperliquid On-Chain Smart Money**: Real-time smart-money net exposure, 24h net delta, whale behavior events, and Top 30 real on-chain liquidation walls.
- **Liquidation Structure**: Estimated liquidation hotspots (Top 20 price zones), max long/short pain levels, and observed forced liquidation totals.
- **Cross-Market OI Leverage**: Options OI vs. Futures OI ratio, derivatives positioning regime (`long_build_up` / `short_covering` / etc.), and cross-exchange funding Z-scores.

---

## Live Data & Architecture

- **Skill (Methodology)**: This repository provides analytical workflows, routing logic, interpretation guidelines, and terminology definitions. It contains no static market data.
- **MCP (Live Data)**: Real-time, authenticated cross-market derivatives data is delivered via the GEX Monitor Remote MCP server:
  ```
  https://gexmonitor.com/api/mcp
  ```

Authentication is handled securely through GEX Monitor's OAuth 2.1 / dynamic client registration architecture.

---

## Example Prompts

### English
- *"Use GEX Monitor to analyze current BTC market structure across options and perpetual futures."*
- *"Compare BTC options Gamma walls with futures liquidation hotspots and Hyperliquid smart money positioning."*
- *"How crowded is BTC/ETH futures funding and OI across Binance, Bybit, OKX, and Hyperliquid?"*
- *"Where are the largest real liquidation walls for Hyperliquid whales on BTC?"*
- *"Is BTC implied volatility currently expensive relative to realized volatility?"*
- *"Analyze a BTC 95k/105k bull call spread expiring next month using live quotes."*

### 中文
- *“使用 GEX Monitor 联合分析当前 BTC 的期权 Gamma 墙、合约清算热区与 Hyperliquid 聪明钱持仓。”*
- *“四所合约聚合 OI、资金费率和散户多空比现在处于什么拥挤度？”*
- *“Hyperliquid 链上聪明钱在 BTC/ETH 上最近 24 小时是加多还是加空？真实清算墙在哪里？”*
- *“当前 ETH 的隐含波动率（IV）是否偏贵？VRP 和 25d Skew 水平如何？”*
- *“对比当前 BTC 期权 OI 与合约 OI 的跨市场杠杆结构。”*
- *“评估这个 BTC 牛市看涨期权价差（Bull Call Spread）的盈亏平衡点与希腊字母敞口。”*

---

## Security & Privacy

- **No Secrets in Repository**: This skill repository contains purely declarative Markdown instructions and workflows. No API keys, database credentials, or private secrets are stored here.
- **OAuth Authentication**: Connecting agents authenticate directly against the GEX Monitor Remote MCP endpoint via OAuth 2.1. Users should never manually expose client secrets, database passwords, or bearer tokens.
- **Research Only**: GEX Monitor MCP tools are strictly read-only and analytical. No trading execution or capital movement capabilities exist.

---

## License

[MIT](LICENSE) © 2026 GEX Monitor
