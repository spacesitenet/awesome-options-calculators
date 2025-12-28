# Awesome Options Calculators & Payoff Tools

A curated list of reliable, practical options calculators and payoff tools. Focus: **real trading scenarios** (breakevens, payoff diagrams, IV changes, theta decay, and earnings IV crush).

If you’ve ever been “right on direction” and still lost money because of volatility collapse or time decay, these tools help you model that before placing the trade.

---

## Contents

- [Core Concepts](#core-concepts)
- [Online Calculators](#online-calculators)
  - [Scenario-first tools](#scenario-first-tools)
  - [Earnings / IV crush tools](#earnings--iv-crush-tools)
  - [Strategy payoff tools](#strategy-payoff-tools)
- [Learning Resources](#learning-resources)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

---

## Core Concepts

- **Breakeven**: The underlying price where your position transitions from loss to profit at expiration.
- **Payoff diagram**: The P/L curve across underlying prices (typically at expiration).
- **Theta decay**: Daily time decay that reduces extrinsic value as expiration approaches.
- **Implied volatility (IV)**: Market-implied expected volatility; higher IV generally increases option premiums.
- **IV crush**: Post-event drop in IV (often after earnings) that can reduce option value even if price moves your way.

---

## Online Calculators

### Scenario-first tools

Tools that make it easy to test **price move + time held + IV change** and understand how those factors interact.

- **Payoff Curve — Options Calculator (Single Call/Put)**  
  Scenario-based P/L for calls/puts with **Greeks**, **theta decay**, and **IV change** modeling.  
  https://www.payoffcurve.com/options-calculator/

### Earnings / IV crush tools

Tools focused on modeling the impact of an **IV drop after earnings** (or other catalysts).

- **Payoff Curve — IV Crush Calculator**  
  Model post-earnings scenarios: expected IV drop, days after earnings, and price move to estimate P/L.  
  https://www.payoffcurve.com/iv-crush-calculator/

### Strategy payoff tools

Tools to visualize payoff diagrams and compute breakevens for multi-leg strategies.

- **Payoff Curve — Straddle Calculator**  
  Long/short straddle payoff visualization with **breakevens**, **implied move**, and scenario tables.  
  https://www.payoffcurve.com/straddle-calculator/

---

## Learning Resources

A few high-signal topics to understand before relying on any calculator:

- **Breakevens & payoff at expiration vs. before expiration** (theta + IV matters)
- **Implied move vs. realized move** (especially around earnings)
- **Greeks basics** (delta/vega/theta and how they interact)

If you have links to high-quality explainers (non-promotional, accurate), PRs are welcome.

---

## Contributing

Contributions are welcome if they improve usefulness.

### Guidelines

- Add tools you’ve actually used or verified.
- Prefer calculators that:
  - clearly state assumptions (e.g., pricing model, IV treatment)
  - allow scenario testing (price/time/IV)
  - avoid misleading “guaranteed profit” framing

### Format

Add a bullet under the best fitting section:

```md
- **Tool Name** — One sentence on what it does and what makes it useful.  
  https://example.com
```

#### Disclaimer
This repository is for educational purposes only and is not investment advice. Options involve risk and are not suitable for everyone. Always verify assumptions and outputs before trading.
