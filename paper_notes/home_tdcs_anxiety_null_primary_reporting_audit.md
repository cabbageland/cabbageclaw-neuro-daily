# Effects of Transcranial Direct Current Stimulation on Anxiety Symptoms and Neurophysiological Markers: A Randomized Controlled Trial

## Basic info

* Title: Effects of Transcranial Direct Current Stimulation on Anxiety Symptoms and Neurophysiological Markers: A Randomized Controlled Trial
* Authors: Flávia de Moraes; Victor Hugo Vieira Benvindo; Roberto Nonohay; Filipe Reis Teodoro Andrade; André Russowsky Brunoni; Rosa Maria Martins de Almeida
* Year: 2026
* Venue / source: Depression and Anxiety; published December 28, 2026
* Link: https://doi.org/10.1155/da/3647472
* Date surfaced: 2027-01-01
* Why selected in one sentence: A negative primary anxiety comparison, exploratory physiological changes, and unresolved trial-reporting discrepancies make this a useful audit of what a neuromodulation biomarker does not establish.

Access: [PMC primary full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13916280/) and the [ClinicalTrials.gov record](https://clinicaltrials.gov/study/NCT07116980), including its structured API record, inspected January 1, 2027. Read the main-text intervention, analysis, results/tables, discussion, limitations, and data-availability statement. Figure images, separate supplements, participant data, and registry revision history were not independently audited. The Europe PMC XML route timed out and the publisher route returned an access error; PMC HTML supplied the main article.

## Quick verdict

* Useful

Keep as a critical clinical/methods caution, not a positive treatment or validated-biomarker result. The reported primary GAD-7 time-by-group comparison is negative; EEG and HRV differences do not establish symptom benefit, mediation, or a useful feedback target. More seriously, the article's reported enrollment, its table denominators, and the registry's enrollment do not reconcile, and the registry was first posted after study completion. Quantitative conclusions should remain provisional until these discrepancies are explained.

## One-paragraph overview

Adults selected for clinically significant anxiety symptoms received active or sham bilateral prefrontal tDCS over four weeks, mostly at home with remote supervision. Both arms improved on anxiety, but active stimulation did not separate from sham on the primary symptom trajectory. The authors also report autonomic and EEG differences, including lower post-treatment RMSSD in the active arm, without testing whether physiological changes tracked clinical changes. Reading past the abstract adds an important evidence-quality problem: the paper says 60 participants, the inspected registry says 36 actual enrollees, and some baseline categorical counts describe still smaller denominators. This is material for designing and auditing future studies, not a clean estimate to plug into treatment selection.

## Model definition

### Inputs

Treatment group, baseline/postintervention time, and their interaction, with repeated symptom, HRV, biochemical, or EEG measurements. EEG analyses cover delta through gamma power at F3/F4, C3/C4, and P3/P4, plus hemispheric contrasts. These are separate outcome models, not a multimodal patient-state estimator. Alcohol-use imbalance is discussed but not robustly controlled.

### Outputs

Marginal fitted outcome means and group, time, and time-by-group contrasts, with Wald tests and selected pairwise comparisons. No individualized response probability, dosing recommendation, online state estimate, or stimulation policy is produced.

### Training objective (loss)

Generalized estimating equations fit repeated-measures associations; this is estimating-equation inference, not a reported prediction-loss optimization. QIC selects among distributional specifications. The paper reports an identity link and unstructured working covariance, with Holm–Bonferroni-adjusted post hoc comparisons. Table 2 labels the GAD-7 specification inverse Gaussian. The main text does not supply a fully reproducible equation-level implementation or an unambiguous global multiplicity plan across all physiological/EEG tests.

### Architecture / parameterization

Marginal statistical GEE models with group/time/interaction terms. No learned neural decoder or mechanistic neural-mass model. There is no held-out predictive validation, subgroup-response model, mediation model, or closed-loop controller. Separate significant outcomes do not constitute integrated multimodal mechanism identification.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Whether a remotely supervised home tDCS protocol improves anxiety beyond sham, and whether it changes accompanying physiological measures. Operational feasibility, clinical efficacy, and biomarker validity are distinct questions.

### 2. What is the method?

Reported randomized, double-blind, sham-controlled parallel trial. Twenty sessions across four weeks: 2 mA for 20 minutes, 35 cm² electrodes, anode F3 and cathode F4. First and final visits were in person; 18 sessions were at home. A marked cap, pre-session video positioning checks, and device logs supported delivery. Sham provided current during the first and last 10 seconds. This is fixed scalp-location stimulation, not individualized network targeting.

### 3. What is the method motivation?

Home delivery could reduce access burden, while prefrontal stimulation might alter anxiety-related processing. But scalability requires a demonstrable treatment effect, and a changed physiological signal is not automatically a desirable state change. The protocol tests neither patient-specific targeting nor an adaptive control law.

### 4. What data does it use?

One Brazilian center; adults with GAD-7 ≥ 10, not a diagnostically confirmed homogeneous GAD cohort. Current psychopharmacological treatment and several higher-risk conditions were excluded, but prior medication exposure/discontinuation was not systematically characterized and no minimum washout was required. Measurements include symptom scales, sleep, EEG, HRV, cortisol, and IL-6 at baseline and postintervention.

**Unresolved denominators:** the abstract/discussion report 30 per arm and the results say all 60 completed. The inspected registry instead lists **36 actual participants**. Table 1's marital-status counts sum to **11 active and 13 sham**, with percentages using those denominators. These may reflect subsets or reporting errors; the main text does not adequately reconcile them. Do not silently choose one number as the verified analyzed sample.

### 5. How is it evaluated?

Primary endpoint: GAD-7 change, with the time-by-group contrast testing differential improvement. Other psychological outcomes and physiological/EEG measurements are analyzed separately. The paper says blinding was assessed but the inspected main text does not establish its success with a clear numerical result. There is no untreated arm, longer-term efficacy evaluation, external validation, or formal symptom–physiology association analysis.

The registry lists primary completion January 30, 2024 and study completion June 25, 2024; first submission was June 18, 2025 and first public posting August 12, 2025. Registration was therefore retrospective. The presence of outcomes in that record cannot establish prospective prespecification. The registry's secondary-outcome list also is not identical to the hierarchy described in the article; the revision history/protocol would be needed to reconcile this.

### 6. What are the main results?

- **Primary clinical contrast:** GAD-7 time-by-group Wald statistic 0.007, **p = 0.933** in Table 2; time effect p = 0.001. Improvement in both groups is not evidence of active efficacy. A nonsignificant contrast is not an equivalence or noninferiority result.
- **Autonomic findings:** Table 3 reports SDNN interaction p = 0.021 and RMSSD interaction p = 0.001. The text reports active RMSSD declining from 24.30 to 19.15, versus 23.60 to 23.61 for sham; post-treatment comparison p = 0.016. These are reported values, not independently reproduced estimates. Lower HRV is not inherently therapeutic.
- **EEG:** the article reports broad between-group spectral-power differences and selected within-group changes. Baseline/group differences and within-arm significance are not substitutes for a clearly quantified treatment-by-time contrast. No link from these changes to anxiety improvement is demonstrated.
- **Reporting warning:** the SDNN paragraph prints β = −6.37, SE = 2.76, and 95% CI [−11.78, +0.96], alongside a significant test. That printed interval is inconsistent with the coefficient/SE and requires clarification; do not repair its sign by assumption.
- Completion/tolerability claims are made, but unresolved denominators limit confidence in their precision. Clinical effect-size uncertainty is not resolved by the available significance tests.

### 7. What is actually novel?

A remotely supervised delivery implementation and paired clinical/physiological observations, rather than a new stimulation mechanism or biomarker. The useful contribution to our thinking is the separation of delivery success, signal perturbation, and patient benefit. The paper does not earn personalized, mechanistically validated, or closed-loop labels.

### 8. What are the strengths?

A sham comparator, an explicitly named primary symptom endpoint, described allocation concealment, practical home-positioning checks, and device-log monitoring. The conclusion acknowledges the absence of active superiority and warns against inferring clinical benefit from physiological changes. These strengths do not cancel reporting inconsistencies.

### 9. What are the weaknesses, limitations, or red flags?

- Retrospective registration, enrollment/denominator discrepancies, and the inconsistent printed SDNN interval impair auditability. These are unresolved reporting problems, not proof of misconduct or grounds to invent a corrected dataset.
- Small/uncertain analyzed samples, heterogeneous symptom-based inclusion, baseline alcohol-use imbalance, and incompletely characterized medication history limit precision and transfer.
- Numerous EEG bands/sites and physiological outcomes; within-model post hoc correction does not by itself settle the full analysis family's multiplicity. The methods and discussion describe the correction scope differently.
- No physiological–symptom association, mediation, causal pathway test, or out-of-sample biomarker performance. Even a real stimulation-induced signal shift need not be the therapeutic mechanism.
- Generic F3/F4 targeting, two principal measurement times, and no demonstrated durability. No basis for adolescent, cross-site, or device-independent extrapolation.
- Raw data are not currently available according to the article; release may require group authorization. We did not reproduce the analyses.

### 10. What challenges or open problems remain?

Reconcile randomized, completed, and outcome-specific analyzed counts; recover a dated protocol and analysis plan; clarify the interval and EEG interaction reporting. Then determine whether a reliable, desirable physiological target exists and whether it predicts treatment-specific benefit rather than context, sensation, or general arousal.

### 11. What future work naturally follows?

Request a corrected CONSORT flow and per-outcome denominators before quantitative reuse. A follow-up should prospectively register endpoints and multiplicity, report treatment-effect confidence intervals and blinding results, monitor medication/substance exposure, add durable clinical follow-up, and test prespecified within-person physiology–symptom links. Any proposed biomarker should face held-out validation before it controls dosing.

### 12. Why does this matter for cabbageland?

It exposes a common failure in adaptive-psychiatry reasoning: treating a measurable perturbation as an optimized patient outcome. Keep observation validity, causal target engagement, clinical benefit, and reporting integrity as separate gates. A CBT-plus-stimulation study needs an additional component/comparator logic; this tDCS-only trial establishes no psychotherapy synergy.

### 13. What ideas are steal-worthy?

Use three independent acceptance tests: reproducible signal measurement, treatment-specific movement in a prespecified desirable direction, and incremental clinical benefit. Add a provenance gate matching registry dates, flow counts, table denominators, and model samples before accepting any of the three. Remote positioning checks and device logs are practical implementation ideas; they are not efficacy evidence.

### 14. Final decision

**Preserve as a useful negative-primary and reporting-audit case.** Do not cite it as positive anxiety efficacy, a validated biomarker, or a ready-made effect size. Main-text and registry inspection support a narrower conclusion: the reported primary comparison does not establish active benefit, exploratory signal changes do not rescue it, and material reporting discrepancies need resolution.
