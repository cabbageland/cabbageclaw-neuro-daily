# Temporal interference stimulation at human-realistic field strengths has weak effects on a layer-5 pyramidal neuron model and no detectable effect on a cortical network model

## Basic info

* Title: Temporal interference stimulation at human-realistic field strengths has weak effects on a layer-5 pyramidal neuron model and no detectable effect on a cortical network model
* Authors: Vibin Parakkattu; Joshua W. Brown
* Year: 2026
* Venue / source: bioRxiv preprint, version 1 posted December 18, 2026; not peer reviewed
* Link: https://doi.org/10.64898/2026.12.17.774948
* Date surfaced: 2026-12-20
* Why selected in one sentence: It tests realistic weak-field temporal interference against explicit biophysical models and noise-aware effect bounds, while exposing how much a network null depends on operating regime and numerical validation.

## Quick verdict

* Useful

Preserve as a conditional mechanistic stress test and simulation-evaluation reference, not a general verdict against temporal interference. The strong parts are long-duration weak-field tests, carrier-only and initial-condition controls, and explicit detectable-effect scales. Sparse network inhibition, restricted morphologies, poor plasticity-arm sensitivity, and unresolved numerical checks prevent a decisive biological exclusion.

## One-paragraph overview

Temporal interference combines nearby kilohertz fields to produce a low-frequency amplitude envelope, but an envelope at a target does not guarantee a meaningful neuronal response. The authors simulate a reduced, retuned layer-5b pyramidal neuron with and without an attached axon arbor, plus a 48-cell cortical network with and without pair-based plasticity. They compare strong fields that evoke obvious responses with 0.5–1 V/m exposures over 30 minutes, examine membrane currents, and repeat noisy conditions to distinguish systematic changes from chaotic trajectory divergence. Weak-field rate effects are tiny in the single neuron and not reliably detected in the network. The most reusable output is the separation of model-conditional effect bounds from unsupported claims about all human TI mechanisms.

## Model definition

### Inputs

- Extracellular field waveform: `E(t) = E/2 × [sin(2π1000t) + sin(2π(1000 + Δf)t)]`. E is the peak summed-field/envelope amplitude, not the amplitude of either constituent field. Δf = 0 gives carrier-only stimulation; most long tests use a 20-Hz beat.
- Compartment positions and orientation determine imposed extracellular potential `Ve = −E(t)p`. Fields are uniform and collinear, not subject-specific rotating head-model fields.
- Injected baseline currents, initial conditions, and Ornstein–Uhlenbeck current noise; noisy designs use 0.05-nA standard deviation and 3-ms correlation time. The network's connectivity draw is fixed.
- Retuning inputs are the published rat-neuron electrophysiological features and parameter bounds inherited from Hay et al.; there is no patient-response training set.

### Outputs

Membrane voltages, ionic currents, spikes, population firing rates, beat phase-locking values, and plastic synaptic weights. Reported intervention endpoints include differences in 30-minute spike counts and cumulative spike-time displacement. This is a forward biophysical simulation, not a learned symptom predictor, targeting policy, or feedback controller.

### Training objective (loss)

Eighteen somatic/apical parameters of the reduced neuron are rescaled by CMA-ES, with 24 candidates per generation. The reported cost is `100 Σ e² + Σ (ln f)²`, where f are parameter scaling factors; e penalizes excess feature z-score above 2.75, wrong spike count at 10 per spike, or an uncomputable feature at 20. An 80-generation BAC-firing stage precedes 120 generations on all gated features. Parameters stay within published bounds, and the log-scaling penalty discourages unnecessary change. This fits inherited electrophysiological targets, not TI responses from new experiments.

In plastic network runs, RS→RS synapses use an additive timing rule with a 20-ms time constant: potentiation `0.020 w0 exp(−Δt/τ)` for positive post-minus-pre timing, depression `−0.024 w0 exp(Δt/τ)` for negative timing, and an upper cap of `2w0`. This local update is not optimization of a therapeutic loss.

### Architecture / parameterization

- Single neuron: 15 compartments, ten voltage/Ca-dependent conductances and an intracellular calcium pool, derived from a rat layer-5b model. An additional morphology condition attaches a myelinated axon arbor from a separate rat model.
- Network: 36 regular-spiking pyramidal cells, six fast-spiking and six low-threshold-spiking interneurons; multicompartment Hodgkin–Huxley-type cells with excitatory/inhibitory synapses. The tested network does not include full axon arbors.
- Numerical implementations include custom double-precision CPU/GPU solvers and NEURON reference comparisons. Single-neuron TI uses a 5-µs step; network TI uses 1 µs. Plasticity is limited to excitatory-to-excitatory synapses.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Can a human-scale TI field appreciably alter an already active neuron, and can recurrent interactions or plasticity amplify the perturbation over a session? This is distinct from asking whether much stronger stimulation makes a silent neuron fire.

### 2. What is the method?

Validate inherited models against reference features/runs, impose extracellular fields across amplitude/frequency/orientation grids, and compare with zero-field and carrier-only conditions. Add an axon in the single-cell model, compare network plasticity configurations, repeat noisy conditions, and perturb initial voltages without stimulation to expose deterministic sensitivity.

### 3. What is the method motivation?

The proposed biological actuator must respond at the exposure available in humans. A plausible field distribution or a striking high-field response does not establish weak-field gain. Conductance models make a candidate transduction mechanism inspectable, although that mechanism remains conditional on the modeled cells and currents.

### 4. What data does it use?

Inherited rodent electrophysiological targets, published cell/network model files, and newly generated simulations. There is no new human cohort, empirical treatment outcome, or cross-site validation. The network architecture is one fixed realization; many noisy repetitions do not become independent biological networks.

### 5. How is it evaluated?

Reference-model agreement, gated feature recovery, time-step checks, Na-conductance-removed spike-detector controls, field/no-field contrasts, frequency/orientation sweeps, and 1-, 3-, and 30-minute network tests. Noisy designs generally use 100 repetitions per condition; selected 3-minute plasticity conditions increase to 1,600. The paper reports Welch intervals/tests, rank checks, Holm corrections, phase locking, and minimum detectable effects at 80% power. Seed matching supports specified configuration comparisons; the stated field-versus-zero tests use Welch inference, not an assumed paired t-test throughout.

### 6. What are the main results?

- **Silent single neuron:** Along-axis activation thresholds are approximately 205–239 V/m without the full axon; perpendicular stimulation evokes no spikes up to 800 V/m. Adding the axon reveals strong-field responses from approximately 60 V/m. These are model/condition-specific thresholds, not human dosing limits.
- **Active single neuron:** At a roughly 40-Hz baseline, 30 minutes of 20-Hz TI yields 72,183 spikes at zero field and 0.5 V/m, versus 72,182 at 1 V/m without noise. With noise, reported 95% intervals for changes lie within −1.31 to +0.65 spikes. The axon reduces fractional weak-field slowing by about 30%, rather than magnifying it.
- **Nonplastic network:** No reliable weak-field rate effect across 0.1–2 V/m in the one-minute test. Over 30 minutes, RS changes are +2.21 and −0.11 spikes per cell at 0.5 and 1 V/m, with intervals within −2.51 to +4.57 spikes; the reported detectable change is about 3.4 spikes.
- **Plasticity configuration:** A preliminary roughly +0.11-Hz weak-field shift in 3-minute runs shrinks toward zero after expansion to 1,600 repetitions. In 30-minute runs, bistable dynamics increase spread 97-fold and the detectable change rises to about 356 spikes per cell. This arm does not support the same tight exclusion as the nonplastic arm.
- **Trajectory instability:** A 0.1-mV initial-voltage perturbation without a field changes deterministic long-run counts about as much as weak stimulation; spike trains diverge within approximately one second.
- **Candidate mechanism:** Outward Kv3.1/SK currents and calcium clearance slower than the envelope troughs oppose strong beat-driven effects in this neuron. Current averages do not fully explain the dependence on baseline firing rate; they are not an experimentally identified universal TI mechanism.

### 7. What is actually novel?

The useful combination is active dendritic-neuron testing, axon sensitivity analysis, session-length weak exposures, a recurrent/plastic network, and explicit uncertainty around small effects. Priority claims about the first TI/STDP model were not independently established. Neither the conductance formalism nor plasticity itself is new.

### 8. What are the strengths?

Concrete exposure conventions; separation of activation from modulation; long noisy repetitions; explicit precision limits; transparent deterministic-instability controls; and candid reporting of failures. Source code and processed outputs are reported available, with protocol/figure mapping. Their availability is not equivalent to an independent reproducibility audit.

### 9. What are the weaknesses, limitations, or red flags?

- **Biological scope:** Reduced rat cortical cells and a small somatosensory network do not represent human hippocampal/striatal targets. Network axons are absent, fast-spiking recruitment is sparse, and current noise is not realistic synaptic bombardment. Subject-specific field geometry, human morphology, across-day protocols, symptoms, and behavior are not tested.
- **Numerical uncertainty:** The network lacks the authors' baseline-current/weak-field time-step protocol B; no step passes every strong-field network validation point. The paper also reports 55 of 252 conditions in a five-minute single-neuron noisy grid differing from one-minute results by over three standard errors, without an explanation. These deserve resolution, not a footnote beneath a universal null.
- **Not a clean plasticity ablation:** Adding STDP also changes RS drive and adds FS drive. Differences between arms cannot automatically be attributed solely to plasticity. Plastic weights remain drifting at 30 minutes; inhibition, homeostasis, richer plasticity rules, and after-effects are absent.
- **Null precision differs:** The plasticity configuration is much less sensitive. No corrected significant effect is not the same as excluding an effect of useful size.
- **Comparator normalization:** Our analysis of the stated waveform gives mean `E(t)² = E²/4` for nonzero beats over complete cycles versus `E²/2` for the equal-peak carrier-only condition. Thus peak matching does not RMS-match exposure. Keep the peak-matched result, but add RMS-matched controls before generalizing beat-versus-carrier efficiency. This does not invalidate field-versus-zero comparisons.
- **Conditional mechanism:** Tuning selected baseline features is not independent validation of weak-field susceptibility. Parameter degeneracy, ungated feature mismatches, fixed connectivity, and only a few operating regimes limit generalization.

### 10. What challenges or open problems remain?

Which biological transduction/amplification routes survive human-scale fields? Are timing or task-dependent effects more informative than mean rate? Can apparent target engagement be separated from superficial or peripheral stimulation and expectancy? A network null cannot answer these by omission.

### 11. What future work naturally follows?

First resolve the numerical discrepancies and test weak-field convergence. Then vary validated parameter sets, morphologies, operating points, synaptic noise, network size, and field vectors; include axons and isolated drive/plasticity ablations. Add equal-peak and equal-RMS carrier controls, follow plasticity to steady state and after-effects, and confront predictions with physiological recordings at tolerable exposure. These are proposed next steps, not completed results.

### 12. Why does this matter for cabbageland?

It separates an optimization target in a field model from an identified actuator in a brain. The clinical [Parkinson's TI note](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/paper_notes/temporal_interference_pd_motor_connectivity) concerns human connectivity changes, whereas [cortex-wide feedback control](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/paper_notes/cortex_wide_perturbome_closed_loop_control) tests measured intervention leverage. Comparing these levels sharpens experimental design without pretending they share a preparation or resolve each other's causal gaps.

### 13. What ideas are steal-worthy?

Publish an exposure ledger alongside every stimulation result; challenge deterministic effects with initial-state perturbations; estimate meaningful-effect bounds separately by operating regime; keep model fitting, numerical verification, biological validation, and therapeutic validation as distinct gates. Require a positive-control actuator response before interpreting a weak-field null as lack of biological responsiveness.

### 14. Final decision

Keep as a useful, qualified methods/mechanism reference. It constrains specific modeled weak-field routes and improves baseline discipline; it does not establish clinical inefficacy or rule out network mechanisms it does not contain. Full text inspected from the [version-1 main-paper PDF](https://www.biorxiv.org/content/10.64898/2026.12.17.774948v1.full.pdf), including methods, results, selected captions, discussion, limitations, and availability text. Separate supplements, figure pixels, code, and raw outputs were not audited; no simulations were rerun.
