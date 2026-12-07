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

## Stage 2: Model Specification (Game Licensing, Scenario 4)

**Date:** 2026-12-06
**LLM used:** Claude

### Prompts
1. Gave Claude the Stage 2 page, asked for help writing the spec in GitHub. Claude produced a skeleton and then a full first draft using my scenario email (EUR 2,600,000, 182 days, forward 1.1705, premiums 0.0194 and 0.0296) and my Stage 1 brief.
2. Pasted my professor's feedback from the last sweep ("which inputs in your Stage 2 specification decide whether those thresholds are crossed, and where will each come from?") and asked how to answer it in the spec.
3. Pasted the course's `template-spec.md` and asked Claude to check my spec against it and the Stage 2 page.

### Gaps found and how I fixed them (before / after)

| # | Gap found in my draft | Before | After |
|---|---|---|---|
| 1 | Interest rates had no real source or date | R_USD and R_FC were guesses (4.00% and 2.65%) that turned out to be policy rates, not 6-month rates | R_USD = 4.52% (Fed H.15 6-month constant-maturity Treasury yield, Dec 4, 2026 release); R_FC = 3.134% (6-month Euribor, Dec 4, 2026); both flagged "indicative, replaced with live data at Stage 4" in §2 |
| 2 | Call option payoff was undefined | §5 had no call formula | §5 now defines USD_CALL = FC_AMT × F0_in + FC_AMT × max(S_T − K_CALL, 0) − FC_AMT × PREM_CALL, marked "proposed, confirm with instructor" |
| 3 | Professor's question about the falsifier thresholds was unanswered | §7 rule 6 used typed dollar amounts (USD 3,048,300 and USD 3,043,300) | Added §7.1 naming the inputs that decide each test and their Stage-4 sources; rule 6 now uses FC_AMT × F0_in + 5,000 and FC_AMT × F0_in |
| 4 | Single-point outputs had no defined settlement spot | §8 said "at the chosen S_T" with no input for it | Added the S_T_SEL scenario cell to §2 |
| 5 | Parity check had no tolerance | "within rounding" | "no more than 0.0005 USD per EUR" |
| 6 | Spec did not follow the template | No metadata table, no derived-values table, no hedge-profit columns, no base-case table, no change log | Added all of them (§2.2, §6, §8.1, Appendix A) |

### Accepted / rejected
- **Accepted:** every fix in the table above, the dated market inputs, and the template's derived-values and base-case tables.
- **Rejected:** the university header block in the template (I am writing as the company's analyst, so the UH branding doesn't belong). I also deleted the "Next steps" paragraph because the Stage 2 page asks for no filler.
- **Rejected the template's premium treatment:** the template future-values the option premium at R_USD, but I kept face value (USD 50,440) to match my Stage 1 brief and the Stage 2 page's put formula. I noted the future-value variant as an improvement in §9.
- **Open issue I chose to document rather than hide:** the 1.1705 forward is far above what spot and rates imply (F_IMPLIED is about 1.1277), so the parity and money-market checks will flag. I documented this in §4 and did not change F0_in. I plan to ask the instructor for a requote.
