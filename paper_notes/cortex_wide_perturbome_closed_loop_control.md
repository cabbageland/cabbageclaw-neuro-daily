# Closed-loop control of cortex-wide neural dynamics

## Basic info

* Title: Closed-loop control of cortex-wide neural dynamics
* Authors: Giuseppe de Alteriis; Matthew Harvey; Filipe Machado Ferreira; Martha Davey; Shi Ying Tor; Paul Expert; Federico E. Turkheimer; Sadra Sadeh; Adil G. Khan
* Year: 2026
* Venue / source: bioRxiv preprint, version 1 posted December 7, 2026; not peer reviewed
* Link: https://doi.org/10.64898/2026.12.03.771222
* Date surfaced: 2026-12-13
* Why selected in one sentence: It experimentally connects a perturbation-identified cortical model to energy-matched reachability tests and real-time closed-loop population-trajectory control, rather than inferring controllability from connectivity alone.

## Quick verdict

* Highly relevant

Preserve for the experimental validation ladder and the separation of target reachability from tracking correction. The strongest engineering result is not that PI feedback exists, but that an empirically identified input map predicts useful versus weak control directions and supports better tracking in vivo. The evidence is small-animal, inhibitory-only, calcium-timescale control without a behavioral-benefit endpoint; the manifold is conditional on that measurement and actuation system.

## One-paragraph overview

The authors combine dorsal-cortex widefield calcium imaging with patterned red-light activation of PV interneurons in awake head-fixed mice, thereby suppressing local excitatory populations at multiple sites. They map how stimulating each of twenty cortical parcels affects all parcels, compare this directed perturbation map with resting functional connectivity, and fit a regularized linear input–response model. Gramian modes define easier and harder activity directions. Equal-energy open-loop stimulation drives targets in the easier subspace more effectively, but leaves large offsets; adding real-time proportional–integral correction reduces absolute error and trial variability. This establishes a practical route from measured perturbations to population steering, not a demonstration that steering those trajectories changes computation, symptoms, or behavior.

## Model definition

### Inputs

- Identification: artifact-corrected, trial-averaged ROI calcium ΔF/F responses and known single-site light inputs; twenty cortical parcels, ten per hemisphere. Opsin-negative templates estimate non-opsin responses.
- Planning: fitted dynamics/input matrices, a desired multi-ROI trajectory, input bounds, and an energy penalty.
- Online: current hemodynamically corrected ROI ΔF/F, session-calibrated baselines, the reference trajectory, and precomputed feedforward commands. There is no hidden-state neural decoder or learned behavioral reward.

### Outputs

- A linear next-state model and predicted perturbational trajectories; a controllability Gramian and its modes.
- Offline, a bounded sequence of per-area light intensities. Online, that sequence plus feedback correction, mapped into the projector's calibrated linear range.
- Controlled outputs are mesoscale excitatory-neuron calcium signals, not spike-resolved states, motor behavior, or clinical outcomes.

### Training objective (loss)

The identified system is `x[k+1] = A x[k] + B u[k]`. A and B are fitted by ridge-regularized one-step prediction; the ridge penalty is selected by held-out-trial cross-validation. A is constrained to be diagonal and B remains full. Half the trials form each training/test mean; free-run prediction from the initial state and known input is scored against the held-out mean response. This is not single-trial forecasting accuracy.

Planning separately minimizes `||Xdesired − H U||² + λ ||U||²`, subject to `0 ≤ u ≤ umax`, using MATLAB quadprog; H is the stacked input-to-trajectory operator, called a compound B in the paper. This controller cost is not the identification loss. The inspected main text does not give a numerical λ to transfer as a default.

Feedback is engineered, not learned end-to-end: an exponential moving average with α = 0.5 filters the observed signal; error is reference minus filtered output; `u = uFF + kp e + ki Σe`. Gains are negative because increasing light suppresses the measured signal. Model-based SISO loop-shaping includes a 0.1-s conservative actuation delay and a 70° phase-margin target; multidimensional gains are detuned, described in the main results as halved. Saturation-aware integral freezing prevents wind-up.

### Architecture / parameterization

A twenty-state linear time-invariant input–output model, offline quadratic optimization, and a bank of channel-wise PI feedback controllers. The retained A is diagonal: the authors explicitly absorb unresolved fast inter-area propagation into B because imaging is dominated by slower calcium dynamics. Thus A is not an identified synaptic recurrent-connectivity matrix. A full B-inverse decoupler was considered but not deployed because the input map is ill-conditioned and inversion amplifies noise and excessive commands.

The infinite-horizon linear Gramian is `Wc = Σ[k≥0] A^k B Bᵀ (Aᵀ)^k`. Leading eigenvectors accounting for 97.5% of its eigenvalue mass define the operational manifold, averaging 5.3 modes, range 4–7. This unconstrained linear geometry guides planning; the bounded nonnegative optimizer and experiments—not the Gramian alone—test practical reachability.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Can we predict which high-dimensional population trajectories real stimulation can produce, then drive them accurately online? Observational covariance, an attractive connectivity graph, and a theoretical control score do not answer that experimental question.

### 2. What is the method?

Measure a single-site perturbome; fit the linear model; validate held-out trials, other animals, new frequencies, and paired-site inputs. Construct elliptical targets in strong or weak Gramian directions with a shared inhibitory offset and matched optimal-input energy. Test them open loop, then compare interleaved feedforward-only and feedforward-plus-PI trials with identical feedforward commands.

Imaging runs at 56 Hz with interleaved calcium/reference channels, approximately 28 calcium frames/s and 36-ms state updates. The next stimulation frame uses the preceding measured state. Separate acquisition/control threads, online hemodynamic correction, and queue monitoring make timing part of the implementation rather than a nominal solver claim.

### 3. What is the method motivation?

Perturbations identify what inputs actually do; the Gramian identifies efficient directions for those inputs; feedback corrects model mismatch and ongoing activity. These are complementary stages. Linear dynamics are motivated and tested at the measured slow mesoscale, not asserted as a universal model of neuronal computation.

### 4. What data does it use?

Awake head-fixed male and female mice expressing GCaMP6s in excitatory neurons and ChrimsonR in PV interneurons. Mapping/model identification uses six opsin-positive and six opsin-negative mice; on/off-manifold testing uses four mice; closed-loop experiments use three. Data include widefield calcium/reference images, registered cortical regions, and projector inputs—not symptoms, task performance, or human measurements.

Protocols include 0.1–1-s pulses, intensity sweeps, 1/2.5/5-Hz periodic stimulation, ninety within-anterior or within-posterior ROI pairs, and four-second manifold trials. Pair tests do not span every possible anterior–posterior combination.

### 5. How is it evaluated?

- Half-trial train/test splits score free-run predictions of held-out mean responses. Spatial-label and temporal-shift nulls, thirty ordered cross-mouse predictions, frequency-response checks, and unseen paired inputs test generalization.
- Opsin-positive/negative contrasts and hemodynamic correction address non-neural/light artifacts; separate light-spread measurements address scattering. Matrix inference permutes ROI labels rather than treating edges as independent.
- Energy-matched on/off-manifold tests use projection gain, correlation, driven energy, and full-trajectory MSE. De-meaned shape metrics and absolute MSE answer different questions.
- Closed-loop versus open-loop tests decompose MSE into bias and trial variability. Reported small closed-loop P values are trial-level tests within each mouse, not a large-animal population experiment.

### 6. What are the main results?

- **Prediction:** Held-out mean-response R² is 0.82 ± 0.02 SEM across six mice; cross-mouse median R² is 0.67. The model predicts paired-input responses with median R² = 0.64, versus an additive-response ceiling of 0.74. This does not imply arbitrary single-trial state estimation at R² = 0.82.
- **Perturbation versus correlation:** Contralateral response strength is 37% of ipsilateral in the perturbome versus 110% in resting FC. The perturbome has reproducible directed asymmetry; resting correlation is symmetric by construction. This identifies intervention-dependent effective influence, not isolated monosynaptic edges.
- **Reachability:** In four test mice, on-manifold projection gain is 1.11 ± 0.11 versus 0.29 ± 0.14 off manifold, mean ± SEM across mice. Trajectory correlation is 0.41 versus 0.13; all four animals favor the on-manifold target. Yet absolute open-loop MSE is not better because offsets remain wrong.
- **Feedback:** SISO MSE and trial variability are respectively 0.15 and 0.19 times open loop; cortex-wide values are 0.33 and 0.30. These are geometric means of per-mouse ratios, with improvements in all three animals—not clinical response rates. Bilateral-M1 circular control includes example-mouse demonstrations and should not be inflated into a separate large cohort.

### 7. What is actually novel?

The combination of perturbational system identification, energy-matched experimental validation of strong/weak control directions, and closed-loop mesoscale trajectory steering. The mathematical ingredients are established. The authors claim a first demonstration of high-dimensional population closed-loop control; that broad priority claim was not independently verified here.

### 8. What are the strengths?

An unusually complete identification-to-intervention chain; meaningful held-out input tests; opsin-negative controls; explicit input bounds, artifact handling, timing checks, and anti-windup. Identical feedforward commands make the added-feedback comparison legible. Reporting the open-loop MSE failure prevents shape reproduction from masquerading as accurate absolute-state control.

### 9. What are the weaknesses, limitations, or red flags?

- **Biological scale:** Three closed-loop mice and four manifold-test mice. Repeated trials improve within-animal precision, not the number of independent animals; durability, across-day drift, disease heterogeneity, and site/device transfer remain unestablished.
- **Measurement-shaped model:** Slow indicator dynamics and ROI averaging determine the effective state. A diagonal A with full B is a useful input–output approximation, not proof that cortical recurrence is local or that the manifold is an intrinsic property independent of the sensor and actuator.
- **Constrained reachability:** The 97.5% cutoff is operational. Weak modes are costly under this preparation, not biologically forbidden. A classical Gramian ignores nonnegative/upper-bound geometry; different actuators or bidirectional control may change reachability.
- **Linear regime:** Regional sublinear/supralinear deviations are reported. Single-pulse and selected-pair validation does not certify arbitrary high-amplitude, long-horizon, or behavior-dependent stimulation.
- **Timing selection:** Trials are rejected if more than 10% of frames have queue depth above three. The first thirty ramp frames, approximately 1.08 s, are excluded from tracking metrics. Performance is conditional on these rules; rejection frequency and onset performance need explicit deployment reporting.
- **Causal scope:** Stimulation causes measured population changes, but no task establishes that the imposed trajectory causes a specific computation or useful behavior. The perturbome includes polysynaptic, cell-type, and readout effects; it is not anatomical wiring.
- **Reproducibility:** The availability statement promises analysis/acquisition code and data after publication. Neither was independently obtained or audited in this read.

### 10. What challenges or open problems remain?

Choose behaviorally meaningful references without making target achievement itself the success criterion. Quantify state/plant uncertainty, saturation and latency failure, manifold drift, nonlinear interactions, and sensing sparsity. Establish what persists when the indicator, cell type, stimulation modality, developmental stage, or disease state changes.

### 11. What future work naturally follows?

Prospectively compare perturbation-derived versus observational/structural models on held-out intervention targets. Test independently selected task-related trajectories and matched alternative trajectories with behavioral endpoints. Report all-trial latency/rejection distributions and onset errors, validate across days/animals, and rederive control geometry under sparse sensing and bidirectional or clinically realistic actuators. These are proposed experiments, not results of this paper.

### 12. Why does this matter for cabbageland?

It supplies a concrete standard for calling a network model intervention-relevant: predict responses to inputs not used for fitting, test practical target reachability, then compare feedback against the same open-loop drive. That framing transfers to personalized neuromodulation; the twenty-region mouse plant and its optical manifold do not transfer numerically to TMS, DBS, or ultrasound.

### 13. What ideas are steal-worthy?

- Preserve a validation ladder: single perturbation → combined perturbations → equal-energy alternative targets → interleaved feedback ablation.
- Separate target infeasibility from tracking failure. Better feedback cannot make a missing actuator direction free.
- Report projection/shape metrics beside offset-sensitive MSE and trial variability.
- Audit which dynamics live in the sensor, recurrent model, and input map before interpreting learned matrices mechanistically.
- Treat timing exclusions and actuator constraints as part of the model's domain, not implementation footnotes.

### 14. Final decision

**Preserve as highly relevant experimental network-control methodology.** Inspection used the primary full-text [dated-path PDF](https://www.biorxiv.org/content/biorxiv/early/2026/12/07/2026.12.03.771222.full.pdf): main results, discussion, methods, relevant captions, and controller Appendix 2. Figure pixels, data, and code were not audited; the theoretical derivations were not independently reproduced. This is causal evidence for measured population steering, not yet behavioral-mechanism validation or therapeutic efficacy.
