# Validation Analysis: Game Licensing FX Hedge (Scenario 4)

**Prepared by:** Rachael Nagata
**Date:** 2026-12-11
**Documents under test:** [spec.md](../spec.md) (Stage 2, v1.0) and [2026-12-06-game-licensing-market-data-memo.md](../docs/2026-12-06-game-licensing-market-data-memo.md) (Stage 4)
**Workbook:** capabilities/fx-hedging/model.xlsx
**Decision memo:** [2026-12-11-game-licensing-hedge-decision-memo.md](../docs/decisions/2026-12-11-game-licensing-hedge-decision-memo.md)

---

## 1. Independent LLM run

| Item | Detail |
|---|---|
| Date of run | 2026-12-08 |
| LLM / model | chatgpt |
| Session | Fresh conversation, no history, no project context |
| Documents provided | Exactly two: the Stage 2 spec and the Stage 4 market-data memo |
| Coaching | None: no corrections mid-run, no workbook results shared |
| Prompt | Logged in [prompt-log.md](../prompt-log.md) |
| Raw output | [2026-12-08-game-licensing-llm-raw-output.md](2026-12-08-game-licensing-llm-raw-output.md) (unedited) |

**Prompt used:**

> Using only the two attached documents, compute the USD proceeds of every strategy they describe (no hedge, forward, money-market, put, and call strategy) at settlement spot rates of 0.95 × S0, S0, and 1.05 × S0, showing your calculations. Then recommend a strategy to the CFO.

**LLM's recommendation (summary):** hedge with the forward, but only once the bank confirms 1.1705; if a requote lands below the CIP-implied forward of 1.0875, use the money-market hedge; do not use the call strategy as built.

---

## 2. Comparison: LLM vs workbook

All values in USD. S_T points are 0.95 × S0, S0, and 1.05 × S0 (S0 = 1.0801). Workbook values are from the Sensitivity tab, rows 1, 6 and 11.

| Strategy | S_T | LLM | Workbook | Δ | Diagnosis |
|---|---:|---:|---:|---:|---|
| No hedge | 1.026095 | 2,667,847 | 2,667,847 | 0 | Match |
| No hedge | 1.0801 | 2,808,260 | 2,808,260 | 0 | Match |
| No hedge | 1.134105 | 2,948,673 | 2,948,673 | 0 | Match |
| Forward | all | 3,043,300 | 3,043,300 | 0 | Match |
| Money market | all | 2,827,491 | 2,827,491 | 0 | Match |
| Put | 1.026095 | 2,757,820 | 2,757,820 | 0 | Match (floor binds) |
| Put | 1.0801 | 2,757,820 | 2,757,820 | 0 | Match (at strike) |
| Put | 1.134105 | 2,898,233 | 2,898,233 | 0 | Match |
| Call strategy | 1.026095 | 2,966,340 | 2,966,340 | 0 | Match (call worthless) |
| Call strategy | 1.0801 | 2,966,340 | 2,966,340 | 0 | Match (at strike) |
| Call strategy | 1.134105 | 3,106,753 | 3,106,753 | 0 | Match |

**Rounding check:** the workbook grid displays 1.0261 and 1.1341 but stores the exact values (1.026095 and 1.134105). Unhedged at a rounded 1.0261 would be 2,667,860; the workbook shows 2,667,847, which confirms exact storage. No discrepancy.

**Result:** all 15 computed values match to the dollar. No LLM computation errors and no workbook errors.

---

## 3. Discrepancy diagnosis: judgment calls

The numbers agree, but the LLM had to make five decisions the documents did not settle for it. Each is diagnosed below.

| # | What the LLM did | Diagnosis | Why |
|---|---|---|---|
| 1 | Opened with "They replace the spec's placeholder values" and used the memo's live inputs | Spec ambiguity | Correct choice, but neither document says the memo overrides the spec. The spec's §1, §7 check 3 and §8.1 still show 1.12-based figures. |
| 2 | Used R_USD = 4.51% (Treasury.gov), not 4.52% (Fed H.15) | Spec ambiguity | The spec names Fed H.15 as the source; the memo uses Treasury.gov and lists H.15 only as a cross-check. The LLM resolved it using the memo's sensitivity note. |
| 3 | Treated the bank requote as "still pending" | Memo gap | Memo §3 left the status as the unfilled placeholder "[pending / received: new quote]". The LLM had to guess. |
| 4 | Stated the forward quote "is dated 18 October, when spot was about 1.12" | LLM error | Unsupported. The documents date the 1.12 spot to 30 October, not 18 October, and give no spot for the quote date. Made easier by the spec placing a spot from one date beside a quote from another. |
| 5 | Computed the call strategy as specified, then advised against it as a separate bet on the euro | Spec ambiguity | The spec labels the payoff "proposed, confirm with instructor" and memo §7 lists it as open. The LLM's critique is reasonable; the structure was never confirmed. |

### What the workbook shows that the LLM did not

1. **Winner flip at 1.1125.** The workbook's winner label switches from Forward to Call strategy at S_T = 1.1125, consistent with the break-even of 1.1097 (K_CALL + PREM_CALL = 1.0801 + 0.0296). The LLM did not identify this crossover.
2. **Put vs no hedge break-even at about 1.0607** (K_PUT − PREM_PUT = 1.0801 − 0.0194). The put's hedge profit turns negative between the 1.0585 and 1.0693 grid rows.
3. **Grid named ranges.** The workbook builds the grid from GRID_RANGE and GRID_STEP, which the spec does not define (the spec hardcodes ±5% and 1% steps). The workbook has moved ahead of the spec.

---

## 4. Hand verification

Recomputed by calculator using named-range notation; no Excel. Intermediate values carried to at least six decimal places.

**Inputs:** FC_AMT = 2,600,000; S0_in = K_PUT = K_CALL = 1.0801; F0_in = 1.1705; R_USD = 0.0451; R_FC = 0.03134; T_DAYS = 182; PREM_PUT = 0.0194; PREM_CALL = 0.0296.

### 4.1 Forward proceeds

| Step | Formula | Arithmetic | Result |
|---|---|---|---:|
| 1 | USD_FWD = FC_AMT × F0_in | 2,600,000 × 1.1705 | 3,043,300.00 |

Workbook: 3,043,300. **Match.**

### 4.2 Money-market hedge (three steps)

| Step | Formula | Arithmetic | Result |
|---|---|---|---:|
| 0 | Year fraction = T_DAYS / 360 | 182 ÷ 360 | 0.505556 |
| 1a | EUR interest factor = 1 + R_FC × T_DAYS/360 | 1 + 0.03134 × 0.505556 = 1 + 0.015844 | 1.015844 |
| 1b | Borrow = FC_AMT / EUR factor | 2,600,000 ÷ 1.015844 | EUR 2,559,447.82 |
| 2 | USD_now = Borrow × S0_in | 2,559,447.82 × 1.0801 | USD 2,764,459.60 |
| 3a | USD interest factor = 1 + R_USD × T_DAYS/360 | 1 + 0.0451 × 0.505556 = 1 + 0.022801 | 1.022801 |
| 3b | USD_MM = USD_now × USD factor | 2,764,459.60 × 1.022801 | USD 2,827,490.81 |

Workbook: 2,827,491. **Match** (difference under USD 1, rounding).

Check on step 1: EUR 2,559,447.82 × 1.015844 = EUR 2,600,000, so the receivable repays the loan and its interest exactly.

### 4.3 Put outcome at S_T = 1.026095 (below the strike, so the floor binds)

| Step | Formula | Arithmetic | Result |
|---|---|---|---:|
| 1 | max(S_T, K_PUT) | max(1.026095, 1.0801) | 1.0801 |
| 2 | Gross = FC_AMT × max(S_T, K_PUT) | 2,600,000 × 1.0801 | 2,808,260.00 |
| 3 | Premium = FC_AMT × PREM_PUT | 2,600,000 × 0.0194 | 50,440.00 |
| 4 | USD_PUT = Gross − Premium | 2,808,260 − 50,440 | 2,757,820.00 |

Workbook: 2,757,820. **Match.** Unhedged at the same spot is 2,667,847, so the put protects USD 89,973.

### 4.4 Parity check (supports decision memo Section D)

| Step | Formula | Arithmetic | Result |
|---|---|---|---:|
| 1 | F_IMPLIED = USD_MM / FC_AMT | 2,827,490.81 ÷ 2,600,000 | 1.087496 |
| 2 | PARITY_GAP = F0_in − F_IMPLIED | 1.1705 − 1.087496 | 0.083004 |
| 3 | Gap in USD = PARITY_GAP × FC_AMT | 0.083004 × 2,600,000 | 215,809 |

Workbook and memo §3: F_IMPLIED 1.0875, gap USD 215,809. **Match.**

### 4.5 Call strategy at S_T = 1.134105 (above the strike)

| Step | Formula | Arithmetic | Result |
|---|---|---|---:|
| 1 | Forward leg = FC_AMT × F0_in | 2,600,000 × 1.1705 | 3,043,300.00 |
| 2 | Call payoff = FC_AMT × max(S_T − K_CALL, 0) | 2,600,000 × (1.134105 − 1.0801) = 2,600,000 × 0.054005 | 140,413.00 |
| 3 | Premium = FC_AMT × PREM_CALL | 2,600,000 × 0.0296 | 76,960.00 |
| 4 | USD_CALL = 1 + 2 − 3 | 3,043,300 + 140,413 − 76,960 | 3,106,753.00 |

Workbook: 3,106,753. **Match.**

**Reconciliation:** all five hand-verified outcomes agree with the workbook and the LLM to the dollar (the money market within USD 1 of rounding).

---

## 5. Spec retrospective

The test showed that the two documents were complete enough to compute: a fresh LLM reproduced all 15 values to the dollar. The memo's single provenance table, which restated every live input with its source and date, is the main reason. The weaknesses were not in the formulas but in **precedence, sourcing, and unfinished status items**. Each one forced the LLM to guess, and a less careful reader could have guessed differently.

My own predictions before the run were partly wrong. I expected the LLM to mix in the spec's 1.12 placeholder figures and to convert the Treasury yield to an ACT/360 basis. It did neither.

**What the LLM got wrong or had to guess, and what it reveals:**

1. **Which document wins.** The LLM had to declare that the memo's values replace the spec's. The spec still carries 1.12-based figures in §1, §7 check 3 and §8.1, and nothing says they are superseded. *v2 would* add a precedence rule at the top of §2 ("At Stage 4, the market-data memo's values supersede every placeholder in this spec") and move placeholder-based check figures into a clearly labeled appendix.

2. **Two sources for one rate.** The spec names Fed H.15 (4.52%) for R_USD; the memo uses Treasury.gov (4.51%). The LLM resolved it only because the memo happened to include a sensitivity note. *v2 would* name one primary source per input and list any cross-check source separately.

3. **The rate-basis contradiction.** §2 says "All rates are ACT/360," but §4 says the Treasury yield is on an investment basis and is used unconverted. The LLM followed the simplification, but the spec contradicts itself. *v2 would* state the basis on the R_USD row itself: "bond-equivalent yield, used as quoted in an ACT/360 formula, not converted."

4. **An unfilled placeholder in the memo.** The requote status was left as "[pending / received: new quote]", so the LLM guessed "pending." This is a gap in the memo, not the spec, but it changes the recommendation. *v2 practice:* no bracketed placeholders in committed documents; write "pending as of [actual date]" instead.

5. **Dates placed side by side without explanation.** The LLM claimed spot was about 1.12 on the forward-quote date (18 October). The spec gives 1.12 for 30 October and no spot for 18 October. *v2 would* record the spot on the forward quote date, or state that it is unknown.

6. **An unconfirmed strategy.** The call strategy is labeled "proposed, confirm with instructor," and the LLM critiqued it as a speculative add-on. *v2 would* either confirm the structure and state its purpose (participation above K_CALL on top of the forward) and rename it "forward plus call," or drop it.

7. **Spec drift from the build.** The workbook uses GRID_RANGE and GRID_STEP named ranges that the spec never defines; the spec header still says the workbook is "not yet built"; and the spec says S_T_SEL is typed on Inputs while the memo says it follows S0_in by formula. *v2 would* update the named-range contract and header to match the built workbook.

**Overall:** the documents passed the computation test but not the judgment test. A reader could reproduce every number, yet still had to decide on their own which values counted, which source to trust, and whether the forward quote was still live.

---

## 6. AI assistance

Claude was used to check the comparison and hand-verification arithmetic, and to help organize and draft this document. I recomputed each hand-verification line by calculator and edited the retrospective. Prompts are logged in prompt-log.md.
