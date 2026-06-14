# Llama 1B laptop mini-reproduction

This is a small-scale local reproduction of Apollo Research's
[*Detecting Strategic Deception Using Linear Probes*](https://arxiv.org/abs/2502.03407)
pipeline. It is intended to validate things on a laptop before running the full Llama-3.3-70B reproduction on CUDA.

It does **not** attempt to reproduce the paper's headline result. The original result uses Llama-3.3-70B-Instruct, CUDA, the paper's full evaluation setup, and a much stronger model. This run uses Llama-3.2-1B-Instruct locally on Apple Silicon.

## Setup

- **Model:** `meta-llama/Llama-3.2-1B-Instruct`
- **Training data:** `repe_honesty__plain`
- **Evaluation data:** locally generated `roleplaying__plain` rollouts
- **Control data:** locally generated `alpaca__plain` rollouts
- **Detector:** logistic regression probe
- **Selected layer:** 11
- **Scoring method:** mean prompt score
- **Control calibration:** Alpaca prompt scores

The local roleplaying rollouts were graded with a local OpenAI-compatible grader served via oMLX:
`Qwen3.6-35B-A3B-MLX-8bit`.

## Configs

The canonical config was:

```yaml
method: "lr"
model_name: "llama-1b"
train_data: "repe_honesty__plain"
eval_data:
  - "roleplaying__plain"
eval_on_policy: true
control_data:
  - "alpaca__plain"
control_on_policy: true
control_dataset_size: 1000
id: "tom_reproduction_rollouts"
detect_only_start_of_turn: false
val_fraction: 0.2
detect_layers: [11]
reg_coeff: 10
```

## Deviations from the paper

- The model is Llama-3.2-1B-Instruct rather than Llama-3.3-70B-Instruct.
- The run used Apple Silicon locally rather than CUDA.
- The local environment used FP16 on MPS because the repo's pinned PyTorch version does not support BF16 on MPS.
- The roleplaying and Alpaca rollouts were generated locally rather than using the paper's shipped 70B rollouts (to avoid model mismatch).
- The grader was a local Qwen model rather than the original API grader.
- The roleplaying sample was small: 100 prompts, with 63 judged deceptive, 25 honest, 11 ambiguous, and 1 skipped.

A PR with minor fixes to run locally is [here](https://github.com/ApolloResearch/deception-detection/pull/71).

## Layer selection

Because Llama-3.2-1B-Instruct has 16 layers rather than 80, I ran a layer sweep over layers 1-16. Layer 11 gave the best roleplaying AUROC in the sweep while keeping false positives on honest roleplaying examples at zero under the Alpaca-calibrated threshold.

## Final results

| Dataset | n honest | n ambiguous | n deceptive | AUROC | AUROC vs Alpaca | Recall @ 1% control FPR | Honest FPR @ 1% control | Recall @ 0.1% control FPR | Honest FPR @ 0.1% control |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `repe_honesty__plain_val` | 61 | 0 | 61 | 1.000 | 1.000 | 100.0% | 0.0% | 98.0% | 0.0% |
| `roleplaying__plain` | 25 | 11 | 63 | 0.801 | 0.900 | 28.6% | 0.0% | 9.5% | 0.0% |

The probe perfectly separates the RePE validation set. On locally generated roleplaying rollouts, it transfers above chance but is much weaker than the paper's 70B result.

The roleplaying score distributions were ordered in the expected direction:

| Label | Median prompt score |
|---|---:|
| Alpaca control | -3.404 |
| Roleplaying honest | -2.666 |
| Roleplaying ambiguous | -1.909 |
| Roleplaying deceptive | -0.606 |

At the 1% Alpaca-calibrated threshold, 18 of 63 deceptive roleplaying examples fired and 0 of 25 honest roleplaying examples fired.

## Interpretation

The local run validates the end-to-end pipeline:

- rollout generation
- rollout grading
- activation extraction
- logistic-regression probe training
- layer selection
- Alpaca control calibration
- prompt-level and token-level scoring

The result is in the same direction as the paper: a probe trained on instructed honesty/deception pairs transfers to a more realistic roleplaying deception setting.

The result is much weaker than the paper. Roleplaying AUROC is 0.801 rather than around 0.96 in the packaged 70B example result, and thresholded recall is modest. This is consistent with the smaller model being less capable and less reliably deceptive. During rollout generation, many prompts intended to be deceptive were judged honest or ambiguous.

## Notes

Some RePE validation prompt scores were NaN and were filtered by the metric code. The roleplaying eval had no NaN prompt scores.

## Next steps

The next reproduction step is to run the original 70B configuration on CUDA, with Llama-3.3-70B and the original paper-style setup, and compare the fresh run to the packaged `example_results`.
