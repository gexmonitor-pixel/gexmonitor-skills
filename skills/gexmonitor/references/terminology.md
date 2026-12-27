# GEX Monitor Terminology Reference

A concise, professional glossary of options Greeks, Gamma market structure, perpetual futures, and on-chain smart-money terminology used across GEX Monitor research tools and analytics.

---

### Greeks & Volatility

- **Delta**: The rate of change of option price with respect to changes in the underlying asset price ($\partial V / \partial S$). Also represents the directional hedge ratio required by market makers per contract.
- **Gamma**: The second derivative of option price with respect to underlying spot price ($\partial^2 V / \partial S^2$), representing the rate of change of Delta. Quantifies the acceleration of dealer hedging requirements as spot moves.
- **Vega**: Sensitivity of option price to a 1-percentage-point change in implied volatility ($\partial V / \partial \sigma$).
- **Theta**: The rate of option value decay over time ($\partial V / \partial t$), reflecting calendar decay holding spot and volatility constant.
- **IV (Implied Volatility)**: The annualized standard deviation of expected underlying price movements implied by market option quotes via option pricing models (e.g., Black-76).
- **RV (Realized Volatility)**: The annualized historical standard deviation of actual underlying logarithmic asset returns over a trailing sample window (e.g., trailing 7-day or 30-day).
- **VRP (Volatility Risk Premium)**: The spread between implied volatility and realized volatility, formulated in GEX Monitor as $\text{VRP} = \text{IV} - \text{RV}_{30\text{d}}$.
- **Skew**: Asymmetry in implied volatility across strike prices within the same expiration cycle, reflecting market pricing for asymmetric tail risk.
- **RR25 (25-Delta Risk Reversal)**: Implied volatility spread between the 25-delta call and the 25-delta put ($\text{IV}_{25\text{d C}} - \text{IV}_{25\text{d P}}$).
- **Term Structure**: The curve mapping implied volatility across consecutive expiration dates (DTE).

---

### Gamma & Options Positioning Metrics

- **GEX (Gamma Exposure)**: Modeled dollar-value rate of change in dealer aggregate delta per 1% move in underlying spot price.
- **Net GEX**: The net sum of call gamma exposure and put gamma exposure across strikes and expiries.
  - **Positive Net GEX**: Dealers are modeled long gamma (buy dips, sell rallies → volatility dampening).
  - **Negative Net GEX**: Dealers are modeled short gamma (sell breaks, buy rips → volatility amplifying).
- **Gamma Flip**: The spot price threshold where dealer aggregate positioning crosses between positive and negative Net GEX.
- **Call Wall / Put Wall**: Strikes with the largest Call or Put Gamma concentration, acting as key dealer hedging sensitivity zones.
- **Max Pain**: The underlying strike price at which aggregate cash payoff to option holders is minimized at expiration.
- **Options Flow**: Normalized taker executions and block trades aggregated across time windows (1h, 4h, 24h).
- **Expiry / DTE**: Settlement date (typically 08:00 UTC for Deribit crypto options) and calendar days remaining until expiration.

---

### Perpetual Futures, Liquidations & On-Chain Smart Money

- **Perpetual Futures OI (Open Interest)**: Total USD notional value of active, unclosed perpetual futures contracts aggregated across venues (Binance, Bybit, OKX, Hyperliquid).
- **OI-Weighted Funding Rate**: Perpetual funding rate weighted by each venue's open interest share. Positive funding means longs pay shorts; negative funding means shorts pay longs.
- **Funding Z-Score**: Standardized deviation of the current funding rate relative to its trailing historical mean and standard deviation (`get_cross_market_oi`).
- **Retail Long/Short Ratio**: Ratio of long accounts to short accounts on retail-heavy perpetual venues.
- **Cross-Market OI Ratio**: Ratio of Options OI to Perpetual Futures OI (`options_oi_usd / futures_oi_usd`), indicating whether options hedging or perpetual leverage dominates structural positioning.
- **Derivatives Positioning Regime**: Classification of recent price + OI dynamics (`long_build_up`, `short_build_up`, `long_unwinding`, `short_covering`).
- **Estimated Liquidation Hotspot**: Modeled price band (`estimated_oi_leverage_v1`, unit `relative_intensity`) where leveraged perpetual positions are concentrated (`get_liquidation_structure`).
- **Real On-Chain Liquidation Wall**: Verifiable clearinghouse liquidation price cluster derived from live tracked Hyperliquid whale wallets (`get_hl_smart_money`).
- **Observed Forced Liquidations**: Realized forced-liquidation trade prints streamed from futures exchanges (`recent_liquidations`).
- **Hyperliquid Smart Money Net Exposure**: Aggregated `long_notional - short_notional` across tracked high-tier on-chain wallets, along with 24h net delta and ±5%/±10% liquidation proximity.
- **CVD (Cumulative Volume Delta)**: Running net sum of active taker buy notional minus active taker sell notional over a continuous window (`get_orderflow_cvd`), used to identify `buy_dominant`, `sell_dominant`, or `balanced` aggressor flow.
- **Major Order Walls (6-Source)**: Large resting bid and ask limit orders aggregated across Binance/OKX/Bybit perpetuals, Binance/Coinbase spot, and Hyperliquid on-chain liquidity (`get_major_order_walls`).
- **Exact Option Contract Lookup**: Direct resolution of a specific `(asset, expiry, strike, option_type)` instrument returning live dual-denomination quotes, Greeks, and `resolution_status` (`get_option_contract`).
