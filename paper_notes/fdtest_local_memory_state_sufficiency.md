# FDTest: Fluctuation-dissipation theorem as a test for memory effects in brain dynamics

## Basic info

* Title: FDTest: Fluctuation-dissipation theorem as a test for memory effects in brain dynamics
* Authors: Sebastian Manuel Geli, Juan Manuel Monti, Adrián Ponce-Alvarez, Gustavo Deco, Yonatan Sanz Perl, Prejaas Tewarie
* Year: 2026
* Venue / source: PLOS Computational Biology; published November 11, 2026
* Link: https://doi.org/10.1371/journal.pcbi.1014883
* Date surfaced: 2026-12-28
* Why selected in one sentence: It turns the adequacy of a measured state into an explicit fluctuation-response test, while making the hidden-variable and sample-budget problems of whole-brain intervention models unusually visible.

Access: full main article via [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13784735/) and its [Europe PMC XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13784735/fullTextXML). Introduction, main results and figure captions, discussion, and methods inspected. Supplement files, figure images, code, and raw data were not independently audited or executed. Main-text descriptions of supplementary checks are identified as reports, not independently reproduced findings.

## Quick verdict

* Highly relevant

Preserve as a computational/network-neuroscience method for testing whether selected observables adequately describe dynamics. The hidden-variable control is convincing within the simulated systems, but the human-state comparison is a result of fitted-model perturbations, not an experimentally validated consciousness biomarker. The most useful transfer is a state-estimation question for intervention design; the largest obstacle is estimating density ratios and response ensembles from realistic data budgets.

## One-paragraph overview

The authors use a generalized fluctuation-dissipation relation to compare spontaneous fluctuations with the mean response after a sustained perturbation is removed. For an adequately observed Markovian system, a particular density-ratio transform has matching autocorrelation and relaxation response; persistent mismatch can reveal that the selected variables omit relevant history-dependent influences. A two-dimensional noisy oscillator supplies a controlled demonstration: retaining both variables satisfies the relation as sampling improves, whereas hiding one leaves a persistent deviation. The authors then calculate regional deviations in a 90-region Hopf model and individualized models fitted to wakefulness and N3 fMRI. Wakefulness models show larger deviations than sleep models. These are conditional model-derived measures of dynamical memory, not tests of remembered content, prospectively evaluated patient classifiers, or stimulation-control policies.

## Model definition

There are two distinct components: a fitted generative dynamics model and a diagnostic computed from simulated perturbation ensembles. The diagnostic is not itself a learned clinical decoder.

### Inputs

- Regional fMRI BOLD time series in AAL90, filtered at 0.008–0.08 Hz; simultaneous polysomnography establishes wake/N3 labels. EEG is used for staging, not fused into a multimodal FDTest predictor.
- Empirical normalized zero-lag and time-lagged covariance matrices for fitting coupling weights. A group structural-connectome mask from a separate 16-person diffusion dataset determines which edges can be nonzero; this is not individual diffusion-based targeting.
- Regional intrinsic frequencies estimated from subject-averaged BOLD spectral peaks. Local bifurcation parameters are fixed at `a = -0.02` and network noise amplitude at `sigma = 0.09`.
- For the diagnostic: simulated unperturbed and perturbed stationary samples and relaxation trajectories after a step input is switched off. The whole-network protocol perturbs all nodes simultaneously, then evaluates each node's two-dimensional oscillator state.

### Outputs

A fitted directed generative coupling matrix and simulated trajectories; node-level and brain-averaged deviation scores, denoted `Delta²`. The score is the integrated squared mismatch between transformed autocorrelation and mean relaxation response, normalized by integrated squared response. There is no predicted depression response, chosen stimulation setting, learned action, clinical decision threshold, or reported held-out classification accuracy.

### Training objective (loss)

The coupling fit targets agreement with empirical zero-lag normalized covariance (`FC`) and normalized lagged covariance (`FS`). The paper specifies a heuristic pseudo-gradient update:

`C_ij <- C_ij + alpha * (FC_emp - FC_model)_ij + delta * (FS_emp - FS_model)_ij`,

with `alpha = delta = 10^-5`, updates restricted to the structural mask, and iteration until convergence. This is not a stated maximum-likelihood objective; an explicit single scalar loss is not supplied in the inspected description. Do not silently substitute a squared-error training objective for the reported update rule.

FDTest itself uses `F = P_perturbed / P_unperturbed - 1`, estimated from stationary densities. It compares the unperturbed autocorrelation of `F` with its ensemble-mean transient after input removal. The normalized mismatch is a diagnostic statistic, not the loss used to fit connectivity.

### Architecture / parameterization

A network of 90 coupled stochastic Stuart–Landau oscillators, with two state variables per region, diffusive coupling, fixed homogeneous local parameters, and anatomically masked fitted weights. Each node's local two-dimensional projection generally omits the rest of the 180-dimensional system. Histogram density estimation and interpolation construct the local transformed observable. This is a mechanistic model family, not identification of a unique biological circuit or a measurement of every model state in humans.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

When is a local brain measurement an adequate state, and when does its future depend on hidden network history? A state-space model can be Markovian in its complete latent state while a regional projection is not. The paper tries to make that mismatch measurable rather than assuming the recording contains everything a controller needs.

### 2. What is the method?

Hold a static perturbation long enough to estimate its stationary distribution; remove it and measure the relaxation; separately estimate the unperturbed stationary distribution and transformed autocorrelation. Under the generalized Markovian relation these two curves coincide. Quantify persistent departure with `Delta²`. Validate on a known oscillator with complete versus incomplete observables, then apply the same protocol to regional projections of a fitted whole-brain network and wake/N3 models. The whole-brain simulations use 5,000 perturbation repetitions per model and step amplitude `0.02` in model units.

### 3. What is the method motivation?

A strongly network-dependent region may require information arriving through other variables, so its isolated present state is insufficient even when the full system is Markovian. Importantly, this generalized relation does not require thermodynamic equilibrium. Its violations should not be relabeled entropy production or conflated with violations of equilibrium-only fluctuation-dissipation formulas.

### 4. What data does it use?

Simultaneous human fMRI/polysomnography yields 15 usable recordings per condition, with 12 participants providing both wake and N3 recordings and three additional unpaired recordings per condition. Stage-specific fMRI durations vary substantially: 110–720 volumes for wakefulness and 88–1,002 for N3. A separate group diffusion-connectivity mask constrains the model. The perturbation outcomes used by FDTest are synthetic: no human stimulation-response dataset is directly tested in this paper.

### 5. How is it evaluated?

- **Known-variable control:** Full two-variable oscillator versus a projection hiding one variable, with increasing simulation count; a reported KDE check addresses histogram-bin artifacts in the supplementary analysis.
- **Network dependence:** Regional deviation versus incoming coupling strength; main text also reports supplementary partial-correlation and disconnected-node controls.
- **Structural specificity:** Fifty realizations each of weight-distribution-, strength-sequence-, and topology-preserving surrogate networks, with local dynamics fixed across comparisons.
- **Brain-state comparison:** Fifteen recordings per condition, including a separate paired test in the 12 shared participants.
- **Related measures:** Linearized stability, variance, autocorrelation length, and a preliminary relationship to previously calculated whole-brain PCI values in the same dataset.

This is not train-on-one-cohort/test-on-another biomarker evaluation. A model's simulated response is not an independent experimental validation of that model's inferred coupling.

### 6. What are the main results?

- With both oscillator variables observed, estimated violation decreases approximately as `1/M` with simulation count. Hiding one variable leaves a nonzero deviation; more repetitions do not fix omitted state.
- Stronger incoming coupling generally accompanies larger regional deviations. The empirical fitted network nevertheless has **lower global deviation than all three rewired-surrogate families**. Higher is therefore not a universal measure of a better or more brain-like network.
- Wakefulness models have larger mean deviations than N3 models: unpaired Wilcoxon rank-sum `p < 0.008`; paired signed-rank in 12 participants `p < 0.02`. These p-values do not supply a clinically calibrated effect size or diagnostic accuracy.
- Deviation relates to proximity to instability, but the reported stability difference between wake and N3 is not significant (`p = 0.4`). Fitted incoming connectivity and autocorrelation lengths are lower in sleep, while model variance is higher.
- Discussion reports correlation with same-dataset whole-brain PCI values (`r = 0.75`, `p < 1.6e-6`), with details in a supplement not independently inspected. This is preliminary related-measure evidence, not independent patient validation.

### 7. What is actually novel?

The application of an existing generalized fluctuation-response/Markovianity result to local memory mapping in high-dimensional whole-brain models, followed by an individualized brain-state proof of concept. The theorem, the idea that hidden variables induce memory, and Hopf whole-brain modeling are prior ingredients. Its useful packaging is an explicit observable-sufficiency test with a known missing-variable example, not a new consciousness theory.

### 8. What are the strengths?

The omitted-variable manipulation tests the claimed dynamical mechanism directly in a known system. Sampling convergence distinguishes estimation noise from persistent model-state insufficiency. Network surrogates constrain simplistic strength-only explanations, and the paired wake/N3 analysis uses available within-person information. The methods expose the density estimator, fitting update, and perturbation budget, making the practical burden visible. Reproduction code is reported at [Zenodo](https://doi.org/10.5281/zenodo.22753266); it was not executed for this note.

### 9. What are the weaknesses, limitations, or red flags?

- **Model-conditional mechanism:** Fixing local bifurcation/noise parameters directs condition differences into fitted connectivity. This isolates a mechanism within the chosen model, not evidence that real wake/sleep differences arise exclusively from coupling changes. Alternative parameterizations and nonunique fits remain live explanations.
- **Limited independent validation:** The fit already uses temporal covariance. Associations of the derived statistic with model timescales are not independent evidence of predictive or clinical utility. No held-out real perturbation responses test the inferred dynamics.
- **Observation mismatch:** The local test accesses both oscillator variables. A human BOLD channel, EEG electrode, or LFP channel does not automatically provide that state. Delays, filtering, hidden inputs, and measurement noise can also generate apparent memory.
- **Finite-sample fragility:** Density ratios become unreliable where unperturbed probability is small. Large perturbations reduce distributional overlap; weak ones reduce response signal. The authors acknowledge that ordinary experiments may offer tens or hundreds of trials, far fewer than 5,000 simulated repetitions. There is no validated low-trial clinical operating point.
- **Stationarity and attribution:** The protocol needs stationary distributions and repeatable relaxation. Nonstationarity can invalidate its premises. Unobserved external sensory or neuromodulatory drivers can produce deviations without identifying intrinsic recurrent feedback; the paper explicitly acknowledges this ambiguity.
- **Cohort and transport:** Small, quality-selected wake/N3 data with variable recording length; no disorders-of-consciousness cohort, patient-specific treatment test, cross-site validation, or long-term stability estimate. Sampling duration and preprocessing warrant matched sensitivity analyses.
- **Diagnostic asymmetry:** A violation under valid assumptions is informative about the selected description. Agreement for one perturbation/observable set is not a general certificate that no hidden relevant variables exist. A missing classifier, uncertainty threshold, and comparison against simpler predictors cannot be replaced by a biomarker label.

### 10. What challenges or open problems remain?

Identifying which missing variables matter, rather than merely detecting an inadequate state; separating intrinsic network memory from external driving; making steady-state density and response estimation work at realistic trial counts; and measuring incremental value beyond strength, timescale, variance, and explicit history models. Adding sensors expands the state but makes density estimation harder, so observability and statistical feasibility must be traded off explicitly.

### 11. What future work naturally follows?

Train models on one session and predict responses in a held-out session before claiming a useful digital perturbation testbed. Downsample simulation ensembles to realistic experimental budgets and report uncertainty, false positives, and sensitivity to filtering, noise, and drift. Compare local-state, history-augmented, and latent-state predictors under matched capacity. Then test suitable real perturbation protocols; step removal at every model node is not interchangeable with a brief TMS pulse. For a clinical use, add prospective cohort and outcome validation separately.

### 12. Why does this matter for cabbageland?

It sharpens the state-estimation half of intervention logic: an attractive regional biomarker may omit precisely the history a controller needs. The model has a network and an intervention, but no implemented feedback policy, demonstrated controllability improvement, or patient benefit. Use it to question the state representation, then borrow the [cortex-wide control note's](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/paper_notes/cortex_wide_perturbome_closed_loop_control) experimental validation ladder rather than calling model diagnostics closed-loop neuromodulation.

### 13. What ideas are steal-worthy?

- Treat selection of sensors, latent variables, and history windows as testable modeling choices, not fixed preprocessing conventions.
- Include a known hidden-variable control and a simulation-count convergence curve before interpreting a deviation biologically.
- Evaluate extra measurements by improvement in held-out response prediction, not simply by a more impressive integration score.
- Keep learned coupling, observation adequacy, actuator reachability, feedback benefit, and clinical benefit as distinct claims with separate tests.
- Avoid maximizing a putative integration marker without an outcome objective: the empirical network scores below rewired controls, and more memory is not automatically healthier or easier to control.

### 14. Final decision

Preserve; Highly relevant computational-methods reference. Its contribution is a precise question about hidden dynamical dependence and a useful validation scaffold. Do not promote it to an established consciousness assay or treatment-selection tool before realistic-sample, held-out experimental tests.
