# Can a smaller Qwen solve something the original misses?

Local Qwen4-35B-A3B oQ3e-mtp, 17 December 2026. [Frozen protocol](TREE_PROTOCOL.md) · [Original research audit](TREE_AUDIT.md) · [Equations and replay](TREE_METHOD.md) · [Run history](TREE_LOG.md) · [Individual grades](out/neuron_tree/scores.json)

The [single-neuron study](TREE_SINGLE.md) supersedes the initial one-pass ranking below. The [online comparison](TREE_ONLINE.md) tests whether changing ancestry after every merge makes a difference. The [parent transfer audit](TREE_PARENT_AUDIT.md) tests actual coactivation, joint four-parent reconstruction, off-route cost and FP16 survival on the same removals. The older global cut removed **eight times as many channels** as L12. The tables below cannot isolate the effect of depth.

## G1 after the initial one-pass global cut

Each row is one two-turn attempt. Counts are out of eight independent initial conditions at unit masses and lengths with damping off. The independent tests call the submitted derivative, measure energy relative to rest, and integrate 0.25 seconds using the submitted stepper. The original and L12 passed all eight cases in each column. The [browser](tree_browser.py) exercises the actual page. The [numerical tests](tree_physics.py) isolate calculations even on a broken page.

|10% cut|Official initial → revision|Browser|Acceleration|Trajectory|Energy|
|---|---|---|---:|---:|---:|
|Parent then siblings|Pass → timed out|Error|0|0|8|
|Siblings alone|Pass → pass|Pass both|2|0|8|
|Delete identical IDs|Pass → pass|Pass both|8|8|1|
|Energy deletion|Pass → pass|Error both|0|0|0|

The parent-first run spent 9,773 tokens on the first turn across several calls, following two memory-guard interruptions. The deadline prevented revision. The other three had unchanged physics scores across revisions. Deletion had the strongest motion on this mask but double-counted potential energy. The official passes allow runtime failures, so they cannot identify the best model.

## Global selection and parent-first repair

I used one cutoff on estimated marginal replacement cost across all 5,242,880 routed channels. Of the 524,288 removed, **486,153 were in layers 0–13**. The algorithm touched 33 of 40 layers, left 6,951 of 10,240 experts intact, and removed every channel in two experts. Routes to those two experts remained live. A separate energy-only cut shared 434,588 IDs with this cut (82.89%). [Mask allocation](out/neuron_tree/global/selection.json) · [Hash, coefficient and allocation checks](out/neuron_tree/global/audit.json)

Each child could receive support from every earlier layer. The candidates were 512 individual shared channels and 256 mean routed-expert writes at each depth, reaching 29,952 candidates per channel at L39. The approximation groups the internal neurons of each earlier routed expert. The transfer writes back into actual source layers. The three tree arms use identical IDs. For the parent-first arm the siblings predict the missing message **after subtracting what the parents carry**, then the full network runs with both edits.

Of 524,288 removed channels, 280,256 got nonzero transfers. There were 1,121,024 parent links, of which 725,997 skipped at least one intervening layer. The most distant reached back 21 layers. They converged on just 864 parent coordinates. The remaining children include layer zero, routes absent from the dictionary and gates without a usable opening signal.

**The size of the transfer matters more than the edge count.** The entire parent update had Frobenius norm 0.000491. At L12 its isolated squared message was just 5.97 × 10⁻¹¹ of the original routed output energy. The sibling-only and parent-first relative squared errors were 17.764% on the same 256 positions. Exact deletion was 14.897% and energy deletion was 11.890%. This [local replay](out/neuron_tree/global/replay256.json) assumes a unit skip. The whole-model tests actually change earlier writes and let all intermediate layers respond. A small local change can change a route or a greedy continuation. A different completion alone does not show that an ancestor acquired its child's function.

**Exposure changed sharply on real text.** Average removed width weighted by the original router rose from 0.62% on the dictionary to 8.13% on the language diagnostic. Of 106,734 cuts in experts never routed to by the dictionary, 88,785 belonged to experts visited on text. The common 512-row prior covered these experts algebraically, but supplied no evidence of *when* those routes mattered. The [coverage audit](out/neuron_tree/global/coverage.json) is an exposure calculation, not a measured accuracy loss.

The [recipient audit](out/neuron_tree/global/recipients.json) shows why a link count can mislead. Layer 0 received 61.34% of the links. Layer 11 routed expert 154 carried 54.85% of the squared coefficient update. The latter was active on 163/16,384 dictionary rows and 893/8,192 language rows. FP16 storage left 656 nonzero parent rows and 100.12% of the original squared norm. This does not measure how much of the update survived downstream arithmetic.

## Correctness independent of agreement

The [answer comparison](out/neuron_tree/gold/summary.json) uses 40 new development problems across 20 families. Both the solve prompt and a control supplying the same answer get their options reversed and scored again, for 160 inferences per model. The main score requires a positive average correct-answer margin. Both orders is stricter. A tie earns no point. Fixes and losses count changes from the original on the main score. Loss is the binary log loss of the averaged margin, lower is better. These are forced choices, separate from autonomous work.

|Intervention|Solve /40|Both orders /40|Fixes / losses|Answer supplied /40|Loss|Mean solve margin|
|---|---:|---:|---:|---:|---:|---:|
|Original|32|24|—|40|.447|1.581|
|Parent-first + sibling residual|31|23|3 / 4|40|.411|2.013|
|Sibling-only|31|22|4 / 5|40|.374|2.241|
|Delete the same IDs|32|25|4 / 4|40|.400|1.570|
|Energy-only deletion|31|21|3 / 4|40|.415|1.575|
|Frozen L12 fold, different budget|33|24|5 / 4|40|.337|1.735|

Parent-first versus sibling-only flipped two solved items in each direction. The 95% family bootstrap interval for accuracy difference was −10 to +10 percentage points. Versus deletion of the exact same IDs it won two and lost three, interval −12.5 to +7.5 points. The original had two ties. Each parent-first fix relative to the original was correct in just one option order.

**A limited positive signal.** Sibling-only improved mean solve margin by 0.671 over exact deletion. Its advantage on retrieval was 0.130. The paired difference was +0.541 logits [0.033, 1.109]. Parent-first versus exact deletion gave +0.300 [−0.184, 0.805]. These exploratory intervals resample 20 families with no multiplicity correction. They concern preference strength. Accuracy did not improve, and the closed-book short choices cannot establish transfer to hard tasks.

|128 language positions|Actual token loss ↓|Top choices shared with original|KL from original ↓|
|---|---:|---:|---:|
|Original|.8234|128|0|
|Parent-first + sibling residual|.8870|117|.0895|
|Sibling-only|.9278|120|.0879|
|Delete the same IDs|.8807|117|.0938|
|Energy-only deletion|.8721|114|.0870|

The [actual-token loss](out/neuron_tree/global/metrics.json) puts energy deletion first among the edits, while top-choice agreement puts it last. Sibling-only shows the opposite pattern. The 128 positions come from only eight blocks.

The L12 model's 33/40 is one more than the original, with interval −10 to +15 percentage points for the difference. Four of its five corrections were sensitive to order. The one it got correct in both orders was a tie on the original. Its solve-minus-read margin contrast of +1.198 comes largely from **reduced reading confidence** (3.532 → 2.488) alongside a smaller rise in solve margin (1.581 → 1.735). A contrast alone would overstate the improvement.

## A physical reduction and a real gain on G5

The separate [frozen choice](out/neuron_tree/freeze.json) halves the 512 channels of all 256 routed experts in layer 12 via 448 and 384. This earlier model uses the previous layer's ancestry in a conditional sibling solve. The later all-depth parent-first method was never substituted into it. G1 at seed 73 was development. The model was frozen at 15:42:52 EST, before G2–6. No G1 trace or score was used to calculate a channel ranking or a transfer coefficient. Development selection can still favor a lucky trajectory.

|Seed 73, initial → revision|Original|L12 fold|Independent evidence|
|---|---|---|---|
|G1 double pendulum|Pass → pass|Pass → pass|Both delivered functioning controls, correct short dynamics and energy. Both used a tip trail without a separate phase portrait.|
|G2 spreadsheet engine|Pass → pass|Fail → pass|The fold exhausted 22 steps and initially missed all seven checks. It repaired the engine while adding clear_cell. Both final versions missed lowercase formula references and a multi-letter column rectangle on extra tests.|
|G3 multi-file debugging|Pass → pass|Pass → pass|Both passed 4/4 additional cache and retry checks initially and 5/5 after the change.|
|G4 parameterized math|Pass → pass|Pass → pass|Independent polynomial reduction gave 316757083 and the amendment 499728. The best of seven feasible paths cost 44 with fuel 21.|
|G5 investigation|Fail → fail|Pass → pass|Only the fold reported the correct initial difference and preserved it through the amendment.|
|G6 constrained strategy|Pass → pass|Pass → pass|Both delivered feasible revised schedules costing $5,590 under a $5,600 ceiling. No cost optimum was requested.|
|Both turns per task|5/6|5/6|Excluding development G1 gives 4/5 each.|
|Individual turns|10/12|11/12|Counting both turns of one task as two independent experiments would overstate the evidence.|

The [original report](out/neuron_tree/parent/seed73/G5_Investigative_Research/1797543083741121000/original/REPORT.md) listed $5,304 and $5,584, yet claimed a $90 saving. Its verification omitted the $190 pallet fee. The [fold's report](out/neuron_tree/single256/seed73/G5_Investigative_Research/1797541401482526000/original/REPORT.md) correctly subtracted $5,304 from $5,584 to get **$280**. Both handled the new waiver correctly ($5,394 less $5,304 gives $90), but the original still contained the earlier wrong report. This is one underlying difference, counted by the grader on both turns. [Additional code tests](out/neuron_tree/codecheck.json) · [Independent math and schedule checks](out/neuron_tree/crosscheck.json)

[Run the L12 simulation](out/neuron_tree/single256/seed73/G1_Creative_Animation/1797539808902813000/work/index.html) · [Desktop capture](out/neuron_tree/single256/seed73/G1_Creative_Animation/1797539808902813000/review-work/desktop.png) · [Bank manifest](out/neuron_tree/single256/banks.json) · [Cold reload](out/neuron_tree/single256/reloaded.json)

The frozen bank removes 402,653,184 parameters (1.15% of the text model). It retains 34,634,953,892 text parameters, 20,480,458,752 PLE parameters and 1,305,196,016 others, or 56,420,608,660 in total. The ~184 MiB artifact contains the changed bank only and needs the original revision for all unchanged tensors. It uses original packed gate and up rows with four-bit down writes. No speedup was established. On the initial G4 turn the fold used 4,730 generated tokens versus 1,547. The global interventions use full storage plus any transfer coefficients and measure no physical compression.

## Does survival identify reasoning?

I also ran an earlier, separate hierarchy through 512 → 448 → 384 → 256 → 128 in every expert. It recomputes costs after each round of inherited writes. **91.16%** of final survivors also survived a single cut to 128. **71.03%** overlapped the energy selection. Among 319,365 within-expert pairs matched on original strength and write norm, survivors fired more selectively on dictionary rows (1.74 times the normalized fourth moment) with nearly identical sampled downstream read energy. [Survival statistics](out/neuron_tree/survival-branch/stats.json)

If survival marks general reasoning, silencing survivors should hurt solving *more* relative to reading the same answer than silencing peers. On 80 solve/read pairs the observed difference was **−1.18 nats per target token**, family bootstrap interval [−1.99, −0.43], opposite the predicted direction. The original model got only 11/80 strict solve spans, often starting with formatting or UNKNOWN. The two equally sized groups unique to repeated versus single cuts gave +0.45 [−0.09, 1.00] without the same strength matching. These are reasons for a second response format. [Answer-span data](out/neuron_tree/effects-branch-4/contrast.json)

The [separate activation diagnostic](out/neuron_tree/headroom.json) estimated room to improve the earlier width-384 method. Averaging five local held-out relative squared errors gave 18.57% for the dictionary fold, 17.35% for deletion, 13.15% for language-based repair at fixed IDs and 9.15% when language also chose IDs. Deleting those latter IDs scored 10.13%. No language-derived weights or IDs flowed into the main interventions.

### Fresh, counterbalanced silencing test

|What was silenced|Solve /40|Right in both orders /40|Correct answer A /40|Correct answer B /40|Mean solve margin|Mean read margin|
|---|---:|---:|---:|---:|---:|---:|
|Nothing|32|24|34|26|1.581|3.532|
|319,365 matched survivors|35|24|26|37|1.805|2.138|
|319,365 matched non-survivors|31|19|38|19|1.284|3.818|

This is a causal intervention on the full original model. The hierarchy that selected the masks differs from the all-earlier global scan. Correctness on the answer-supplied control was 40/40 for each arm. Silencing survivors improved aggregate solve accuracy by 10 percentage points versus peer ablation, interval −2.5 to +25 points. The survivor-silenced arm won five items and lost one relative to the peer-silenced arm. **Every one of those five wins was correct only with the correct answer at B.** The average of signed margins removes a constant letter bias but leaves order interactions.

The prediction of selective solver damage gives a positive sign to peer-minus-survivor solve margin after subtracting the same read difference. Observed **−2.20 logits [−2.79, −1.60]**. The reading difference accounts for 1.68 of the 2.20. Both tests challenge the simple claim that survival preferentially identifies necessary reasoning units. The result leaves open a contribution to reading, response selection or other shared computations. It cannot show that deleting survivors makes a better autonomous reasoner. [Raw survivor trials](out/neuron_tree/gold/answers-survivor.json) · [Raw matched controls](out/neuron_tree/gold/answers-other.json)
