# Cale reasoning basis

This local experiment asks whether a compact set of directions carries a computation across unfamiliar problems. It separates three questions.

1. **Steerability.** Does adding a direction improve the corresponding task, with a reversal when its sign changes?
2. **Necessity.** Does removing it selectively break the task? Does restoring it recover the answer?
3. **Sufficiency.** Can the model still solve tasks while every residual update remains in the proposed space?

An answer to the first question does not imply the third. A change in expert routing, output length or activation energy cannot be scored as a reasoning gain.

## Running locally

Use Python 3.13 with the existing Mac lab MLX 0.32.2, MLX-LM 0.31.3, NumPy, SciPy and the sibling Topia checkout. Commands below run in this folder. The NF4 expert banks, backbone, config and tokenizer stay in their current locations. Quantized runs need no original BF16 expert files. This code uses no hosted inference or Colab. It checks the shared-machine guard before model work and yields on competing jobs. Rerunning a command reuses completed cases. After interruption during decoding the paired baseline can also resume from the last completed token. Only the generated files under `out/` change.

```sh
python3 -m pip install -r requirements.txt --target out/deps --no-deps
python3 -B cli.py corpus
python3 -B -m unittest -v test_lab
python3 -B smoke_mlx.py
python3 -B cli.py sizes
python3 -B -u pilot.py --cap 8
```

`pilot.py` defaults to **exploratory NF4** with the early shared adjustment, chosen provisionally. It runs four-skill discovery, basis construction and a transfer screen in separate processes. It never launches a BF16 baseline. Expert rows are decoded from the original NF4 banks into temporary BF16 values. The backbone, routers and LM head retain their native precision. For a fast ungraded diagnostic use `--cap 1`. A single token cannot establish success. For the ten-faculty commands, set PARENT to the result of `python3 -B cli.py provisional` or to a completed paired run. Look in `out/latest-screen.json` for the four artifact paths. It waits for other evaluation workers and yields on memory pressure. Rerun it after a pause. For a fresh quantized parent comparison use `python3 -B cli.py baseline --wait` and save the returned path as PARENT. A partial result cannot select a parent. The short local baseline uses twelve open Pathways questions, greedy generation and a 16-token limit, counting caps as failures. Both arms are PLE-off. The second arm scales shared writes at L0 through L3 by 0.5, 0.25, 0 and 0. It wins ties. The earlier GPU results used a different 64-token allowance. Set `--cap 64` to match that allowance.

### Steering and propagated responses

```sh
python3 -B cli.py steer-fit "$PARENT" -n 4
# Set FIT to that directory. Save the next command's result as ATLAS.
python3 -B cli.py steer-basis "$FIT"
python3 -B screen.py "$FIT" "$ATLAS" --width 1984 --cap 10
python3 -B cli.py curves "$ATLAS"
python3 -B cli.py sweep "$ATLAS" --width 1984 --count 10
python3 -B cli.py chat "$ATLAS" --method steering --width 1984
python3 -B cli.py steer "$FIT" deduction -n 4
python3 -B cli.py steer "$FIT" induction -n 4
python3 -B cli.py steer "$FIT" contradiction -n 4
python3 -B cli.py steer "$FIT" uncertainty -n 4
# Pass only the four returned qualification directories here.
python3 -B cli.py steer-basis "$FIT" "$D" "$I" "$C" "$U"
```

`curves` measures fractions of discovery energy across widths 1984, 1920, 1792, 1536, 1024, 512, 256 and 128 without loading the model. `sweep` runs complete greedy generations with independent caches for each arm and reports lost and gained cases, the first prompt-end expert membership change and layerwise residual displacement. The default ten-case run uses one development question per faculty. Use `--count 160` for the complete development pilot with four variants per question. Repeat with different batch sizes before trusting small differences. The sibling [microscope study](../local_mac_lab/downstream_microscope/README.md) found a near-tie at L31 where an apparent change from an L12 intervention depended on batch context.

The short screen uses one transfer problem per skill, seven intervention arms and three width-matched models. The screen cannot qualify a vector. The full test uses fresh cases and an unrelated skill per site. Discovery estimates task-minus-direct-read contrasts at every layer and stream and subtracts the shared prompt-format difference. Site selection uses split-half agreement on discovery inputs only. The steering scale is 2% of the current stream norm at the final prompt position. The control has the same norm. Each continuation recomputes the remaining layers and subsequent tokens with its own state.

Qualification requires positive and negative changes in correct answers against clean and random arms, selective removal damage, exact token restoration and no caps or loops. At least four target and four unrelated observations are required. This is a screening rule. Confirm on independent examples before interpreting a signal. The propagated response is the centered difference between the two steered trajectories divided by twice the injected length. Expert switches are recorded separately. The finite response across a discrete switch is not a derivative.

Pure `steering_strict`, `verified_strict` and `reachable_strict` use the measured 99% energy rank. Wider versions complete the subspace with state covariance geometry. They test an augmented basis. If qualification fails, no verified or reachable basis is emitted. A small rank among steering directions is bounded by the sample count and cannot establish that reasoning has this rank.

### Ten-faculty experiment

```sh
python3 -B cli.py capture "$PARENT" --split discovery
python3 -B cli.py capture "$PARENT" --split development
python3 -B cli.py discover "$DISCOVERY" --layerwise
python3 -B cli.py transfer "$BASIS" "$DEVELOPMENT"
python3 -B cli.py intervene "$BASIS" deduction --layer 12 --count 4
python3 -B cli.py compare "$BASIS" --method shared --width 1984 --suite pilot
python3 -B cli.py compare "$BASIS" --method pca --width 1984 --suite pilot
python3 -B cli.py compare "$BASIS" --method random --width 1984 --suite pilot
python3 -B cli.py chat "$BASIS" --method shared --width 1984
```

Captures default to the balanced pilot, 80 discovery and 40 development worlds, eight prompts each. Use `--count 20` for a smaller two-family smoke test. `--full` expands the open partitions. A world has a canonical anchor and six variations. The extra direct-read counterfactual supplies an answer-identity control. We never train on teacher continuations. The ten faculties are a falsifiable working taxonomy. Success on these finite tasks would not prove coverage of every type of reasoning.

Capture the prompt-end residual, attention, routed and shared writes, reader inputs, injection gates, top-nine expert identities, router margin and recurrent state change from zero. Use the difference of premise-change and direct-read change, attenuate nuisance variation and weight it by subsequent reader movement and routing proximity. The microscope's grouped normalization and mixing derivatives estimate signed direct effects at each later attention input and router boundary. Intermediate writes stay fixed during that estimate. The data-dependent attention cotangent follows the paired change. The routing cotangent uses the clean eighth minus ninth expert weight. These weights are diagnostic and omit indirect paths through changed writes. `sensitivity-*.npy` contains both signed effects per pair of layers. Leave-one-out estimates use independent faculty spans before pooled nuisance shrinkage so the held-out faculty cannot change the reconstruction basis. Cross-faculty overlap and leave-one-out energy are geometric diagnostics. The actual interchange test changes the target's hidden state using a different answer codebook, so copying a donor's final answer fails.

The pilot contains short, procedurally checked problems. Names and full render templates are partitioned. Discovery and development intentionally reuse the first two rule generators per faculty. The third generator is reserved entirely for confirmation. All logical families have a finite two-world checker and independent solution code. Z3 checks the witnesses and independently verifies Reasoning Gym scheduling constraints. This cannot eliminate ambiguity in natural language. Review the prompts and raw answers when a case looks suspicious.

### Compression, controls and validation

The narrow state has shape [batch, tokens, 4, width]. The implementation reconstructs native inputs for nonlinear hyperconnections and projects updates back into the smaller state. Layer-specific bases use explicit lift and re-encoding at each boundary. Test global widths 1984, 1920, 1792, 1536, 1024 and 512 before more aggressive cuts. Compare `shared`, `union`, `layer`, `pca`, `shuffled`, `reader`, `writer`, `reverse` and `random`. See `cli.py sizes` for the ledger.

```sh
# Optional later validation only. Requires discovery from a completed --precision bf16 baseline.
python3 -B cli.py compress "$BASIS" --method shared --width 1984
python3 -B cli.py compare "$BASIS" --method shared --width 1984 --precision bf16 --model "$MODEL" --suite open
python3 -B cli.py compare "$BASIS" --method shared --width 1984 --precision bf16 --model "$MODEL" --suite safety --cap 96
python3 -B cli.py compare "$BASIS" --method shared --width 1984 --precision bf16 --model "$MODEL" --suite composition
python3 -B cli.py compare "$BASIS" --method shared --width 1984 --precision bf16 --model "$MODEL" --suite gym
```

`compress` writes real BF16 embedding, attention output, shared output and per-expert down tensors and an FP32 orthogonal basis. Unchanged tensors use verified parent files by reference. This is an incremental research artifact, not a standalone distribution. Replacing parent data on disk would disrupt other studies. Physical bytes written and logical parameter counts are separate. A folded model has a different rounding path from a projected simulation and needs independent cold testing. The first width cut still leaves over 34 billion parameters. A separate input-side approximation is needed to shrink expert gate/up matrices because Qwen's four-stream mixer is nonlinear.

NF4 is the default for interactive research. No automatic candidate promotion is enabled. Precision, provenance and provisional status are kept in the basis manifest. For later validation, `--precision bf16` on `compare` and `intervene` uses exactly the same basis on the original expert banks. Supply at least three matching complete BF16/NF4 pilot pairs and paired `intervene` result files to `cli.py agreement` to check the 95% behavioral agreement and 0.90 Spearman gates. Review results with `cli.py review` every five comparisons. Never promote a candidate with lost parent successes, worse fabrication or protocol failures. Arithmetic execution is diagnostic. Tool formulation, evidence, verification and dialogue remain protected. A successful model must separately clear the existing frozen independent interview, Topia G1–G6 and 300-question evaluation. No command here opens those suites.

## Reuse and scope

The existing Mac lab and Topia supply model math, BF16 paging, strict tool parsing, calculator and grading. The [MIT steering-vectors implementation](https://github.com/steering-vectors/steering-vectors/blob/main/steering_vectors/aggregators.py) uses PyTorch. We use its mean-contrast idea with MLX and four independently editable streams. [Function Vectors](https://arxiv.org/abs/2310.15213) motivates transfer tests. [Steering reliability](https://arxiv.org/abs/2407.12404) and [subspace patching pitfalls](https://openreview.net/forum?id=Ebt7JgMHv1) motivate signed and random controls and separate sufficiency tests. [SliceGPT](https://github.com/microsoft/TransformerCompression/blob/main/src/slicegpt/rotate.py) uses Torch layer adapters and a conventional residual. The custom projection here preserves the existing Qwen nonlinear readers and selected expert dispatch. [Reasoning Gym](https://github.com/open-thought/reasoning-gym) is Apache-2.0. [Z3](https://github.com/Z3Prover/z3) and [MLX](https://github.com/ml-explore/mlx) use MIT licenses.


### Inspect a discovery checkpoint while another job runs

The NF4 fit saves completed layers when the shared resource guard fires. Rerunning the same command resumes at the next layer. Use the saved snapshot below for the first 16 layers. It contains four pairs each for deduction, induction, contradiction and epistemic uncertainty. The local HTML file is self-contained.

```sh
python3 -B inspect_fit.py out/partial-16
python3 -B display.py out/partial-16
python3 -B check_display.py out/partial-16/geometry.html
```

The last command is optional and uses Playwright with local Chrome. The geometry check runs without the model. It fits two examples per faculty and evaluates the other two, then swaps. Binary prompts change polarity between halves. The two input forms are a reasoning task and a direct read of the same answer. The test vector averages their differences after removing the cross-faculty mean, then normalizes each site. The reported fraction is squared projection length over total squared length. PCA denotes uncentered principal directions of unit-normalized observations. Paired PCA uses unit task-minus-direct differences without faculty labels. The shuffled comparison changes the assignment between the two training examples for each skill. All 23 nonidentity permutations are included.

At width 32 the steering basis retained 61.4% of the test signal and paired PCA retained 52.5%. At width 128 those figures were 71.8% and 73.1%. The test objective matches the construction of the steering basis. Repeated templates, few examples and the common-mean subtraction can all make these signals appear low-dimensional. The common-mean subtraction alone leaves at most three independent faculty contrasts per layer and stream. No test here establishes generalization or licenses a compression claim.
