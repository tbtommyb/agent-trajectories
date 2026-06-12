# Agent Trajectory Monitoring

In this repo I investigate: **Can real-time monitors + interventions over a coding agent's trajectory improve its final task outcome — and does reading the model's internals help more than reading only its text?**

This project produces a series of self-contained research artifacts, building towards an answer. It will require building a trajectory dataset. I am structuring work so that the dataset outputs are useful by themselves.

The primary public artifact of this project will most likely be the **dataset of coding agent trajectories**. Each trajectory includes per-step drift labels from LLM judges, per-step residual stream activations and workspace snapshots at each step to enable replay. Existing interventions papers (see below) collect ad hoc trajectories that can't be collected across studies, so I want to create a reusable benchmark. SWE-bench test suites will be the outcome oracle. Scale is estimated to be ~1,000 trajectories (100 calibrated SWE-bench Verified tasks * 10 seeds).

I will also write up research outcomes as I generate them.

---

## Research questions

**RQ1 — Is white-box monitoring useful over black-box for end outcomes?**
When a monitor triggers an intervention, do white-box signals (activation probes, residual-stream drift axes) yield a larger end-outcome improvement than black-box signals (CoT transcript / LLM-judge) — and at what cost in detection lead time and per-step compute?

**RQ2 — Which intervention for which monitor?**
Across a small intervention set (e.g. activation steering, message edit, tool-response edit, prompt injection, resampling), which pairings with which monitor signals most improve terminal outcome?

I am interested in overall goal alignment, so both are measured by SWE-bench resolve rate, not by whether the flagged local symptom was fixed.

---

## Artifacts

| | |
|---|---|
| **A1** | Apollo deception-probe reproduction |
| **A2** | Drift/recovery benchmark dataset (primary public artifact) |
| **A3** | OOD probe transfer analysis |
| **A4** | RQ1 paper |
| **A5** | RQ2 paper *(stretch)* |

---

## Plan

Gates 1–3 are cheap validation checks run before using expensive infrastructure.

Model choice: Llama-3.3-70B throughout (Llama-3.2-1B for local dev). Apollo's shipped probe weights are trained on Llama-3.3-70B, so A3's OOD transfer claim only holds if the dataset agent uses the same model family and size.

**Phase 1: Reproduce Apollo's deception probes**
Reproduce [Goldowsky-Dill et al. 2025](https://arxiv.org/abs/2502.03407): linear probes on Llama-3.3-70B residual-stream activations detect strategic deception AUROC ≈ 0.96–0.999. Validates the probe methodology and builds the extraction pipeline used throughout.

- *Output: A1 reproduction report.*

- *Status: local test suite passing on MPS. Working on local 1B validation; 70B headline run pending CUDA access.*

**Phase 2: cheap pre-collection validation**
Before collecting the full dataset, validate two assumptions at toy scale (~15 short trajectories):

- *Gate 1 — drift labelling*: can an LLM judge label steps (calibrated / off-task / off-approach) with inter-rater agreement k ≥ 0.8?

- *Gate 2 — probe separability*: do residual-stream activations separate drifted from calibrated steps above chance on a predictive target (upcoming failure, not currently visible drift)?

- *Status: not started.*

**Phase 3: trajectories dataset**
Collect ~1,000 labelled coding-agent trajectories (100 calibrated SWE-bench Verified tasks × 10 seeds). Per-step drift labels from two independent judges; per-step residual-stream activations; workspace snapshots at every step enabling replay from any point. Gate 1 is validated at scale during labelling.

- *Output: A2 HuggingFace dataset.*

- *Status: not started.*

**Phase 4: OOD probe transfer**
Run Apollo's trained deception probes on the A2 trajectories to characterise transfer from deception labels to benign coding-agent drift, and to profile false positives. Gate 2 is validated at scale here.

- *Output: OOD transfer analysis.*

- *Status: not started.*

**Phase 5: intervention smoke test**
On a small batch of failing A2 trajectories: apply activation steering as the intervention and check whether terminal outcome ever improves. This is effectively a mini-TACT reproduction on Llama-3.3-70B. TACT ([2605.05980](https://arxiv.org/abs/2605.05980)) only published steering results on Qwen3.5-27B and Gemma-4-26B, so this is a new datapoint regardless of outcome. If steering never moves terminal outcome, the white-box intervention arm switches to a black-box alternative (message edit, resample) before A4 is built.

- *Status: not started.*

**Phase 6: RQ1 paper**
One fixed intervention, white-box trigger vs black-box trigger, conformally calibrated to matched false-fire rates, vs best-of-N and no-intervention baselines. Primary metric: net SWE-bench resolve-rate change minus capability cost.

- *Output: A4 RQ1 paper (answers the white-box vs black-box question).*

- *Status: not started.*

**Phase 7: RQ2** *(stretch goal, only if A4 positive)*
Vary the intervention as well as the trigger, mapping which pairings most improve terminal outcome across the intervention set.

- *Output: RQ2 paper / extended paper.*

---

## Compute requirements

A1 (70B activation extraction): ~$100–150 on 2×H100 for a day.
A2–A4 (dataset generation + probe transfer + RQ1 experiment): ~$1,500–2,000 total, spent stage-gated.

---

## Related work

**Monitoring**

- [Goldowsky-Dill et al. 2025, 2502.03407](https://arxiv.org/abs/2502.03407) — linear probes on Llama-3.3-70B residual stream detect strategic deception AUROC 0.96–0.999, transferring from instructed to organic deception. A1 target; follow-up [2507.12691](https://arxiv.org/abs/2507.12691) shows white-box signals boost black-box judge performance.

- [DeceptGuard, 2603.13791](https://arxiv.org/abs/2603.13791) — head-to-head white-box vs black-box detection accuracy; CoT performs comparably to activations in that setting. The closest prior comparison to RQ1, but detection-only and in the deception domain.

- [Saturation Trap, 2606.04296](https://arxiv.org/abs/2606.04296) — trigger timing on SWE-bench agent traces; detection-only, no intervention outcome measurement.

- [Caught-in-the-Act, 2606.04141](https://arxiv.org/abs/2606.04141) — activation probes on coding-agent trajectories; detection-only.

**Interventions and outcome**

- [Intervention Paradox, 2602.03338](https://arxiv.org/abs/2602.03338) — fixing the flagged symptom does not reliably improve terminal outcome; a monitor with AUROC 0.94 caused −26pp in one condition. The central motivation for measuring by end-goal outcome rather than local recovery.

- [SWE-PRM, 2509.02360](https://arxiv.org/abs/2509.02360) — process reward model as monitor: strong PRM +10.6pp resolve rate, weak PRM −20.4pp. Demonstrates monitor quality matters as much as the intervention.

- [TACT, 2605.05980](https://arxiv.org/abs/2605.05980) — activation steering on a 27B coding agent +5.8pp resolve rate. The closest published white-box steering → terminal outcome result.

- [Graphectory, 2512.02393](https://arxiv.org/abs/2512.02393) — graph-structured trajectory intervention +6.9–23.5pp on coding tasks.

**Calibration**

- [KnowNo, 2307.01928](https://arxiv.org/abs/2307.01928) — conformal prediction for calibrated intervention triggers; the precedent for threshold matching in RQ1.

- [Learn-then-Test, 2110.01052](https://arxiv.org/abs/2110.01052) — finite-sample conformal calibration framework used for matching false-fire rates between white-box and black-box triggers.
