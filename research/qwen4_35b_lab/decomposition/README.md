# Cale decomposition on the M5

The reference uses [MLX Community Qwen4-35B-A3B-oQ3e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ3e-mtp/tree/95e250a45e26d247056b33964ccea908bc3ac1cf), an Apache-2.0 mixed-precision conversion of [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B). All 40 layers, 10,240 routed experts, eight active experts per token per layer and the full native 160,003,584 × 128 PLE table are present. The text path keeps the 35.038B language body resident at 15.53 GiB. The additional 20.480B PLE coefficients use four-bit affine storage in the original safetensors. Text evaluation excludes vision and the optional speculative head. There is no assumed BF16 equivalence.

[Live evidence index](out/fast/oQ3e-mtp/REPORT.md) · [worker log](out/fast/oQ3e-mtp/worker.log) · [weights receipt](out/fast/oQ3e-mtp/verified.json) · [reference settings](out/fast/oQ3e-mtp/reference/identity.json)

## Run locally

Work from this directory, on this Mac, with one model process at a time. The interactive program uses the frozen thinking configuration if present. Add `--checkpoint PATH` to use a physical export. The reporting command is CPU-only and safe during inference.

```sh
out/fast/env/bin/python -B fast_report.py
out/fast/env/bin/python -B -m unittest -v
out/fast/env/bin/python -B gauntlet.py
out/fast/env/bin/python -B fast_test.py
out/fast/env/bin/python -Bu interactive.py "Compute 734 times 451." --tools
```

The eight-hour window is stored in `out/window.json`. Resume within it with `caffeinate -i out/fast/env/bin/python -Bu native_loop.py`. The supervisor holds an exclusive lock. It releases the model on resource contention, retries after a minute and resumes completed records. A process-local MLX-LM wired limit uses the recommended Metal working set. System settings remain unchanged. The scheduled stop is enforced between supervisor polls. Unfinished sandbox domains start in a new directory on retry.

### Rebuild on this workspace

The local setup uses macOS, the adjacent Topia checkout, Python 3.12.15, MLX 0.32.5, MLX-VLM 0.8.5, MLX-LM 0.32.2, transformers 5.26.0 and tiktoken 0.14.0. See [environment lock](out/fast/freeze.txt). The verifier uses the system Python 3.13 framework inside Seatbelt. The prompt banks live under `../reasoning_basis/out/corpus`. The original language configuration is pinned under `out/native/official.json`.

```sh
mkdir -p out/fast/oQ3e-mtp out/native
uv venv --python 3.12 out/fast/env
uv pip install --python out/fast/env/bin/python -r out/fast/freeze.txt
git clone https://github.com/jundot/omlx.git out/fast/omlx
git -C out/fast/omlx checkout --detach d0f6124b6df5cfc682cfb36bee7bd0731a7beebf
curl -fLsS 'https://huggingface.co/api/models/mlx-community/Qwen4-35B-A3B-oQ3e-mtp/revision/95e250a45e26d247056b33964ccea908bc3ac1cf?blobs=true' -o out/fast/oQ3e-mtp/hub.json
curl -fLsS 'https://huggingface.co/Qwen/Qwen4-35B-A3B/resolve/849378c8db0d4537b7c6731738147378729d8920/config.json' -o out/native/official.json
python3 -Bu fast_fetch.py
out/fast/env/bin/python -Bu fast.py
```

### Protocol and interpretation

* Before intervention, compare low and off on ten fixed, tool-enabled development dialogues. Tie breaks are clean answers then fewer protocol failures. Score 60 other dialogues with tools and without them. Greedy singleton decoding uses 320 generated tokens per step and four steps per turn on these tasks. The root evidence includes complete histories, immutable task inputs, stops, PLE reads, generated token IDs, peak memory and tool results. All tools are local with zero API fees.
* Topia G1–G6 use the original step budgets plus a follow-up per domain. The harness limits prompts to 6,144 tokens and isolates shell commands, JS checks and hidden Python tests via macOS Seatbelt. No unrestricted fallback is allowed. Search uses frozen offline documents. The six test fixtures check verifier behavior. Passing fixtures say nothing about model ability. G1 syntax and event checks still require independent inspection of rendered interaction.
* Replay development trajectories for phase-specific expert observations. The stage labels are proxies based on token boundaries. Replay can differ numerically from incremental generation. Reroute error is a single-expert estimate, and coactivation is an interaction heuristic. Test whole cut sets with matched next-token probes and actual conversations. The controls retain counts per layer and approximately match observed usage. Structural trials remain exploratory.
* Development regressions cannot be offset by gains. A provisional reduction requires 120 additional paired scenarios with fresh generated specifications, compared with both original and previously accepted systems. The same broad tasks can share structure, so the Wilson intervals are descriptive. For a proposed calculator replacement the off arm must degrade, an autonomous execution must produce the right answer, the outage probe must remove recovery and transfer must be observed. Explicit calls receive no replacement credit. The inventory counterfactual changes a private result while keeping its request identical.
* A compact checkpoint physically slices the expert banks and router rows in original-ID order. Unchanged shards are hard-linked, so treat all weight files as immutable. Reload in a fresh process and reproduce the confirmation streams. Preserve both parent milestone results and critical subchecks. Use `review.py original/best8` with the actual ancestor and label to create a review template. Independently inspect the paired six domains, fill findings and use `--accept FILE` only after confirming preservation. Hash checks bind the judgment to the saved evidence.

### Implementation evidence

[Upstream oMLX](https://github.com/jundot/omlx/tree/d0f6124b6df5cfc682cfb36bee7bd0731a7beebf/omlx/patches/mlx_vlm_qwen4_exp_compat) supplies the Apache-2.0 Qwen4 implementation, compiled hyper-connections and the mmap reader with the shared PLE weight scale. The adapter uses [MLX-VLM](https://github.com/Blaizzy/mlx-vlm) weight installation and [MLX-LM](https://github.com/ml-explore/mlx-lm) generation directly. The pinned Topia tokenizer matches the conversion. No downloaded checkpoint Python is required for this path.

[REAP](https://github.com/CerebrasResearch/reap/blob/main/src/reap/observer.py) and [HOPE](https://github.com/vllm-project/llm-compressor/blob/main/src/llmcompressor/modifiers/pruning/hope/base.py) are Apache-2.0 PyTorch implementations. The local MLX hooks handle original-ID routing, reversible cuts and packed heterogeneous export. Their scores are local estimates. [REAP-MLX](https://github.com/0xSero/reap-mlx) was reviewed and no code was copied. [Reasoning Gym](https://github.com/open-thought/reasoning-gym) supplies cached procedural tasks. [When2Call](https://huggingface.co/datasets/nvidia/When2Call) informed controls and was not scored as an external benchmark. Topia already owns the agent loop and sandbox, so [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) is not a runtime dependency.

### Retired baselines

The earlier `out/parent` and `out/gauntlet` used an approximate trigram PLE. The separate [bounded Q4 comparison](out/native/reference/) used the entire native table but streamed experts slowly. Both stopped during reference work before any reduction. Neither contributes a score or expert ranking to the oMLX reference.

### Reproduce the working-memory experiments

Run from this directory. The full weights stay immutable on disk. These two isolated data and utility directories supplement the pinned environment above.

```sh
uv pip install --python out/fast/env/bin/python --target out/fast/offload-deps jsonschema==4.26.0
uv pip install --no-deps --python out/fast/env/bin/python --target out/fast/atlas countryinfo==0.1.2
out/fast/env/bin/python -Bu interactive.py 'What is the capital of Japan? Answer with the value only.' --slots 8
out/fast/env/bin/python -Bu interactive.py 'A shop sold 185 units at 881 cents and gave 13 refunds of 33 cents. Give net cents as one integer.' --tools --slots 48 --outside 1
out/fast/env/bin/python -Bu interactive.py 'Give only the product of 431 and 386.' --tools --bank stage-32-16
out/fast/env/bin/python -Bu interactive.py 'Give only the product of 431 and 386.' --tools --trial original/best128 --extended
out/fast/env/bin/python -B findings.py
```

Use one worker at a time. The session saves the [comparisons](out/fast/oQ3e-mtp/FINDINGS.md), [raw measurements](out/fast/oQ3e-mtp/comparisons.json), [resumable trial history](out/fast/oQ3e-mtp/search/ledger.jsonl) and [cold streamed work](out/fast/oQ3e-mtp/search/original/frontier/demand/work/). Completed task records are reused. The runs use model-generated calls from Topia with deterministic local tools. The [geographic fixture](https://github.com/porimol/countryinfo/tree/master/countryinfo/data) uses the packaged 0.1.2 records indexed offline, including negative controls with unavailable or stale responses. Stale results are diagnostics.

The [oMLX Apache-2.0 expert loader](https://github.com/jundot/omlx/blob/d0f6124b6df5cfc682cfb36bee7bd0731a7beebf/omlx/patches/moe_expert_offload.py) provides the safetensors reader, eviction algorithm and quantized on-demand execution. The local adapter enables the existing MLX-VLM lazy installation option, drops the original bank objects and materializes just the resident modules before inference. The full router is kept. Native PLE and the shared branches stay active. An eight-slot cache runs all eight selected experts at each layer, chunking a prefill across many loads. Numbers are observed process and MLX peaks. They do not bound the OS file cache or guarantee constant cost at larger dimensions or sequence lengths.

Three related interventions answer different questions.

* `--slots 8` and `--slots 48` change the number of resident slots per layer. They retain all 10,240 expert identities. `--outside 1` with 48 slots limits eligibility to 47 high-importance rows plus whichever outside row scores highest for that token. `--outside 3` uses 45 plus three. The cache replaces rows as needed. `--pool 128` masks all but 128 identities per layer. The full backing files remain available.
* `--bank` replays a stage schedule from the saved design. The experiment first loads the full parent and then packs the initial bank. Each switch fetches only missing rows using oMLX. The selector consumes visible delimiters and whether a tool just ran. The first token after thinking is selected before the controller can know whether the model will delegate. Calibration uses development blocks 00 and 01. Block 02 tests the causal rule and block 04 tests transfer. The 03 failure screen informs repairs. The 05 block is additional development evidence. None qualifies as a sealed confirmation battery.
* `--trial` replays an ordinary reversible removal and `--nominated` takes an existing label under `search/original/frontier/nominated` for a physically sliced in-memory bank with per-token selection. A separate frozen schema diagnostic via `--extended` accepts bounded min, max, abs and round. None of these CLI options promotes a checkpoint.

The phase controller, local eligibility masks, packing and read counters are experiment-specific. Upstream offload alone leaves router decisions unchanged. Timing controls cyclically misassign the phase maps. The targeted pulse trials intervene only at specified points. The measured read volume counts requested tensor bytes. Transfers served from the file cache are included. The two larger sandbox probes use original task numbers, follow-ups and isolation settings. The verifier checks files separately from conversation quality.

### Physical checkpoint and controls

The [experiment summary](RESULTS.md) links the checkpoint, raw conversational evidence and working-set measurements. The physical checkpoint is experimental. To rerun its payload comparison and refresh the evidence tables, use the following commands.

```sh
out/fast/env/bin/python -B audit_export.py
out/fast/env/bin/python -B fast_report.py
out/fast/env/bin/python -B findings.py
out/fast/env/bin/python -B -m unittest -q
ruff check *.py
```

The window supervisor uses `native_search.py` as its entry point after the frozen baseline finishes. Completed diagnosis directories double as resume points. `specimen.py` stores the experimental export independently of qualification. The separate acceptance path still requires fresh paired confirmation, cold reproduction and the full reviewed milestone suite. The one-step probes in `impulse.py`, `isolate.py` and `stability.py` distinguish packed weight replacement, gate-only replacement, index order, intervention timing and router normalization. The alternate normalization is confined to a single prediction in the diagnostic process.
