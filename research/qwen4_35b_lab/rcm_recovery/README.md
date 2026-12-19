# Qwen4 weights-only recovery

The release decision and measured outcomes are in [RESULTS.md](RESULTS.md). The [audit](out/attested/audit.json) covers four physical exports. The [scoreboard](out/scoreboard.json) covers only complete, freshly generated runs. The [historical replay](out/historical.json) is separate and cannot qualify a model.

## What the experiments test

The primary extraction takes BF16 source tensors and tokenizer metadata. It keeps all 40 layers, hyperconnections, attention and indexers, DeltaNet, shared experts, and 32,768 original embedding and output rows. No PLE, training, prompt calibration, regression, output matching or text covariance participates. Tokenizer metadata identifies all byte and native protocol tokens. The remaining rows follow ascending original token ID. The shared exporter has an opt-in `protocol_only` path so the original prompt-specific keep list remains isolated from this experiment.

The [AIMER formula](https://docs.vllm.ai/projects/llm-compressor/en/latest/api/llmcompressor/entrypoints/converter/aimer_expert_pruner/) keeps the lowest mean-absolute to RMS ratios across gate, up and down together. The [reference implementation](https://github.com/ZongfangLiu/AIMER) is Apache-2.0. We implement this statistic with PyTorch on the fused tensors already read by the lab. Its expert pruning alone cannot choose the retained channels or emit a Topia checkpoint. [REAP](https://github.com/CerebrasResearch/reap) uses calibration data and is excluded. The existing `pathways/selection.py` selector slices aligned rows and columns and remaps restricted routers. No calibration helpers are invoked. For each expert the primary channel score is the product of its gate, up and down vector norms. Random permutations use NumPy seed 3401 plus the layer number. Reverse selection takes the opposite ends of both rankings. The experimental Gram rule was fixed in the [original extraction bundle](out/attested/extraction.tar.gz) before testing. Its score is twice the row sum minus the diagonal of the elementwise product of the three channel Gram matrices. It estimates the reduction of quadratic residual energy from adding a single channel. It is an approximation to nonlinear behavior.

There are 4,096 routed channels per layer, or 1,006,632,960 routed projection weights. Topia's existing hybrid representation adds 245,760 serialized zero weights. Counts include those, routers, and native FP32 parameters. Integer vocabulary indices are metadata. Only real serialized counts enter the integrity decision. Sizes for live restorations are hypothetical export estimates.

## Reproduction

Run from this directory. The local lab and Topia checkouts are dependencies. `TOPIA_ROOT` defaults to `~/topia`. Python 3.13 on this Mac has MLX and MLX-LM. Python 3.11 has PyTorch. Tests that need the other environment skip explicitly.

```sh
python3 -B test_recovery.py
python3.11 -B test_recovery.py
python3 -B test_harness.py
python3 -B audit_weights.py
python3 -B resume.py
python3 -B review.py
```

The M5 runner admits one job at a time under the Friday lab's resource checks and resumes only when identity hashes agree. Each case records actual input and remapped IDs, the complete generated stream returned by the backend, EOS status, decoded output, parser errors, calls and repetition. Stop tokens stripped by the engine are represented by the stop flag. The follow-up uses the actual prior answer. Only the real gauntlet executes tools. The seven decision probes measure whether the right tool and arguments were selected or a direct response was appropriate.

For live M5 interventions run `python3 -B mac_controls.py LABEL` separately for `base`, `shared`, `vocab`, and `shared_vocab`. These share a batch schedule and 31 cases, with 18 development probes and 13 trivia checks. The shared control scales only the first four shared down projections by 0.5, 0.25, 0 and 0. The vocabulary restoration reads both full raw vocabulary tensors from the verified backbone. A restoration exceeds the parameter budget and is diagnostic only.

### Isolated H100

`python3 -B exchange.py pack` snapshots the 54 fixed development inputs. `python3 -B package.py` makes [the rerun archive](out/rerun.tar.gz) using the [explicit file list](out/rerun.json). The package excludes blind items and results. Inside a fresh, authorized, dedicated H100 folder with enough space for the public parent and four exports, unpack and run the following commands.

```sh
tar -xzf rerun.tar.gz
bash bootstrap.sh
bash run_gpu.sh --start 0 --stop 5
```

Bootstrap installs the lab's pinned Transformers version and dependencies, downloads the parent, and checks all four output hashes against the saved audit. The 2026-12-16 run used the CPU on the Colab host for extraction. Forward passes use the GPU. The lock and free-memory checks preserve other work. Retain the raw `out/remote/*.json` files in the same relative local directory and run `python3 -B exchange.py` then `python3 -B review.py`. A mismatch in provenance or original prompt IDs stops grading. The original native PLE implementation needs a batch of one. The live PLE-off diagnoses use up to eight with exact-M1 greedy decoding. The scoreboard flags differing batch schedules. Compare live and cold evidence separately.

| Start | Exclusive stop | Intervention |
|---:|---:|---|
| 0 | 5 | Parent, PLE off, shared control, smaller vocabulary, both |
| 5 | 10 | 256×16, full and small vocabulary, random, reverse, shared |
| 10 | 15 | 64×64, separate expert and channel cuts, combined, random |
| 15 | 20 | 64×64 reverse and shared, 32×128 and its two single cuts |
| 20 | 25 | 32×128 combined and controls, 8×512 full vocabulary |
| 25 | 29 | 8×512 combined and controls |

Pause after each five. Review gained and lost questions, abstention versus false answers, repetition and cost. Reject a hypothesis if matched controls do as well, a restoration fails to reverse the loss, or a benefit depends on changing the grader. Record decisions before another batch. Only after independent pruning loses reasoning, run `bash run_gpu.sh --gram --start 0 --stop 3`. Full experts have no channel choice. Cold H100 verification uses `bash run_gpu.sh --cold out/weights/aimer_256x16.safetensors`. Keep source receipts with any transferred model. Do not promote on a live score.

## Release path

`qualify.py MODEL BATTERY` checks the serialized checkpoint against cold M5 evidence, rerenders inputs and regrades tokens. It requires complete integrity, the arithmetic, Socratic, native, fictional and clean abstention checks, and the six development checks including evidence, counterfactual and dialogue. Other development answers are diagnostic. The semantic rules are conservative and require review of raw replies before interpreting failures. A correct direct answer never satisfies a required tool call.

The Topia strict parser remains authoritative. [MLX-LM PR 1811](https://github.com/ml-explore/mlx-lm/pull/1811) addresses function-name extraction. The regression checks valid names against installed MLX-LM and rejects malformed calls with Topia. The original G1–G6 single-agent verifier, task limits, Seatbelt isolation and offline search fixtures are reused. The recorder retains workspaces, artifact hashes, parsed generations, tool events, verifier results and the corrected failure classification. The inert fixture in test_harness.py is solely a recorder test.

The optional external dependencies are checked by SHA-256 before loading the official Python functions. Use the unmodified [GSM8K grader](https://github.com/openai/grade-school-math/blob/master/grade_school_math/dataset.py) under [MIT](https://github.com/openai/grade-school-math/blob/master/LICENSE) and [BFCL Python AST checker](https://github.com/ShishirPatil/gorilla/blob/main/berkeley-function-call-leaderboard/bfcl_eval/eval_checker/ast_eval/ast_checker.py) from [bfcl-eval 2026.3.23](https://pypi.org/project/bfcl-eval/2026.3.23/) under Apache-2.0. Neither package is redistributed. Keep their licenses if redistributing. The adapter loads the required definitions without importing unrelated training and hosted-client dependencies. This covers the pinned Friday 12+12 subset, never the full benchmarks.

```sh
mkdir -p /private/tmp/rcm_deps
curl -fL https://raw.githubusercontent.com/openai/grade-school-math/master/grade_school_math/dataset.py -o /private/tmp/rcm_deps/dataset.py
python3 -m pip download --no-deps -d /private/tmp/rcm_deps bfcl-eval==2026.3.23
```

A passing frozen run still requires independent review. `independent.py FROZEN_DIR MODEL INTERVIEW.json` consumes a separately authored file with a reviewer identifier, a true `unseen_families_attested` flag, and `sessions` containing a family name and ordered questions. It freezes identity before using the existing Pathways sampler with [Reasoning Gym](https://github.com/open-thought/reasoning-gym) 0.1.25, held-out GSM8K items and multi-turn checks. It stores the complete responses locally. An independent reviewer must verify novelty and assess the interview. Seeds alone do not establish novelty. No automatic release or Pareto claim follows from these scores.

## Audit trail

The first cold grading pass and its two Python files are in `out/initial`. Run `python3 -B regrade.py` to verify the prompt IDs and rescore those exact streams under the corrected open-book rule. `python3 -B historical_review.py` validates the separate item-level review against the historical source records. `python3 -B resume.py --controls` runs the cold batteries and four live M5 interventions in order with resumable admission. Then run `python3 -B review.py` to refresh the scoreboard.
