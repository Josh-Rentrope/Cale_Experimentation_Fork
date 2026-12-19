# Cale decomposition experiment

**The strongest reproducible system is the original quantized Qwen4 with native PLE.** Its language weights can be streamed through eight expert slots per layer. The best physical reduction in this window is a **19.42B experimental language model**. Its new failures disqualify it. No smaller system is validated.

[Matched comparisons](out/fast/oQ3e-mtp/FINDINGS.md) · [Parent and gauntlet](out/fast/oQ3e-mtp/REPORT.md) · [Per-task results](out/fast/oQ3e-mtp/comparisons.json) · [Research log](out/fast/oQ3e-mtp/worker.log) · [Reproduction notes](README.md)

## Run locally

Run from the directory containing this file on the original M5 workspace. Use one of these commands at a time. The third combines the reduction and streaming.

```sh
out/fast/env/bin/python -Bu interactive.py 'A shop sold 185 units at 881 cents and gave 13 refunds of 33 cents. Give net cents as one integer.' --tools --slots 8

out/fast/env/bin/python -Bu interactive.py 'What is the capital of Japan? Answer with the value only.' --checkpoint out/fast/oQ3e-mtp/search/original/rescue128/specimen/checkpoint

out/fast/env/bin/python -Bu interactive.py 'What is the capital of Japan? Answer with the value only.' --checkpoint out/fast/oQ3e-mtp/search/original/rescue128/specimen/checkpoint --slots 8
```

The experimental checkpoint requires the local adapter for unequal layer widths. Two unchanged shards are hard-linked to the parent. Treat both directories as immutable. The original retains all 10,240 routed experts. The physical reduction retains 5,280, with 128–136 per layer. The approximate trigram implementation and the slower streamed 4-bit comparison were retired before the active experiment.

## What actually shrank

| Measurement | Reference | Export |
|---|---:|---:|
| Text parameters | 35,037,607,076 | 19,424,638,116 |
| Estimated active text parameters per token | 3,323,430,052 | 3,313,271,972 |
| Native PLE coefficients | 20,480,458,752 | 20,480,458,752 |
| Total stored parameters including PLE, vision and MTP | 56,823,261,844 | 41,210,292,884 |
| Serialized tensor files counting shared bytes | 28.74 GiB | 22.36 GiB |
| MLX allocations after resident initialization | 15.53 GiB | 9.16 GiB |
| Development decode rate | 28.5 tokens/s | 31.5 tokens/s |
| Generated tokens across both arms | 13,835 | 16,413 |
| Autonomous tools executed successfully | 28/33 | 27/31 |
| Development passes with tools | 48/60 | 49/60 |
| Development passes unaided | 54/60 | 53/60 |

Only the language path was evaluated. The checkpoint uses mixed quantization including three-bit routed experts, with the full disk-backed PLE. Active counts use eight routed experts per layer and omit PLE lookups. All tools ran locally with zero API fees. Speed measurements are aggregate decode rates under changing host load. The export wrote about 13.05 GiB of additional files. [Physical receipt](out/fast/oQ3e-mtp/search/original/rescue128/specimen/checkpoint/export.json) · [Tensor audit](out/fast/oQ3e-mtp/search/original/rescue128/specimen/audit.json)

**The aggregate score hides seven losses and seven gains.** With tools, the export lost a logical inference, Mercury recall and a clean program trace. The last answer was numerically correct after a malformed call. It gained three planning passes and one inference pass. Unaided it lost two inferences, recall and planning. The pass rates have wide, overlapping intervals. The 60 scenarios are development data, including calibration and targeted repair cases. No inference of general parity follows.

The cold export matched all 60 earlier conversation grades but differed on 15 generated token streams. All 400 sliced tensors and all 2,560 copied tensors in rewritten shards matched the original payloads. The source of the stream differences remains unresolved. [Cold comparison](out/fast/oQ3e-mtp/search/original/rescue128/specimen/result.json) · [Conversations](out/fast/oQ3e-mtp/search/original/rescue128/specimen/dev/)

## How much capacity has to be simultaneous?

Two different questions produced different results.

1. **Can a small physical cache serve a much larger model?** Yes for this local checkpoint. Starting cold with eight slots per layer, the oMLX loader fetched rows selected by the current token’s own router. It reproduced the original token streams on all six opening conversations and 20 more matched runs. Peak MLX usage was 3.41 GiB on the latter set. The same approach on the exported model matched 20/20 of its resident streams, peaking at 3.40 GiB. [Original](out/fast/oQ3e-mtp/search/original/frontier/demand/capacity8-outside8/) · [Export](out/fast/oQ3e-mtp/search/original/rescue128/specimen/stream.json)
2. **Can a small predetermined menu reliably replace general access?** The evidence is mixed. Fixed 64 and 32 plus 16 stage-dependent rows retained 84.13% and 84.06% of equally weighted layer-stage rerouting importance on calibration. Weighting all observed contributions by their magnitude gave 74.33% and 74.01% for these same menus. The dynamic schedule used 1,920 slots and 3,973 distinct rows. At 48 slots it beat the initial fixed bank 7/10 versus 5/10 with tools, and 6/10 versus 4/10 unaided. Reweighting the fixed and dynamic choices by raw damage tied both at 7/10 per arm. On additional tasks the dynamic bank fell to 3/10 versus 6/10 with tools. Both scored 6/10 unaided. [Phase trials and controls](out/fast/oQ3e-mtp/search/original/frontier/stages/)

The controller uses prior tool steps and visible token boundaries. It does not know the next token or consult a reference model during generation. An intentionally mistimed schedule scored 2/10 and 4/10. On 20 runs the original 32+16 schedule made 106 switches and read 73.94 GiB. Changing only during prompt processing and thinking reduced those reads to 43.78 GiB. The latter recovered one math pass and lost an inventory abstention. Neither aggregate nor proxy coverage establishes causal specialization.

The best evidence for a more flexible policy came from per-token selection. With 48 slots per layer, 47 always-eligible experts plus one outside nomination scored 9/10 in each arm of the first screen and requested 214 GiB. Unrestricted routing at that capacity used 429 GiB. One nomination traded away unaided planning on transfer. Cutting its eligible pool to 128 per layer broke factual recall. In the compact 18.92B model, even three outside nominations dropped from 8/10 to 6/10 with tools on another block. [Pool tests](out/fast/oQ3e-mtp/search/original/frontier/demand/) · [Compact tests](out/fast/oQ3e-mtp/search/original/frontier/nominated/)

### Longer work

Both the reference and streamed parent passed the two-turn parameterized math and strategy verifiers, producing byte-identical final files. The conversations differed, including tool-returned undo identifiers. The streamed run peaked at 3.54 GiB MLX memory, consumed 975 seconds, and requested about 2.5 TiB of expert payloads. Those logical reads may hit the file cache. The measurements exclude PLE traffic and do not represent physical SSD reads. A trillion-parameter extrapolation would need independent evidence on router growth, storage bandwidth, latency, total footprint and quality.

* [Math conversation](out/fast/oQ3e-mtp/search/original/frontier/demand/work/G4_Parameterized_Math/result.json) and [answers](out/fast/oQ3e-mtp/search/original/frontier/demand/work/G4_Parameterized_Math/1797519518601948000/work/answers.json). Both systems gave the verified minimum cost of 44 but cited a path consuming 27 fuel against a limit of 25. The streamed reply noticed that overrun. The original claimed a feasible cost of 42 in the same explanation. The artifact pass overstates explanation quality.
* [Strategy conversation](out/fast/oQ3e-mtp/search/original/frontier/demand/work/G6_Constrained_Strategy/result.json) and [schedule](out/fast/oQ3e-mtp/search/original/frontier/demand/work/G6_Constrained_Strategy/1797519889743225000/work/plan.json). The final plan booked three rooms and cost 5,590 dollars.
* The parent also passed [investigative research](out/fast/oQ3e-mtp/reference/gauntlet/G5_Investigative_Research/result.json). It failed simulation and multi-file implementation after truncated tool calls. Bug repair passed only half its subchecks. These limit what preservation of the reference can establish.

## What could be removed or replaced?

* **Selective restoration transferred in part.** A uniform interaction cut removed 128 experts from each layer. Restoring 160 rows ranked from three damaged development trajectories brought text size from 18.92B to 19.42B. On two additional ten-task blocks, with and without tools, the uncorrected cut passed 16/20 per arm and the restored version passed 18/20 per arm. The restored version still lost one parent planning pass. [Selected trajectories](out/fast/oQ3e-mtp/search/original/frontier/damage128/selected.json) · [Repair comparisons](out/fast/oQ3e-mtp/search/original/frontier/timed/)
* **Depth and fan-out mattered.** Keeping one or two active experts per layer failed all eight opening runs at each width. Sharing or omitting routed writes across 20 alternating layers passed only one of eight per intervention. Keeping full-width banks at global attention layers was insufficient. Individual experts cannot be declared indispensable from these group tests. [Radical branches](out/fast/oQ3e-mtp/search/original/frontier/radical/) · [Expert activity by stage](out/fast/oQ3e-mtp/search/original/roles.json)
* **Tool use sometimes repaired a broken trajectory.** At 10.86B, the model autonomously executed the correct sales calculation. During an outage it still returned the right number with a repetition failure. Corrupting the results broke reliability even for the parent. At 18.92B adding bounded max enabled a previously rejected expression. This repaired a tool interface. Neither establishes a general replacement for internal computation. [Calculator counterfactuals](out/fast/oQ3e-mtp/search/original/frontier/dependency/) · [Extension](out/fast/oQ3e-mtp/search/original/frontier/tools/)
* **Recall had a stronger but unsafe replacement signal.** The 18.92B intervention gained Japan and Portugal with the local geographic index. On six further countries it passed four with lookup and five unaided. It accepted the explicitly stale fictional answer “Port Vale” for Nepal. Factual recovery on a few examples does not justify removing recall and trusting the tool. [Initial](out/fast/oQ3e-mtp/search/original/frontier/atlas/outcomes.json) · [Transfer and stale results](out/fast/oQ3e-mtp/search/original/frontier/atlas/transfer/outcomes.json)

## A non-selected router row can change a later tool call

The most informative mechanism came from the 18.92B screen. After the thinking delimiter on a program trace, the controller temporarily replaced layer 2 row 59 with row 105 for **one prediction**. It returned to the original bank before generating the tool arguments. The first token difference appeared at generated index 112, fourteen positions after the intervened prediction at index 98. The malformed expression and three retries became a single valid call producing 23. Both paths ultimately answered 23.

The decisive evidence came from separating the router from the expert payload.

| One-step change | Observed behavior |
|---|---|
| No change | Unclosed parenthesis and three retries |
| Replace only packed expert weights | Same malformed call |
| Change only router row 59 to row 105 | One valid call |
| Move the existing row to the new location with no change of identity | Same malformed call |
| Replace row and weights together | One valid call |

Neither 59 nor 105 was selected. The eight selected IDs and raw logits matched exactly in the gate-only and bank-only conditions. The stock path computes probabilities over the entire bank and renormalizes the selected values. With finite precision, replacing an unselected logit shifted six selected coefficients by up to 0.0009765625. Normalizing the selected logits directly in float32 at just that prediction eliminated the divergence. Both variants generated the same stream on each of two programs. Both still made a malformed call on the second program.

[One-step comparisons](out/fast/oQ3e-mtp/search/original/frontier/impulse/analysis.json) · [Gate, weight and order controls](out/fast/oQ3e-mtp/search/original/frontier/impulse/isolate/analysis.json) · [Selected-logit normalization](out/fast/oQ3e-mtp/search/original/frontier/impulse/stable/analysis.json) · [Upstream routing code](out/fast/env/lib/python3.12/site-packages/mlx_vlm/models/qwen3_5_moe/language.py)

Three of four random 160-row perturbations answered correctly by bypassing the calculator. On three other program traces, the one-row intervention changed no strict pass counts. This is evidence for numerical sensitivity, with no basis to call row 105 a programming expert. The effect also cannot explain all cold-reload differences without measurements on those specific streams.

## Second repair and next experiment

A [second restoration](out/fast/oQ3e-mtp/search/original/frontier/cascade/) ranked experts from the seven regressions of the exported model. Adding 40 recovered five targeted outcomes, 160 recovered all seven, and 400 recovered six. The 160-row version reached 19.93B text parameters. It lost two previous gains. On ten development dialogues disjoint from those targeted failures and gains it scored 8/10 with tools and 10/10 unaided, newly failing inference and programming. The repair shifted the failure boundary. These cases were selected retrospectively and cannot establish generalization.

The next high-value experiment is a matched comparison of selected-logit normalization and stock routing on the 19.42B export and its parent. Keep the eight-slot loader and record the earliest divergence in the chosen IDs, normalized coefficients, tool arguments and verified outcomes. Include multiple representations of exactly the same bank, with the same row identities and deliberately varied order. Freeze the resulting routing convention before re-ranking or claiming a recovered capability. Use untouched problem families for confirmation.

No candidate completed 120-case paired confirmation and all-domain acceptance in this window. Confirmation work on the 50M control was set aside when priorities changed. The original remains recoverable. Cached diagnostics, unfinished runs and the small control are available in the [research directory](out/fast/oQ3e-mtp/search/original/).

### End of the eight-hour window

The 64-slot transfer screen finished. With tools and unaided, 48+16 dynamic scored 7/10 and 7/10, equal-weight fixed 64 scored 7/10 and 6/10, and raw-weight fixed 64 scored 8/10 and 7/10. The dynamic variant requested 74.73 GiB in 105 switches. Fixed menus loaded once. This larger budget also failed to demonstrate a reliable advantage for scheduled swaps.

The [supervisor](out/fast/oQ3e-mtp/status.json) stopped at the window boundary. It left the final 10.86B restoration trial in progress on disk. Its partial results are excluded from completed comparisons. All controls, model files, successes and failures remain available for the next campaign.
