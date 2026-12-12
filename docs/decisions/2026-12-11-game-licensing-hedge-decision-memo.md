# Decision Memo: Hedging the EUR 2.6M Licensing Receivable

**To:** CFO
**From:** Rachael Nagata, Treasury Analyst
**Date:** 2026-12-11
**Re:** Recommended hedge for the French publisher royalty receivable (Scenario 4)
**Supporting work:** [market-data memo](https://github.com/rachael-nagata/Rachael-Nagata/blob/fbf913956463c26277984471e5799095278a22e0/data/2026-12-06-game-licensing-market-data-memo.md) · [validation analysis](../../analysis/2026-12-11-game-licensing-validation-analysis.md) · workbook `capabilities/fx-hedging/model.xlsx`

---

## Recommendation in one paragraph

**Hedge the full receivable with a forward contract, but sign only after the bank confirms the rate.** The quoted forward of 1.1705 would lock in USD 3,043,300, the best certain outcome on the table, but it sits USD 215,809 above what today's spot and interest rates support, so I do not trust it until the bank reconfirms. If the bank requotes near the fair rate of about 1.0875, the forward still wins on simplicity; if it requotes below 1.0875, use the money-market hedge instead. In every case the answer is a certain outcome, not an option, because the brief's priority is protecting the budget, not capturing upside.

---

## A · Exposure summary

We are owed EUR 2,600,000 by a French publisher, payable in 182 days. We budget in USD, so every 1-cent fall in EURUSD costs us USD 26,000. The original budget of USD 2,912,000 was set when spot was about 1.12. Spot is now 1.0801 (ECB, 4 Dec 2026), so the receivable is already worth USD 2,808,260 today, USD 103,740 below that budget before any further move.

## B · Hedge outcomes

All figures are from the workbook, using live market data as of 4 Dec 2026, and were independently reproduced by a separate AI model and by hand.

| Strategy | Outcome | What it means for the decision |
|---|---|---|
| **Forward (at quoted 1.1705)** | USD 3,043,300, fixed | The best certain result, beating every other strategy across the whole ±5% range. Its value depends entirely on the quote being real. |
| **Money market** | USD 2,827,491, fixed | Equally certain, but USD 215,809 below the quoted forward. It is the fair-value benchmark: this is what spot and interest rates actually support. It requires borrowing EUR 2.56M today. |
| **Put (strike 1.0801)** | Floor of USD 2,757,820; rises with the euro | Costs USD 50,440 up front. The floor is USD 69,671 below the money-market result and USD 285,480 below the quoted forward. It beats the quoted forward only if the euro passes 1.1899. |
| **Forward + call** | Floor of USD 2,966,340; rises above 1.0801 | Looks strong, but the entire USD 208,520 advantage over the put comes from the doubtful forward quote. The structure was never confirmed, and the call adds USD 76,960 of premium to bet on a euro rally after the receivable is already hedged. |
| **Unhedged** | USD 2,667,847 to 2,948,673 across ±5% | The baseline. At the brief's downside case of 1.07 it falls to USD 2,782,000, USD 130,000 short of budget. |

## C · Sensitivity interpretation

**If the euro falls**, the forward and money market are unaffected. The put stops the loss at USD 2,757,820 but has already spent USD 50,440 to do so. Unhedged, a 5% fall to 1.0261 leaves USD 2,667,847, USD 244,153 short of the original budget. This is the scenario the brief warns could mean underfunding or layoffs.

**If the euro rises**, unhedged proceeds climb, but even a 5% rise (USD 2,948,673) does not reach the quoted forward's USD 3,043,300. The put participates in the rally but always trails unhedged by its premium. The forward gives up upside only above 1.1705, a level outside the ±5% range we modeled.

**The trade-off:** the forward and money market buy certainty at no up-front cost; the put buys flexibility for USD 50,440; staying unhedged keeps all the upside and all the risk. With the budget already under pressure, certainty is worth more than flexibility here.

## D · Recommendation and the forward-rate problem

**Recommendation: a forward contract on the full EUR 2,600,000, executed only once the bank confirms the rate.**

**The bank's quote and the parity-implied forward do not agree.**

| Item | Rate | USD on EUR 2.6M |
|---|---:|---:|
| Bank quote | 1.1705 | 3,043,300 |
| CIP-implied forward (spot and rates, 4 Dec 2026) | 1.0875 | 2,827,491 |
| **Gap** | **0.0830 (7.6%)** | **215,809** |

**What explains it.** The quote is dated 18 October, seven weeks before the market data, so part of the gap is staleness: spot has fallen from about 1.12 to 1.0801. But staleness explains only about half. Even at a 1.12 spot with today's rates, parity implies about 1.1277, still 0.043 (about USD 111,000) below the quote. To justify 1.1705, USD interest rates would need to be about 20%. Bank spreads and credit costs normally push a client's forward rate *below* fair value, not above it. A quote this far in our favor would give any counterparty a risk-free gain of about USD 215,809, so I treat it as stale or mistaken until the bank confirms it.

**Does it change the recommendation?** It changes *how* we execute, not *what* we choose:

1. **Request a requote from the bank now.** This has not yet been done and is the first action item.
2. **If the bank confirms 1.1705:** sign the forward immediately and lock in USD 3,043,300.
3. **If the requote is near 1.0875:** still sign the forward. It gives about the same USD 2,827,500 as the money market, without borrowing EUR 2.56M.
4. **If the requote is below 1.0875:** use the money-market hedge, which then yields more (USD 2,827,491).

**Why not the put?** Against a fair forward near 1.0875, the put pays off only if the euro rises above about 1.1069, a 2.5% rally from today, and we have no view that a rally is likely. Its floor sits USD 69,671 below the certain alternatives.

**Budget implication.** Unless the 1.1705 quote is confirmed, no hedge restores the original USD 2,912,000 budget; the best certain outcome is about USD 2,827,500. I recommend reforecasting the budget to that figure once the hedge is executed.

## E · Executive justification

- **Cash-flow stability:** the forward fixes the USD amount on the settlement date regardless of where the euro trades.
- **Budget certainty:** we know the number today and can plan staffing and spending against it, which is the outcome the brief prioritizes.
- **Liquidity:** the forward requires no cash up front. The money market requires borrowing EUR 2.56M and uses credit capacity; the put and call require USD 50,440 and USD 76,960 in premium.
- **Optionality:** the forward gives up gains only if the euro rises above the locked rate. Given the budget is already USD 103,740 under water at today's spot, protecting the downside matters more than keeping upside.
- **Premium cost:** zero for the forward, versus USD 50,440 for the put, with no stated view that justifies paying for upside.
- **Accounting (optional):** a forward designated against the receivable may qualify for hedge accounting; this model reports pre-tax cash outcomes only and accounting treatment is out of scope.

---

*Prepared with AI assistance (drafting and arithmetic checks). Figures trace to the workbook and the market-data memo; prompts are logged in prompt-log.md.*
