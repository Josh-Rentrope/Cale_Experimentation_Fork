# Locating a causal contribution before the answer

[Kean and Boix-Adsera, §3 and Figure 9](https://arxiv.org/pdf/2609.32907) test retention and removal of a learned residual subspace. Their late-layer answer-format control motivates repeating interventions with different response tokens. We use geometric contrasts without their Adam optimization. [COMPASS](https://arxiv.org/abs/2610.07469) also distinguishes head-level decodability from intervention efficacy. This experiment estimates each operation directly from training contrasts, with no answer-logit objective.

[TransformerLens head patching](https://github.com/TransformerLensOrg/TransformerLens/blob/main/transformer_lens/patching.py) provides an [MIT-licensed](https://github.com/TransformerLensOrg/TransformerLens/blob/main/LICENSE) PyTorch reference for changing selected head outputs. Our checkpoint uses the resident MLX engine with 30 recurrent linear layers and 10 full-attention layers. The temporary hooks wrap its existing out_proj and o_proj. This keeps the checkpoint, PLE, quantized projections, four hyperconnection streams and evaluation runner unchanged. The model loads once per command. Run the commands sequentially.

```sh
python3 -B -u search_kant.py profile_replay
python3 -B -u head_probe.py
python3 -B -u head_capture.py
python3 -B -u head_search.py sparse --sites word subject --groups
python3 -B -u validate_heads.py sparse --attempt 1
python3 -B -u head_search.py pooled --sites span pair --strengths 0.65 1.25
python3 -B -u causal_heads.py
python3 -B -u head_mediation.py
python3 -B -u head_schedule.py
python3 -B -u validate_heads.py scheduled --attempt 2 --routes
python3 -B head_report.py
python3 -B -m unittest test_head_search
```

The baseline is attempt 1. The first command tests alternative amplitude profiles on the same residual vectors. The second swaps gated outputs before attention output projection, using clean donors from the opposite operation with the same question. The donor lookup follows length sorting. The evidence span starts at the first differing token and ends before the period. The question region contains the first differing question token and one successor. Other masks partition the suffix. The probe checks that recording alone exactly reproduces clean margins.

The third command stores five positions from the same 128 training and 32 development pairs per concept. The word position is the end of the tracked command, updated object's name, actual signal color or first state in record B. The following token, operation period, last shared question word and prompt end are also available. Positions for fixed interventions are computed independently from each prompt. No donor is available during steering.

The fourth command ranks heads by the sum of pairwise inner products of their contrast components across distinct training domains, after within-domain polarity balancing. It keeps four heads per layer and maps the pooled contrast through each resident attention output projection. Each normalized 2,048-dimensional direction is added or subtracted immediately after that projection and before the attention write enters the residual streams. The layer amplitude is the training gap along that direction times the development strength. The same position selection and scale apply to both signs and to the controls. Development AUROC uses standardized attention writes averaged across layers. A pilot must pass the fixed 4, 8 and 32 pair screens. The optional donor test compares swapping the selected heads, a random group of the same size, and the complementary group. A successful swap can transfer example-specific information and cannot qualify a direction.

## Follow-up experiments

Use an empty experiment output directory for a clean reproduction. Source hashes protect the measured runs. For the recorded sparse and pooled revisions the changed scripts are archived in the corresponding source directories. Recompute the summary from existing results with `python3 -B head_report.py` without loading the model.

- Pooled fits average the head outputs at the word and following position, or at both plus the operation period and question subject. Each layer has a single direction written at all designated positions.
- Depth weighting uses eight training pairs per concept. It measures matched evidence swaps of the four selected heads over four ten-layer intervals. It scales each interval by its positive mean shift relative to the best interval, with 10% of the baseline amplitude retained throughout.
- The mediation test isolates the selected heads' change after output projection. At each layer it adds either the whole change, its component parallel to the fixed direction, or its orthogonal remainder. These are separate nonlinear forward passes. Their final logit changes need not add up. The sample uses eight development pairs with equal donor and recipient token counts. One scenario was replaced across all four axes before completing this comparison because the persistence prompts had different token counts. The first four pairs reproduce the prior clean and selected-head swaps exactly.
- The token schedule keeps the directions fitted with all 128 training pairs. It estimates a signed amplitude at each of five or six evidence positions from 32 balanced training pairs per concept. Each amplitude equals the mean difference in the selected heads' output projected onto the fixed direction. All positions precede the question. A command and its distractor can move in opposite directions. Inference uses only the individual prompt and the frozen coefficients.
- The validator chooses among development survivors with the existing ranking. It repeats the eight-pair pilot with True/False as a diagnostic and measures all 64 unrelated prompts before any held-out inference. For a single evidence word it edits the final content token of the unrelated question. For the multi-position intervention the same number of consecutive tokens ending at its question mark are edited. These placements test collateral damage under a forced intervention. No intervention is suppressed based on the task. One failed gate ends qualification for that candidate.
- The routing diagnostic swaps either queries and keys or values at the evidence tokens, before the attention computation. It leaves the other channels and the gates in place. In a recurrent layer the swap precedes the causal convolution. In a full-attention layer the query projection's gate half stays untouched. These swaps cover all heads and use the original four-pair pilot. They don't estimate the performance of a deployable direction.

The four-pair pilot contains two scenarios in both wordings. The eight-pair and 32-pair sets likewise share scenarios within question reversals. These are development measurements. Neither a donor result nor the best score after screening multiple settings is evidence of held-out generalization.

## Input channels and the two-word intervention

Run `python3 -B -u head_inputs.py` to screen the same vectors on the inputs to queries and keys or to values. This changes only the nominated projection at the evidence positions. It uses the signed training gap divided by the training mean write norm, bounded with tanh, times the local input norm and the development strength. AUROC describes the source attention write, so a strong AUROC alone says nothing about these input interventions.

Run `python3 -B -u head_roles.py` to test a schedule using just the command and its distractor, the two final tokens of the affected object's name, the signal and spare, or the two reported states. It tests the original training profile and a depth-weighted profile. Both profiles keep all 40 layers active. The two-word experiment uses the same development and unrelated gates. The validator reserves previously unused domains and refuses to use an already evaluated concept and domain combination. Failed collateral checks leave the concept test pairs unused.

The saved reports live under `out/kant_resident/attention_1`. The `summary.json` file is generated by `head_report.py`. It verifies the candidate hashes, replays pilot scoring from raw margins and checks matching clean outputs for the independently instrumented runs. Subdirectories separate frozen candidates, alignment diagnostics, controls, and qualification results. The scripts retain the original failure logs.

The rank-one donor comparison is a diagnostic of how much an example-specific change can travel through one line at each layer. Its perpendicular intervention transfers the remainder of that same change. Neither arm deletes the model's unmodified activations outside the nominated write. This is a different question from retaining a subspace of the entire residual stream as in the paper.

## Interpreting failures

`head_retries.py` tests the two lower strengths from the two-word experiment after the strongest one failed collateral validation. It starts with the smaller dose and stops if a direction qualifies. Each setting was already screened on development. The same 64 unrelated prompts are reused for comparability, so their scores after repeated experiments are not independent replications. The two-word trials have a different removal footprint from the five-position schedule. For a fixed schedule and fixed direction, removal is independent of addition strength. The lower strength of the original five-position contradiction schedule therefore shares its failed removal check with the larger strength. None of these checks uses any of the 176 Python tasks.
