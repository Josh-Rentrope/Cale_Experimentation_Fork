# Two numbers per token

Run in the fast_mac_lab directory on Apple Silicon with the local Python 3.13 environment, MLX, mlx-lm 0.31.3, NumPy, safetensors and Transformers. The independent demo needs the projected plane.safetensors, export.json, the local tokenizer/chat code and the Python runner. It never opens the original weight files. Output lives in out/kant_resident/plane_v1.

## Demo

```sh
python3 -B demo_plane.py --serve
```

Open http://127.0.0.1:8765/ on this Mac. The four examples include the model's mistakes. Edit the input, include “Answer True or False.” and run. Select a token and move the slider to zero for its input coordinates. Play traces the same token through all 40 residual updates. The answer always uses the final token after layer 40. Custom questions have no supplied answer key. Stop with Control-C.

Run `python3 -B demo_plane.py` to save a self-contained demo.html for offline playback of the four pilot examples. For JSON use `python3 -B demo_plane.py --prompt "A switch is on. Is it off? Answer True or False."`.

## Recorded experiment

The two-axis network got 10/16 on the pilot, 65/128 on the held-out comparisons and 17/32 on each primitive. None of the 32 new scenarios had four correct answers. The independent unit is a scenario, since four prompts share the same subject. Accuracy here does not establish emergence.

| Configuration | Held-out correct out of 128 |
|---|---:|
| Two named coordinates | 65 |
| X alone | 60 |
| Y alone | 62 |
| Shuffled contrast labels | 64 |
| Random within selected heads | 69 |
| Random planes preserving each layer's Gram matrix | 55, 62 |

Each of 40 layers retains 256 routed experts (eight used per token) and one shared expert, each with 512 neurons. The export has 33,852,916 stored scalars including normalization and rotary constants. Its file occupies 71,544,883 bytes. All 248,320 embeddings have two coordinates. Reads use WB and writes use B⁺W. The two projected answer rows are scored directly in double precision. Ties are incorrect. An ablation zeroes one coordinate on input and after each attention and feed-forward update. The 128 comparisons took 5.12 seconds for the named plane in batches of four on the M5, excluding loading and tokenization.

This is a lossy projection. The axes are unqualified attention-write directions from validation_2. Their token-specific intervention schedules are absent. The residual skip carries the two named coordinates unchanged between layer-specific bases. The teacher's four-stream mixing and PLE are absent. Attention retains wider query and key features. Full attention mixes two values per head before value projection. DeltaNet convolves queries and keys, with two value channels per head and a wider recurrent state. Only the final binary answer is supported.

## Reproduction

```sh
python3 -B -u export_plane.py
python3 -B -u eval_plane.py
python3 -B diagnose_plane.py
python3 -B inspect_plane.py
KANT_METAL_TEST=1 python3 -B -m unittest test_kant_resident test_head_search test_fast_mac_lab test_plane
```

Export uses a resident Q4 teacher only when an arm is missing. Cached weights are hash-checked. The four-axis qualification path is unchanged. Evaluation runs in a separate process. Use --pilot for the short screen. The direct directory contains a frozen suite with prompts, token IDs and code hashes, per-arm JSON metrics and NPZ arrays of both scores and all 41 final-token positions. Repeating the same suite is a replay. Use fresh subjects and templates for future confirmation.

The baseline directory preserves the earlier Metal readout. Direct dot products removed a small numerical discrepancy without changing any decisions. Use direct/diagnostics.json for grouped replay. The earlier top-level diagnostics.json compared differently ordered primitive rows and its replay delta is invalid. The grouped replay matched exactly. Single-prompt pilot scores shifted by up to 0.000137 with zero answer changes. Scaling normalized reads by 32 to restore the original vector length made all 80 development answers False.

The post-hoc readout audit checks every possible orientation of a line through the origin on saved states using gold labels. It saves counts only. Even that optimistic bound is 71/128 on the named plane. Changing the two answer rows alone cannot recover reliable performance from these final states. This leaves open what another basis or projection could retain.
