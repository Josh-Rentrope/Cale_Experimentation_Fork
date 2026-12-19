# How to reproduce the coarsening experiment

Start in `research/qwen4_35b_lab/decomposition` on the same Mac with the existing offline environment. The original model is mlx-community/Qwen4-35B-A3B-oQ3e-mtp at revision 95e250a45e26d247056b33964ccea908bc3ac1cf. The [parent settings](out/neuron_tree/parent/seed73/settings.json) record the model receipt, tokenizer, oMLX commit and package versions. The [frozen recipe](out/neuron_tree/single256/recipe.json) and [lineage metadata](out/neuron_tree/single256/lineage.json) record source hashes. This directory shares dependencies with the existing [decomposition lab](README.md) and the user's Topia checkout.

## Why this implementation

- [Goodfire's essay](https://already-clean.goodfire.com/) and [neurons as an interpretable basis](https://www.goodfire.com/research/neurons-as-an-interpretable-basis/) motivate examining actual gated channels. Here the gating product can change sign. A nonpositive gate does not guarantee no contribution. No step takes semantic labels as input. None of the measurements establish that every unit can be named.
- [The earlier project code and results](TREE_AUDIT.md) supplied the interacting opener and veto signatures, directed family relationships, keeping original writes, signed sibling solution, and the need to measure the remainder after any positive parental broadcast. A mixture-of-experts switch introduces a second gating scale.
- [REAP](https://github.com/CerebrasResearch/reap) addresses expert pruning with calibration. The [Neuron Merging reference](https://github.com/friendshipkim/neuron-merging) targets vision models in PyTorch. [OSSCAR](https://github.com/mazumder-lab/OSSCAR) has relevant second-order structured pruning ideas. None directly implements this routed ancestry, MLX packing and native Qwen4 PLE combination. No code from these three repositories was vendored. The existing [oMLX adapter](fast.py) supplies quantized execution, [MLX](https://github.com/ml-explore/mlx) provides batched linear algebra and native quantization, and SciPy supplies the reference solve. The original [Topia runner](gauntlet.py) supplies tasks, access policy, sandbox and grading. A separate [Playwright](https://github.com/microsoft/playwright-python) check was needed because static G1 verification accepted non-running submissions.
- The reused paired evaluation material is the [reasoning-basis corpus](../reasoning_basis/corpus.py) and the factual pairs from [the 24-rung study](../../clean/neurons/m1_llm/rcore_stage1_24rung_explorer.py#L470). Text-based repairs use discovery inputs only. Development and confirmation material serve different purposes. No external benchmark download is required.

## Under the hood

A channel is a SwiGLU gate row, its paired up row and an outgoing down column. Routing is unchanged. For row \(t\) and expert \(e\), the firing of channel \(j\) is

\[
 A_{tj}=r_{te}\,\mathrm{SiLU}(g_j^\top x_t)(u_j^\top x_t).
\]

The [roots pass](tree_roots.py) propagates embedding rows through the original model with its real PLE, recurrent and attention paths. The first dictionary has 32,768 independent rows. The second has 16,384 rows in a fixed random permutation divided into causal blocks of 128. No prompts or natural token order enter either pass. Every expert also receives one common set of 512 positions weighted by 1/8, in addition to the positions actually routed to it. Some experts otherwise receive zero rows. This is a prior about unobserved inputs. The dictionary construction is weight-derived and still uses forward computation, not a static weight-angle calculation.

Let \(s_j=\|A_{\cdot j}\|_2\), \(Z=A\,\mathrm{diag}(s)^{-1}\), and \(C=Z^\top Z\). The preceding layer's shared channels are candidate parents. The [routed extension](tree_lineage.py) adds each preceding expert's conditional mean signed write with its per-position router coefficient. Shared parents use the actual shared scale. A gain derived from the current hyper-connection normalization approximates the transfer of parent writes. Attention-mediated paths and exact counterfactual parent removal are not represented by this approximation.

Use each candidate parent's write–gate projection times its route-weighted activity with the child gate open to estimate positive support. Likewise measure negative support with the child gate closed. Normalize positive and veto signatures separately, then average their Gram matrices to get \(F\). A separate rival score \(V\) multiplies shared positive ancestry by opposite-side gate overlap. All siblings remain eligible. A negative firing correlation can transfer a write with reversed sign.

The initial [family implementation](tree_metal.py) ranks channels using current write energy \(s_j^2\|d_j\|^2\) divided by \(1+\sum_{k\ne j}(C_{jk}^2 F_{jk} + V_{jk}^2)\). This is a redundancy heuristic. The [conditional variant](tree_conditional.py) instead uses the regularized prediction residual from **all** remaining siblings. With \(K=C\odot(1+F)/2\), the one-at-a-time cost factor is

\[
 q_j = 1/[(K+0.15 I)^{-1}]_{jj}-0.15.
\]

Multiply \(q_j\) by the current write energy. This is the Schur complement for a held-out column in this kernel. It avoids counting the same prediction multiple times. It gives the exact regularized residual for removing one channel in the chosen feature space. Simultaneously removing a batch of low-cost channels is still an approximation. The conditional variant uses signed coactivation and opener/veto affinity, with no additional explicit rival penalty.

At each cut, kept set \(S\) absorbs discarded set \(D\) using
\[
 B=(K_{SS}+0.15 I)^{-1} K_{SD},\qquad
 d'_S=d_S+\mathrm{diag}(s_S)^{-1} B\,\mathrm{diag}(s_D)d_D.
\]
The new writes enter the next eviction calculation. Surviving gate and up rows keep their exact original packed values. Down writes are quantized only at the terminal width. This is a many-parent, many-sibling directed graph. No child is forced to have exactly one parent. It is not an agglomerative clustering dendrogram. The [CPU reference](tree_math.py) additionally tests explicit broadcast, split credit, weak gate firing and read broadening. Parent broadcasting remains a local diagnostic because an upstream edit could disrupt other downstream readers.

## Intervention and inference

The [survival assay](tree_survival.py) reduces all 10,240 routed experts hypothetically to width 128 via 448, 384 and 256. At the original firing scale it matches survivors against non-survivors in the same expert within ratios 1.05 for energy and 1.10 for write norm. Greedy nearest pairs are disjoint, up to 32 per expert. This tests the matched part of the population. The two exclusive sets in the repeated versus single-cut comparison have equal counts but are not matched for strength. The [causal experiment](tree_effect.py) makes selected gate reads exactly zero by zeroing both affine quantizer terms while leaving routing weights intact. It always starts from the full parent and restores the original tensors between arms.

For each problem the solver must derive a result. Its twin states the same answer on a card. This is a reading control, distinct from the additional closed-book factual probes. The main contrast is the survivor-minus-peer change in per-token answer loss on solving minus the same change on reading. Positive favors selective reasoning dependence. Bootstrap intervals resample families rather than treating all prompts or millions of neurons as independent. The [counterbalanced check](tree_choice.py) uses fresh development problems, changed-world distractors and both letter orders. Neither span scoring nor option preference substitutes for end-to-end autonomous work.

The [runner](tree_run.py) uses greedy, batch-one inference, low effort, 8,192 new tokens per response and 32,768 total tokens. Cache reuse is confined to identical 512-token-aligned prefixes in the same task and model. Tool commands and hidden tests use offline macOS Seatbelt. [Browser tests](tree_browser.py) run in isolated Chrome with no external requests. [Dynamics checks](tree_physics.py) exercise the submitted derivative in the same offline sandbox, with both lengths and masses one, gravity 9.81, zero damping, and eight fixed states. They test acceleration, not all parameter combinations or the renderer. [G4 and G6 cross-checks](tree_crosscheck.py) independently solve the recurrence by polynomial reduction and enumerate feasible routes and schedules.


## Global comparison after steering

The global experiment is distinct from the frozen layer-12 model. The original [global skip search](../../clean/neurons/m1_llm/pw_whole_network_tree.py#L579) compares a child's gate with mean-weighted writes from every earlier rung. [Session 13](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py#L136) chooses the strongest positive parents in matched units and solves the sibling remainder. The [original subtraction](../../clean/neurons/s13/exp1_pure_weight_twin_rival.py#L191) explicitly deducts the parent contribution before computing the sibling coefficients. Those are the two relevant pieces combined here. The following changes adapt dense ReLU code to signed routed SwiGLU.

1. [Score all children](tree_global.py). At layer ℓ there are 768ℓ potential parent columns. Each previous layer contributes 512 actual shared neurons and 256 conditional mean expert writes. A routed expert is one macro-parent, with its observed routing weight as the activation. For layer 39 this means 29,952 potential parents per child. This approximates the full network, as it does not enumerate every earlier expert's internal channels individually. It keeps all earlier layers eligible and uses the actual dictionary states. Parent influence through attention and the four-stream hyper-connection is only approximated.
2. Project each gate against every earlier mean-scaled, oriented write. Separate positive and veto ancestry and aggregate their respective activation signatures over 512 common dictionary rows. Use those two fingerprints in the signed sibling kernel. Compute the conditional residual q and the fraction c of child firing predicted by the two fingerprints via a two-feature ridge solve. Rank by original squared firing times write energy multiplied by q(1 − c/2). The half credit is an explicit modeling choice. Estimated marginal damage is a proxy, not true change in loss. The exact same energy term, without q or c, defines pure energy pruning.
3. Choose the 524,288 smallest costs globally. There are no per-layer or per-expert minimums or maximums. Equalize the *threshold* of estimated individual damage. This does not guarantee equal aggregate damage per expert. The same total count is enforced on pure energy pruning. A secondary local energy control uses the tree's observed counts per expert only to separate allocation from within-expert ranking.
4. [Assign outgoing contributions](tree_parent.py). For each discarded channel, choose four strongest positive voters among all previous shared channels and macro-parents using RMS-normalized firing coordinates, oriented by the sign of mean firing. Split one peak-strength budget by positive L1 shares. For a ReLU child the historical rule used gate opening probability. Here use that probability times mean route × sigmoid(gate) × up value conditional on opening. The average includes unrouted positions at zero. This accounts for expert duty cycle and permits signed value polarity. Undo parent normalization and add each share times the missing down write at its source. Never erase the parent's old contribution. At layer zero or without measured positive support, the broadcast is zero.
5. Evaluate the assigned parent prediction Pβ on the same basis rows as the sibling solve. Use identical surviving columns Z, regularization and routing on both arms. The sibling-only right hand side is ZᵀA_removed. The dual right hand side is Zᵀ(A_removed − Pβ), with the same column normalizations applied in both cases. Solve both together. No implicit extra broadcast or ad hoc bias is added. Parents are from retained banks, so this approximation does not require recursively redirecting a removed parent's own write.
6. [Apply the edits in the actual network](tree_transport.py). Shared parents receive a parallel down-projection increment before shared scaling. Macro-parents receive a vector on the routed output before weighting. Thus intervening layers can respond to the changed parent. The residual predictor assumes a unit skip for fitting and cannot capture every such response. The active sibling vector times its transfer coefficients reconstructs coordinates before the original down projection. By associativity this adds the removed down writes to survivors without requantizing any original tensor. Removed activations are zeroed in all arms. The original packed tensors remain stored, and the fold has additional coefficient storage. This experiment measures a functional intervention. It is not a compact checkpoint or a speedup.
7. Compare the same mask with no write repair, sibling-only repair and dual repair. Compare global energy deletion at the same total. [Local replay](tree_global_replay.py) adds the attributed earlier writes directly at their original target for estimation only. The actual models alter the parents in place. The whole-model diagnostic compares output distributions on identical prefixes and original top choices over 128 language positions. G1 is the separate hard task, with an equal ten-minute generation window per global arm inside the overall four-hour budget. A timeout counts as incomplete even when static file checks succeed.

## What counts as better

Judge the artifact against its request and the answer against independently known truth. In particular, intact behavior can differ from the source, and improvement can involve moving away from it. Neither model outputs nor task rewards are targets in the builder. The structural cost estimates how much of a channel's computation is replaceable. It has no term that requires the original model's top token or confidence to win. This does still impose a prior in favor of preserving computations. Evaluating an edit on merit and directly optimizing it for a downstream score are different experiments.

- For G1 the tool trajectory, two official grades, browser interactions, acceleration, energy and short motion are separate observations. After the initial dynamics checks, I added two supplemental tests for the parent, frozen candidate and new global comparison. Execute each submission's actual energy routine at eight inputs, subtract its own reference value at rest, and compare with kinetic energy from Cartesian velocities plus gravitational potential. Run its actual integrator for 60 steps at 1/240 s and compare all four coordinates with an independent mass-matrix solver at 1/960 s. Require absolute Euclidean error below 1e−5 in the relevant units. Nonfinite outputs fail. The zero offset permits different energy origins. These additional checks are post hoc and do not affect the frozen choice. See the adjacent `physics-*.extended.json` files.
- For G2–6 count successes on both turns and also report individual turns. Check the underlying math and code independently on disposable copies with [codecheck](tree_codecheck.py) and [crosscheck](tree_crosscheck.py). The campaign does not need a teacher model to reward correct work.
- The [gold comparison](tree_ground.py) takes problems 5–6 by family in the development ordering, beyond the first four per family used in the answer-span assay. There are two problems in each of 20 families. Use a changed-world answer as distractor, score both option orders, and do this once for solving and once with the answer supplied. A positive mean of the two correct-minus-incorrect logit margins in the same forced letter slot counts as correct. Zero is a tie and earns no point. Also retain individual-order accuracy, hits in both orders, log loss of the mean margin, fixes and regressions. Contrasts record accuracy difference first, then margin difference on solving minus margin difference on reading. Intervals use 10,000 paired bootstrap resamples of the 20 families with seed 20261217. They describe these families and are exploratory. No multiple-testing correction. These are short preference probes, with no generated chain of thought.
- The 128-position text assay evaluates the negative log probability of the actual next token as well as parent KL and top-token agreement. Eight blocks contribute the final 16 positions each. They are correlated, so differences are descriptive.
- [Coverage](tree_global_audit.py) uses the original router's observed coefficients, normalized within each layer, to average each expert's fraction of channels removed. It then averages over layers. This is predicted exposure, distinct from activation loss, actual compute saved or rerouting by the edited model. The 8,192 language positions enter evaluation only. Local replay uses the final 256 of these at five depths.

## Replay guide

The scripts share the existing local model receipt, tokenizer, Topia checkout and environment. Run a single worker at a time. Start with these readbacks in the existing directory. The Python analysis commands regenerate derived summaries from individual records. The reload checks the frozen bank against both its hash and the original base.

```sh
cd /Users/shonusengupta/Cale_Experimentation/research/qwen4_35b_lab/decomposition
export TREE_PREFIX=2
PY=out/fast/env/bin/python
"$PY" -B test_tree.py
"$PY" -B tree_global_audit.py
"$PY" -B tree_scores.py
"$PY" -B tree_ground.py
"$PY" -Bu tree_bundle.py reload
```

The following is the key build and evaluation sequence for a **fresh reproduction**. Use a separate output directory in a copy of the lab and set a new campaign end in `tree_run.py` before a new run. The original deadline is absolute. Root capture, transfer files and browser reviews can overwrite data. Existing results are skipped by the main runner. Do not mix a new build with the original evidence. The browser tool uses the local Python installation with Playwright and Chrome. Generated code and hidden checks require the offline macOS sandbox. No model download is included here.

```sh
"$PY" -Bu tree_run.py parent 73 1
TREE_LABEL=rescue-clean "$PY" -Bu tree_run.py rescue128 73 1
"$PY" -Bu tree_roots.py 32768 40
"$PY" -Bu tree_roots.py 16384 40 context
"$PY" -Bu tree_roots.py 8192 40 diagnostic
"$PY" -Bu tree_survival.py branch
"$PY" -Bu tree_headroom.py 12 4 15 20 28
"$PY" -Bu tree_lineage.py branch single256 conditional 256 12 - 4
/opt/homebrew/opt/python@3.11/bin/python3.11 -Bu tree_browser.py out/neuron_tree/{parent,single256}/seed73/G1*/result.json
"$PY" -Bu tree_physics.py parent single256
# Only after independent development review and a passing candidate
"$PY" -Bu tree_confirm.py freeze single256
"$PY" -Bu tree_effect.py branch 4 parent survivor other unique single
"$PY" -Bu tree_bundle.py export
"$PY" -Bu tree_bundle.py reload 73/46 73/235
"$PY" -Bu tree_confirm.py parent 73/46 73/235
"$PY" -Bu tree_crosscheck.py
"$PY" -Bu tree_codecheck.py
"$PY" -Bu tree_global.py
"$PY" -Bu tree_parent.py
"$PY" -Bu tree_global_replay.py 256 4 12 15 20 28
for arm in dual sibling prune energy
do
  "$PY" -Bu tree_resume.py "$arm"
  /opt/homebrew/opt/python@3.11/bin/python3.11 -Bu tree_browser.py out/neuron_tree/global-"$arm"/seed73/G1*/result.json
done
"$PY" -Bu tree_physics.py global-dual global-sibling global-prune global-energy
"$PY" -Bu tree_ground.py parent dual sibling prune energy single256 survivor other
```

The browser and physics adapters target the saved double pendulums. Inspect generated function names, state conventions and the task variant before applying them to new submissions. The generation settings are pinned. Machine pressure, different numeric kernels, tool outcomes and timing can still change a greedy trajectory. The earlier pilots and failed attempts are indexed in the [experimental record](TREE_LOG.md).

### Reproduction notes for the extension

The original 32,768 independent-row capture was scratch space. Its layer arrays were released during the campaign, retaining seeds and receipts. Recapture in a fresh output directory if needed. The context dictionary of 16,384 rows powers both [single-channel](TREE_SINGLE.md) and [online](TREE_ONLINE.md) selection. The original global source snapshot is in [global/v1](out/neuron_tree/global/v1). Initial time bounds in the original protocol were extended by 90 minutes, to 19:16:26 EST. Comparisons, changes in direction and interruptions are recorded in the [research log](TREE_LOG.md).
