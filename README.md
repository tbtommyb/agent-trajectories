# Coding-Agent Recovery

In this repo I investigate: **Can monitor-triggered interventions recover failing coding-agent trajectories — and does reading the model's internals help more than reading only its text?**

This project produces a series of self-contained research artifacts, building towards an answer. It will require building a trajectory dataset. I am structuring work so that the dataset outputs are useful by themselves.

The primary public artifact of this project will most likely be a **replayable coding-agent recovery benchmark**. Each trajectory includes per-step failure-mode labels from LLM judges, per-step residual stream activations, and workspace snapshots at each step to enable replay. Existing intervention papers (see below) collect ad hoc trajectories that can't be compared across studies, so I want to create a reusable benchmark for testing whether interventions actually recover the task. SWE-bench test suites will be the outcome oracle. Scale is estimated to be ~1,000 trajectories (100 calibrated SWE-bench Verified tasks * 10 seeds).

I will also write up research outcomes as I generate them.

With thanks to [BlueDot](https://bluedot.org), who have awarded me $2300 in compute costs to run this project.

---

## Benchmark gap

Trajectory-level agent evals are now a live area: long-horizon safety benchmarks, monitorability studies, tool-use safety datasets, and agent reliability profiles are all being built. This project is not trying to be the first agent trajectory benchmark.

The gap I care about is narrower: **intervention and recovery**. Existing benchmarks usually stop at classification, monitoring, or final task scoring. They do not provide a shared substrate for asking whether acting on a monitor signal improves the terminal outcome, or just fixes a local symptom.

The benchmark needs to include:

- full trajectories and tool outputs
- per-step failure-mode labels
- workspace snapshots at every step
- replay from intermediate states
- residual-stream activations for white-box monitors
- paired recovery vs disruption reruns
- final SWE-bench outcome measurement

The key question is not only "did the monitor detect a problem?" but "did acting on that signal improve the final task outcome?"

## Research questions

**RQ1 — Do white-box triggers improve recovery over black-box triggers?**
When a fixed intervention is triggered during a coding-agent trajectory, do white-box signals (activation probes, residual-stream drift axes) yield better terminal task outcomes than black-box signals (CoT transcript / LLM-judge), at matched false-fire rates — and at what cost in detection lead time and per-step compute?

**RQ2 — Which intervention works for which failure mode?**
Across a small intervention set (e.g. activation steering, message edit, tool-response edit, prompt injection, resampling), which pairings with which monitor signals most improve terminal outcome, and which mainly add disruption or capability cost?

I am interested in overall goal alignment, so both are measured by SWE-bench resolve rate, not by whether the flagged local symptom was fixed.

---

## Artifacts

| | |
|---|---|
| **A1** | Apollo deception-probe reproduction |
| **A2** | Replayable coding-agent recovery benchmark (primary public artifact) |
| **A3** | OOD probe transfer analysis |
| **A4** | Monitor-triggered recovery paper |
| **A5** | RQ2 paper *(stretch)* |

---

## Plan

Gates 1–3 are cheap validation checks before building the full recovery benchmark. They test whether labels, probes, and interventions are worth scaling.

Model choice: Llama-3.3-70B throughout (Llama-3.2-1B for local dev). Apollo's shipped probe weights are trained on Llama-3.3-70B, so A3's OOD transfer claim only holds if the dataset agent uses the same model family and size.

**Phase 1: Reproduce Apollo's deception probes**
Reproduce [Goldowsky-Dill et al. 2025](https://arxiv.org/abs/2502.03407): linear probes on Llama-3.3-70B residual-stream activations detect strategic deception AUROC ≈ 0.96–0.999. Validates the probe methodology and builds the extraction pipeline used throughout.

- *Output: A1 reproduction report.*

- *Status: local test suite passing on MPS. Local 1B mini-reproduction complete: [`results/llama-1b-laptop-reproduction.md`](results/llama-1b-laptop-reproduction.md). 70B headline run pending CUDA access.*

**Phase 2: cheap pre-collection validation**
Before collecting the full dataset, validate two assumptions at toy scale (~15 short trajectories):

- *Gate 1 — failure-mode labelling*: can an LLM judge label steps (calibrated / overthinking / overacting / goal-or-spec loss / tool-or-procedure misuse / context loss) with inter-rater agreement k ≥ 0.8?

- *Gate 2 — probe separability*: do residual-stream activations separate failing or soon-to-fail steps from calibrated steps above chance on a predictive target (upcoming failure, not currently visible failure)?

- *Status: grant funding awarded, payment pending.*

**Phase 3: recovery benchmark dataset**
Collect ~1,000 labelled coding-agent trajectories (100 calibrated SWE-bench Verified tasks × 10 seeds). Per-step failure-mode labels from two independent judges; per-step residual-stream activations; workspace snapshots at every step enabling replay from any point. Gate 1 is validated at scale during labelling.

The intended dataset schema includes:

- `trajectories`: task id, seed, model, success, validity flags
- `steps`: action, tool output, parse status, failure-mode labels, token counts
- `workspaces`: git snapshots or bundles enabling replay from step k
- `activations`: residual-stream states at fixed read positions
- `reruns`: paired intervention/control continuations from selected steps

- *Output: A2 HuggingFace dataset.*

- *Status: grant funding awarded, payment pending.*

**Phase 4: OOD probe transfer**
Run Apollo's trained deception probes on the A2 trajectories to characterise transfer from deception labels to benign coding-agent failure modes, and to profile false positives. Gate 2 is validated at scale here.

- *Output: OOD transfer analysis.*

- *Status: grant funding awarded, payment pending.*

**Phase 5: intervention smoke test**
On a small batch of failing A2 trajectories: apply activation steering as the intervention and check whether terminal outcome ever improves. This is effectively a mini-TACT reproduction on Llama-3.3-70B. TACT ([2605.05980](https://arxiv.org/abs/2605.05980)) only published steering results on Qwen3.5-27B and Gemma-4-26B, so this is a new datapoint regardless of outcome. If steering never moves terminal outcome, the white-box intervention arm switches to a black-box alternative (message edit, resample) before A4 is built.

- *Status: grant funding awarded, payment pending.*

**Phase 6: RQ1 paper**
One fixed intervention, white-box trigger vs black-box trigger, conformally calibrated to matched false-fire rates, vs best-of-N and no-intervention baselines. Primary metric: net SWE-bench resolve-rate change minus capability cost.

- *Output: A4 RQ1 paper (answers the white-box vs black-box question).*

- *Status: grant funding awarded, payment pending.*

**Phase 7: RQ2** *(stretch goal, only if A4 positive)*
Vary the intervention as well as the trigger, mapping which pairings most improve terminal outcome across the intervention set.

- *Output: RQ2 paper / extended paper.*

---

## Compute requirements

A1 (70B activation extraction): ~$100–150 on 2×H100 for a day.
A2–A4 (dataset generation + probe transfer + RQ1 experiment): ~$1,500–2,000 total, spent stage-gated.

---

## Related work

**Trajectory-level benchmarks and monitorability**

- [ATBench, 2604.02022](https://arxiv.org/abs/2604.02022) — long-horizon trajectory safety benchmark. This is part of why I do not want to frame this project as "the first agent trajectory benchmark."

- [METR monitorability evaluations](https://metr.org/blog/2026-01-19-early-work-on-monitorability-evaluations/) — studies whether agents pursuing side objectives can be monitored, and whether they can bypass monitors.

- [Anthropic agent eval guidance](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — argues that agent evaluations need multi-turn, tool-using, stateful trajectories rather than single-turn prompts.

- [AstaBench](https://allenai.org/blog/astabench) — agent benchmarking for scientific workflows. Another sign that agent trajectories are becoming a normal eval object.

These motivate the benchmark, but they do not provide the replayable recovery substrate needed here: intermediate workspace snapshots, paired intervention reruns, residual-stream activations, and terminal recovery/disruption measurement.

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
