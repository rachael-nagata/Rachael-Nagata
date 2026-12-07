---
title: Game Licensing Hedge Model Specification
scenario: game-licensing
llm_used: Claude
type: spec
engagement: fx-hedging
capability: fx-hedging
date: 2026-12-06
status: committed
---

## 1. Problem Statement

A U.S. video-game studio has invoiced a French publisher EUR 2,600,000 in licensing royalties, payable in 182 days (about six months). The studio budgets in USD, so the value of the receivable depends on the EURUSD rate at settlement. At a spot of about 1.12 the receivable is worth USD 2,912,000. If the euro falls to 1.07, it is worth USD 2,782,000, a USD 130,000 shortfall against budget that could mean underfunded resources, downsizing, or layoffs.

The workbook compares three hedges (forward, money-market, put option) plus a call-based participation strategy and an unhedged baseline, across a range of settlement spot rates, so the CFO can see which protects the budget at what cost.

## 2. Inputs: the Named-Range Contract

All values below are **indicative, replaced with live market data at Stage 4** unless marked otherwise. All rates are ACT/360.

| Name | Value | Unit | Stage-4 source |
|---|---|---|---|
| FC_AMT | 2,600,000 | EUR | Scenario 4 (fixed, not a placeholder) |
| S0_in | 1.12 (indicative, replaced with live data at Stage 4; Google quote, Oct 30, 2026; ECB reference rate that day 1.1172) | USD per EUR | ECB euro reference rate on the Stage-4 date, cited with date |
| F0_in | 1.1705 | USD per EUR | Bank quote from Scenario 4; not a placeholder, never substituted |
| R_USD | 4.52% annual, ACT/360 (indicative, replaced with live data at Stage 4; Fed H.15 6-month constant-maturity Treasury yield, release of Dec 4, 2026) | Annual % | Fed H.15 6-month Treasury yield, same date as S0_in |
| R_FC | 3.134% annual, ACT/360 (indicative, replaced with live data at Stage 4; 6-month Euribor fixing, Dec 4, 2026) | Annual % | 6-month Euribor fixing, same date as S0_in |
| K_PUT | = S0_in (1.12) | USD per EUR | Scenario 4: strike at spot |
| K_CALL | = S0_in (1.12) | USD per EUR | Scenario 4: strike at spot |
| PREM_PUT | 0.0194 (indicative, replaced with live data at Stage 4) | USD per EUR | Scenario 4; bank quote at Stage 4 |
| PREM_CALL | 0.0296 (indicative, replaced with live data at Stage 4) | USD per EUR | Scenario 4; bank quote at Stage 4 |
| T_DAYS | 182 | Days | Scenario 4 |

K_PUT and K_CALL are formulas pointing to S0_in, so they move with spot at Stage 4.

**S_T_SEL (scenario cell, in addition to the ten names):** the settlement spot used for the single-point outputs in §8. Typed on the Inputs tab, default = S0_in, unit USD per EUR. The Sensitivity tab builds its own S_T grid from S0_in and does not use S_T_SEL.

## 3. Tab Architecture

- **Cover:** title, author, date, purpose, status.
- **Legend/Key:** color code (inputs blue, formulas black, outputs gray), named-range list with units.
- **Inputs:** the ten named ranges from §2; the only tab where values are typed.
- **Forward:** forward hedge proceeds.
- **MoneyMarket:** the three-step money-market pipeline, one cell per step.
- **Options:** put floor and call participation payoffs, premiums, and net proceeds at a chosen S_T.
- **Sensitivity:** proceeds by strategy across the S_T grid, plus the comparison chart.
- **Notes & Assumptions:** the §4 list, sources, and dates.

## 4. Assumptions & Constraints

- Rate basis is ACT/360 for both currencies; T_DAYS/360 is the year fraction.
- No transaction costs, bid-ask spreads, or borrowing spreads. Borrow and invest rates equal R_FC and R_USD.
- Option premiums are paid in USD at inception and are not future-valued; the net-proceeds formulas subtract them directly.
- The forward is the bank's quote. Parity with the spot and rates is expected to hold approximately; a large gap triggers a requote request to the bank (the instructor), not a change to F0_in.
- The publisher pays in full and on time; no credit or timing risk.
- One settlement date; options are European and settle at S_T.
- Borrowing capacity is sufficient for the money-market loan.
- The placeholder spot (Oct 30, 2026) and placeholder rates (Dec 4, 2026) are from different dates. At Stage 4 all three are replaced with values from one date.
- The 6-month Treasury yield is quoted on an investment basis, not ACT/360. It is used as R_USD directly, as a simplification, and the difference is noted in the memo.
- Known data issue: at placeholder values, F_implied is about 1.1277, while F0_in is 1.1705. The money-market proceeds are then about USD 2,932,100, roughly USD 111,000 below the forward. The parity and money-market checks in §7 are therefore expected to flag. F0_in is not changed; a requote is requested from the bank (the instructor).

## 5. Calculation Flow (named ranges only)

**Unhedged.** USD proceeds equal FC_AMT multiplied by S_T.

**Forward.** USD proceeds equal FC_AMT multiplied by F0_in.

**Money-market hedge (three cells).**
1. Borrow: compute the euro loan by dividing FC_AMT by (1 + R_FC × T_DAYS/360), so the receivable repays the loan and its interest exactly.
2. Convert: compute USD_now by multiplying the Borrow amount by S0_in.
3. Invest: compute Proceeds by multiplying USD_now by (1 + R_USD × T_DAYS/360).

**Put option (floor).** Net proceeds equal FC_AMT × max(S_T, K_PUT) minus FC_AMT × PREM_PUT.

**Call participation (proposed, confirm with instructor).** Sell the euros forward and buy a call so upside above the strike is retained: net proceeds equal FC_AMT × F0_in plus FC_AMT × max(S_T − K_CALL, 0) minus FC_AMT × PREM_CALL.

**Parity reference.** F_implied equals S0_in × (1 + R_USD × T_DAYS/360) divided by (1 + R_FC × T_DAYS/360).

## 6. Sensitivity Plan

- S_T runs from 0.95 × S0_in to 1.05 × S0_in in 1% steps (11 rows, built from S0_in so the grid moves with spot).
- For each S_T, show USD proceeds for: unhedged, forward, money-market, put net, call strategy net.
- One line chart: S_T on the x-axis, USD proceeds on the y-axis, one line per strategy.
- The chart should let the CFO see: (a) forward and money-market as flat lines; (b) the put's floor and its upside above the strike, offset by the premium; (c) where unhedged crosses the forward and the put, which are the break-even euro rates for each choice.

## 7. Validation Rules (check figures)

1. **Parity:** F_implied differs from F0_in by no more than 0.0005 USD per EUR. If not, display a visible flag on the MoneyMarket tab and note it in the memo.
2. **Money-market vs forward:** the absolute difference is at most USD 5,000 (the Stage 5 tolerance from the brief). A failure is reported, not hidden.
3. **Hand checks at placeholder values:** forward proceeds equal USD 3,043,300; put premium total equals USD 50,440; call premium total equals USD 76,960; unhedged at S_T = 1.12 equals USD 2,912,000; unhedged at S_T = 1.07 equals USD 2,782,000.
4. **Put floor:** for any S_T at or below K_PUT, put net proceeds are constant and equal to FC_AMT × K_PUT − FC_AMT × PREM_PUT.
5. **Money-market at S_T:** money-market proceeds do not vary with S_T.
6. **Brief's wrong-test:** across S_T from 1.07 to F0_in, flag any case where money-market proceeds exceed FC_AMT × F0_in + 5,000, or where put net proceeds exceed FC_AMT × F0_in.
7. **Sensitivity grid:** first row equals 0.95 × S0_in, last equals 1.05 × S0_in, step is 1%.
8. **No error cells anywhere.** Every output cell is a formula; no hardcoded results; inputs typed only on Inputs.

### 7.1 Inputs that decide the brief's falsifier

The brief says the forward was the wrong choice if either test below is crossed. These are the inputs that decide each test and where each comes from.

**Test 1: money-market proceeds exceed forward proceeds by more than USD 5,000.**
- Money-market proceeds = FC_AMT × S0_in × (1 + R_USD × T_DAYS/360) / (1 + R_FC × T_DAYS/360).
- Threshold = FC_AMT × F0_in + 5,000, computed by formula.
- Crossed only if F_implied is above (FC_AMT × F0_in + 5,000) / FC_AMT.

**Test 2: put net proceeds exceed forward proceeds at any S_T from 1.07 to F0_in.**
- Put net = FC_AMT × max(S_T, K_PUT) − FC_AMT × PREM_PUT.
- Threshold = FC_AMT × F0_in.
- With K_PUT = S0_in, this is crossed at S_T = F0_in only if PREM_PUT is negative, so PREM_PUT is the deciding input.

| Input | Decides | Stage-4 source |
|---|---|---|
| S0_in | Test 1, and Test 2 through K_PUT | ECB euro reference rate, dated |
| R_USD | Test 1 | Fed H.15 6-month Treasury yield, same date as S0_in |
| R_FC | Test 1 | 6-month Euribor fixing, same date as S0_in |
| T_DAYS | Test 1 | Scenario 4 (182), recomputed from the actual settlement date |
| F0_in | Both thresholds | Bank quote; never replaced |
| FC_AMT | Both thresholds | Scenario 4 invoice |
| PREM_PUT | Test 2 | Scenario 4, then a bank quote at Stage 4 |
| S_T | Test 2 | Evaluated at 1.07 and at F0_in in a separate check block on the Options tab, so the 11-row sensitivity grid stays unchanged |

## 8. Outputs (gray cells)

- OUT_UNHEDGED_USD: unhedged proceeds at the chosen S_T.
- OUT_FWD_USD: forward proceeds.
- OUT_MM_BORROW_EUR, OUT_MM_USD_NOW, OUT_MM_USD: the three money-market steps.
- OUT_PUT_NET_USD: put net proceeds at the chosen S_T.
- OUT_CALL_NET_USD: call strategy net proceeds at the chosen S_T.
- OUT_F_IMPLIED: implied forward from parity.
- OUT_PARITY_GAP: F0_in minus OUT_F_IMPLIED.
- Sensitivity table (11 rows by 5 strategies) and the comparison chart.
