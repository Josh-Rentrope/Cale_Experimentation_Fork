# Direct extraction from Qwen4 weights

[Results and per-item responses](RESULTS.md) · [Software, checkpoint and shard identities](out/provenance.json) · [Solver allocations](out/ladder.json)

This is a diagnostic branch of the Cale lab. The release gate is single-agent parity with the original BF16 parent across six domains, the required behavioral checks and a frozen evaluation. The size goal counts every stored floating-point model parameter and requires fewer than 3,000,000,000. All selected expert tensors come from the source. There is no SGD, teacher answer collection for fitting, quantization, or optimization against blind scores.

## What the tests establish

The parent is the lab's BF16 text engine with the original native PLE module. Its 160,003,584 × 128 lookup alone holds 20,480,458,752 parameters in addition to the roughly 35B text core. All 33 shard metadata records identify revision c93e56b88723044caa5fb44d752795e41f7a0cc8. The CPU table feeds GPU projection and convolution. Loading is strict, the full versus cached PLE test agreed exactly, and the parent repeated its greedy smoke output. The whole custom engine has not been validated against an independent end-to-end Transformers implementation.

The first screen has twelve direct-answer prompts, two per domain, plus six controls. It uses greedy decoding with reasoning effort off, up to 64 generated tokens, no external tools and strict answer grading. One response that computed 67 correctly failed the counterfactual format requirement because it also included working. Hitting the cap fails even when an early substring looks right. The high-effort follow-up uses a separate 512-token allowance including native thinking and grades the final response. Neither screen estimates frontier capability. The 300-item evaluation remains separate.

The parent and each intervention use the same underlying tokenizer and public prompt text. A reduced vocabulary expands omitted tokens into retained byte sequences, which can change sequence length and processing cost. Generation caps count each model's own tokens. Individual agents never share conversational state or vote on an answer. New experiments should use a fresh output directory for any changed source or protocol. Resume files are keyed by label and evaluation settings, and cannot detect a changed weight file behind an unchanged name.

## Reuse and additions

* The [Qwen4 checkpoint](https://huggingface.co/Qwen/Qwen4-35B-A3B) and [Transformers model source](https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen4_moe/modeling_qwen4_moe.py) provide the original architecture and weights under Apache-2.0. The lab's existing BF16 engine, Stage1N folding context, depth hooks, Triton expert kernels and exporter supply inference. The custom adapter loads the sharded native table without placing the entire 55B model in GPU memory. The pre-existing descending experiment only exposes a CPU smoke entry point. Its proposed teacher-target regression is outside this study.
* [LLM Compressor REAP](https://github.com/vllm-project/llm-compressor/tree/main/examples/reap_expert_pruning) and its [Apache-2.0 modifier](https://github.com/vllm-project/llm-compressor/blob/main/src/llmcompressor/modifiers/pruning/reap/base.py) supply the reference heuristic. This lab implements the routed output norm in its native hooks. It does not run the upstream model rewriter. For channel ranking we use the absolute gated activation times the corresponding down-column norm and routing probability. We average per token, normalize within each domain, reward mean and median salience, and penalize activation on a factual-recall control. Six groups of 16 prompts use independent templates with varied inputs. These are narrow probes of task diversity and recall dependence.
* The grid holds routed channel count constant, varying how many whole experts or channels survive. Original routing computes top-k and probabilities before zeroing removed contributions. Restricted routing selects and normalizes within the retained set. Frequency controls rank experts by activation count and channels by average contribution. Random controls permute both. The only dense addend required by the existing hybrid format is a zero channel, counted in the budget. The frequency control for all 256 experts can only differ by its channel ranking.
* [SciPy milp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.milp.html) uses HiGHS for the per-layer integer choices. The solver maximizes sensitivity-weighted log capacity with a preference for the selected aspect ratio. The four budget runs verify assembled networks. All-zero restoration gains give no evidence of a sensitivity ranking. The independent 40-layer sweep avoids depth and vocabulary changes. Its no-pruning control must reproduce the source.
* The blind runner uses the pinned [GSM8K](https://github.com/openai/grade-school-math) test split (MIT), excluding the twelve indices already selected by friday_core, and [Reasoning Gym](https://github.com/open-thought/reasoning-gym) 0.1.25 (Apache-2.0) for zebra puzzles, spiral matrices, BF program output, shortest paths, and list-rule induction. Each family contributes 50 unique questions and stays outside calibration. Public benchmark exposure during pretraining cannot be ruled out. Programming measures execution prediction. Software development is covered separately by Topia. The official path grader accepts alternative shortest paths. Other graders use strict comparisons to avoid partial rewards or evaluating model-generated code. The blind comparison uses high effort, no tools, greedy decoding and a 2,048-token total allowance per turn for both models. Seven independent controls are additional to the 300. Topia’s sandboxed six-domain gauntlet is a separate functional check for actual deployments.
* Topia already owns shared-weight scheduling and hardware limits. The CPU patch adds the missing compact input and output tables, expert index mapping, both routing variants, dense SwiGLU, and the configured DeltaNet output gate. The laptop harness samples process RSS and MLX peak allocations, rotates inputs between lanes, rejects changes from solo generation, and backs off on memory pressure or throughput loss. The measured increment includes temporary buffers and allocator effects. A cached allocation can hide growth. The harness measures a width for the tested workload only.

## Reproduce on the existing H100

Use the H100 environment recorded in the provenance file. The default paths point to /content/us_workspace, /content/cache/qwen4_35b_a3b and the Stage1N spec in /content/us_out. Place the ten additional original embedding shards under ple/ if missing from the cache. Keep blind_run absent until a model qualifies. The launch wrapper serializes GPU use. For a fresh research run in a separate copy of this directory, omit out/ before copying.

~~~sh
sh launch.sh h100.py
sh launch.sh cold.py /content/us_out/u17d_1_*.safetensors /content/us_out/u20_1_*.safetensors /content/us_out/u20_3_*.safetensors /content/us_out/u23_crown_*.safetensors
sh launch.sh repair.py
sh launch.sh study.py
sh launch.sh recover.py
sh launch.sh boundary.py
sh launch.sh roundtrip.py
sh launch.sh deliberate.py
sh launch.sh isolate.py
python3 provenance.py
python3 report.py
~~~

The failed-source search runs only for diagnosis. The optional roundtrip script deliberately tests serialization of a failed 3B configuration in diagnostics/ and never writes a release. The study can export a candidate only when the source and a budgeted model clear development. A failed run must leave blind prompts unopened. Inspect the response records every five iterations and use disjoint calibration families for any follow-up.

## Frozen evaluation and deployment

After development gates pass, install Reasoning Gym 0.1.25 into an isolated environment compatible with the recorded dependencies, and stage the pinned friday_core external.json and datasets/gsm8k.jsonl under the inputs directory. Freeze verifies the smallest passing layout against real file counts and cold responses, then binds the checkpoint, manifest, inference scripts, seed and protocol. Store the resulting hashes separately for an independent audit. Local hashes support reproducibility. A separate keeper would be needed to prevent tampering.

~~~sh
sh launch.sh blind.py freeze
python3 blind.py materialize --inputs ../friday_core
sh launch.sh blind.py parent
sh launch.sh blind.py candidate
python3 blind.py score
~~~

On the Mac, copy the frozen model and report with their hashes, include the matching tokenizer, and rebuild the Topia native backend for the host if necessary. Use the system Python framework for the sandboxed gauntlet. Run the gauntlet on the candidate after the frozen comparison. Its reference self-test only validates the graders. Use the smoke switch for the synthetic scheduler fixture only.

~~~sh
python3 test_pathways.py
python3 laptop.py --smoke --backend cpp
python3 laptop.py --smoke --backend mlx
python3 ../friday_core/evaluate.py . selftest --suite gauntlet
python3 ../friday_core/evaluate.py out/candidate.safetensors frozen_pathways --suite gauntlet
python3 laptop.py --backend cpp
python3 laptop.py --backend mlx
~~~

The laptop benchmark requires psutil, the sibling Topia checkout and its built native library. The synthetic smoke fixture additionally uses pytest. On a release-sized model, check sustained runs at the intended context lengths on each physical tier before advertising concurrency. The H100, the 24 GiB smoke fixture and a theoretical memory calculation cannot establish performance on an 8 GiB laptop.

## Resuming after runtime expiration

The original qwen4_g4 Colab VM disappeared after 24 hours. Its failed diagnostic weight file and the original Stage1N and Stage1R fold files were on ephemeral storage. The local comparison artifacts include the source spec hash, allocation, serialized manifest, checksum and complete evaluation responses. No passing model was lost.

On a fresh H100, stage the matching Cale engine and dependency modules under /content/us_workspace and these scripts under /content/pathways. Copy the saved parent, provenance, ladder and sensitivity JSON files to out/. Run bash bootstrap.sh to download the pinned public weights, followed by sh launch.sh recheck.py and sh launch.sh isolate.py. The former measures the original, its embedding ablation, and an independent 3B slice from the unpurified backbone using the same layer budget. The latter runs parent-only interventions, skipping any private alternatives that are unavailable. These tests do not recreate the missing private source. Exact Stage1N reproduction requires the original fold matching the recorded hash.
