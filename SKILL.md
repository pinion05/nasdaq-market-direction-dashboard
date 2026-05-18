---
name: nasdaq-market-direction-dashboard
description: Use when judging current Nasdaq/QQQ/NDX market direction from real latest values across liquidity, leverage, flows, options, valuation, earnings, rates/credit, breadth, and AI capex ROI. Collect public-source data, date-stamp every value, score bullish vs late-cycle risk, and produce a concise Korean conclusion-first report.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [nasdaq, market-analysis, finance, macro, ai-cycle, leverage, flows]
    related_skills: [financial-instrument-data-workflows, research-verification-and-due-diligence]
---

# Nasdaq Market Direction Dashboard

## Overview

Use this skill to answer: **“나스닥 지금 장세가 어떤 상태냐?”** with actual latest values, not vibe.

Core judgment frame:

> 유동성 → 레버리지 → 수급 → 개인 투기 → 옵션/파생 → 밸류에이션 → 실적 → 금리/신용 → AI 사이클

One-line decision:

> 돈이 들어오나? 그 돈이 현금인가 빚인가? 누가 사고 있나? 실적이 받치나? 금리가 허락하나? AI capex가 revenue로 검증되나?

Output must be Korean, conclusion-first, terse by default. Every data point needs: **value, date, comparison, source URL, interpretation**.

## When to Use

Use when user asks:

- “실제값 수집해서 현재 나스닥 상태 판단”
- “QQQ/NDX 장세 방향성 판단”
- “AI 랠리 진짜인지 과열인지 봐줘”
- “margin debt / free credit / EPS revision / AI capex ROI 같이 봐줘”
- “나스닥 위험 조합 발생했는지 확인”
- “레버리지·옵션·ETF flow 포함해서 시장 상태 판단”

Do NOT use for:

- Single-stock valuation only → use stock-specific finance workflow.
- Portfolio diagnosis → use portfolio workflow if present.
- Pure chart screenshot extraction → use chart-image-analysis.

## Mandatory Style

- Korean 반말.
- Conclusion first.
- No giant tables on Telegram; use bullets.
- Label stale or proxy data clearly.
- Never present model memory as current market data.
- For current date/time, call terminal `date`.
- For arithmetic/scoring, use terminal or execute_code.

## Required Output Shape

Minimum report:

1. **결론**
   - 장세 이름: e.g. `AI 실적이 받치는 유동성 랠리 + 레버리지 과열`
   - 단기 방향: 상방/중립/하방
   - 중기 risk-reward: 좋음/중립/나쁨
   - Bullish score / Risk score

2. **핵심 15개 실제값**
   - FINRA margin debt
   - Margin debt / free credit balances
   - Money market fund assets
   - Equity/Tech/QQQ/SMH/SOXX/TQQQ flows or proxy
   - QQQ/NDX top-10 concentration
   - Nasdaq-100 forward P/E proxy
   - Forward EPS revision / FactSet earnings insight
   - AI capex vs AI revenue
   - CBOE equity put/call ratio
   - 0DTE share if accessible; otherwise label unavailable
   - TQQQ/SOXL/TECL/FNGU/BULZ/SQQQ volume/returns
   - Retail activity proxy: AAII, NAAIM, RTAT if accessible
   - 10Y Treasury / real yield
   - HY/IG credit spread
   - Chicago Fed NFCI/ANFCI

3. **9축 판정**
   - Liquidity
   - Leverage
   - Fund flows / supply-demand
   - Retail speculation
   - Options/derivatives
   - Valuation
   - Earnings/revisions
   - Rates/credit
   - AI cycle

4. **위험 트리거**
   - What would flip from risk-on to danger.

5. **Sources / limitations**
   - Source URLs.
   - Paid/inaccessible data noted.

## Fast Workflow

### 1. Split collection into 3 buckets

For large requests, use 3 parallel subagents or scripts:

- **Macro/liquidity/leverage**
  - FINRA margin debt/free credit
  - ICI MMF
  - Fed assets/reserves/RRP/TGA
  - M2
  - NFCI/ANFCI

- **Sentiment/options/flows/market structure**
  - CBOE put/call
  - VIX/VXN/VVIX/MOVE
  - TQQQ/SOXL/TECL/FNGU/BULZ/SQQQ volumes
  - AAII/NAAIM
  - QQQ top-10 concentration
  - QQQ vs QQEW / NDX vs equal-weight
  - ETF flows if accessible

- **Valuation/earnings/AI/rates-credit**
  - Nasdaq-100 forward P/E proxy
  - S&P 500 forward P/E / FactSet
  - EPS beat/surprise/guidance/revisions
  - Hyperscaler capex and AI/cloud revenue
  - Nvidia data center, TSMC monthly revenue
  - 10Y/2Y/real yield, HY/IG OAS, DXY, USDJPY, oil

### 2. Use primary/public sources first

Prefer official/API sources. Use secondary only when official blocks/paid.

Always preserve source URL.

### 3. Normalize units

- `B = billion`, `T = trillion`.
- Put ratios in `x` or `%` consistently.
- For spreads: report both `%` and `bp` when useful.
- For ETF volume: latest day volume + 20D average.

### 4. Score

Compute two independent scores:

- **Bullish support score**: liquidity, earnings, AI revenue, credit stability, actual inflow.
- **Late-cycle risk score**: leverage, concentration, valuation, options/retail heat, breadth weakness, rates pressure.

Do not force false precision. Simple 0/1/2 per indicator is enough.

Example:

```text
Bullish +2: EPS beat/surprise strong
Bullish +2: AI revenue/cloud/Nvidia/TSMC strong
Bullish +1: MMF dry powder high
Bullish +1: NFCI negative/loose
Risk +2: margin/free-credit ratio rising fast
Risk +1: QQQ top10 concentration high
Risk +1: QQQ >> QQEW breadth weak
Risk +1: real yield near/above 2%
```

## Key Data Sources and Fetch Notes

### FINRA margin debt / free credit

Source:

- `https://www.finra.org/sites/default/files/2021-03/margin-statistics.xlsx`

Fields:

- Customer debit balances = margin debt
- Free credit balances in cash accounts
- Free credit balances in securities margin accounts
- `total free credit = cash free credit + margin account free credit`
- `margin/free-credit ratio = debit balances / total free credit`

Interpretation:

- Margin debt up + free credit flat/down = dangerous leverage.
- Ratio rising above prior month = late-cycle risk.
- Use MoM and YoY if possible.

Pitfall:

- Monthly data; latest often prior month.
- If `openpyxl` missing, parse xlsx XML directly or use LibreOffice conversion.

### ICI money market fund assets

Source:

- `https://www.ici.org/research/stats/mmf`

Interpretation:

- MMF high = dry powder.
- MMF falling + tech inflow rising = FOMO migration risk.
- MMF rising + equities falling = safety preference.

### Fed liquidity

Sources:

- Fed H.4.1: `https://www.federalreserve.gov/releases/h41/current/h41.htm`
- FRED WALCL: `https://fred.stlouisfed.org/series/WALCL`
- FRED WRESBAL: `https://fred.stlouisfed.org/series/WRESBAL`
- FRED WTREGEN: `https://fred.stlouisfed.org/series/WTREGEN`
- NY Fed RRP API: `https://markets.newyorkfed.org/api/rp/reverserepo/propositions/search.json`

Useful formula:

```text
Fed net liquidity proxy = Fed total assets - TGA - ON RRP
```

Interpretation:

- Reserves up + TGA down + RRP down = risk-asset supportive.
- RRP near zero = extra cushion depleted.

### M2

Source:

- `https://fred.stlouisfed.org/series/M2SL`

Interpretation:

- M2 rising + Nasdaq rising = liquidity support.
- M2 flat/down + margin debt up = leverage-led risk.

### Chicago Fed NFCI / ANFCI

Source:

- `https://api.data.chicagofed.org/NFCI/nfci-data-series-csv.csv`

Interpretation:

- Negative = looser than average.
- Positive = tighter than average.
- ANFCI controls for economic conditions.

### CBOE put/call and options stats

Sources:

- Current market page: `https://www.cboe.com/us/options/market_statistics/market/`
- Daily stats page: `https://www.cboe.com/us/options/market_statistics/daily/`
- YCharts proxy if CBOE history incomplete: `https://ycharts.com/indicators/cboe_equity_put_call_ratio`

Interpretation:

- Equity P/C low = call enthusiasm / complacency.
- Index P/C high with equity P/C low = retail optimism + institutional hedge.

Pitfalls:

- CBOE historical CSVs can be stale or end at old dates.
- CBOE current page may show intraday/exchange-specific values, not same as consolidated YCharts series.
- State method/source explicitly.

### 0DTE share

Public exact latest share is often not available without paid datasets.

Acceptable handling:

- Search official CBOE 0DTE page/research.
- If no current value: write `0DTE 최신 share: 공개 무료 소스로 미확인, 점수 제외`.
- Do not invent.

### VIX/VXN/VVIX/MOVE and ETF prices/volumes

Yahoo chart API works for quick values:

```text
https://query1.finance.yahoo.com/v8/finance/chart/QQQ?range=1y&interval=1d
https://query1.finance.yahoo.com/v8/finance/chart/%5EVIX?range=1y&interval=1d
```

Useful symbols:

- Index/vol: `^IXIC`, `^NDX`, `^VIX`, `^VXN`, `^VVIX`, `^MOVE`
- ETFs: `QQQ`, `QQEW`, `SPY`, `IWM`, `SMH`, `SOXX`
- Leveraged/inverse: `TQQQ`, `SQQQ`, `SOXL`, `SOXS`, `TECL`, `FNGU`, `BULZ`
- FX/commodities: `DX-Y.NYB`, `JPY=X`, `CL=F`

Report:

- Latest close/date
- Latest volume
- 20D avg volume
- 1M / 3M / YTD return

Interpretation:

- SOXL/TQQQ volume above 20D avg + huge returns = speculative heat.
- QQQ up much more than QQEW = narrow breadth.

### QQQ top-10 concentration

Primary:

- Invesco QQQ holdings if downloadable/accessible.

Fallback:

- StockAnalysis: `https://stockanalysis.com/etf/qqq/holdings/`

Report top names and total top-10 weight.

Interpretation:

- Top 10 near/above ~45–50% = high concentration.
- Concentration rising with equal-weight weakness = fragile rally.

### AAII sentiment

Sources:

- Official AAII if accessible: `https://www.aaii.com/sentimentsurvey`
- YCharts fallback:
  - `https://ycharts.com/indicators/us_investor_sentiment_bullish`
  - `https://ycharts.com/indicators/us_investor_sentiment_bearish`
  - `https://ycharts.com/indicators/us_investor_sentiment_neutral`

Report:

- Bullish, neutral, bearish
- Bull-bear spread

Interpretation:

- Bullish high + bearish low = crowd optimism.
- Neutral high = undecided, not max euphoria.

### NAAIM exposure

Source:

- `https://naaim.org/programs/naaim-exposure-index/`

Report:

- Latest exposure index
- Prior week
- Last quarter average if visible

Interpretation:

- Above ~80–90 = managers heavily exposed.
- Drop from high = some risk trimming.

### ETF flows

Sources vary and may block.

Try:

- ETF.com daily flows pages
- Benzinga/Yahoo syndication for major flow stories
- ICI combined flows: `https://www.ici.org/research/stats/combined_flows`
- ETF issuers / fund pages

Acceptable if exact flow inaccessible:

- Use reported major flow article with URL/date.
- Label as article-reported, not direct API.

### Valuation

Primary/known public:

- FactSet Earnings Insight: `https://www.factset.com/earningsinsight`
- Nasdaq-100 forward P/E may require proxy; label proxy.
- Public proxy example: `https://vcpscanner.com/market-valuation/nasdaq-100`

Report:

- Nasdaq-100 forward P/E or proxy
- S&P 500 forward 12M P/E
- Compare to 5Y/10Y averages if FactSet provides.

Optional formulas:

```text
Earnings yield = 1 / forward P/E
Equity risk premium proxy = earnings yield - 10Y Treasury yield
PEG = P/E / EPS growth
```

Use execute_code for calculations.

### Earnings / EPS revision

Sources:

- FactSet Earnings Insight
- Yardeni if accessible
- Refinitiv/LSEG summaries if public
- Company guidance / earnings transcripts for mega-cap AI names

Report:

- EPS beat rate
- Revenue beat rate
- EPS surprise magnitude
- Blended EPS growth
- Forward guidance counts if available
- EPS revisions up/down if available

Interpretation:

- Strong beat/surprise and upward revisions = rally supported.
- Price up while EPS revisions down = danger.

### AI capex vs AI revenue

Track both spending and monetization.

Capex group:

- Microsoft
- Alphabet
- Amazon
- Meta
- Optional: Oracle, CoreWeave, xAI if relevant

Revenue/validation group:

- Microsoft Cloud / Azure / AI ARR
- AWS revenue / AI ARR
- Google Cloud revenue/backlog
- Nvidia data center revenue
- TSMC monthly revenue
- Broadcom AI revenue if available
- AMD data center/MI revenue if available

Sources:

- Company IR earnings releases
- SEC 10-Q/10-K
- CNBC/Reuters if official pages block
- Nvidia newsroom
- TSMC monthly revenue release or reliable mirror

Interpretation:

- Capex up + AI/cloud revenue up = real cycle.
- Capex up + revenue slowing/margins pressured = AI ROI concern.

### Rates / credit

Sources:

- 10Y: `https://fred.stlouisfed.org/series/DGS10`
- 2Y: `https://fred.stlouisfed.org/series/DGS2`
- 10Y real/TIPS: `https://fred.stlouisfed.org/series/DFII10`
- HY OAS: `https://fred.stlouisfed.org/series/BAMLH0A0HYM2`
- IG OAS: `https://fred.stlouisfed.org/series/BAMLC0A0CM`
- DXY/FX/oil fallback: Stooq or Yahoo chart API

Interpretation:

- Real yield near/above 2% = pressure on long-duration Nasdaq.
- HY OAS stable/tight = no credit stress.
- HY OAS widening toward 3.5–4.0% = early warning.
- VIX low + MOVE rising = equity calm, rates stress.

## Scoring Template

Use execute_code to avoid mental arithmetic.

Suggested scoring:

### Bullish support

- +2 EPS beat/surprise/revisions strong
- +2 AI revenue/cloud/Nvidia/TSMC strong
- +2 AI capex still paired with revenue/backlog growth
- +1 MMF dry powder high
- +1 Fed/reserves/TGA/RRP liquidity supportive
- +1 NFCI/ANFCI loose
- +1 HY/IG spreads stable
- +1 actual QQQ/tech inflow positive

### Late-cycle risk

- +2 margin/free-credit ratio rising fast or high
- +1 margin debt record/high and accelerating
- +1 QQQ/tech flows record-like
- +1 leveraged ETF volume/returns hot
- +1 equity put/call low / call-heavy
- +1 QQQ top-10 concentration high
- +1 QQQ outperforming QQEW materially
- +1 NDX forward P/E high
- +1 real yield high/rising
- +1 HY OAS widening or credit stress
- +1 AI capex ROI doubts / revenue slowing

Decision:

```text
Bullish > Risk + 3: risk-on supported
Bullish ≈ Risk: trend alive but fragile / late-cycle risk-on
Risk > Bullish + 3: dangerous overheat or deteriorating setup
Credit/EPS break overrides score: defensive
```

## Market Regime Labels

Use one:

- **유동성+실적 동반 risk-on**: liquidity good, EPS good, leverage not extreme.
- **AI 실적이 받치는 유동성 랠리**: AI revenue strong, capex credible, flows positive.
- **late-cycle risk-on**: trend up, but leverage/concentration/valuation high.
- **레버리지 과열장**: margin/free ratio, TQQQ/SOXL, call activity hot.
- **위험 전환 초입**: EPS revisions down or HY widening while prices high.
- **방어장**: credit spreads widening, EPS down, rates up, breadth weak.

## Dangerous Combination Checklist

If many true, warn strongly:

- Nasdaq/QQQ/NDX new highs
- FINRA margin debt resurges
- Free credit balances stagnate/fall
- Margin/free-credit ratio rises
- Tech/QQQ/semiconductor fund inflows record-like
- TQQQ/SOXL volume surges
- Equity put/call low / retail call heat
- 0DTE share elevated if known
- QQQ top-10 concentration rising
- QQEW/equal-weight Nasdaq sluggish
- EPS revisions down
- 10Y real yield rises
- HY spread widens
- AI capex headlines shift from growth to ROI/cost concern

Summary phrase:

> 현금·빚·콜옵션이 AI 대형주만 밀어올리는데, 실적·금리·신용이 더는 받쳐주지 않는 장.

## Verification Checklist

Before final answer:

- [ ] `date` called for current timestamp if saying “현재”.
- [ ] Arithmetic done by tool.
- [ ] Every actual value has date + source.
- [ ] Monthly/weekly/daily frequency differences stated.
- [ ] Proxy values labeled as proxy.
- [ ] Inaccessible paid data not guessed.
- [ ] Source URLs included.
- [ ] Final judgment distinguishes short-term trend from medium-term risk-reward.
- [ ] AI capex and AI revenue both checked.
- [ ] Credit/EPS override considered.

## Common Pitfalls

1. **Using memory as market data.** Memory can define the framework, never current values.
2. **Mixing CBOE methodologies.** CBOE current exchange stats, YCharts consolidated series, and old CSVs can differ.
3. **Calling NDX forward P/E official when using proxy.** Label proxy.
4. **Ignoring publication lag.** FINRA and M2 are monthly; NFCI/ICI weekly; market prices daily/intraday.
5. **Overweighting one indicator.** Margin debt alone misses market-size growth; always pair with free credit and price/flow context.
6. **Treating AI capex as automatically bullish.** It is bullish only if revenue/backlog/margins validate ROI.
7. **Shorting just because valuation high.** If EPS, credit, liquidity, and AI revenue are still strong, short is early.
8. **Declaring bubble without source-backed deterioration.** Need EPS revision down, credit stress, ROI doubt, or liquidity deterioration.

## Example Final Mini-Conclusion

```text
결론: 상승 추세 아직 살아있음. 근데 건강한 상승장 아님.

상태 = AI 실적이 받치는 유동성 랠리 + 레버리지/집중도 과열.
Bullish 10 / Risk 10.
단기: 상방 모멘텀 유효.
중기: risk-reward 나빠짐.

아직 아닌 것: 신용위기, EPS 붕괴, AI 매출 부재.
이미 맞는 것: margin/free 급등, QQQ inflow, SOXL/TQQQ 과열, QQQ top10 집중, QQEW 부진, P/E 부담, real yield 부담.
```
