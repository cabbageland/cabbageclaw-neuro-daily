# Transcutaneous auricular vagus nerve stimulation enhances the response to subsequent intermittent theta burst stimulation

## Basic info

* Title: Transcutaneous auricular vagus nerve stimulation enhances the response to subsequent intermittent theta burst stimulation
* Authors: Mark H. Sundman; Kaitlyn Lai; Gavin Arnold; Catherine Jezerc; Jacob Green; Lisbeth Haaheim; Hannah Siu; Carol Chen; Shraddha Dwivedi; Yilin Liu; Ying-hui Chou
* Year: 2026
* Venue / source: Frontiers in Human Neuroscience; published December 11, 2026
* Link: https://doi.org/10.3389/fnhum.2026.2013212
* Date surfaced: 2026-12-30
* Why selected in one sentence: A randomized within-person priming experiment separates coarse baseline excitability from the response to subsequent iTBS, while exposing the missing tests for mechanism, stable individual benefit, and combination synergy.

## Quick verdict

* Useful

Preserve as a physiological sequence-design paper, not a treatment recommendation. Active versus sham auricular stimulation before a common iTBS protocol increased the subsequent MEP ratio in healthy young adults, with useful sensitivity checks. Unblinded operators/analysts, unverified masking, indirect target engagement, and the absence of behavioral or clinical endpoints keep the inference narrower than “enhanced therapeutic plasticity.”

## One-paragraph overview

Thirty-four healthy young adults completed two randomized-order sessions, each with a 30-minute active or zero-current sham taVNS period followed by motor-cortex iTBS. MEPs were measured before taVNS, after taVNS, and after iTBS, allowing the authors to distinguish a baseline shift from altered response to the next perturbation. The post-iTBS/post-taVNS MEP ratio averaged 1.40 after active preconditioning versus 1.09 after sham. Baseline MEP, resting motor threshold, and brief HRV contrasts did not show significant active–sham differences. This supports a difference between the two intervention sequences under the tested protocol; it does not identify a vagal/neuromodulatory pathway, a full component interaction, or durable useful learning.

## Model definition

### Inputs

There is no learned neural decoder, patient-response predictor, or adaptive therapeutic policy. The inferential inputs are participant/session identity, randomized active/sham taVNS condition, crossover period and sequence, and mean peak-to-peak MEP amplitude from 20 single-pulse trials per measurement block. Secondary inputs are resting motor threshold and pre/post 60-second HRV snapshots. Sensitivity models additionally use whether iTBS intensity was adjusted or the pre/post-taVNS RMT change.

### Outputs

The primary response is `MEP after iTBS / MEP after taVNS`, using the immediate pre-iTBS measurement as denominator. Statistical outputs are paired condition contrasts and uncertainty, plus a crossover-adjusted condition coefficient. Secondary responses are the post/pre-taVNS MEP ratio, RMT change, and changes in RMSSD/PNS/SNS indices. An exploratory threshold labels ratios above 1 as facilitation; this is an outcome definition, not a validated clinical response label or prospective classifier.

### Training objective (loss)

No machine-learning training objective is used. Paired t-tests/Wilcoxon tests estimate the condition contrast; a linear mixed-effects model includes condition, period, and sequence as fixed effects and participant as a random intercept. The main text does not specify the mixed-model fitting criterion sufficiently to identify ML versus REML. Separately, motor-threshold calibration uses a maximum-likelihood sequential PEST procedure; it estimates a stimulation threshold rather than learning a transferable biomarker. A Monte Carlo no-treatment-effect simulation probes regression to the mean in the post-hoc subgroup; the inspected main text does not fully specify its generative assumptions.

### Architecture / parameterization

A randomized two-period crossover experiment with repeated physiological measurements, paired inference, and random-intercept linear mixed models. Outcomes are winsorized at the 5th/95th percentiles for the main tests, with unwinsorized and log-ratio sensitivity analyses. Five secondary outcomes receive Benjamini–Hochberg FDR correction. There is no fitted cortical dynamical model, network representation, or closed-loop brain-state controller.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Can an intervention delivered before iTBS change the cortex's subsequent physiological response without an obvious shift in baseline corticospinal output? This addresses variability in stimulation responsiveness, but not yet clinical nonresponse or patient selection.

### 2. What is the method?

Participants receive active and sham taVNS in randomized, counterbalanced session order with at least five days between sessions. Active stimulation is delivered bilaterally to cymba concha/tragus for 30 minutes at 25 Hz and 250 μs, immediately below each ear's perceptual threshold; sham uses the same thresholding procedure followed by zero current. Both periods include the same documentary viewing. The device did not display delivered current: intensity was recorded as device steps, with later bench estimates averaging about 0.36 mA left and 0.27 mA right—not contemporaneous individual dose measurements.

Neuronavigated left motor-cortex iTBS delivers 600 pulses, nominally at 70% RMT, with prespecified safety caps and downward adjustment when post-taVNS RMT is lower. Single-pulse MEP measurements use nominally 120% RMT, subject to caps. The primary comparison normalizes post-iTBS MEP to the after-taVNS/before-iTBS block, rather than the original baseline. These are study parameters, not a validated therapeutic dosing recipe.

### 3. What is the method motivation?

Neuromodulatory afferent stimulation might change susceptibility to a subsequent perturbation rather than simply raising resting excitability. Measuring both stages makes that distinction testable. Afferent vagal, locus-coeruleus/noradrenergic, cholinergic, and inhibitory-circuit accounts remain hypotheses here: none was directly established by the experiment.

### 4. What data does it use?

Thirty-nine university-community adults were enrolled; 34 completed both sessions and entered the primary analysis. Completers were right-handed, aged 18–30, with mean age 20.59 years and 21 females. They were healthy, not patients with depression, stroke, or another target disorder. All 34 contributed MEP/RMT measurements; 31 contributed HRV because recording was absent for the first three participants. Signals include APB/FDI surface EMG and peripheral heart-rate recordings, not EEG, fMRI, implanted recordings, or direct neuromodulatory measurements.

### 5. How is it evaluated?

The primary paired test compares within-person iTBS response ratios after active versus sham preconditioning. Robustness checks include Wilcoxon testing, unwinsorized values, log ratios, crossover period/sequence modeling, a carryover test, baseline comparisons, and adjustment for iTBS intensity changes. Secondary tests examine baseline physiological changes with FDR correction. Participants were intended to be masked; the TMS administrator and analysts were not masked, and participant masking efficacy was not tested. No prospective prediction, held-out cohort, behavioral learning test, symptom outcome, or long-term follow-up is reported.

### 6. What are the main results?

- The primary MEP ratio was **1.40 ± 0.60** after active taVNS versus **1.09 ± 0.41** after sham; paired t(33) = 2.75, p = 0.010, Cohen's d = 0.47, 95% CI [0.11, 0.82]. These are ratios of physiological amplitudes, not clinical improvement percentages. The means are 0.31 ratio units apart; they do not imply a 31% therapeutic gain.
- Unwinsorized testing retained the difference (p = 0.020; d = 0.42). The crossover-adjusted condition estimate was 0.32 ratio units, 95% CI [0.10, 0.55], p = 0.009. Log-ratio and intensity-adjustment checks also retained a condition effect.
- The preconditioning-only MEP ratio averaged 1.01 in both conditions. RMT and HRV-derived contrasts were not significant. These null tests do not establish physiological equivalence or rule out central engagement.
- Fifteen participants were labeled nonresponders from their sham-session ratio; 12 exceeded 1 in the active session. The reported Monte Carlo sensitivity p = 0.006 addresses one regression-to-the-mean null model, not independent replication of a treatment-selection rule.
- No significant period, sequence, or tested carryover effect was detected. With 34 completers, absence of significance is not proof that all such effects are negligible.

### 7. What is actually novel?

The specific empirical contribution is testing taVNS as a preceding priming intervention for a subsequent iTBS response, rather than measuring taVNS alone or merely placing two treatments together. The authors claim first demonstration of this sequence effect; priority was not independently established here. The transferable novelty is the baseline-versus-response decomposition, not a new controller, identified circuit, or proven clinical combination.

### 8. What are the strengths?

Within-person randomized order reduces stable between-person variability. Three measurement stages make the denominator and temporal claim explicit. Neuronavigation, a common TMS operator, crossover checks, alternative outcome transformations, and intensity-adjustment analyses improve interpretability. The paper acknowledges that a sham-defined low-response subgroup is vulnerable to regression to the mean and tests a relevant sensitivity null rather than hiding that issue.

### 9. What are the weaknesses, limitations, or red flags?

- **Causal contrast is narrower than mechanism.** Randomization supports an active-preconditioning versus sham-preconditioning sequence contrast, subject to masking and execution biases. It does not isolate vagal specificity from other auricular-afferent pathways. Zero-current sham is not an active nonvagal control.
- **Not factorial synergy.** Both sessions contain active iTBS. Baseline measurements help, but there is no corresponding sham-iTBS cell to estimate the full interaction or exclude every delayed preconditioning/time effect.
- **Masking is incomplete.** The operator and analysts knew condition; successful participant masking was not demonstrated. Attention, expectation, and measurement decisions remain plausible contributors.
- **The measured output is coarse.** MEP amplitude is neither direct synaptic LTP nor a full network state. Larger MEPs are not necessarily better learning or useful treatment. There are no central engagement measures or paired-pulse circuit assays.
- **Dose and transportability are weakly pinned down.** Current was reconstructed afterward; the sample is young and healthy; the tested target is motor cortex, not a prefrontal therapeutic circuit. No adolescent, disease, multisite, or repeated-treatment claim follows.
- **Personalization is retrospective.** A threshold of any facilitation selects a noisy subgroup from the same comparison. Sensitivity simulation does not establish test–retest stability or prospective subgroup benefit. The main analysis is small and completer-based; preprocessing robustness does not remove all bias.

### 10. What challenges or open problems remain?

Which afferents and central circuits mediate the sequence effect? Is there a measurable state change that predicts response better than repeated baseline MEP? Does the effect persist, improve behavior, or survive repeated clinical dosing? Can current, sensory experience, and interval between interventions be controlled across devices and sites? A latent-state model would need validation against these questions rather than being attached as a mechanistic label.

### 11. What future work naturally follows?

Run a preregistered, adequately powered replication with masked operators/analysis and tested masking; independently log current and add an active nonvagal control. Use a factorial taVNS/sham × iTBS/sham design and manipulate interval/order. Pair repeated MEP measurements with central state/engagement measures, then test a frozen predictor on independent sessions and people. Only after reproducibility and dose tolerability are established should a relevant clinical cohort, repeated treatment, and a prespecified meaningful endpoint carry the therapeutic claim.

### 12. Why does this matter for cabbageland?

It operationalizes an important intervention question: can one input change the gain of the response to another, rather than just moving a resting biomarker? That connects neuromodulation sequencing to computational state estimation and the logic of psychotherapy-plus-intervention stacks. The analogy is a design lesson, not evidence that taVNS, CBT, hypnosis, and iTBS share a mechanism or can be substituted for one another.

### 13. What ideas are steal-worthy?

- Build protocols around **baseline → priming → perturbation → response**, and keep the measurements at each boundary separate.
- Model the response conditional on an independently measured pre-intervention state; distinguish that proposed predictor from a retrospective responder label.
- Test whether a canonical network representation transfers to the device/cohort before using it as a control variable. Offline smoothed states must not be presented as already available in real time.
- Keep component effects, interactions, target engagement, physiological change, and clinical benefit as distinct claims with distinct controls.
- Use repeated low-response measurements and an independent validation cohort before marketing “rescue of nonresponders.”

### 14. Final decision

Keep as a useful, full-text-grounded translational methods note. The sequence contrast is worth replicating; the pathway, stable responder subgroup, durable plasticity, and clinical benefit remain unestablished. Inspection used the accessible NCBI main-article XML for [PMC13911820](https://pmc.ncbi.nlm.nih.gov/articles/PMC13911820/), focusing on methods, results, figure captions, and discussion/limitations. Figure images, raw data, code, and independent reproduction were not audited.
