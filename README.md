# Nasdaq Market Direction Dashboard

Hermes skill for judging current Nasdaq/QQQ/NDX market direction from real latest values.

Core frame:

> Liquidity → leverage → flows → retail speculation → options/derivatives → valuation → earnings → rates/credit → AI cycle

## What it does

- Collects public-source actual values with dates and URLs.
- Checks FINRA margin debt/free credit, MMF, Fed liquidity, NFCI, CBOE put/call, AAII/NAAIM, QQQ concentration, ETF volumes, valuation, EPS/earnings, AI capex vs AI revenue, rates, and credit spreads.
- Scores bullish support vs late-cycle risk.
- Produces a Korean, conclusion-first market regime report.

## Install

```bash
hermes skills install https://raw.githubusercontent.com/pinion05/nasdaq-market-direction-dashboard/main/SKILL.md
```

## Use

Ask Hermes something like:

```text
나스닥 현재 상태 실제값 수집해서 판단해줘
```

## Note

This is a research workflow, not financial advice.
