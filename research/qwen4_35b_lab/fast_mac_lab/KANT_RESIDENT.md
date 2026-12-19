# Whole-model Kantian steering

Run from this directory with the existing local MLX and Q4 environment. The checkpoint stays resident through extraction and interventions. Batch size is four. The process sets a 15 GiB MLX wired limit only after checking the device limit. A device that cannot support it stops before model loading. No per-layer weight reads or secondary teacher processes are needed.

## Quick iterations

With the revised training and development captures available, test one concept at a time. A single invocation keeps the model in RAM across strengths. Repeating the same candidate and strengths reads the saved measurements without opening the teacher. To screen a new training-only direction, add `--vector path/to/file.npy` with one row per layer and 2,048 columns. This command has no held-out or publication path.

```sh
python3 -B -u pilot_kant.py consistent_contradict --strengths 0.005 0.02
```

## Reproduce

```sh
python3 -B -m unittest test_fast_mac_lab test_kant_resident
(cd ../kant_emergence_lab && python3 -B -m unittest test_kant_lab)
KANT_METAL_TEST=1 python3 -B -m unittest test_kant_resident.MetalTests
python3 -B -u qualify_kant.py --attempt 0
```

The current runner screens causal effects before doing full validation. The first recorded run predates this screen. For the revised experiment run `python3 -B -u qualify_kant.py --attempt 1`. Completed attempts print their saved results without loading Qwen.

For each concept, site and strength the screen first checks four development pairs, two scenarios asked in both directions. Three correct pair effects advance to eight pairs. At eight, require at least three hits in each wording and 0.90 development AUROC before confirming on all 32 development pairs. Require at least 75% in both wordings on that confirmation. Only surviving concepts open their own held-out examples. The screen can reject good candidates by chance. Its results never count as qualification. Look in each `*_screen.json` for sample sizes, settings and counts.

The run resumes matching caches in `out/kant_resident`. Checkpoint hashes, the capture source, prompt IDs, split metadata, experiment code, settings and seeds identify the measurements. The numerical captures are stored locally in 64-prompt files. Those files contain activations at two token positions, never weights. The earlier `out/kant_whole_model` timing experiment is excluded. The initial development-only selection in `baseline_development` used a different ranking. Only its identical raw operation-site margins were reused after verifying the candidate arrays byte for byte.

The second fit uses `--attempt 1`. It crosses negation verbs with both clause orders, counterbalances trigger colors and normalizes individual differences before averaging. Its operation-site intervention spans the operation boundary through the final prompt token. Scaling by the inverse square root of the span length holds the total squared addition constant. It uses fresh ticket and door scenarios with new trigger colors. These changes are tested together, so this comparison cannot attribute a gain to any single change. Never tune on test scores. Keep failed attempts, including raw margins. Reruns of a completed attempt reuse its test set and do not constitute new replications.

## Interpretation

Each concept has 128 training pairs spread over four domains. Development uses 32 board-game pairs. Each evaluation has 64 pairs across two other domains. Both wordings of a question belong to the same entity and scenario. They count as separate pairs for the predeclared rates, so these rates should not be interpreted as independent trials. The examples test operational proxies for the four categories. Shared sentence structures can carry shortcuts.

For each concept there are 40 unit directions, one per layer. The teacher runs with `ple_3gram`. For each position, split the positive-minus-negative differences by domain and question polarity. Normalize each mean, combine the two polarities equally, then combine the four domain directions equally. Center and standardize layer scores with training statistics before averaging over all 40 layers. AUROC compares the resulting positive and negative scores. The split-domain cosine is diagnostic only, including during model selection.

Measure interventions at both the operation boundary and the last prompt token. Each forward pass edits the designated position or span after every decoder layer on all four hyperconnection streams. Addition and subtraction use 1%, 3% or 6% of the training mean activation norm at that layer. The comparison asks whether the Yes-minus-No logit margin under positive steering exceeds the margin under negative steering in the expected direction for **both** members of a pair. Reverse the expected sign when the question is reversed. Ties fail. A uniform push toward Yes cannot meet the threshold. This measures causal directionality, separately from accuracy.

Choose on development data. Prefer sites reaching 0.90 AUROC, then maximize the harmonic mean of the two question-polarity success rates, overall directional success, weaker question polarity, AUROC, mean signed shift and finally prefer smaller strength. Freeze every choice before the held-out interventions. Matched random and label-shuffled directions use the same layer norms and strength. The shuffled pairs share signs across question reversals. Removal subtracts the centered projection. Immediate restoration is a numerical round-trip check. Unrelated loss uses the worst drop from clean accuracy across positive, negative and removal runs on 64 probes.

Every concept needs at least 0.90 held-out AUROC, 80% directional success, a 15 percentage point advantage over the stronger control, and at most three percentage points of unrelated accuracy loss. All 40 layers are reported. No single-layer threshold applies. Exact restoration and a finite, rank-four basis with condition number at most 100 are integrity checks. Read `attempt_N/results.json` for the scores, diagnostics and failures. A failed experiment writes no verified basis.

## Conditional standalone test

Only after qualification, run the following as separate processes with the passing attempt number.

```sh
python3 -B export_kant.py --attempt 0
python3 -B eval_kant.py --attempt 0
```

The exporter projects embeddings with the pseudoinverse, neuron reads with the four columns, and writes with their pseudoinverse. All shared and routed neurons are retained. The residual carries four named coordinates unchanged between layers. The reduced system uses four-coordinate RMS normalization, native head features computed from those coordinates and four value channels per head. DeltaNet filters query and key features, then projects retrieved values. This simplifies the native value convolution. The teacher's multistream mixing and PLE remain teacher-only. This construction is an approximation. A full-rank set of four columns cannot preserve all 2,048 input dimensions.

The isolated evaluator loads the projected networks into memory and tokenizes the 176 prompts locally. It records per-example True-minus-False margins, final-token coordinates at input and after all 40 layers, balanced and raw accuracy, AUROC and all SELECT and XOR cells. It masks a dropped coordinate at input and after every update. The reported runtime covers inference and scoring for the eight arms. A successful qualification alone cannot establish emergence. Check repeated, independent compositional gains over controls and ablations before making that claim.
