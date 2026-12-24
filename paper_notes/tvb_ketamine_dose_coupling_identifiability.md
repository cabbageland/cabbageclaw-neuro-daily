# Computational modeling with The Virtual Brain derives pharmacodynamics of ketamine

## Basic info

* Title: Computational modeling with The Virtual Brain derives pharmacodynamics of ketamine
* Authors: Jennifer Them; Lion Deger; Halgurd Taher; Jan Stasinski; Leon Martin; Jil M. Meier; Leon Stefanovski; Petra Ritter; Jorge F. Mejias
* Year: 2026
* Venue / source: PLOS Computational Biology 22(12), e1014055; published December 21, 2026
* Link: https://doi.org/10.1371/journal.pcbi.1014055
* Date surfaced: 2026-12-24
* Why selected in one sentence: It makes alternative dose-dependent coupling mechanisms auditable while exposing the difference between reproducing ketamine signatures and empirically identifying pharmacodynamics.

Access: primary [publisher full text](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1014055) and [manuscript XML](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1014055&type=manuscript). Main results, data/model/simulation methods, discussion/limitations, and relevant figure captions were inspected. Figure pixels, supplements, source-code execution, and cited experimental datasets were not independently audited.

## Quick verdict

* Highly relevant

Preserve as a transparent computational mechanism scaffold, not a validated dosing model. Distinct assumptions about when excitation onto inhibitory versus excitatory populations weakens produce different firing and spectral trajectories. The healthy-connectivity calibration is empirical; the ketamine-to-coupling curves are constructed scenarios, not pharmacodynamic parameters estimated from a ketamine-exposed cohort. The title therefore deserves a narrower interpretation than “we recovered the drug's mechanism from patient data.”

## One-paragraph overview

The authors place Jansen–Rit neural masses on an 84-region normative human structural network, choose a resting working point by matching healthy fMRI connectivity, and then reduce three local excitatory couplings along dimensionless ketamine-dose curves. They compare equal reductions, unequal reductions with a shared midpoint, and unequal reductions with an earlier midpoint for excitation onto inhibitory neurons. The last scenario produces an initial firing increase followed by suppression, declining alpha power, and stronger slow-frequency power at higher modeled doses. Single-node bifurcation analysis helps explain how local attractors and network-dependent input generate these transitions. It is a constructive explanation of selected known effects, not a fitted clinical predictor or a demonstration that no alternative mechanism could generate them.

## Model definition

### Inputs

- Normative structural weights and tract lengths derived from the dTOR-985 tractogram, built from 985 HCP young-adult subjects; the retained model has 84 regions.
- Group-average resting-state fMRI functional connectivity from 100 randomly selected HCP subjects, used to calibrate the healthy baseline.
- A dimensionless dose variable `Ket` in [0, 1], hand-specified sigmoid parameters, neural-mass constants, initial conditions, and stochastic input.
- There is no subject-specific ketamine exposure, plasma concentration, symptom trajectory, receptor-occupancy measurement, or treatment-response label in the fitted baseline.

### Outputs

Regional simulated postsynaptic-potential signals, pyramidal-population firing rates, simulated BOLD connectivity, alpha/theta/delta spectral power, and dose-dependent attractor/bifurcation structure. These are model outputs, not directly measured scalp EEG or individual clinical outcomes. No stimulation policy, treatment recommendation, or response probability is produced.

### Training objective (loss)

There is no trained neural-network decoder. Baseline calibration uses a 21-by-21 grid over global coupling G in [0, 5] and conduction speed in [2, 12] m/s. The selection criterion maximizes Pearson correspondence between the Fisher-z-transformed upper-triangular simulated and empirical FC entries. The selected baseline is G = 1.75 and conduction speed = 7 m/s, with r = 0.353.

The subsequent ketamine curves are specified rather than optimized against a treated dataset: normalized inverted sigmoids reduce selected local couplings with chosen slopes, ranges, and midpoints. The paper does not report a held-out pharmacodynamic prediction loss, parameter-recovery test, or clinical-response objective. Calling the scenarios “dose response curves” must not obscure that distinction.

### Architecture / parameterization

A delayed, stochastic whole-brain network of three-population Jansen–Rit neural masses: pyramidal cells, excitatory interneurons, and inhibitory interneurons. Structural weights are log-transformed and normalized; tract length divided by conduction speed determines transmission delay. Local couplings c1 (pyramidal → excitatory interneuron), c2 (excitatory interneuron → pyramidal), and c3 (pyramidal → inhibitory interneuron) are reduced to represent NMDAR antagonism; inhibitory feedback c4 is not the drug-modulated pathway. These are effective coupling changes, not an explicit receptor-occupancy/pharmacokinetic model.

“Heterogeneous” here distinguishes coupling classes, not regional drug exposure: each region receives the same corresponding dose transformation. The favored scenario weakens c3 earlier and c1/c2 later. Simulations examine 101 dose values, with ten initial-condition/noise trials; neural simulations run 120 seconds and retain the last five seconds after a 115-second transient. Baseline BOLD calibration uses a separate longer simulation.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How can ketamine's NMDAR antagonism yield different population and oscillatory effects across dose? More specifically, can preferential weakening of excitation onto inhibitory neurons at lower doses, followed by weakening of recurrent excitation at higher doses, reproduce a coherent set of observed signatures?

### 2. What is the method?

Calibrate healthy network dynamics, map local coupling parameter space, compare three constructed dose trajectories through it, and explain the resulting activity with single-node continuation/bifurcation analysis and network-mediated input. The contrast between scenarios matters more than the mere presence of a whole-brain simulator.

### 3. What is the method motivation?

Uniformly weakening all excitatory pathways need not reproduce disinhibition followed by suppression. Explicitly separating which coupling changes first converts a verbal drug hypothesis into distinct dynamical predictions. The structural network also changes each node's effective drive, allowing common local rules to produce different regional regimes.

### 4. What data does it use?

An HCP-derived normative diffusion tractogram and healthy HCP resting fMRI, reduced to matched 84-region structural and functional matrices. The structural template pools 985 subjects; the calibration FC averages 100. These are not 100 ketamine-treated participants. Empirical ketamine signatures come from cited prior studies, not a jointly fitted multimodal drug-exposure cohort in this analysis.

### 5. How is it evaluated?

Baseline simulated FC is compared with healthy group-average FC. Drug scenarios are then judged by whether they reproduce qualitative firing-rate and frequency-band trends reported in the literature; bifurcation analysis supplies a mechanistic account within the model. Ten stochastic/initial-condition realizations probe simulation variability, not independent biological replication. There is no reported participant-held-out dose prediction, treatment-response validation, or prospective perturbation test.

### 6. What are the main results?

- Healthy-FC calibration peaks at r = 0.353. This modest fit limits regional interpretation; it is not a drug-response accuracy statistic.
- Equal fractional coupling reductions reduce alpha but yield monotonically increasing firing and falling slow-band power, missing other intended signatures.
- Unequal reductions with the same midpoint can produce slow-band increases but instead yield monotonically decreasing firing.
- Earlier weakening of excitation onto inhibitory neurons, with later weakening of excitatory pathways, produces a biphasic firing trajectory, alpha suppression, and high-dose theta/delta increases. These are conditional simulation results, not estimated biological dose thresholds.
- Local attractor changes and network-dependent input explain much of the transition structure; the authors acknowledge that many effects follow from the local model. Matching a whole-brain signature does not by itself establish that connectome structure uniquely explains it.

### 7. What is actually novel?

The useful contribution is the explicit integration of alternative coupling-class dose dependencies with a calibrated network and interpretable bifurcation analysis. Neither disinhibition theory nor neural-mass whole-brain modeling is new by itself. The paper offers a concrete sufficiency argument for one implementation, not a general proof of pharmacodynamic identifiability or priority over all earlier models.

### 8. What are the strengths?

The assumptions are inspectable; multiple candidate scenarios prevent alpha suppression alone from passing as a complete explanation. Calibration, local parameter exploration, whole-network simulation, and attractor analysis are separated. The authors explicitly acknowledge low FC fit, missing regional receptor information, absent gamma dynamics, and ketamine's non-NMDAR actions. A public code/data repository is identified in the availability statement, though it was not executed or audited here.

### 9. What are the weaknesses, limitations, or red flags?

- **Identification:** The preferred dose ordering is built into the sigmoid construction. Reproducing selected consequences supports plausibility, not unique recovery of the mechanism. No explicit competing-model evidence or parameter-recovery analysis is reported.
- **Dose realism:** `Ket` is dimensionless, without a calibrated conversion to mg/kg, exposure, occupancy, or infusion timing. Simulator transition points are not prescribing thresholds.
- **Population realism:** A normative healthy network does not establish patient stratification, depression-specific mechanisms, developmental transfer, or cross-site robustness.
- **Spatial specificity:** Coupling-class heterogeneity is not anatomical receptor heterogeneity. Region-level targeting claims would require more than the modest group-FC fit.
- **Mechanistic coverage:** The model omits characteristic gamma changes and does not capture ketamine's other receptor systems, metabolites, or the longer-term processes associated with antidepressant benefit.
- **Evaluation:** Literature-level qualitative agreement is weaker than jointly predicting measured responses. Only five seconds of neural signal remain per trial for spectral analysis, a constraint on slow-frequency precision that deserves sensitivity testing.
- **Causal scope:** Computational perturbations are causal inside the specified equations, not new causal identification in humans. No behavioral, symptom, psychotherapy, or closed-loop-control endpoint is tested.

### 10. What challenges or open problems remain?

Determine whether several parameterizations or model families explain the same signatures; quantify uncertainty in dose curves and local working points; test network-specific contributions beyond local dynamics. Connect simulated PSPs and firing to actual observation modalities, including gamma, and determine whether acute neural changes predict any clinically meaningful later outcome.

### 11. What future work naturally follows?

Fit competing uniform, coupling-class-specific, receptor-map-informed, and alternative-mechanism models to part of a measured exposure series. Predict held-out doses, participants, regional responses, and jointly observed spectra; compare against a matched local-only baseline. Repeat across structural templates and spectral-window lengths before adding personalization. These are proposed experiments, not results established by this paper.

### 12. Why does this matter for cabbageland?

It sharpens the boundary between a useful mechanistic simulator and a validated intervention model. For ketamine or neuromodulation, require an explicit bridge from intervention input to latent dynamics to measured signals, and then a separate bridge to clinical benefit. The framework can organize hypotheses about state changes, but does not yet determine a dose, a stimulation target, or when CBT/hypnosis should be delivered.

### 13. What ideas are steal-worthy?

- Maintain a mechanism ledger: which parameters were measured, fitted, fixed, or chosen to instantiate a hypothesis?
- Demand multiple signatures that competing scenarios cannot all match, rather than celebrating one favorable spectral band.
- Separate coupling-class, regional, and patient heterogeneity; demonstrate each instead of letting the word “heterogeneous” do all three jobs.
- Pair interpretable local bifurcations with a test of the network's incremental predictive value.
- Use prospective perturbation and component-controlled clinical comparisons as later validation gates, not as evidence that a simulator already possesses.

### 14. Final decision

**Preserve as highly relevant computational/network mechanism framing.** The central transferable result is an auditable comparison of dose-to-coupling assumptions. Do not cite it as a clinically calibrated ketamine pharmacodynamic model, established antidepressant mechanism, treatment-selection biomarker, or validated controller. The primary full text supports a narrower and still useful conclusion: this implementation can reproduce several selected drug signatures, and makes the next identification tests unusually clear.

Artifacts reported by the paper: [TVB-Ketamine code/data repository](https://github.com/virtual-twin/TVB-Ketamine/), not independently executed or audited in this read.
