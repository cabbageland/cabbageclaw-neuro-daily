# Treatment of bipolar depression with theta-burst stimulation (TBS): results from a double-blind, randomized, sham-controlled clinical trial

## Basic info

* Title: Treatment of bipolar depression with theta-burst stimulation (TBS): results from a double-blind, randomized, sham-controlled clinical trial
* Authors: Diego Freitas Tavares; Karen Cabus; Doris Hupfeld Moreno; Valquíria Aparecida da Silva; Matthias S. Luethi; Leandro Valiengo; Izio Klein; Rafael Benatti; Lucas Borrione; Leonardo Afonso dos Santos; Kalenne Summer Moreira Vidal; André R. Brunoni; Ricardo Alberto Moreno
* Year: 2026
* Venue / source: Brazilian Journal of Psychiatry; accepted-article pre-proof, accepted November 18, 2026; primary index first-publication date December 3, 2026
* Link: https://doi.org/10.47626/1516-4446-2026-5095
* Date surfaced: 2026-12-04
* Why selected in one sentence: A bipolar-I-only sham-controlled trial supplies a useful negative clinical comparison while exposing why treatment labels, motor-threshold dosing, and scalp coordinates do not identify target engagement or failure mechanism.

Access: **publisher full text**, not an abstract-based preserve. The [40-page accepted-article PDF](https://www.bjp.org.br/export-pdf/3760/bjp-2026-oa-5095.pdf) was acquired; main Methods, Results, Discussion, Tables 1–2, and selected included per-protocol/safety supplementary material were inspected as extracted text. Figure images and analysis code were not audited. The current [NCT05501626 registry record](https://clinicaltrials.gov/study/NCT05501626) was checked through its public API; the registry's version history was not audited. This pre-proof is accepted for publication but not yet the final copyedited version.

## Quick verdict

* Useful

Keep as a negative clinical baseline, not a universal verdict on TBS for bipolar depression. Active adjunctive iTBS did not outperform sham on the primary outcome in 60 randomized adults, but this is neither an equivalence trial nor a test of individualized network targeting or accelerated dosing. The absence of target-engagement measurements, 20% attrition, limited reporting of the analysis implementation, and an inconsistent pulse total constrain what the null explains.

## One-paragraph overview

In a single-center outpatient trial, adults with treatment-resistant bipolar I depression without mixed features received active or sham left-DLPFC iTBS alongside stable pharmacotherapy. BeamF3 scalp localization and motor-threshold-scaled intensity were used over a six-week, 21-session schedule, with fewer sessions after week three. Both groups improved substantially; the randomized comparison did not show an incremental benefit from active stimulation. This tests a particular clinical package against its sham counterpart. It does not measure whether the intended network was engaged, whether that network was the right target, or whether any individual patient's cortical state changed in the hypothesized direction.

## Model definition

### Inputs

No trained treatment-response predictor, decoder, or online state estimator is used. Inferential inputs are treatment assignment, assessment time, participant identity, repeated symptom/function/quality-of-life scores, response/remission indicators, and adverse-event reports. There are no imaging-derived target features, measured cortical E-fields, EEG biomarkers, or closed-loop stimulation inputs.

### Outputs

Population-level group-by-time contrasts and confidence intervals for clinical scales; response/remission odds ratios; and group/session comparisons of adverse-event frequency. These are estimates of trial outcomes, not validated predictions for new patients or recommendations for stimulation settings.

### Training objective (loss)

The paper names linear mixed models fitted with R's lme4 and emmeans, plus logistic regression for response/remission and mixed logistic regression for adverse events. It does not specify the exact ML-versus-REML setting or a fully reproducible fitting/imputation/pooling configuration in the inspected main text; do not invent an implemented loss. Multiple imputation is described for missing longitudinal scores. Secondary continuous-outcome p-values use Bonferroni correction. There is no controller optimization or out-of-sample model-training objective.

### Architecture / parameterization

Continuous longitudinal outcomes use group, time, and their interaction as fixed effects and subject as a random effect. WHO quality of life uses repeated-measures ANOVA; response/remission uses logistic regression; adverse events use group and session fixed effects with a subject random effect. The authors define the ITT set as participants receiving at least one week of intervention, and PP as six-week completers. These analysis-set definitions and missing-data assumptions matter more here than any model branding.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Does adjunctive left-prefrontal iTBS improve treatment-resistant bipolar I depression beyond sham? Protocols effective in unipolar depression cannot simply be assumed to transfer to bipolar depression. Restricting enrollment to bipolar I without mixed features reduces one source of heterogeneity, but does not make the remaining patients mechanistically homogeneous.

### 2. What is the method?

Randomized 1:1 active–sham, parallel-group treatment over six weeks. Computer-generated block randomization and concealed allocation are described; participants, stimulation personnel, and raters were blinded. Active and sham butterfly coils were used. The active target was left DLPFC localized with BeamF3, not individualized MRI/connectivity guidance.

The schedule was five sessions/week for three weeks, then two/week for three weeks: 21 sessions. The manuscript specifies triplets at 50 Hz, two-second trains repeated every ten seconds, 570 seconds/session, **1,710 pulses/session at 120% resting motor threshold**. It also declares **37,800 total pulses**. These cannot both describe the stated 21-session course: 1,710 × 21 = 35,910. The current registry also lists 37,800; it does not resolve the per-session mismatch. Preserve the discrepancy rather than silently substituting an intended protocol.

### 3. What is the method motivation?

Test a shorter-session stimulation approach in a clinically difficult population while retaining a sham comparison and stable concomitant medication. The familiar left-prefrontal/excitatory rationale motivates treatment but is not itself tested mechanistically. Motor-threshold scaling does not establish a matched prefrontal E-field or a measured network dose.

### 4. What data does it use?

Sixty randomized adults aged 18–65 at the University of São Paulo; 30 per arm, 48 six-week completers (25 active, 23 sham). Participants had moderate/severe non-mixed bipolar I depression, at least two failed appropriate medication trials during the current episode, and stable medication doses for at least four weeks. Mean age was about 38 years; 73% were women. Enrollment ran July 2022–December 2024 according to the paper. This is not adolescent, bipolar-II, mixed-episode, or medication-free evidence.

### 5. How is it evaluated?

Primary endpoint: active–sham difference in HDRS-17 change from baseline to week six. Assessments occurred weekly through week three and at week six. Secondary measures included MADRS, response/remission, anxiety, mania, functioning, rhythms, quality of life, adverse events, and end-of-treatment allocation guesses. Both reported ITT and PP analyses were examined; there is no held-out prediction or target-engagement endpoint.

### 6. What are the main results?

- Table 1 reports an HDRS-17 least-squares mean difference of **1.65 points, 95% CI −1.61 to 4.91; p=0.322**. Active stimulation was not superior. The interval crosses zero; no equivalence margin was tested.
- Observed week-six HDRS-17 means were **10.56 active versus 9.43 sham**, from approximately 23 at baseline in both arms. These are descriptive observed values, not the adjusted longitudinal contrast above.
- HDRS-17 response was **16/25 (64.0%) active versus 17/23 (73.9%) sham**, p=0.461; remission was **9/25 (36.0%) versus 9/23 (39.1%)**, p=0.823. Although Table 2 is labeled ITT, these displayed percentages use observed week-six denominators, not all 30 randomized participants per arm.
- No secondary superiority was established. A nominal anxiety difference did not survive Bonferroni correction (raw p=0.012; adjusted p=0.084).
- Active stimulation produced more headache/scalp pain. No treatment-emergent manic switch was reported over six weeks. Sixty participants and short observation cannot establish rare-event or long-term safety.

### 7. What is actually novel?

The authors position this as the first sham-controlled TBS trial restricted to bipolar I depression. Its useful addition is population-specific randomized clinical evidence, not a new pulse waveform, control strategy, biomarker, or demonstrated circuit mechanism. This note does not independently certify the priority claim.

### 8. What are the strengths?

A real sham counterfactual; explicit treatment-resistance criteria; stable background dosing; clinically relevant outcomes; and reporting of negative primary and corrected secondary results. The separation from mixed features and bipolar II makes the tested population clearer. Endpoint allocation guesses did not show a detectable association with assignment, although that is weaker than proving successful blinding.

### 9. What are the weaknesses, limitations, or red flags?

- **Not equivalence:** A nonsignificant superiority test does not establish zero benefit, nor reject all schedules/targets in bipolar depression.
- **Unmeasured mechanism:** No connectivity, electrophysiology, or E-field verification separates target failure, inadequate engagement, dose/schedule mismatch, and genuine therapeutic inefficacy. Different targeting might help is a hypothesis, not a rescue demonstrated here.
- **Attrition and estimand clarity:** Twelve of 60 participants did not complete treatment. Missing-data modeling cannot eliminate informative-dropout bias; displayed binary endpoints use completer denominators despite an ITT table label.
- **Reporting reproducibility:** The pulse-count mismatch needs author clarification. Exact imputation/pooling and fitting choices were not independently reproduced.
- **Registration timing:** The current registry gives an actual start date of July 10, 2022, first submission August 11, and first public posting August 15. First submission therefore followed enrollment onset. The registered six-week Hamilton outcome agrees broadly with the paper, but this is not clean prospective registration; version history was not audited.
- **Scope:** Single site, heterogeneous concomitant drugs, no post-treatment follow-up, and no validated responder stratification. High sham improvement does not make active stimulation effective or establish why the contrast was null.

### 10. What challenges or open problems remain?

Distinguish reproducible physical dose from intended dose; measure target engagement separately from symptom change; and determine whether a defined bipolar subgroup benefits from a particular target/timing policy. Medication–plasticity interactions and sustained benefit remain unresolved. None can be identified from within-arm improvement alone.

### 11. What future work naturally follows?

First reconcile the delivered pulse count and publish analysis details. Then test individualized targeting or altered schedules with an informative sham/active comparator, prespecified clinical effect sizes, explicit missing-data sensitivity analyses, and follow-up. If claiming improved targeting, measure the perturbational response; if claiming a biomarker-defined subgroup, validate it prospectively rather than mining this small null trial.

### 12. Why does this matter for cabbageland?

It makes the clinical counterfactual non-negotiable while leaving mechanism honest. Network models and adaptive stimulation are valuable only if they add measurable engagement, better decisions, or benefit beyond sensible baselines. A standard scalp target is not a circuit assay, and a future personalized controller should not inherit efficacy from the word TBS.

### 13. What ideas are steal-worthy?

Keep four separate records: intended waveform, delivered physical/network dose, target-engagement response, and clinical outcome. Audit arithmetic and registry timing before building a mechanistic story. Pair a targeting trial with strength-matched/network-informed baselines where appropriate, and compare adaptive dosing with a fair fixed-dose policy before crediting feedback itself. These are proposed design improvements, not findings established by this trial.

### 14. Final decision

Preserve as a **useful negative clinical baseline**. Cite for absence of demonstrated superiority under the tested adjunctive BeamF3-targeted schedule in non-mixed, treatment-resistant bipolar I depression. Do not cite it as evidence of equivalence, verified circuit nonresponse, universal bipolar-TBS inefficacy, or proven benefit from an untested personalized alternative.
