# Learning complex temporal dependencies via local synaptic plasticity

## Basic info

* Title: Learning complex temporal dependencies via local synaptic plasticity
* Authors: Julian Ng-Kee-Kwong; Mufeng Tang; Thomas Akam; Rafal Bogacz
* Year: 2026
* Venue / source: PLOS Computational Biology; published December 22, 2026
* Link: https://doi.org/10.1371/journal.pcbi.1014545
* Date surfaced: 2026-12-23
* Why selected in one sentence: It decomposes temporal learning into recurrent state, hierarchical temporal interactions, and synaptic eligibility traces while exposing an important observation-access confound in RNN comparisons.

## Quick verdict

* Highly relevant

Preserve for mechanism-level modeling and baseline design, not as evidence that the brain implements this algorithm. The valuable result is a set of controlled simulation distinctions: local weight updates do not imply identical state inference, hierarchy can improve temporal representations, and delayed credit assignment can require synaptic memory. The tasks are deliberately small, prediction is not control, and repeated inference carries a real implementation budget.

## One-paragraph overview

The authors analyze temporal predictive coding (tPC), a recurrent latent-state model trained by alternating state inference with local prediction-error-driven weight updates. They relate its updates to one-step truncated backpropagation through time, then show why the resulting behavior can still differ: observations influence the inferred hidden state. Synthetic tasks progressively test recurrence, hierarchical recurrence with delayed interlayer inputs, distractor resistance, and eligibility traces. The paper's strength is this decomposition and its explicit controls, rather than a new therapeutic application or proof of a cortical learning rule.

## Model definition

### Inputs

- Task-dependent synthetic signals: velocity for position estimation, current binary observations for next-step prediction, binary sequences for delayed parity, or a cue followed by delay/distractor and a Go signal.
- During online training/inference: the current target observation `y_t`, external input `x_t`, and previous inferred hidden state `z_(t-1)`. The current target is not used to compute that step's scored prediction: prediction loss is recorded before inference.
- Hierarchical tPC-H layers also receive current and previous states from the preceding layer. Eligibility-augmented tPC-E maintains decaying synaptic traces.

### Outputs

- A continuous task prediction `y_hat_t = C z_t`, interpreted as position, next binary value, parity, or recalled cue according to the task.
- Inferred latent states, local prediction errors, and learned input/recurrent/readout weights. There is no stimulation policy, clinical response score, or experimentally validated neural biomarker.

### Training objective (loss)

For standard tPC, the generative model is `z_t = tanh(A z_(t-1) + B x_t) + noise` and `y_t = C z_t + noise`. With identity Gaussian noise covariances, its per-step free energy, up to constants, is:

`F_t = 0.5 ||z_t - tanh(A z_(t-1) + B x_t)||² + 0.5 ||y_t - C z_t||²`.

Inference minimizes this objective over the current hidden state; learning updates the weights using local state/observation prediction errors and presynaptic activity. tPC-H adds a latent prediction-error term per hierarchical level. tPC-E substitutes a leaky state prediction and eligibility-weighted updates; its trace recurrence has the form `e_t = (1-alpha)e_(t-1) + alpha * presynaptic_activity`, with `alpha = 0.5` in the reported experiments.

Training free energy and scored prediction loss are not interchangeable: the latter is computed before current-target inference. Most experiments use Adam to rescale local updates; the eligibility-trace experiment applies its learning rule directly.

### Architecture / parameterization

Rate-based recurrent networks, generally tanh hidden dynamics and a linear readout, with optional hierarchical recurrence or eligibility traces. The proposed neural implementation uses value/error populations and a population retaining the preceding state. tPC performs 20 inference steps per observation in the reported tables. Hierarchy experiments match parameter counts, using 64 units in the single-layer model, 32 per layer in two-layer tPC-H, or 24 per layer in three-layer tPC-H. This is not a demonstrated spiking, anatomically constrained, or hardware-timed implementation.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How can locally available learning signals support dependencies across time without storing and backpropagating through an entire sequence? More specifically, which temporal problems can ordinary recurrent predictive coding solve, and what additional memory mechanisms does it need?

### 2. What is the method?

Derive the relationship between tPC and one-step truncated BPTT, then compare controlled variants on progressively harder synthetic tasks. Ablations include fixed-reservoir/readout-only learning, hidden-state reset, observation-augmented RNNs, different truncation horizons, hierarchical depth, and eligibility traces. An e-prop baseline and random-feedback local online learning (RFLO) test alternative local temporal-credit mechanisms.

### 3. What is the method motivation?

Recurrent state can preserve history, but preserving information and assigning later error to an earlier synapse are different problems. Hierarchical delayed interactions may improve the former; eligibility traces retain a synapse-specific record for the latter. The paper tests these ingredients rather than assuming that a local rule automatically provides arbitrary temporal credit assignment.

### 4. What data does it use?

Entirely synthetic task streams: Gaussian velocity inputs, alternating binary blocks, delayed parity sequences, cue/distractor/Go tasks, and variable-delay cue recall. In the recall experiment, short delays span 1–5 steps and long delays 5–10, with intertrial intervals of 1–3 steps. These simulation steps are not established biological milliseconds. There are no patient cohorts, neural recordings, stimulation logs, or cross-site datasets.

### 5. How is it evaluated?

Online task-prediction loss, learning curves, hidden-trajectory projections, task difficulty, distractor amplitude, and memory delay. Models use batch size one; learning rate and inference step size are grid-searched. Reported means/standard errors use at least five seeds; the hierarchy/distractor tables specify 20. Hierarchy comparisons match parameter counts. Most importantly, predictions are scored before inference sees the current target. This avoids immediate target access during scoring, but prior observation access still differs across architectures unless explicitly controlled.

### 6. What are the main results?

- **Update form is not algorithm identity.** tPC and one-step truncated BPTT have structurally similar weight updates, but tPC inference also incorporates the observation into its hidden state. In the position task, giving an RNN the previous position markedly improves its performance; the explicit-previous-observation tPC variant closely matches that RNN.
- **Recurrent memory matters.** Fixed reservoirs and tPC solve the simplest non-Markovian alternating-block task; resetting hidden state prevents success. Learning recurrent weights becomes more helpful as the history requirement increases.
- **Hierarchy helps, conditionally.** All tested approaches learn delayed 3-bit parity. Three-layer tPC-H approaches the reported learning performance of three-step truncated BPTT; single-layer tPC fails on delayed 4-bit parity, whereas deeper hierarchy and longer-horizon tBPTT succeed.
- **Distractor resilience is not automatic.** At distractor standard deviation 1, hierarchy adds little; at 10 it substantially improves over single-layer tPC in the reported cue-recall setup.
- **Eligibility supplies delayed credit.** Standard tPC fails to reliably recall cues after the tested variable delays. tPC-E and the implemented e-prop succeed at longer delays, with e-prop converging faster. RFLO handles shorter delays but fails to extend to the longer conditions. These are bounded benchmark comparisons, not universal rankings.

### 7. What is actually novel?

An explicit synthesis and extension of temporal predictive coding: clarify its local-update relationship to tBPTT1, expose the observation-to-state information pathway, and demonstrate hierarchical and eligibility-augmented variants on distinct temporal challenges. Reservoir computing, eligibility traces, and predictive coding themselves are not new inventions here.

### 8. What are the strengths?

The observation-augmented baseline directly tests an alternative explanation for apparent learning superiority. Parameter matching and state-reset controls make specific mechanisms more legible. The authors report failure cases and distinguish hierarchy from eligibility-based learning. Main-text equations, hyperparameter tables, and a linked simulation repository make the work inspectable; the code was not independently run for this note.

### 9. What are the weaknesses, limitations, or red flags?

- **Biological locality is not biological identification.** Proposed value/error populations, feedback structure, state retention, and timescale separation are model assumptions, not measured circuit mechanisms. The inference equation uses the readout transpose; how biology supplies the required feedback remains an implementation question.
- **Online information must be declared.** After a prediction, observed targets influence the state carried forward. That is legitimate filtering when those observations exist, not proof of leakage; it is unavailable when a deployed task lacks the corresponding feedback.
- **Compute is not matched by parameter count.** Twenty iterative inference steps can alter latency and energy. Hardware cost and closed-loop deadlines were not established.
- **Small tasks and short horizons.** Five-to-ten-step delays do not establish long-timescale biological learning, naturalistic generalization, or robustness to clinical noise and drift.
- **Optimization assumptions remain.** Adam preserves parameter-wise signal locality but adds synapse-specific moment states and adaptive rescaling. That is not equivalent to experimentally validated synaptic plasticity.
- **No causal neural or therapeutic test.** Architectural ablations identify causes of simulated performance, not causes of human memory or treatment response. There is no targeting logic, patient stratification, multimodal biological integration, or clinical benefit evaluation to endorse.

### 10. What challenges or open problems remain?

Continuous-time treatment of hierarchical delays; distributions of neuronal/synaptic time constants rather than fixed `alpha`; scaling to richer signals and longer dependencies; imperfect feedback; and separating memory maintenance from learning credit. The authors themselves frame the mechanisms as part of the temporal-learning problem, not its complete solution.

### 11. What future work naturally follows?

Our proposed next test is an information- and latency-matched comparison under delayed/noisy/dropout observations, with fixed-reservoir, observation-augmented RNN, tPC-H, tPC-E, and gated-memory baselines. Add known perturbation inputs only after prediction is characterized; then test whether learned states support intervention selection rather than merely good readout. Clinical translation would separately require observable-state validation, safe actuation, and prospective benefit assessment.

### 12. Why does this matter for cabbageland?

Adaptive neuromodulation depends on histories, delayed outcomes, and incomplete measurements. This paper supplies a useful vocabulary for auditing what an online estimator remembers and how delayed evidence changes its parameters. It does not supply a patient-ready estimator or controller. Pair it with the existing [sensing/actuation-budget control note](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/paper_notes/feasible_closed_loop_latent_dynamics_control), without importing that simulator's intervention results into this one.

### 13. What ideas are steal-worthy?

An information-access ledger for every baseline; independent ablations of state persistence, hierarchical temporal offsets, and synaptic traces; pre-inference prediction scoring; matched parameter and wall-clock budgets; and reporting where the simplest mechanism fails. Treat distractor amplitude, delay, and missing-feedback duration as operating-envelope axes, not decorative robustness checks.

### 14. Final decision

Preserve as **Highly relevant** computational neuroscience. Best used for model decomposition and fair baseline design, not for claiming a biological learning law or stimulation mechanism. Basis: the publisher's [full article XML](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1014545&type=manuscript), inspected across model equations, results/captions, discussion, and training methods/tables. Supplementary derivations and figure pixels were not independently audited; simulations were not reproduced. The publisher links [reproduction code](https://github.com/jngkeekwong/bioplausible_temporal_learning_2026), whose correctness is unverified here.
