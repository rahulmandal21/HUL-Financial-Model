# HUL Financial Model — 3-Statement DCF Valuation

**Company:** Hindustan Unilever Limited (NSE: HINDUNILVR)  
**Prepared by:** Rahul Mandal | IIT Kanpur  
**Date:** May 2026  
**Purpose:** Investment Banking / FP&A Placement Project

🔗 **[View Live Interactive Dashboard](https://rahulmandal21.github.io/HUL-Financial-Model/hul_full_dashboard.html)**

---

## Project Summary

Built a complete integrated 3-statement financial model for Hindustan Unilever (market cap ₹5.3L Cr), India's largest FMCG company. The model includes a bottom-up DCF valuation, reverse-DCF, sensitivity analysis, scenario analysis, peer comparison, and ratio analysis — all driven from a single Assumptions sheet.

| Metric | Value |
|--------|-------|
| DCF Implied Price | ₹957 |
| Current Market Price (CMP) | ₹2,262 |
| Downside vs CMP | –57.6% |
| WACC | 10.44% |
| Reverse DCF Implied Growth | 7.10% |
| Historical 5Y Revenue CAGR | 6.51% |
| Gap (Market vs Historical) | +0.59% |
| Terminal Growth Rate | 5.0% |
| FY26 Revenue | ₹64,468 Cr |
| FY26 EPS | ₹64.01 |
| Cash Conversion Cycle | –80 days |
| Interest Coverage | 36.68x |

---

## Files

| File | Description |
|------|-------------|
| HUL – 3 Statement Financial Model.xlsx | Complete Excel model with all 13 sheets |
| hul_full_dashboard.html | Interactive dashboard — open in any browser |

---

## Model Structure (13 Sheets)

| # | Sheet | Description |
|---|-------|-------------|
| 1 | **Assumptions** | Single input sheet — all drivers in one place |
| 2 | **Income Statement** | FY21–FY26 actuals + FY27–31 projections |
| 3 | **Balance Sheet** | FY21–FY26, balanced ✓ |
| 4 | **Cash Flow** | FY21–FY26 cash flow statement |
| 5 | **DCF Valuation** | WACC build, FCF projections, terminal value, implied price |
| 6 | **Reverse DCF** | Implied growth rate market is pricing in at CMP |
| 7 | **Sensitivity Analysis** | 5×5 WACC vs terminal growth rate matrix |
| 8 | **Ratio Analysis** | 15+ ratios across profitability, leverage, valuation, efficiency |
| 9 | **Scenario Analysis** | Bear / Base / Bull implied prices |
| 10 | **Peer Comparison** | HUL vs ITC vs Nestle India |
| 11 | **Football Field Chart** | Valuation range across 4 methods |
| 12 | **Cover Sheet** | Model summary and data sources |
| 13 | **Management Commentary** | Investment thesis and key insights |

---

## WACC Build

| Component | Value | Source |
|-----------|-------|--------|
| Risk-Free Rate (Rf) | 7.05% | India 10Y G-Sec, TradingEconomics, May 2026 |
| Beta (β) | 0.62 | Moneycontrol, May 2026 |
| Equity Risk Premium (ERP) | 5.5% | Damodaran India ERP 2025 |
| Cost of Equity (Ke) | 10.46% | CAPM: Rf + β × ERP |
| Cost of Debt (post-tax) | 5.61% | HUL Annual Report FY26 |
| **WACC** | **10.44%** | Ke × We + Kd × Wd |

---

## Key Findings

**Valuation:** DCF implies ₹957 vs CMP ₹2,262 — a 57.6% downside across all scenarios including the bull case (₹1,473). HUL trades at a structural quality premium.

**Reverse DCF insight:** Market is pricing in 7.10% perpetual growth vs 6.51% historical CAGR — a gap of only 59bps. This confirms the premium is driven by brand moat quality, not irrational growth speculation.

**Moat indicators:**
- Cash Conversion Cycle of –80 days (collects before paying suppliers)
- Near debt-free: ₹1,478 Cr debt vs ₹5.3L Cr market cap
- Interest Coverage: 36.68x
- Dividend Payout: 92.4%
- 19 brands with >₹1,000 Cr annual turnover

**Investment Thesis:** HOLD — accumulate below ₹2,000 where margin of safety improves.

---

## Interactive Dashboard Features

The HTML dashboard includes:
- Live DCF calculator with 4 adjustable sliders (Revenue Growth, EBIT Margin, WACC, Terminal Growth Rate)
- Bear / Base / Bull scenario toggle buttons
- Real-time implied price, upside/downside and verdict
- Revenue & Net Profit bar chart (FY21–FY26)
- Margin trends line chart (FY22–FY26)
- Peer comparison table (HUL vs ITC vs Nestle)
- Scenario implied prices bar chart
- Football Field valuation chart with live DCF line

---

## Data Sources



 Financial statements | Screener.in (consolidated), May 2026 |
 Market data, Beta, CMP | Moneycontrol.com, May 2026 |
 Risk-free rate | TradingEconomics — India 10Y G-Sec, May 2026 |
 Equity Risk Premium | Damodaran India ERP 2025, pages.stern.nyu.edu |
 Peer data | Screener.in, May 2026 |

---

*Built as part of IIT Kanpur placement preparation for Investment Banking and FP&A roles.*
