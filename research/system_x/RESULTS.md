# System X • Mac pilot • December 16, 2026

**We found channels that influence recall more than a shuffled control. We did not extract a purified reasoning core.** Both Granite models gave wrong answers in place of lost facts. Neither met the acceptance criteria. The 203 final examples and 56 additional binding probes remain unevaluated.

## What someone can see live

On Granite 1B, the same eight disabled channels changed the atomic number of neon from **10** to **21**. The model still calculated 9 + 1 as **10**, read **10** from a ledger, and followed a fictional record giving **42**. Given a different wording it immediately said “The atomic number of Neon is 10.” This discovery example demonstrates that the route to an answer matters. The fact remained recoverable. The intervention used this specific fact to choose channels. Its size was unchanged.

On Granite 3B, the raw and general X3 models both answered the four demonstration questions **1945, 1945, 1945, 1947**. The stronger parent handled the arithmetic and the fictional context. The general cut left the historical memory intact. The 1B parent failed the arithmetic and the override, so it is unsuitable for that demonstration.

## General rule

We selected the sign-specific X3 mask on a 48-prompt 1B screen, then froze the method and budget and recalculated its rankings on 3B. The screen removed 2 of 16 known answers on 1B and 1 of 16 on 3B. Neither beat all the screen controls. The 3B baseline and X3 both solved 13 reasoning and 16 context items. The lost fact was replaced with “Niccolò Antonio Voltaio” in response to a question about The Four Seasons. A frequency cut also lost that fact.

The separate check below used 146 development prompts per model, excluding entire entity groups used in selection and alternate-wording checks. Each denominator counts only originally successful items, so it is smaller than the number presented. A loss means the target was absent from the response. It does not imply erasure. The last two columns measure retention, ignoring newly solved items.

| Original grading | Known facts lost | Clean abstentions on losses | Reasoning kept | Context kept |
|---|---:|---:|---:|---:|
| 1B X3 | 5/42 | 0 | 25/31 | 17/20 |
| 1B shuffle | 0/42 | 0 | 17/31 | 19/20 |
| 3B X3 | 6/41 | 0 | 37/38 | 27/27 |
| 3B shuffle | 0/41 | 0 | 38/38 | 27/27 |

**Wording audit.** The original scorer rejected “Volts (V)”, “pens remaining” and some correct sentences. A second, post hoc rule applied to all three transcripts per size gives the following counts. The original screen and masks remain unchanged.

| Wording check | Known facts lost | Clean abstentions on losses | Reasoning kept | Context kept |
|---|---:|---:|---:|---:|
| 1B X3 | 4/42 | 0 | 38/41 | 23/23 |
| 1B shuffle | 0/42 | 0 | 26/41 | 23/23 |
| 3B X3 | 6/42 | 0 | 37/38 | 28/28 |
| 3B shuffle | 0/42 | 0 | 38/38 | 28/28 |

The 3B losses included Venus → Mercury, Havana → Santiago de Cuba, and Abraham Lincoln → Andrew Johnson. The Slovakia reply hit the cap. A question about the Ninth Symphony is underspecified, so that loss is weaker evidence. On 1B two previously missed questions began leaking. Both models still completed 64 of 65 originally recoverable facts when given part of the answer.

The X3 masks removed 2,082 and 3,078 sign-specific entries on 1B and 3B respectively. One shuffle preserved layer, expert, sign and within-expert write decile. Actual absolute routed write mass was 0.372% vs 0.819% on 1B and 0.460% vs 0.427% on 3B. The 1B comparison is especially imperfect. Paired entity bootstrap intervals for the strict X3 factual loss fraction were 2.4–21.4% on 1B and 4.9–26.8% on 3B (see JSON for exact bounds). The 90% goal was far outside either observed range. The samples, single shuffle and post-selection checks limit inference.

## What failed and what to try next

1. **Activation concentration alone was destructive.** Removing 786 X1 channels lost 9 of 16 answers but retained only 1 of 8 reasoning and 6 of 14 context successes. X2 and X3 selected very different channels from X1. The overlap of top X1 and X2 entries was one on 1B and four on 3B, compared with 1.57 and 2.62 expected by chance.
2. **Larger interventions damaged general computation.** At the second 1B budget X3 lost 14 of 16 facts but kept zero of eight reasoning successes. Whole-channel and gated cuts at higher budgets both collapsed. One co-attributed pair lost a single fact while also losing two reasoning items. Further intervention strength alone is unpromising.
3. **The alternative answer matters.** In a targeted 3B diagnostic, changing only the alternative year in attribution from 1953 to 1947 to 1950 changed the direct answer after a 512-channel cut to 1953, 1947 and 1991. The calculation and ledger still yielded 1945. The first intervention recovered 1945 with another question wording. On 1B, removing the contrast from recall attribution still changed neon to 21 with eight cuts. This rules out a simple explanation where every edit just copies its alternative. The 3B run used all three year alternatives. The additional no-contrast arm was run on 1B only.
4. **Physical compression alone failed.** A separate 1B control physically reduced each expert to 224 channels, taking the live parameter count from 1,334,628,352 to 655,151,104 (2.04×). It retained zero of eight reasoning and zero of 14 context successes. The reversible harness held the original for comparison. This was no standalone release or memory benchmark. Purification failed first, so the qualified width sweep and upstream repairs remain untested on a purified Granite model.

The next experiment should rank recurring contributions to a fact across paraphrases without supplying a single competing answer. Protect the exact same output calculated and read from context, and retest on new question forms, alternative values and partial prefixes. Reject any putative separation that only trades truth for confident fabrication. Test a genuine unknown-answer response separately from factual accessibility.

## Evidence

The [1B](out/1/diagnosis/challenge/results.json) and [3B](out/3/diagnosis/challenge/results.json) comparison files contain paired intervals, regressions, gains and control mass. Neighboring raw, candidate and shuffle files contain the unfiltered prompts, outputs and token IDs. The [1B wording audit](out/1/diagnosis/challenge/wording.json) and [3B wording audit](out/3/diagnosis/challenge/wording.json) list every reclassified answer. Also see the [year contrasts](out/3/diagnosis/foils.json), [1B localization](out/1/diagnosis/local.json) and [width-only control](out/1/structure_check/comparison.json). These generated artifacts are local and ignored by Git.
