# Chronic modulation of human memory and anterior thalamic-hippocampal theta connectivity

## Basic info

* Title: Chronic modulation of human memory and anterior thalamic-hippocampal theta connectivity
* Authors: Maria B. Renke; Patrik Began; Michal Lech; Victoria S. Marks; Nicholas M. Gregg; Vladimir Sladky; Filip Mivalt; Zahra Nasiri; Eva Alden; Brian N. Lundstrom; Steven A. Messina; Benjamin H. Brinkmann; Kai J. Miller; Jamie J. Van Gompel; Vaclav Kremen; Gregory A. Worrell; Michal T. Kucewicz
* Year: 2026
* Venue / source: eBioMedicine; first publication December 12, 2026
* Link: https://doi.org/10.1016/j.ebiom.2026.106608
* Date surfaced: 2026-12-29
* Why selected in one sentence: Repeated home memory testing with chronic thalamic–hippocampal sensing makes the gap between a task-related network correlate and a validated adaptive memory treatment unusually concrete.

Access: full main article available through [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13889431/) and [Europe PMC XML](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13889431/fullTextXML). Cohort/stimulation design, task, coherence methods, statistical analysis, primary results, captions, and limitations inspected. Supplement files, figure images, raw data, and analysis code were not independently inspected or reproduced. This note distinguishes directly reported main-text results from proposed control-system extensions.

## Quick verdict

* Highly relevant

Preserve for chronic human sensing, repeated real-world cognitive testing, and task-conditioned network measurement. The clinical inference is substantially weaker: five participants, highly uneven exposure, an active comparator that changes more than frequency, and no prospective biomarker-driven stimulation. Most importantly, session-level theta coherence was not a significant standalone recall predictor, and testing occurred with stimulation off. This is a platform and biomarker-development paper, not a demonstrated closed-loop memory therapy.

## One-paragraph overview

Five people with bilateral drug-resistant mesial temporal lobe epilepsy received investigational implants recording bilateral anterior thalamic and hippocampal local field potentials while delivering anterior thalamic DBS. They repeatedly performed a delayed free-recall word task at home, with stimulation paused during the task. Across the reported 128 paired task sessions, left thalamic–hippocampal theta coherence differed between subsequently recalled and forgotten words in a timing-dependent way. Low-frequency chronic stimulation was associated with better session-average recall than high-frequency stimulation, but the main comparison is not a balanced crossover for most participants. Coherence–recall relationships depended on anatomy, task window, and stimulation condition; the data do not identify a general scalar target to maximize.

## Model definition

The fitted components are retrospective statistical models, not a neural decoder or stimulation controller.

### Inputs

- Bipolar anterior thalamic and hippocampal LFPs, recorded at 250–500 Hz; task timestamps, word recall outcomes, patient identity, and chronic stimulation condition.
- Theta coherence at 3–8 Hz, estimated with a multitaper sliding-window method after preprocessing. Task recordings avoid active-stimulation contamination by pausing DBS; low-frequency stimulation overlaps the band of interest.
- Subsequent-memory GEE: four session-averaged coherence values per channel pair, crossing recalled/forgotten words with pre-onset/at-onset windows. Predictors include memory outcome, window, stimulation condition, specified interactions, and patient fixed effects. **Recall labels are explanatory inputs to this analysis, not held-out prediction targets.**
- Behavioral LMMs: stimulation condition and, in channel-specific extensions, coherence and its interaction with stimulation; participant random intercepts.

### Outputs

Estimated coherence contrasts and interactions from four channel-pair GEEs; session-average numbers of words recalled and fitted stimulation/coherence associations from LMMs. There is no learned action, feedback policy, deployed threshold, or held-out per-word success prediction.

### Training objective (loss)

GEE fits estimating equations with exchangeable within-session working correlation and robust sandwich standard errors; this is not a classifier trained with cross-entropy. Behavioral LMMs use restricted maximum likelihood. The main text specifies these estimators but does not provide enough independently inspected implementation detail here to reproduce every fit. There is no prospective training/test split or controller cost to report.

### Architecture / parameterization

Four separate channel-pair GEE models use patient fixed effects after a patient random-intercept coherence model became singular. Session-level behavioral models include patient random intercepts but no random slopes because there are only five participants. Bonferroni correction is applied separately to two four-test interaction families; post hoc GEE contrasts use Holm correction. Session clustering does not account for residual correlation across different sessions of the same person.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How can human memory performance and candidate network biomarkers be tracked repeatedly over long periods, alongside chronic therapeutic stimulation rather than only during brief inpatient experiments? A second, harder question is whether those measurements support effective adaptive memory interventions; this study does not complete that step.

### 2. What is the method?

The Summit RC+S implant and BrainRISE platform stream LFPs and synchronize tablet-based memory tasks with remote supervision. Each list contains 12 words, followed by a 20-second arithmetic distractor and 30-second spoken recall. Chronic low-frequency ANT-DBS uses 2 or 7 Hz, 200-microsecond pulses, and 2–6 mA; high-frequency DBS uses 125–145 Hz, 100–200-microsecond pulses, 2–5 mA, and a duty cycle of one minute on/up to five minutes off. Frequencies are pooled within the two conditions. DBS is stopped immediately before testing and resumed afterward.

### 3. What is the method motivation?

ANT and hippocampus participate in memory-relevant circuitry, and theta interactions offer a plausible measurable state variable. Repeated at-home testing makes longitudinal validation possible. Pausing stimulation prevents artifacts, but deliberately changes the estimand from online stimulation effects to carry-over effects of prior chronic stimulation.

### 4. What data does it use?

Seven people consented; five were implanted. The main text reports 496 aggregate participant-weeks of LFP recording, follow-up up to 50 months, and 128 paired behavioral/LFP task sessions covering 1,920 word lists. These are repeated measurements from **five people**, not 128 independent participants. Clinical histories, medication regimens, and session contributions differ substantially. Two participants had clinically necessary medication changes; one had diazepam discontinued after implantation.

### 5. How is it evaluated?

Within-session subsequent-memory coherence contrasts, session-level recall comparisons between stimulation conditions, and coherence-by-condition associations. The protocol describes randomized block order, but realized data are highly unbalanced: the Discussion says only one participant had enough observations in both conditions for robust within-person testing. There is no sham/no-stimulation efficacy arm, pre-implant ambulatory memory baseline, external cohort, prospective decoder test, or adaptive-policy evaluation.

### 6. What are the main results?

- Left ANT–left hippocampus coherence shows an outcome-by-onset interaction: coefficient 0.73, p < 0.001. Successful encoding is associated with higher coherence before a word and lower coherence during presentation. The pre-onset contrast is weaker: its paired Wilcoxon check gives p = 0.055 despite a significant GEE contrast.
- Left–right ANT shows a different timing pattern, with an outcome-by-onset coefficient of −0.58, p = 0.005. A single “more theta coherence is better” rule is not supported.
- Low-frequency stimulation is associated with higher session-average recall than high-frequency stimulation: coefficient 0.473, p = 0.002. The outcome is average words recalled per list within a session, not a standardized effect size or a percent improvement.
- Theta coherence is **not** a significant standalone session-level recall predictor. A right ANT–right hippocampus onset-coherence-by-stimulation interaction is significant (coefficient −0.613, p = 0.001); corresponding interactions in other channel pairs are not. This is not a demonstrated common mediating mechanism.

### 7. What is actually novel?

The useful contribution is longitudinal human thalamic–hippocampal electrophysiology linked to repeated remote memory tasks and chronic stimulation conditions. The cohort's low-frequency behavioral advantage was reported previously by this group; this is not an independent efficacy replication. The added network analysis is hypothesis-generating rather than a finished control biomarker.

### 8. What are the strengths?

Rare chronic human intracranial access; paired behavioral and physiological measurements outside hospital; explicit task synchronization; artifact-conscious stimulation-off measurements; timing- and anatomy-specific rather than purely global features. The main text explicitly acknowledges failed standalone prediction and consequential dependence-model limitations.

### 9. What are the weaknesses, limitations, or red flags?

Five heterogeneous participants support narrow inference despite many observations. Patient identity covariates cannot remove residual within-person temporal dependence; GEE session clustering leaves that dependence unmodeled. Stimulation condition is entangled with time, duty cycle, dose, and clinical state. Stimulation-off delays were neither standardized nor reported. Medication, seizure burden, sleep, and mood were not jointly modeled. Coherence is undirected and can reflect shared drive; it does not identify a causal thalamus-to-hippocampus pathway. Fixed word timing also complicates interpretation of preparatory dynamics. No subjective memory-benefit endpoint was measured. Some broad Discussion language about adaptive therapy runs ahead of the actual evaluation.

### 10. What challenges or open problems remain?

Does the signal generalize to future sessions and new patients after accounting for task phase and clinical state? Is the apparent benefit reproducible in a balanced design, and attributable to frequency rather than the stimulation package? Can task-dependent coherence be measured reliably during ongoing stimulation? Does changing it cause better memory, rather than merely accompany successful encoding?

### 11. What future work naturally follows?

Preregister a balanced comparison with controlled dose/duty cycle, standardized washout or off-delay, and explicit period/order effects. Evaluate future-session and leave-patient-out prediction against patient/time/clinical-state baselines. Then compare biomarker-guided stimulation with matched open-loop or yoked stimulation, preserving seizure control and measuring meaningful cognitive outcomes. These are proposed experiments, not results of this paper.

### 12. Why does this matter for cabbageland?

It separates four things that neuromodulation papers often blur: a measurable state, a retrospective correlate, a manipulable target, and a clinically useful policy. The platform is a strong methods lead for repeated within-person intervention studies. The statistical and design limitations are equally useful baselines for avoiding decorative closed-loop claims.

### 13. What ideas are steal-worthy?

- Pair repeated short behavioral probes with implanted sensing instead of relying on a few clinic scales.
- Condition the biomarker on task phase and anatomy; consider a trajectory or contrast rather than a universal coherence setpoint.
- Keep observation, intervention identification, and policy evaluation as separate validation gates.
- Use the existing [FDTest note](../paper_notes/fdtest_local_memory_state_sufficiency.md) to sharpen questions about unobserved history—not as an already validated episodic-memory test. Use [cortex-wide control](../paper_notes/cortex_wide_perturbome_closed_loop_control.md) as an experimental identification/feedback benchmark, not as clinical transfer evidence.

### 14. Final decision

Keep as a highly relevant chronic-sensing and experimental-design reference, with provisional biomarker and therapeutic claims. Do not cite it as proof that theta coherence mediates memory enhancement, that low frequency alone explains the behavioral difference, or that closed-loop memory treatment has been demonstrated.
