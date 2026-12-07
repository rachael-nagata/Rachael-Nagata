# Market-Data Memo: Game Licensing FX Hedge (Scenario 4)

**Prepared by:** Rachael Nagata
**Memo date:** 2026-12-06
**Market data as of:** close of Friday 2026-12-04 (latest close before the retrieval date)
**Workbook:** capabilities/fx-hedging/model.xlsx

## 1. Inputs and provenance

| Input | Value | Source | Data timestamp | Retrieved | Proxy / computation |
|---|---|---|---|---|---|
| `S0_in` | 1.0801 USD per EUR | ECB euro reference rate, ecb.europa.eu | 2026-12-04, published about 16:00 CET | 2026-12-06 | None |
| `R_USD` | 4.51% | US Treasury daily par yield curve, 6-month constant maturity, home.treasury.gov | 2026-12-04 close | 2026-12-06 | Used as quoted (bond-equivalent basis) in an ACT/360 formula; see §2 |
| `R_FC` | 3.134% | 6-month Euribor fixing (EMMI), via euribor-rates.eu | 2026-12-04 | 2026-12-06 | None (Euribor is quoted ACT/360) |
| `F0_in` | 1.1705 USD per EUR | Bank quote, Scenario 4 email from instructor | 2026-10-18 | 2026-10-18 | None; kept as given (see §3) |
| `K_PUT`, `K_CALL` | 1.0801 | Set equal to `S0_in` (scenario convention: strike at spot) | n/a | n/a | Formula = `S0_in` |
| `PREM_PUT` | 0.0194 USD per EUR | Scenario 4 email | 2026-10-18 | 2026-10-18 | Assumption (see below) |
| `PREM_CALL` | 0.0296 USD per EUR | Scenario 4 email | 2026-10-18 | 2026-10-18 | Assumption (see below) |
| `FC_AMT` | EUR 2,600,000 | Scenario 4 email | 2026-10-18 | 2026-10-18 | None |
| `T_DAYS` | 182 | Scenario 4 email | 2026-10-18 | 2026-10-18 | None |

**Assumption: premiums.** The scenario-given premiums are kept. Retail-accessible FX option quotes are unreliable, so the premium stays a stated assumption, not a live market input.

Cross-check on `R_USD`: the Fed H.15 release of 2026-12-04 shows 4.52% for the 6-month constant-maturity yield on 2026-12-03. Using 4.52% instead of 4.51% moves the implied forward by less than 0.0001.

## 2. Rate choices

- **`R_USD`:** the 6-month US Treasury constant-maturity yield. A government yield matching the 182-day tenor, free of bank credit risk. It is quoted on an investment (bond-equivalent) basis rather than ACT/360; converting would lower it to about 4.45% and move the implied forward by less than 0.0004, so I used it as quoted, as the spec states.
- **`R_FC`:** the 6-month Euribor fixing. A euro money-market rate matching the 182-day tenor and quoted on the ACT/360 basis the formulas use. It carries bank credit risk, unlike the Treasury yield; a euro government bill rate would be a possible alternative.

## 3. CIP-implied forward vs the bank's quote

F_implied = S0_in × (1 + R_USD × T/360) / (1 + R_FC × T/360) = 1.0801 × 1.0228006 / 1.0158441 = **1.0875**

| Item | Value |
|---|---|
| Bank quote `F0_in` | 1.1705 |
| CIP-implied forward | 1.0875 |
| Gap (quote minus implied) | 0.0830 per EUR (7.6% of the implied forward) |
| Gap in USD on EUR 2,600,000 | USD 215,809 |
| Forward proceeds at the quote | USD 3,043,300 |
| Money-market proceeds | USD 2,827,491 |

Holding spot and `R_FC` fixed, the quote of 1.1705 would be consistent only with a USD rate of about 20%.

**Decision:** `F0_in` stays at the bank's quote of 1.1705. I did not substitute my own rate. A requote at the current spot was requested from the instructor on [date sent]. Status: [pending / received: new quote].

## 4. Populating the workbook and structural fixes

Live values were entered through the named-range input cells (`S0_in`, `R_USD`, `R_FC`) only. `K_PUT`, `K_CALL` and `S_T_SEL` follow `S0_in` by formula. No formula errors appeared (0 errors across 217 formulas), and the sensitivity table and chart recalculated around the new spot.

Fixes needed (documented, not hidden):
1. **Check 3d held a hardcoded expected value** (USD 2,912,000) tied to the old placeholder spot of 1.12. I re-based it to USD 2,808,260 (2,600,000 × 1.0801), computed independently.
2. **Notes & Assumptions quoted placeholder numbers** in its text. I updated them to the live figures.
3. **Observation, no change made:** the ±5% grid now spans 1.0261 to 1.1341, so it never reaches 1.1705 and the chart cannot show where the unhedged line crosses the forward. The spec fixes the grid at ±5%, so I left it. The falsifier check block still tests at S_T = 1.1705.

## 5. Checks re-run with live data

- **Parity check: FAIL.** Gap 0.0830 against a tolerance of 0.0005.
- **Money-market vs forward: FAIL.** Difference USD 215,809 against a tolerance of USD 5,000.
- **Falsifier tests:** money-market above forward + USD 5,000: NOT CROSSED. Put above forward at S_T = 1.07 and at 1.1705: NOT CROSSED.
- **Other checks:** 14 PASS (hand checks, put floor, flat money-market line, grid, no errors, formulas only).

No input was changed to make a check pass. Both failures trace to the quoted forward, not to a formula error: the workbook's money-market and implied-forward figures match my independent hand calculation to the cent.

## 6. FX Hedging Lab cross-check

| Output | Workbook | FX Lab | Difference |
|---|---|---|---|
| Forward proceeds | USD 3,043,300 | USD 3,043,300 | 0 |
| Money-market proceeds | USD 2,827,491 | USD 2,827,491 | 0 |
| Put net proceeds at S_T = S0_in | USD 2,757,820 | USD 2,757,820 | 0 |
| CIP-implied forward | 1.0875 | 1.0875 | 0 |
| Parity gap (USD on receivable) | +215,809 (quote minus implied) | −215,809 (implied minus quote) | Same size, opposite sign convention |

Resolution: my first Lab run differed from the workbook by USD 26 on the money-market and unhedged figures because I typed spot as 1.08011 instead of 1.0801 (2,600,000 × 0.00001 = USD 26). I also mistyped the call premium as 0.0194 instead of 0.0296; the Lab shows no call output, so no displayed result changed. After correcting both inputs, the Lab and the workbook agree to the dollar. The Lab subtracts the put premium at face value, matching my spec. The parity gap is not a formula error: both tools agree on it, so it reflects the bank's quote of 1.1705 against the CIP-implied forward of 1.0875, and a requote was requested. The Lab has no call output, so the call strategy could not be cross-checked.

## 7. Open items for Stage 5

- Requote from the bank, and whether it closes the gap.
- Confirmation of the call payoff structure (forward plus call, as built).
- The brief's hand figures (USD 2,912,000 and USD 2,782,000) were computed at the old 1.12 spot; Stage 5 reconciliation uses the live spot.
- The grid range relative to the forward (see §4, item 3).

## 8. AI assistance

Claude (web search) was used to retrieve and cross-check the values above. I re-verified each value at its cited source on [date].
