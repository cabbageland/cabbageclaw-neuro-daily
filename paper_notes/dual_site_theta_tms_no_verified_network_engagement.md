# No Evidence of Frontoparietal Network Modulation Using Dual-Site Synchronized Repetitive Transcranial Magnetic Stimulation

## Basic info

* Title: No Evidence of Frontoparietal Network Modulation Using Dual-Site Synchronized Repetitive Transcranial Magnetic Stimulation
* Authors: Siddhartha Raj Pande; Zhaoxia Liu; Kai Bin Law; Muhammad Zaki Bin Azhar; Haijing Huang; Vivien Czapla; Adriano H. Moffa; Donel Martin; Colleen Loo; Tjeerd W. Boonstra; Stevan Nikolin
* Year: 2026
* Venue / source: European Journal of Neuroscience, 64(11), e70783; peer-reviewed article, December 2026
* Link: https://doi.org/10.1111/ejn.70783
* Date surfaced: 2026-12-14
* Why selected in one sentence: A randomized within-person dual-site TMS experiment exposes the gap between imposing a device timing relationship, verifying neural target engagement, and obtaining a reliable cognitive benefit.

## Quick verdict

* Useful

Preserve as a negative timing/target-engagement benchmark, not as evidence that frontoparietal phase coupling is irrelevant. No reliable condition effects emerged for reaction time or post-stimulation theta power/connectivity, while the nominal accuracy effect failed corrected pairwise testing. Critically, online EEG was unusable, so the intended neural synchronization was not verified. Full main-text inspection used PMC, including methods, results, discussion, conclusions, and figure captions; separate supporting tables, figure pixels, data, and code were not audited.

## One-paragraph overview

Twenty-three healthy young adults completed randomized, counterbalanced sessions of dual-site 6-Hz TMS over right F4/P4 scalp targets, with simultaneous pulses, an 83.3-ms parietal delay, or auditory sham. Behavioral interference-task trials followed short stimulation trains rather than being continuously stimulated. Pre/post EEG measured conflict-related potentials, theta power, and sensor-space lagged connectivity; during-stimulation EEG could not support inferential analysis because of artifacts. The protocol did not deliver the expected synchronized-stimulation benefit. This constrains the particular open-loop schedule and targeting scheme, not all phase-sensitive network interventions or clinical TMS.

## Model definition

### Inputs

Stimulation condition, During/Post block, task congruency, the corresponding Pre baseline outcome, and participant identity; reaction times and accuracy from the Multi-Source Interference Task (MSIT); 64-channel EEG. The stimulation protocol additionally uses first-session resting motor threshold (RMT), scalp F4/P4 coordinates, and a fixed 6-Hz clock. It does not ingest an online neural phase estimate or an individualized functional network map.

### Outputs

Mixed-model estimates/contrasts for reaction time, accuracy, N200/P300 amplitudes, theta power, and debiased weighted phase lag index (dWPLI). EEG processing produces artifact-cleaned signals, event-related potentials, wavelet power, and F4–P4 lagged connectivity. There is no learned stimulation policy, prospective response classifier, or validated state estimator.

### Training objective (loss)

The outcome models are fitted linear mixed-effects models (lme4), not supervised neural predictors. Their estimation is likelihood-based; the accessible main text does not specify the ML-versus-REML option, optimizer, or every formula detail, so do not invent an exact configured loss. The preprocessing ICA uses Infomax to separate signal components, followed by artifact-component removal; this learns a source decomposition, not therapeutic response. Hypothesis tests use Type III ANOVA with Satterthwaite degrees of freedom and Bonferroni-adjusted pairwise contrasts.

### Architecture / parameterization

A participant-random-intercept LMM with condition, block, congruency, and baseline terms for behavior; post-only EEG models use condition, congruency, and corresponding baseline. Sensitivity models add congruency interactions; baseline-by-condition interactions are exploratory. EEG features use Infomax ICA, Morlet wavelets, amplitude windows, and sensor-space dWPLI rather than a directed network model. The actuator is an open-loop dual-coil schedule: 0 or 83.3 ms relative delay at fixed frequency/intensity, with no feedback update.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Does imposing a theta-frequency timing relationship between frontal and parietal stimulation sites improve cognitive control and change the network signals thought to support it? The authors transfer a hypothesis motivated by tACS studies into focal, suprathreshold TMS; the interventions are not physiologically interchangeable.

### 2. What is the method?

Each participant receives synchronized, desynchronized, and sham sessions approximately 48 hours apart in randomized, counterbalanced order. Two figure-eight coils target right DLPFC/PPC using F4/P4 in the 10–20 system. Optical tracking reproduces positions across visits; it does not make the targets individually functional or MRI-derived. Active stimulation uses 120% RMT, 6-second 6-Hz trains, and a reported 44 trains/1584 pulses across the stimulation block. In the task protocol, a train is followed by a 2-second pause and nine MSIT trials. Sham supplies clicks through earphones but no magnetic stimulation. MSIT and EEG are compared across Pre, During, and Post blocks, with inferential EEG restricted to Post.

### 3. What is the method motivation?

If task-relevant interregional communication depends on theta relationships, changing relative input timing might facilitate or disrupt it. The missing guarantee is that 0-degree or 180-degree **coil timing** produces the corresponding **brain phase**. Individual frequency, ongoing state, propagation delays, and phase resetting can all break that mapping.

### 4. What data does it use?

Twenty-three right-handed undergraduates: 12 female and 11 male, mean age 22.43 ± 2.26 years. They reported no neurological illness/brain injury and no central-nervous-system-active medication use. Each session includes 432 task trials across three blocks, plus eyes-open resting EEG. These repeated observations do not create hundreds of independent participants. There is no patient cohort, clinical symptom endpoint, intracranial recording, or individual structural/functional imaging integration.

### 5. How is it evaluated?

Randomized crossover comparisons provide within-person protocol contrasts. Baseline-adjusted mixed models examine behavior during/after stimulation and EEG after stimulation. N200/P300, theta, and connectivity windows/ROIs are derived from baseline or averaged data rather than a held-out validation cohort. Corrected pairwise tests matter more than descriptive numerical rankings. The power calculation assumes a large d = 0.6 effect with 80% power, partly informed by different stimulation paradigms; this is not an equivalence design or strong exclusion of small effects.

### 6. What are the main results?

- **Reaction time:** no condition effect, p = .27; no Condition × Block interaction, p = .29. Responses were faster Post than During across conditions, p = .003.
- **Accuracy:** condition omnibus p = .043, but Sham versus Sync was nonsignificant after correction, p = .057, with reported d = .35. Desync versus Sync p = .15; Desync versus Sham p = 1.0. Condition × Block p = .37 does not establish a selective transient Sync impairment.
- **Post-stimulation theta power:** condition p = .12. Incongruent trials did increase theta power, p < .001, demonstrating task sensitivity rather than stimulation engagement.
- **Post-stimulation connectivity:** dWPLI condition p = .077. The Desync–Sham contrast was numerically positive but nonsignificant, p = .080; exploratory contrasts were pursued after an omnibus p below .1.
- **ERPs:** primary condition effects were absent for N200, p = .69, and P300, p = .90. An N200 Condition × Congruency sensitivity interaction reached p = .050, but relevant contrasts failed correction and did not distinguish Sync from Desync.
- **Heterogeneity:** an exploratory condition-by-baseline-accuracy interaction had p < .001; lower baseline accuracy was associated with worse accuracy under Sync. This is not a preregistered or externally validated selection rule. No corresponding interaction was found for reaction time or EEG measures.

### 7. What is actually novel?

An explicit synchronized-versus-offset dual-site TMS test of a network timing hypothesis, with cognition and multiple EEG outcomes in the same people. The contribution is empirical constraint, not a novel control algorithm or demonstrated causal manipulation of a neural phase variable. The useful distinction from tACS is precisely that similar clocks need not create similar neural perturbations.

### 8. What are the strengths?

Randomized, counterbalanced within-person comparisons; an active timing comparator in addition to sham; reproducible coil placement; baseline adjustment; converging behavioral and physiological measurements; and reporting of mostly negative results rather than suppressing them. The task elicited the expected theta conflict response, so one relevant measurement pathway was sensitive to task demand. That positive control is not proof that stimulation reached its intended state.

### 9. What are the weaknesses, limitations, or red flags?

- **Target engagement is unresolved:** fixed 6 Hz and scalp coordinates do not measure endogenous phase, functional node identity, or delivered cortical E-field. Motor-threshold normalization does not ensure matched dose at frontal and parietal cortex.
- **The critical time is missing:** during-stimulation EEG artifacts force post-only inference. Task trials also follow the train. Transient entrainment could decay before measurement without contradicting the offline null.
- **Readout alignment:** dWPLI is a sensor-space lagged-coupling statistic, not directed effective connectivity. Our additional methodological concern: suppressing zero-lag contributions makes it an incomplete assay of a hypothesis framed around 0/180-degree locking. A null cannot directly adjudicate that entire phase relationship; alternative phase/source measures need their own artifact controls.
- **Control fidelity:** clicks-only sham does not match scalp sensation/muscle activation. The two active schedules also differ in temporal sensory pattern. No single-site condition isolates the incremental value of interacting two sites, and blinding success is not established in the inspected text.
- **Statistical scope:** n = 23 and large-effect-based power do not rule out modest effects. The exploratory baseline interaction, marginal N200 interaction, and post hoc dWPLI contrasts warrant replication, not responder/mechanism branding. A random-intercept model does not establish individualized treatment effects.
- **Reporting inconsistencies:** the graphical summary claims significant during-block accuracy impairment that resolves Post; the main Results show no significant corrected condition contrast or Condition × Block interaction. Follow the latter. Methods also say only correct trials enter behavioral analyses while listing accuracy as an outcome; the exact accuracy construction and model assumptions need clarification before reproduction.
- **Access/reproducibility:** data are available upon request, not an inspected public dataset; supporting tables and analysis code were not audited here. No clinical, developmental, multi-site, or long-term generalization is demonstrated.

### 10. What challenges or open problems remain?

Was the intended tissue stimulated strongly enough, was a task-relevant neural phase relationship induced, and would a brief change survive until the task readout? These are distinct questions. Accurate state estimation during dual-coil TMS, sensory-matched controls, physiological delay calibration, and reliable subject-level effects remain unresolved. Neither the null results nor the authors' proposed personalization establishes controllability of the FPN.

### 11. What future work naturally follows?

Prespecify an engagement-first study with individualized functional/anatomical targets and field estimates. Measure immediate neural phase responses using validated artifact-aware windows, sweep frequency and physiological delay rather than assuming 180 degrees is disruptive, and compare fixed timing against measured-phase triggering. Include sensory-matched sham and single-site controls; then test whether verified engagement predicts an independently specified behavioral change. Power for a smallest meaningful effect and validate baseline moderators in held-out participants. These are proposals, not demonstrated rescues.

### 12. Why does this matter for cabbageland?

It is a brake on treating network labels and synchronized hardware as mechanistic validation. For adaptive TMS, DBS, ultrasound, or psychotherapy–stimulation sequencing, specify the sensed state, actuator-to-state map, relevant timescale, and outcome before claiming a control loop. The [cortex-wide control note](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/paper_notes/cortex_wide_perturbome_closed_loop_control) offers complementary experimental identification/reachability tests, but at another biological scale without patient benefit. This study itself contains no psychotherapy-combination or treatment-efficacy evidence.

### 13. What ideas are steal-worthy?

- Separate the engineering specification into **device timing → measured neural timing → task/symptom effect**, with a falsifiable test at every arrow.
- Pair a task-sensitivity positive control with an independent stimulation-engagement positive control; they pay different evidential debts.
- Validate the readout against the exact manipulated quantity before using a connectivity metric as the mechanism endpoint.
- Treat baseline-dependent response as a prospectively testable interaction, not permission to discover an attractive subgroup after a weak average result.
- Report corrected contrasts and interaction tests beside any graphical claim of transient impairment or benefit.

### 14. Final decision

Keep as a useful negative network-stimulation benchmark. Cite the failed reliable facilitation and unverified online engagement under this fixed protocol, not a demonstrated neural desynchronization, established cognitive impairment, or universal rejection of phase-targeted intervention. Revisit for implementation only alongside supporting tables/code and a measurement strategy that can observe the neural timing actually being manipulated.
