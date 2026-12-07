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
