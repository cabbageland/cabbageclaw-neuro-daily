# Ketamine-Augmented Hypnotherapy

## Basic info

* Title: Ketamine-Augmented Hypnotherapy
* Authors: Dirk Revenstorf, Joost Mertens, Martin Schipplick
* Year: 2026
* Venue / source: Brain Sciences 16(11), 1166; published October 27, 2026
* Link: https://doi.org/10.3390/brainsci16111166
* Date surfaced: 2026-12-02
* Why selected in one sentence: It describes a concrete hypnosis–ketamine treatment sequence while exposing how little an uncontrolled treatment package can identify about its active ingredients.

Access: accessible [publisher main full text](https://www.mdpi.com/2076-3425/16/11/1166), with focused inspection of protocol, preliminary-data methods/results, discussion/conclusions, and ethics/data statements. Background mechanism discussion was selectively inspected. Figure images, underlying data, cited studies, and the separate ongoing case report were not independently audited.

## Quick verdict

* Useful

Preserve as a protocol and component-identification caution, not evidence that hypnosis augments ketamine's antidepressant effect. The 89 treated patients are not an 89-person controlled efficacy sample: paired depression scores are reported for only 20, with no comparator. The theoretical account of altered states is a rationale to test, not a neural mechanism measured in these patients.

## One-paragraph overview

The paper combines a narrative account of hypnosis and ketamine with retrospective clinical experience from a private hypnosis practice. The package includes preparation, a single hypnotherapeutically guided intravenous ketamine session, integration within three days, and concurrent psychotherapy. Sixty-five of 89 treated patients completed a mystical-experience questionnaire; 20 had depression scores before and within a week after treatment. A nominal pre–post depression-score result and mixed subjective reports establish neither efficacy over a comparator nor the contribution of hypnosis. The useful contribution is enough procedural detail to formulate a dismantling trial: change the hypnotic component while holding drug exposure, attention, setting, and follow-up support comparable.

## Model definition

There is no trained predictor, decoder, neural state estimator, or control policy. The paper offers a conceptual treatment model and descriptive/paired statistical analyses; these should not be relabeled computational psychiatry.

### Inputs

Clinical history, problems and resources discussed during preparation, patient preferences, concurrent psychotherapy, and a planned single intravenous racemic-ketamine dose of 0.5 mg/kg. Clinicians also observe cardiovascular parameters and the patient's experience. Analytical inputs include MEQ responses, paired PHQ-9 scores, and an online survey about immediate and later effects.

### Outputs

Clinician-selected hypnotic content and an individually adjusted infusion profile; descriptive experiential reports and pre–post depression-score comparisons. These are human clinical decisions and study summaries, not outputs of a fitted treatment-selection model.

### Training objective (loss)

None. Paired t-tests assess score change in the available PHQ-9 sample and its clinically depressed subgroup. No learned response objective, prospectively optimized policy, or validated mediation model is reported. A treatment intention to increase psychological flexibility is not a specified or fitted loss function.

### Architecture / parameterization

A human-delivered preparation → guided infusion → integration sequence, embedded in ongoing psychotherapy. The described 90-minute session includes a 40-minute infusion; integration occurs within three days. Hypnotic elements include resource activation, metaphor, perspective shifting, and work with biographical/conflicting material. The clinician may tailor infusion timing as well as psychological content, so drug exposure and guidance are not experimentally separated. There is no formal observation model or closed-loop control law.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How to use a ketamine-induced altered state as a context for psychotherapeutic change, rather than treating the subjective experience solely as a side effect. The empirical question that remains unresolved is whether the specified hypnotherapy adds benefit beyond ketamine and a comparable therapeutic setting.

### 2. What is the method?

Narrative synthesis plus retrospective, uncontrolled routine-care observations. Patients receive hypnotherapeutic preparation, a guided infusion, and integration. An anesthesiologist monitors ECG and repeated blood-pressure measurements; infusion details can be adjusted in consultation with the therapist. MEQ, PHQ-9, and subjective surveys describe experience and change. The article is not a randomized trial, and its monitoring description is not independently validated as an implementation protocol here.

### 3. What is the method motivation?

The proposed complementarity is that ketamine temporarily loosens habitual self-related processing while hypnotic language, imagery, and integration help direct subsequent change. That is a plausible design hypothesis. Phenomenological resemblance between hypnosis and drug-induced states does not establish shared circuit mechanisms, enhanced learning, or a synergistic treatment interaction.

### 4. What data does it use?

Clinical experience in 89 self-selected patients seeking ketamine treatment at a private practice in Tübingen, Germany. Presentations include depression, generalized anxiety, existential crises, and cancer-related contexts. All patients were receiving concurrent psychodynamic or cognitive-behavioral psychotherapy. The article reports MEQ data from 65 patients and paired PHQ-9 scores from 20, including a clinically depressed subgroup of 14. Statements about effects were solicited from the first 20 patients; do not assume all reported subsets form one fully linked dataset. No EEG, imaging, molecular plasticity assay, or neural target-engagement measure is reported for this sample.

### 5. How is it evaluated?

The PHQ-9 is collected before and within one week after the session. Paired t-tests compare scores in the 20 available cases and in the subgroup of 14. MEQ ratings and subjective immediate/later effects are descriptive. There is no ketamine-only, hypnosis-only, attention-matched, or waitlist comparator, no blinded assessment, and no held-out response prediction. The later subjective reports do not establish a standardized long-term depression endpoint.

### 6. What are the main results?

- Paired PHQ-9 analysis in 20 patients: `t(19) = 2.11, p = 0.048`.
- Clinically depressed subgroup, 14 patients: `t(13) = 1.86, p = 0.09`.
- Among the 20 patients asked about later effects, 12 reported positive changes, six no change, and two negative changes. This is not a remission rate or a systematic adverse-event incidence estimate.
- MEQ descriptions emphasize altered time/space experience and generally calming or psychedelic experiences. No analysis establishes that these experiences cause symptom improvement.
- Negative reports include panic, symptom worsening, loss of control, and prolonged nightmares. These matter despite the generally positive narrative.

Absolute mean PHQ-9 change, its confidence interval, and a clinical response threshold were not extracted from figure images. The inspected results text's p-values alone do not establish the magnitude or clinical importance of improvement. Nonsignificance in 14 patients is neither evidence of no benefit nor proof that low power is the only explanation.

### 7. What is actually novel?

The useful specificity is the worked description of hypnosis during ketamine exposure, with preparation and integration, rather than generic encouragement to combine drugs and psychotherapy. Ketamine-assisted psychotherapy and hypnosis are not new inventions. The article cites an earlier 2025 KAHT report; this note does not establish that the 89-patient experience is a new independent cohort or a first demonstration.

### 8. What are the strengths?

Concrete sequencing and content make a future comparison more reproducible than an undefined “supportive setting.” The text distinguishes several outcome subsets, acknowledges missing comparison conditions, includes negative experiences, and explicitly calls for randomized studies. Routine-care observations generate implementation questions, though not controlled efficacy estimates. Ethics review was waived for retrospective anonymized routine-care analysis; informed consent is reported, and patient data are available only by request because of privacy restrictions.

### 9. What are the weaknesses, limitations, or red flags?

- **Causal identification:** Medication effects, expectation, clinician contact, spontaneous change, regression to the mean, and ongoing therapy are inseparable. A within-group p-value is not an augmentation effect.
- **Selective measurement:** Only 20 of 89 patients have the reported paired depression outcome. Reasons for availability and comparability with the remaining patients are not adequately resolved by the inspected reporting; bias could go either way.
- **Heterogeneity:** Broad diagnoses and concurrent therapy orientations are not handled through adequately powered stratification or a validated treatment-selection model. Transdiagnostic applicability is a hypothesis, not demonstrated efficacy across diagnoses.
- **Mechanism:** DMN changes, entropy, plasticity, reconsolidation, and psychological flexibility belong to the explanatory account; they were not measured as causal mediators in this cohort. MEQ scores are not substitutes for these constructs.
- **Intervention definition:** Both psychological content and infusion profile vary. Without fidelity/exposure measures, a successful replication would still have difficulty identifying which part mattered.
- **Outcome/safety reporting:** Short-term symptom scores and loosely timed later impressions cannot establish durability. Two negative-change reports are not the full safety denominator. Practitioner-delivered, unblinded private-care observations invite selection and allegiance effects.
- **Novelty and access:** Earlier KAHT work is cited, raw patient data are not public, and the separate ongoing two-year case cannot strengthen the causal identification of this series.

### 10. What challenges or open problems remain?

Identify incremental benefit, distinguish transient experience from lasting functional change, and measure harms and nonresponse prospectively. Determine whether hypnotic responsiveness, baseline symptoms, expectations, or drug exposure predict benefit using adequate samples and out-of-sample validation. Establish which preparation and integration components are necessary before treating the entire package as one indivisible mechanism.

### 11. What future work naturally follows?

Start with ketamine plus hypnosis versus ketamine plus credible attention-matched support, balancing preparation, integration, drug exposure, concurrent therapy, and assessment schedules. This estimates an add-on effect under ketamine; to claim synergy, use a factorial drug-by-hypnosis design and test the interaction directly. Because drug masking is difficult, measure expectations and masking credibility rather than assume them away. Preregister a clinical primary endpoint, follow-up duration, missing-data strategy, fidelity checks, and systematic adverse-event capture. Add time-resolved neural/behavioral measurements only with explicit, falsifiable mediator hypotheses.

### 12. Why does this matter for cabbageland?

It directly addresses the standing interest in hypnosis, state change, and psychotherapy combined with interventional psychiatry. Its main value is defining the gap between an interesting intervention sequence and an identified causal contribution. For CBT-plus-stimulation or other hybrid stacks, the same discipline applies: name the added component, hold the rest comparable, and test an outcome independently of the intermediate experience.

### 13. What ideas are steal-worthy?

- Represent a hybrid intervention as timed components with observable fidelity and exposure, not a single treatment label.
- Separate acute experience, hypothesized learning/plasticity, and clinical outcome into distinct variables.
- Use active neighboring controls in targeting studies as a design analogy for credible matched-contact controls in psychotherapy augmentation; do not infer shared biology.
- Report the denominator at every step: treated, questionnaire-complete, paired-outcome-complete, and followed longitudinally.
- Treat personalization as a testable policy question only after defining what the clinician observes and changes. Flexible delivery alone is not validated adaptive control.

### 14. Final decision

**Preserve as a useful critical protocol/design reference; do not cite as proof of hypnosis-specific efficacy or neural mechanism.** The primary main text is accessible and the core protocol, numerical reporting, discussion, and limitations were inspected. The preservation confidence concerns the methodological lesson, not the therapeutic claim. A controlled incremental-effect test remains the next evidence-bearing move.
