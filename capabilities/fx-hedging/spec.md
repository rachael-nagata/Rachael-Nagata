# Game Licensing Studio — FX Transaction Hedge Model · Technical Specification

| Field | Value |
|------|------|
| **Created by** | Rachael Nagata |
| **Updated by** | Rachael Nagata |
| **Date Created** | 2026-12-06 |
| **Date Updated** | 2026-12-06 |
| **Version** | 1.1 |
| **LLM Used** (optional) | Claude: reviewed the draft for gaps, looked up dated market inputs, built the Stage 3 workbook from this spec, and drafted wording that I edited |
| **Role** | Treasury Analyst |
| **Audience** | CFO / Director of Treasury |
| **Companion Workbook** | capabilities/fx-hedging/model.xlsx |

---

## 1. Problem Statement

A U.S. video-game studio has invoiced a French publisher EUR 2,600,000 in licensing royalties, payable in 182 days (about six months). The studio budgets in USD, so the value of the receivable depends on the EURUSD rate at settlement. At a spot of about 1.12 the receivable is worth USD 2,912,000. If the euro falls to 1.07, it is worth USD 2,782,000, a USD 130,000 shortfall against budget that could mean underfunded resources, downsizing, or layoffs.

The workbook compares three hedges (forward, money-market, put option) plus a call-based participation strategy and an unhedged baseline, across a range of settlement spot rates, so the CFO can see which protects the budget at what cost.

---

## 2. Inputs: the Named-Range Contract

All values below are **indicative, replaced with live market data at Stage 4** unless marked otherwise. All rates are ACT/360. Quote convention is USD per EUR; a higher quote means the euro has appreciated.

### 2.1 Core Inputs

| Name | Description | Unit | Value | Stage-4 source |
|---|---|---|---|---|
| `FC_AMT` | Foreign-currency receivable | EUR | 2,600,000 | Scenario 4 (fixed, not a placeholder) |
| `S0_in` | Spot rate at inception | USD per EUR | 1.12 (indicative, replaced with live data at Stage 4; Google quote, Oct 30, 2026; ECB reference rate that day 1.1172) | ECB euro reference rate on the Stage-4 date, cited with date |
| `F0_in` | Forward rate | USD per EUR | 1.1705 | Bank quote from Scenario 4; not a placeholder, never substituted |
| `R_USD` | USD interest rate | Annual % | 4.52% annual, ACT/360 (indicative, replaced with live data at Stage 4; Fed H.15 6-month constant-maturity Treasury yield, release of Dec 4, 2026) | Fed H.15 6-month Treasury yield, same date as `S0_in` |
| `R_FC` | EUR interest rate | Annual % | 3.134% annual, ACT/360 (indicative, replaced with live data at Stage 4; 6-month Euribor fixing, Dec 4, 2026) | 6-month Euribor fixing, same date as `S0_in` |
| `K_PUT` | Put option strike | USD per EUR | = `S0_in` (1.12) | Scenario 4: strike at spot |
| `K_CALL` | Call option strike | USD per EUR | = `S0_in` (1.12) | Scenario 4: strike at spot |
| `PREM_PUT` | Put premium per unit of FC | USD | 0.0194 (indicative, replaced with live data at Stage 4) | Scenario 4; bank quote at Stage 4 |
| `PREM_CALL` | Call premium per unit of FC | USD | 0.0296 (indicative, replaced with live data at Stage 4) | Scenario 4; bank quote at Stage 4 |
| `T_DAYS` | Days to settlement | Days | 182 | Scenario 4 |

`K_PUT` and `K_CALL` are formulas pointing to `S0_in`, so they move with spot at Stage 4.

**`S_T_SEL` (scenario cell, in addition to the ten names):** the settlement spot used for the single-point outputs in §8. Typed on the Inputs tab, default = `S0_in`, unit USD per EUR. The Sensitivity tab builds its own `S_T` grid from `S0_in` and does not use `S_T_SEL`.

**Model assumption cells (blue, in addition to the ten names):** `TOL_PARITY` = 0.0005 (USD per EUR), `TOL_MM` = 5,000 (USD), `S_T_LOW` = 1.07 (USD per EUR), `GRID_RANGE` = 0.05, `GRID_STEP` = 0.01. Typed on the Inputs tab; formulas reference them by name.

### 2.2 Derived / Intermediate Values

| Name | Description | Source |
|------|-------------|--------|
| `S_T_grid` | Sensitivity spot grid at settlement | `0.95 × S0_in` to `1.05 × S0_in` in 1% steps (11 rows) |
| `USD_NO_HEDGE` | USD proceeds with no hedge | `S_T × FC_AMT` |
| `USD_FWD` | USD proceeds, forward hedge | `FC_AMT × F0_in` |
| `Borrow` | EUR loan taken today (money-market step 1) | `FC_AMT / (1 + R_FC × T_DAYS/360)` |
| `USD_now` | USD from converting the loan at spot (step 2) | `Borrow × S0_in` |
| `USD_MM` | USD proceeds, money-market hedge (step 3) | `USD_now × (1 + R_USD × T_DAYS/360)` |
| `PREM_PUT_USD` | Put premium cost in USD | `FC_AMT × PREM_PUT` |
| `PREM_CALL_USD` | Call premium cost in USD | `FC_AMT × PREM_CALL` |
| `USD_PUT` | USD net proceeds, put hedge | `FC_AMT × max(S_T, K_PUT) − FC_AMT × PREM_PUT` |
| `USD_CALL` | USD net proceeds, forward-plus-call strategy (proposed) | `FC_AMT × F0_in + FC_AMT × max(S_T − K_CALL, 0) − FC_AMT × PREM_CALL` |
| `F_IMPLIED` | Forward implied by parity | `S0_in × (1 + R_USD × T_DAYS/360) / (1 + R_FC × T_DAYS/360)` |

---

## 3. Tab Architecture

- **Cover:** scenario, author, date, purpose, status, and the data-provenance block (placeholders noted as indicative).
- **Legend-Key:** color code (yellow = inputs, blue = assumptions, green = formulas, gray = outputs) and named-range list with units. The tab is named Legend-Key because Excel tab names cannot contain a slash.
- **Inputs:** the ten named ranges, `S_T_SEL`, and the model assumption cells from §2; the only tab where values are typed.
- **Forward:** forward hedge proceeds.
- **MoneyMarket:** the three-step money-market pipeline, one cell per step, and the parity check.
- **Options:** premium costs in USD, put floor and call participation payoffs at `S_T_SEL`, and the falsifier check block from §7.1.
- **Sensitivity:** proceeds by strategy across the `S_T_grid`, plus the comparison chart.
- **Notes & Assumptions:** the §4 list, market-data sources and access dates, and the live table of §7 validation checks with a status for each.

---

## 4. Assumptions & Constraints

- Rate basis is ACT/360 for both currencies; `T_DAYS/360` is the year fraction. The 360 is written into the formulas, as in §5.
- No transaction costs, bid-ask spreads, or borrowing spreads. Borrow and invest rates equal `R_FC` and `R_USD`.
- Option premiums are paid in USD at inception. This spec subtracts them at face value (USD 50,440 for the put), matching the Stage 1 brief. The template's variant that carries the premium forward at `R_USD` is listed in §9 as an improvement.
- The forward is the bank's quote. Parity with the spot and rates is expected to hold approximately; a large gap triggers a requote request to the bank (the instructor), not a change to `F0_in`.
- The publisher pays in full and on time; counterparty and credit risk are excluded.
- One settlement date; options are European and settle at `S_T`.
- Borrowing capacity is sufficient for the money-market loan.
- Future spot `S_T` is varied deterministically across a grid; no probability weights or volatility model are applied.
- Taxes and accounting treatment are excluded; the model reports pre-tax cash outcomes.
- The placeholder spot (Oct 30, 2026) and placeholder rates (Dec 4, 2026) are from different dates. At Stage 4 all three are replaced with values from one date.
- The 6-month Treasury yield is quoted on an investment basis, not ACT/360. It is used as `R_USD` directly, as a simplification, and the difference is noted in the memo.
- Known data issue: at placeholder values, `F_IMPLIED` is about 1.1277, while `F0_in` is 1.1705. The money-market proceeds are then about USD 2,932,100, roughly USD 111,000 below the forward. The parity and money-market checks in §7 are therefore expected to flag. `F0_in` is not changed; a requote is requested from the bank (the instructor).

---

## 5. Calculation Flow (named ranges only)

**Unhedged.** `USD_NO_HEDGE` equals `FC_AMT` multiplied by `S_T`.

**Forward.** `USD_FWD` equals `FC_AMT` multiplied by `F0_in`.

**Money-market hedge (three cells).**
1. Borrow: compute `Borrow` by dividing `FC_AMT` by (1 + `R_FC` × `T_DAYS`/360), so the receivable repays the loan and its interest exactly.
2. Convert: compute `USD_now` by multiplying `Borrow` by `S0_in`.
3. Invest: compute `USD_MM` by multiplying `USD_now` by (1 + `R_USD` × `T_DAYS`/360).

**Put option (floor).** `USD_PUT` equals `FC_AMT` × max(`S_T`, `K_PUT`) minus `FC_AMT` × `PREM_PUT`.

**Call participation (proposed, confirm with instructor).** Sell the euros forward and buy a call so upside above the strike is retained: `USD_CALL` equals `FC_AMT` × `F0_in` plus `FC_AMT` × max(`S_T` − `K_CALL`, 0) minus `FC_AMT` × `PREM_CALL`.

**Parity reference.** `F_IMPLIED` equals `S0_in` × (1 + `R_USD` × `T_DAYS`/360) divided by (1 + `R_FC` × `T_DAYS`/360).

---

## 6. Sensitivity Plan

- **Grid:** `S_T_grid` runs from `0.95 × S0_in` to `1.05 × S0_in` in 1% steps (11 rows, built from `S0_in`, `GRID_RANGE` and `GRID_STEP` so the grid moves with spot).
- **Columns:** for each `S_T`, show USD proceeds for no hedge, forward, money-market, put, and call strategy.
- **Hedge profit columns:** for each of forward, money-market, put, and call strategy, the USD proceeds minus `USD_NO_HEDGE`, one sub-column per strategy.
- **Winner labels:** an overall-winner label (highest proceeds including no hedge) and a best-active-hedge label (highest proceeds excluding no hedge) for each row.
- **Chart:** one line chart with `S_T` on the x-axis and USD proceeds on the y-axis, one line per strategy.
- **What the chart should let the CFO see:** (a) forward and money-market as flat lines (certainty); (b) the put's floor and its upside above the strike, offset by the premium (optionality); (c) where the unhedged line crosses the forward and the put, which are the break-even euro rates for each choice.

---

## 7. Validation Rules (check figures)

1. **Parity:** `F_IMPLIED` differs from `F0_in` by no more than `TOL_PARITY` (0.0005 USD per EUR). If not, display a visible flag on the MoneyMarket tab and note it in the memo.
2. **Money-market vs forward:** the absolute difference between `USD_MM` and `USD_FWD` is at most `TOL_MM` (USD 5,000, the Stage 5 tolerance from the brief). A failure is reported, not hidden.
3. **Hand checks at placeholder values:** forward proceeds equal USD 3,043,300; put premium total equals USD 50,440; call premium total equals USD 76,960; unhedged at `S_T` = 1.12 equals USD 2,912,000; unhedged at `S_T` = 1.07 equals USD 2,782,000.
4. **Put floor and kink:** for any `S_T` at or below `K_PUT`, `USD_PUT` is constant and equal to `K_PUT` × `FC_AMT` − `FC_AMT` × `PREM_PUT`.
5. **Money-market at S_T:** `USD_MM` does not vary with `S_T`.
6. **Brief's wrong-test:** across `S_T` from `S_T_LOW` (1.07) to `F0_in`, flag any case where `USD_MM` exceeds `FC_AMT` × `F0_in` + `TOL_MM`, or where `USD_PUT` exceeds `FC_AMT` × `F0_in`.
7. **Sensitivity grid:** first row equals `0.95 × S0_in`, last equals `1.05 × S0_in`, step is 1%, and the grid is symmetric around `S0_in`.
8. **No error cells anywhere.** Every output cell is a formula; no hardcoded results; inputs typed only on Inputs.
9. **Sources:** the Notes & Assumptions tab records the source and access date for `S0_in`, `R_USD`, and `R_FC`.
10. **Colors:** cell colors match the Legend-Key: yellow inputs, blue assumptions, green formulas, gray outputs.

### 7.1 Inputs that decide the brief's falsifier

The brief says the forward was the wrong choice if either test below is crossed. These are the inputs that decide each test and where each comes from.

**Test 1: money-market proceeds exceed forward proceeds by more than `TOL_MM`.**
- `USD_MM` = `FC_AMT` × `S0_in` × (1 + `R_USD` × `T_DAYS`/360) / (1 + `R_FC` × `T_DAYS`/360).
- Threshold = `FC_AMT` × `F0_in` + `TOL_MM`, computed by formula.
- Crossed only if `F_IMPLIED` is above (`FC_AMT` × `F0_in` + `TOL_MM`) / `FC_AMT`.

**Test 2: put net proceeds exceed forward proceeds at any `S_T` from `S_T_LOW` to `F0_in`.**
- `USD_PUT` = `FC_AMT` × max(`S_T`, `K_PUT`) − `FC_AMT` × `PREM_PUT`.
- Threshold = `FC_AMT` × `F0_in`.
- With `K_PUT` = `S0_in`, this is crossed at `S_T` = `F0_in` only if `PREM_PUT` is negative, so `PREM_PUT` is the deciding input.

| Input | Decides | Stage-4 source |
|---|---|---|
| `S0_in` | Test 1, and Test 2 through `K_PUT` | ECB euro reference rate, dated |
| `R_USD` | Test 1 | Fed H.15 6-month Treasury yield, same date as `S0_in` |
| `R_FC` | Test 1 | 6-month Euribor fixing, same date as `S0_in` |
| `T_DAYS` | Test 1 | Scenario 4 (182), recomputed from the actual settlement date |
| `F0_in` | Both thresholds | Bank quote; never replaced |
| `FC_AMT` | Both thresholds | Scenario 4 invoice |
| `PREM_PUT` | Test 2 | Scenario 4, then a bank quote at Stage 4 |
| `S_T` | Test 2 | Evaluated at `S_T_LOW` and at `F0_in` in a separate check block on the Options tab, so the 11-row sensitivity grid stays unchanged |

---

## 8. Outputs (gray cells)

| Output | Description | Format |
|--------|-------------|--------|
| Input panel | All named-range inputs with units, sources, and access dates | Top of Inputs tab |
| `USD_FWD` | Forward proceeds | Single gray cell, Forward tab |
| `Borrow`, `USD_now`, `USD_MM` | The three money-market steps | Three gray cells, MoneyMarket tab |
| `PREM_PUT_USD`, `PREM_CALL_USD` | Premium costs in USD | Gray cells, Options tab |
| `USD_NO_HEDGE`, `USD_PUT`, `USD_CALL` | Proceeds at `S_T_SEL` | Gray cells, Options tab |
| `F_IMPLIED`, `PARITY_GAP` | Implied forward, and `F0_in` minus `F_IMPLIED` | Gray cells, MoneyMarket tab |
| `USD_FLOOR_PUT` | Minimum of `USD_PUT` across `S_T_grid` | Gray cell, Sensitivity tab |
| Sensitivity table | Proceeds, hedge-profit columns, and winner labels across `S_T_grid` | Table, Sensitivity tab |
| Sensitivity chart | Line chart of USD proceeds vs. `S_T`, all strategies | Embedded chart |

### 8.1 Computed Base-Case Values

Base-case outcome at `S_T` = `S0_in` = 1.12, at placeholder values. This block is the regression checkpoint for the Stage 3 build and the Stage 4 repopulation; values marked ≈ are rounded.

| Strategy | USD Proceeds (Receivable) | Hedge Profit vs. No Hedge |
|----------|--------------------------:|--------------------------:|
| No hedge | 2,912,000 | — |
| Forward | 3,043,300 | 131,300 |
| Money market | ≈ 2,932,100 | ≈ 20,100 |
| Put option | 2,861,560 | −50,440 |
| Call strategy (proposed) | 2,966,340 | 54,340 |

---

## 9. Limitations & Known Risks

**Limitations.** This specification does not incorporate:
- Partial, layered, or dynamic hedging (a static, full-notional hedge at inception)
- Credit, counterparty, and settlement risk
- Implied-volatility-based option pricing (premia are scenario inputs)
- Accounting treatment (ASC 815 / IFRS 9 hedge accounting)

**Known risks and improvements.**
- The forward is far above what spot and rates imply; see §4 and the requote request.
- The call payoff in §5 is proposed and not yet confirmed.
- Premium future-valuing at `R_USD` and separate day-count bases for each currency are possible improvements to the build.
- The day-count 360 is typed inside the formulas; a named `DAYS_BASIS` cell would be a possible improvement.

---

## Appendix A: Change Log

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 1.0 | 2026-12-06 | Rachael Nagata | Initial specification. AI review added dated market inputs, `S_T_SEL`, the falsifier-inputs section (§7.1), and the template derived-values table. |
| 1.1 | 2026-12-06 | Rachael Nagata | Aligned with the Stage 3 build contract: corrected the color legend, renamed the Legend-Key tab, placed the validation checks on Notes & Assumptions, named the model assumption cells, and added the premium cost outputs. |
