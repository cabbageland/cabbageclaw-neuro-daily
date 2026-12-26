# Dynamic routing on a static structure: Neuromodulatory gating of cortical wave propagation

## Basic info

* Title: Dynamic routing on a static structure: Neuromodulatory gating of cortical wave propagation
* Authors: Rishikesan Maran; James M. Shine; Ben D. Fulcher; Eli J. Müller
* Year: 2026
* Venue / source: PLOS Computational Biology; published December 23, 2026
* Link: https://doi.org/10.1371/journal.pcbi.1015032
* Date surfaced: 2026-12-26
* Why selected in one sentence: It makes timing and spatially patterned gain explicit determinants of which structural connections shape evoked dynamics, supplying useful network-intervention counterfactuals without claiming clinical validation.

## Quick verdict

* Highly relevant

Preserve as a mechanistic modeling and baseline-design reference, not an empirically identified locus-coeruleus mechanism or a stimulation controller. The strongest contribution is the separation of driving input, gain modulation, geometry, and fast long-range projections. Zero-delay idealizations, manually chosen modulation patterns, qualitative high-rate responses, and absent held-out physiological validation limit translation.

## One-paragraph overview

The authors extend a corticothalamic neural-field model with an ascending modulatory population parameterized using noradrenergic locus-coeruleus physiology. A sensory-like impulse drives one thalamic relay; a separate input changes cortical excitatory gain rather than directly driving its membrane potential. On a distance-weighted ring, stimulus-locked phasic modulation sustains spatial propagation, whereas stable tonic modulation mainly prolongs a localized response. Restricted modulation determines where waves stop, and stronger fast non-local projections can recruit distant endpoints when gain is sufficient. Repeating a subset of comparisons on human cortical geometry checks dependence on the ring, but does not compare predicted waves with measured human responses. The useful claim is conditional routing in a specified dynamical model, not evidence that the biological system necessarily uses this mechanism.

## Model definition

### Inputs

- A sensory-like impulse delivered to one node's thalamic relay population; stimulus location and onset.
- A distinct modulatory population with stimulus-locked phasic input or constant tonic firing, configurable delay, strength, and cortical target support.
- Structural weights, Euclidean distances, conduction speeds/delays, population couplings, and neural/synaptic time constants.
- Either a 200-node ring with exponentially distance-decaying weights or left-hemisphere geometry/connectivity derived from a Schaefer-400 human connectome. Selected comparisons add fast-conducting non-local projections (FNPs).

### Outputs

Time-resolved self-excitatory propagator at every cortical node, defined in S1 as `phi_j = phi_ee_j`, expressed as a perturbation from steady state; dynamic gain factors; peak spatial activation; and cosine dissimilarity between responses with and without FNPs. A zero-frequency summary approximates slow-timescale spatial differences. These are simulated population signals, not measured fMRI, calibrated EEG, symptoms, treatment responses, or control actions.

### Training objective (loss)

There is no newly trained decoder, learned policy, patient-response predictor, or end-to-end loss. The distance-decay parameter is fitted to empirical structural estimates by nonlinear least squares, yielding lambda = 101.79 per meter. Legacy corticothalamic parameters were previously fitted to human eyes-open electrophysiological spectra; this is inherited calibration, not a fresh held-out validation. New gain, delay, and projection configurations are set or swept to test mechanisms rather than optimized to explain trial-level recorded waves. The accessible main text does not specify all weighting details of the structural fit.

### Architecture / parameterization

A delayed, nonlinear, biophysical neural-field model discretized into coupled cortical–thalamic nodes. Each node contains cortical excitatory/inhibitory populations and thalamic relay/reticular populations. One additional modulatory population changes target-population gain. In S1 Eq. 15, the modulation-factor perturbation obeys a first-order filter, equivalently `dM/dt = eta * (g * phi_mod - M)`. Eq. 16 changes the sigmoid's threshold spread and threshold so its slope changes while preserving the reference steady-state point. This is not an additive cortical drive disguised as gain.

The main experiments modulate only cortical excitatory populations, use positive gain strengths, and set eta = 20 per second, corresponding to a 50-ms receptor timescale. Ring radius is 0.08 m; default maximum geometric conduction speed is 2 m/s. Numerical integration uses a time step of 2^-14 seconds, centered finite differences for second-order equations, and backward Euler for first-order equations. Most FNP experiments use zero conduction time as a deliberate limiting case; the final parameter sweep varies conduction properties.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How can repeated stimuli yield local responses, sustained traveling waves, or distant recruitment without changing anatomy between trials? Static connectivity alone does not specify which routes are dynamically expressed.

### 2. What is the method?

Hold structural connectivity fixed while varying modulatory firing mode, delay, strength, and spatial support. Then compare geometric connectivity against the same geometry augmented by FNPs, quantify response differences at fast and slow timescales, and test whether modulating two distant endpoints can recruit a remote target without modulating the intervening territory. A human-geometry experiment checks that the basic FNP/gain interaction is not exclusive to the ring.

### 3. What is the method motivation?

Ascending systems can change responsiveness rather than supply the content of cortical activity. Separating that gain-changing input from a sensory driving input makes a concrete hypothesis: an unchanged tract can contribute differently depending on when and where gain is raised. The LC is the parameterized example; the generic formalism is not neurotransmitter-specific evidence.

### 4. What data does it use?

No new primary dataset. The model inherits prior physiological parameters and uses published human diffusion-derived cortical connectivity/geometry associated with Pang et al., *Geometric constraints on human brain function* (Nature, 2023; DOI: 10.1038/s41586-023-06098-1). The ring is synthetic. For the empirical-geometry experiment, FNP candidates exceed the fitted distance rule by more than three standard deviations of log residual. This is an anatomical operationalization, not a direct measurement of their conduction speeds or functional recruitment. There is no clinical cohort, individual treatment stratification, or prospective physiological test set.

### 5. How is it evaluated?

Through controlled in-model comparisons, parameter sweeps, gain/delay changes, spatial gaps, graph augmentation, and transfer of selected comparisons to empirical geometry. Outcomes include wave onset/extent, peak activation, target recruitment, time-resolved cosine dissimilarity, and its zero-frequency counterpart. These interventions identify dependencies inside the specified equations. They do not identify biological causal mechanisms, establish out-of-sample prediction, or compare alternative mechanisms on recorded evoked responses.

### 6. What are the main results?

- Without modulation, waves are strongly dissipative. Phasic modulation at g = 0.01 s sustains propagation. Tonic firing at 10 per second and the same g prolongs responses without comparable spatial spread **within the chosen stable tonic regime**; the paper explicitly limits that generalization.
- Modulation delays of 25 and 50 ms delay wave onset. At delays beyond roughly 400 ms, modulation misses the response and the peak is more than tenfold smaller in the reported sweep. Spatially unmodulated gaps stop propagation under the tested conditions.
- An added strong FNP makes little difference at low gain, but at g = 0.02–0.03 s it initiates remote recruitment around 100 ms. Its long-timescale contrast with geometric connectivity peaks at intermediate gain; above the threshold near g = 0.015 s, increasing gain further can make both graphs converge toward widespread activity. These are model-specific parameters, not clinical doses.
- Under empirical geometry, FNPs change the spatial pattern while leaving peak activation nearly unchanged. That is a more specific effect than global amplification, although still a simulation result.
- In the endpoint-routing example, adding an FNP supports target recruitment at g <= 0.05 s versus approximately 0.75 s for geometric connectivity alone at the maximum distance. This comparison depends on selected edge strengths and conduction assumptions; it is not a measured biological gain saving.

### 7. What is actually novel?

The explicit combination of dynamic gain, spatial support, delays, and fast non-local projections in a corticothalamic propagation model. The distinctive prediction is an interaction: the relevance and apparent timescale of structural shortcuts depend on modulation regime. Neither generic arousal effects nor the existence of traveling waves is new by itself.

### 8. What are the strengths?

Clear separation of driving and modulating inputs; interpretable mechanistic components; no-modulation, temporal, spatial, and structural counterfactuals; fast-versus-slow response metrics; and a geometry check beyond the idealized ring. The article acknowledges important limits, including the conditional tonic result and unscaled firing-rate changes. Model code is linked at https://github.com/Rishi-Maran/LC-Cortical-Model, but was not executed or audited for this note.

### 9. What are the weaknesses, limitations, or red flags?

- **Model sufficiency is not biological identification.** No new wave/arousal data or held-out evoked recordings distinguish this explanation from baseline state, shared input, or plasticity alternatives.
- **FNP idealization:** most experiments assign zero conduction delay. The initial ring FNP is strengthened by a factor of 100,000 relative to its tiny distance-rule weight. This is motivated by empirical long-range residuals, but gives favorable shortcut conditions; the authors identify the zero-delay limit as an upper bound on its effect and a lower bound on required modulation.
- **Physiological scaling:** high-rate attractors and normalized stimulus drive make reported firing changes qualitative without scaling to biological bounds.
- **Restricted gain model:** only excitatory cortical populations are positively modulated, with uniform strengths within chosen patches. Inhibitory/thalamic targets, receptor-dependent signs, spatial receptor gradients, and coupled ascending systems are simplified away.
- **Tonic comparison is regime-dependent:** the stable tonic operating point cannot establish a general phasic/tonic dichotomy or a resource-matched advantage.
- **No optimized targeting or closed loop:** spatial support and timing are selected by the investigator. There is no observation-noise model, state estimator, safety constraint, actuator calibration, or feedback policy.
- The zero-frequency response is only a linear slow-timescale approximation, not a hemodynamic forward-model validation. Empirical geometry alone cannot settle clinical or cross-person transport.

### 10. What challenges or open problems remain?

Identifying gain separately from stimulus drive, connection strength, conduction delay, and background-state changes; recovering those parameters from observable signals; and separating fast propagation from a slow measurement's apparent lack of tract effects. Patient heterogeneity and across-device/site robustness are entirely open. Sparse LC projections make selective gating plausible, not automatically controllable with an available intervention.

### 11. What future work naturally follows?

Jointly manipulate driving input and ascending modulation while recording propagation and an independent arousal readout. Fit on one set of states/stimuli and predict held-out delays, sites, and response trajectories. Compare gain modulation with additive-drive and baseline-state alternatives under realistic delays, matched response scale, and physiological bounds. Add receptor maps, signed excitatory/inhibitory effects, and mixed phasic-on-tonic states; only then test whether online state estimates improve an intervention objective over fixed/yoked controls. These are proposed experiments, not reported results.

### 12. Why does this matter for cabbageland?

It sharpens the intervention question from “Which edge or target is important?” to “Under which measured state and timescale will this input recruit that route?” That is directly relevant to state-dependent stimulation and personalized targeting. It also supplies a principled warning against treating a connectome-based control parameter, arousal proxy, or attractive simulated target as an identified patient mechanism.

### 13. What ideas are steal-worthy?

Factor the model into driving input, modulatory state, propagation dynamics, and observation timescale. Evaluate the input-by-state interaction instead of only a mean stimulation effect. Include a geometry-only baseline across gain regimes, test whether effects survive realistic delays, and measure off-target spread as well as target activation. Use perturbation-identified input maps and confound-controlled state markers as complementary validation tools, not evidence that this model has already integrated them.

### 14. Final decision

Keep as a high-relevance computational/network hypothesis and comparator reference. Do not promote it to a patient digital twin, validated LC biomarker, or treatment policy.

Inspection basis: publisher full article XML and S1 model-equation PDF. Inspected model construction/implementation, major results and associated captions, empirical-geometry and endpoint-routing comparisons, discussion/limitations, and S1 state/output and gain equations. Figure pixels, supplementary figures, S2/S3 appendices, code, and numerical reproduction were not independently checked. Full text was accessible on the first publisher route; no partial-access fallback was used.
