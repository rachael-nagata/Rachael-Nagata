## 2026-10-30

**What I asked:** how do i move a file into a different folder on github
**What the assistant produced:** pen analysis/capabilities/README.md, click the pencil.
In the filename box at the top, change the path to capabilities/README.md. (Click in the box, delete analysis/ from the front.)
Commit message: Move capabilities README to top level 
**What was wrong:** created a space in between the file name instead of making a path
**How I caught it:** looked at the file vs the example and realized there was supposed to be a slash not a space

## 2026-10-30
**What I asked:** help fixing the hedging brief
**What the assistant produced:** made up numbers forgot to include the scenario email from the professor
**What was wrong:** was the wrong scenario so I had to change my hypothesis 
**How I caught it:** looked at the professors email with my scenario

## 2026-12-06
What I asked: help writing the Stage 2 spec for my scenario (Scenario 4, game licensing) and putting it in GitHub.
What the assistant produced: a spec with interest rates of 4.00% (USD) and 2.65% (EUR) for R_USD and R_FC. They were not sourced.
What was wrong: those numbers were central bank policy rates, not the 6-month rates the spec needs. The Stage 2 page says rates must come from the market with a source and a date.
How I caught it: I asked the assistant to look up the real 6-month rates. It reported that its earlier numbers were the wrong kind of rate. I replaced them with R_USD = 4.52% (Fed H.15 6-month Treasury yield, Dec 4, 2026) and R_FC = 3.134% (6-month Euribor, Dec 4, 2026), both flagged as placeholders in §2.

## 2026-12-06
What I asked: how to answer my professor's feedback about which inputs decide whether my falsifier thresholds are crossed.
What the assistant produced: a spec whose §7 rule 6 had typed dollar amounts (USD 3,048,300 and USD 3,043,300) and no section explaining which inputs decide those tests.
What was wrong: the spec only listed inputs. It did not connect them to the brief's thresholds or say where each one comes from, so the professor's question was unanswered.
How I caught it: the professor's feedback ("Looking ahead") asked the question directly. I added §7.1, which names the deciding inputs and their Stage-4 sources, and changed rule 6 to use formulas (FC_AMT × F0_in + 5,000 and FC_AMT × F0_in).

## 2026-12-06
What I asked: check my spec against the course's template-spec.md and the Stage 2 page.
What the assistant produced: a spec that used the Stage 2 page's eight sections but had no metadata table, no derived-values table, no hedge-profit columns or base-case table, and no change log.
What was wrong: the Stage 2 page says to start from the template, and mine was missing several of the template's required pieces. The call option payoff was also undefined and the parity check had no tolerance.
How I caught it: I pasted the template and compared it with my spec. I added §2.2, hedge-profit and winner columns in §6, the base-case table in §8.1, the change log, the call formula in §5 (marked "proposed, confirm with instructor"), and a 0.0005 parity tolerance. I removed the university header because I'm writing as the company's analyst.

2026-12-06
What I asked: build the Stage 3 workbook from my committed Stage 2 spec (I gave the assistant the Stage 3 page with the build contract).
What the assistant produced: capabilities/fx-hedging/model.xlsx with all ten named ranges, formulas only, a Cover with a provenance block, a Legend-Key tab, the forward, the three-step money-market hedge, put and call payoffs, a formula-driven ±5% sensitivity table with a chart, and 19 live validation checks.
What was wrong: the build exposed four gaps in my spec. (1) The spec's color legend said "inputs blue, formulas black," but the Stage 3 contract says yellow inputs, blue assumptions, green formulas, gray outputs. (2) The spec named a tab "Legend/Key," which Excel does not allow because tab names cannot contain a slash. (3) The tolerances, the 1.07 test floor, and the grid range and step were never defined in the spec, so they had no named cells. (4) The spec had no tab for the validation checks and no names for the premium costs in USD.
How I caught it: I compared the build with the Stage 3 contract and then opened the workbook in Excel to test it. I fixed the spec (§2.1, §2.2, §3, §7, §8), bumped it to v1.1 with a change-log row, and committed it.

## 2026-12-06
What I asked: double-check all of Stage 3 against the build contract.
What the assistant produced: a mechanical audit of the workbook. It confirmed all ten names point to the right Inputs cells, every formula cell has the right fill color, and the file recalculates with 0 errors across 217 formulas. It also scanned for numbers typed inside formulas.
What was wrong: check 8c had a hardcoded 132 (the number of cells in the sensitivity table), and the Cover still said "Build 1... pre-audit," which no longer matched the spec's v1.1 history.
How I caught it: the scan for constants inside formulas listed the 132. I had the assistant replace it with a formula that counts the table's rows and columns, and update the Cover text. I re-uploaded the corrected model.xlsx.

## 2026-12-06
What I asked: audit whether the workbook's own checks pass at my placeholder inputs.
What the assistant produced: a workbook where checks 1 and 2 show FAIL. The parity gap is 0.0428 (F_IMPLIED 1.1277 against the 1.1705 forward), and money-market proceeds are $2,932,086 against $3,043,300, a gap of $111,214.
What was wrong: the 1.1705 forward from Scenario 4 is far above what spot and the 6-month rates imply, so the forward and money-market hedges cannot match.
How I caught it: the checks table on the Notes & Assumptions tab flagged both failures. I did not force them to pass or change F0_in. I recorded them in the audit note and will ask the instructor for a requote.

## 2026-12-06
What I asked: test the workbook myself in Excel, since the page says "everything was perfect" is a red flag.
What the assistant produced: a list of six tests to run (Name Manager, formula bar on every gray cell, changing S0_in, the checks table, colors, the chart).
What was wrong: [write what you actually found, or write "nothing broke" if that is true].
How I caught it: changed S0_in from 1.12 to 1.10 and confirmed the sensitivity table started at 1.045, K_PUT moved to 1.10, and the money-market result changed; then restored 1.12.

## 2026-12-08
Using only the two attached documents, compute the USD proceeds of every strategy they describe (no hedge, forward, money-market, put, and call strategy) at settlement spot rates of 0.95 × S0, S0, and 1.05 × S0, showing your calculations. Then recommend a strategy to the CFO.

## Appendix A: Raw LLM output
I used the live Stage-4 inputs from the memo. They replace the spec's placeholder values.

Inputs: FC_AMT = EUR 2,600,000; S0 = K_PUT = K_CALL = 1.0801; F0 = 1.1705; R_USD = 4.51%; R_FC = 3.134%; T = 182 days, so T/360 = 0.505556; PREM_PUT = 0.0194; PREM_CALL = 0.0296.

Settlement spots: 0.95 × 1.0801 = 1.026095, then S0 = 1.0801, then 1.05 × 1.0801 = 1.134105. The memo rounds the first and last to 1.0261 and 1.1341.

Calculations

Unhedged = 2,600,000 × S_T

1.026095 gives 2,667,847
1.0801 gives 2,808,260
1.134105 gives 2,948,673

Forward = 2,600,000 × 1.1705 = 3,043,300 at every spot.

Money market (the same at every spot):

Borrow = 2,600,000 / (1 + 0.03134 × 0.505556) = 2,600,000 / 1.0158441 = EUR 2,559,447.82
Convert = 2,559,447.82 × 1.0801 = USD 2,764,459.60
Invest = 2,764,459.60 × (1 + 0.0451 × 0.505556) = 2,764,459.60 × 1.0228006 = 2,827,491

Put = 2,600,000 × max(S_T, 1.0801) − 2,600,000 × 0.0194. The premium total is 50,440.

At 1.026095 and at 1.0801, the floor applies: 2,808,260 − 50,440 = 2,757,820
At 1.134105: 2,948,673 − 50,440 = 2,898,233

Call strategy (forward plus call) = 3,043,300 + 2,600,000 × max(S_T − 1.0801, 0) − 76,960. The premium total is 2,600,000 × 0.0296 = 76,960.

At 1.026095 and at 1.0801, the call expires worthless: 3,043,300 − 76,960 = 2,966,340
At 1.134105, the call pays 2,600,000 × 0.054005 = 140,413, so the total is 3,106,753
Results (USD; hedge profit vs no hedge in brackets)
Strategy	S_T = 1.026095	S_T = 1.0801	S_T = 1.134105
No hedge	2,667,847	2,808,260	2,948,673
Forward	3,043,300 (+375,453)	3,043,300 (+235,040)	3,043,300 (+94,627)
Money market	2,827,491 (+159,644)	2,827,491 (+19,231)	2,827,491 (−121,182)
Put	2,757,820 (+89,973)	2,757,820 (−50,440)	2,898,233 (−50,440)
Call strategy	2,966,340 (+298,493)	2,966,340 (+158,080)	3,106,753 (+158,080)

The money-market, put-floor and forward figures match the memo's workbook and FX Lab results to the dollar.

Recommendation to the CFO

Hedge with a forward, but don't sign at 1.1705 until the bank confirms that rate.

If 1.1705 is confirmed, take it. It beats the money market by USD 215,809. It also beats the put at every rate up to 1.1899 and the unhedged position up to 1.1705, and both of those are above the top of the grid. It locks in USD 3,043,300, which is above the original USD 2,912,000 budget.
The quote is doubtful, though. Spot and interest rates imply a forward of 1.0875. The quoted 1.1705 sits 7.6% above that and would only make sense with a USD rate of about 20%. It is also dated 18 October, when spot was about 1.12. This looks like a stale or mistaken quote, and the requote in memo §3 is still pending. Treat the 3,043,300 as unconfirmed.
If the requote comes back near 1.0875, the forward and money market both give about USD 2,827,500. That is about USD 84,500 short of the old budget, which was set at a spot of 1.12, but it is fixed. The put costs USD 50,440 and would only beat it if the euro rose above about 1.1069 (1.0875 + 0.0194). I'd still choose the certain forward, because the brief's goal is to protect the budget. If the bank's requote is worse than the money-market rate (implied forward below 1.0875), do the money-market hedge instead.
I would not recommend the call strategy as built. It shows the highest proceeds, but only because it sits on top of the unconfirmed 1.1705 forward. Selling the euros forward and also buying a call is not an extra hedge. The receivable is already covered, so the call becomes a separate bet that the euro will rise, at a cost of USD 76,960. The spec also says the payoff structure still needs the instructor's confirmation.

Two things to note:

All three grid spots are below 1.1705. So the table can't show where the unhedged line crosses the forward, as memo §4 item 3 says.
The spec calls for the Fed H.15 rate of 4.52%, but the memo uses Treasury's 4.51%. The memo says this moves the implied forward by less than 0.0001, so the recommendation doesn't change. this was the response
