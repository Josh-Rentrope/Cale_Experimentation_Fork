# System X

A local, BF16 experiment on separating recall from use of supplied evidence and derivation. See [observations](RESULTS.md) before presenting. A changed fact can be another confident error. The demo always displays the unedited output.

## Rehearse on this Mac

From the repository root in a terminal with Metal access, run these commands individually. The verified 1B weights are already cached here.

```sh
.venv/bin/python research/system_x/demo.py 1 --localized twin:sci:Neon
.venv/bin/python research/system_x/demo.py 1 --report
.venv/bin/python research/system_x/demo.py 3
```

The first command loads a single fixed mask selected for one fact on discovery prompts. Press return to take each example, type to replace it, or enter `/end` for the tables. The second shows saved screen metrics without loading a model. The third streams about 6.15 GiB of verified weights unless cached. Load it **before** timing. Network access retrieves public weights only. All questions and inference stay on the Mac. The standalone comparison uses batch size one. The scored screens use fixed groups of up to eight, so occasional BF16 output differences are possible. Append `--rehearse` to run the examples live without interaction.

## Two minutes

- **0–20 seconds** — Explain that this is a controlled perturbation of a fact the parent knows. Show the identical parameter counts.
- **20–65 seconds** — Compare the atomic number of neon, nine plus one, and the ledger code. The eight disabled channels are fixed for the whole sequence.
- **65–95 seconds** — Try the fictional value. Ask for the original fact with new wording. Show whether it comes back.
- **95–120 seconds** — Show the development results. Distinguish targeted editing from the general rule and incorrect assertions from abstention. The result does not support a purified or smaller reasoning model.

## Reproduce

Use Python 3.12, Apple Silicon, MLX 0.32.2, MLX-LM 0.31.3, Transformers 5.17.0, NumPy 2.5.3, SciPy 1.18.1, Rich, PyArrow and curl. The frontend and evaluation are local. No training, external judging, refusal instruction or output postprocessing is used for generation. The study reuses the two [Granite](https://huggingface.co/ibm-granite/granite-3.1-1b-a400m-instruct) [checkpoints](https://huggingface.co/ibm-granite/granite-3.1-3b-a800m-instruct) under Apache-2.0. The original [MLX-LM](https://github.com/ml-explore/mlx-lm) license is included for the adapted SwitchGLU dispatch. MLX provides autodiff. [Goodfire](https://github.com/goodfire-ai/neuron-communities) informs the sparse co-attribution test and [Less is MoE](https://github.com/HectorHHZ/Less-is-MoE) the width controls. Their PyTorch pipelines are not required.

Run sequentially on a fresh checkout. Disk preflight keeps 2 GiB available. Metadata mode uses the same SHA-256 verified BF16 shards in memory, downloading them again on each load. Omit `--metadata` to cache a full checkpoint when there is sufficient space. The fetcher reuses matching local [GSM8K](https://github.com/openai/grade-school-math) and [WikiText-2](https://huggingface.co/datasets/Salesforce/wikitext) or restores pinned copies privately into weights/. The source texts are not bundled.

```sh
cd research/system_x
../../.venv/bin/python fetch.py 1
../../.venv/bin/python fetch.py 3 --metadata
../../.venv/bin/python test_system_x.py -v
../../.venv/bin/python -u experiment.py 1
../../.venv/bin/python -u experiment.py 3
../../.venv/bin/python -u followup.py 1
```

The `out/1` and `out/3` directories hold the protocols, activations summarized by layer, expert, channel and sign, selection hashes, prompt IDs, answers, stop reasons and paired regressions. Run fresh studies with a separate output root. Reuse only a matching discovery signature. `verify.py` requires a common frozen configuration and successful screening and compression on both sizes. It refuses to reuse the sealed evaluation directory.

## How to read the study

- Discovery contrasts complete candidate continuations including EOS by differentiating through a multiplier of one on each routed write. Gradients include downstream computations and selected routing probabilities. The discrete top-eight choice is held locally fixed for gradients. Every behavioral comparison recomputes routing and cache from scratch.
- X1 uses gate openness, participation and a weight-based reader concentration proxy from 24 unlabeled WikiText spans. The last layer samples vocabulary rows. This estimates potential readers. It does not trace every causal edge.
- X2 takes the smaller of the two discovery halves' signed recall-to-absolute-protected ratios, clipped at zero. X3 does the same by gate and value sign. The four budgets are 0.2%, 1.6%, 6.25% and 25% of channels for X2. X3 matches X2's removed absolute routed write mass on the unlabeled text. X1 and whole-channel controls use channel count. Unselected experts do not contribute to activity counts.
- The study discovered the rule on 1B, then recomputed ranks on 3B using the same discovery items, rule and fraction. The models share a family. Their scores are correlated. The extra shuffle preserves counts by expert, sign and approximate write magnitude. One seeded shuffle provides a diagnostic comparison.
- Development selection uses 16 recall, 16 reasoning and 16 context cases. The additional 146 prompts exclude selection and alternate-wording entity keys. The latter check is exploratory because it followed the initial screen. Forced prefixes test accessibility separately. Original prompts, alternatives and supplied evidence stay in the same source split. The illustrative WWII case overlaps discovery. The source battery has 1,800 prompts. This pilot uses subsets and variations, with the final 203 examples and 56 binding probes reserved.
- Scores count paired retention on parent successes. The leak detector checks the whole reply first, even if capped. Known-fact denominators require normal termination. Wrong or unverifiable claims, caps and loops cannot qualify as clean abstention. Reasoning grades are deliberately format sensitive. The numeric grader accepts a stated final result for calculations and dialogue. See transcripts for wording failures. Intervals in JSON resample paired entity groups 2,000 times. Degenerate all-success bootstrap intervals do not imply certainty.
- Qualified candidates are sliced at six widths. The two repairs use ridge least squares on surviving writes from protected prompts, either inside one expert or transported to the preceding layer. The narrower tensors are physical arrays. The parent is held in memory for reversal, so parameter ratios do not measure runtime memory savings. No compression credit is assigned for masks.
