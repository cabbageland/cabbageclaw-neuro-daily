# Combined effects of concurrent motor imagery and high-frequency repetitive transcranial magnetic stimulation on human motor performance and corticospinal excitability

## Basic info

* Title: Combined effects of concurrent motor imagery and high-frequency repetitive transcranial magnetic stimulation on human motor performance and corticospinal excitability
* Authors: Miyabi Toriyama; Miki Kaneshige; Amiri Matsumoto; Rieko Aruga; Nan Liang
* Year: 2026
* Venue / source: Frontiers in Psychology, volume 17, article 1931984; article XML publication date November 11, 2026
* Link: https://doi.org/10.3389/fpsyg.2026.1931984
* Date surfaced: 2026-12-01
* Why selected in one sentence: A four-condition human perturbation study separates a normalized physiological response from behavioral benefit and exposes the missing contrast in claims that behavioral engagement enhances stimulation.

Access: [PMC main full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13796173/) and Europe PMC XML. Inspected the main methods, results, discussion, limitations, Table 1, and relevant figure captions; original figure images, supplementary files, raw recordings, and analysis code were not independently audited. The article XML gives November 11 as publication date, whereas the Europe PMC discovery record gives November 26 as first publication; this is newly preserved here, not claimed to be a December paper.

## Quick verdict

* Useful

Preserve as a combination-design and biomarker-interpretation caution, not evidence of better rehabilitation. In 14 healthy adults, concurrent motor imagery and 5-Hz rTMS changed a task-to-rest MEP measure relative to control and imagery alone, but not relative to rTMS alone; motor behavior did not measurably improve. The four conditions are valuable, but incomplete counterbalancing, a small sample, and the lack of a demonstrated combination-specific interaction prevent a strong synergy claim.

## One-paragraph overview

Participants completed rest, kinesthetic motor imagery of keypad typing, left-M1 rTMS, and concurrent imagery plus rTMS. Before and after each three-minute procedure, the investigators measured actual and imagined typing performance and TMS-evoked muscle responses at rest, during imagery, and during movement. Raw MEP amplitude showed no significant Time × Intervention interaction, but changes in movement-related FDI MEPs normalized to contemporaneous rest differed across procedures. During combined stimulation, the fraction of pulses producing a detectable MEP also fell from the first to second half. These observations motivate state-sensitive stimulation experiments; they do not establish behavioral improvement, circuit-specific inhibition, or superiority of the combination over stimulation alone.

## Model definition

### Inputs

There is no learned decoder, online state estimator, or adaptive stimulation policy. Statistical analyses use participant identity, intervention, pre/post time, assessment task, raw peak-to-peak MEP amplitude and latency, behavior, and EMG. The derived task response is `100 × mean task MEP / mean resting MEP`, with resting responses averaged from the beginning and end of the corresponding assessment. The analyzed change is post minus pre in these percentage-of-rest units.

### Outputs

Fixed-effect tests and condition contrasts, normalized MEP changes, behavioral changes, and the proportion of valid rTMS pulses eliciting MEPs above 50 microvolts. These are group-level experimental readouts, not patient-response predictions or stimulation prescriptions.

### Training objective (loss)

No predictive model is trained. The paper reports linear mixed-effects inference, repeated-measures ANOVA or Friedman tests, and paired follow-ups as appropriate; pairwise comparisons after omnibus tests use Benjamini–Hochberg correction. It does not specify an explicit fitting loss, ML versus REML choice, or complete covariance parameterization. Those details should not be invented. MEP persistence is tested early versus late separately within each rTMS protocol using Wilcoxon signed-rank tests.

### Architecture / parameterization

For raw MEP amplitude and behavioral endpoints, the mixed model includes Time, Intervention, their interaction, and Participant as a random effect. Latency uses Time and Task. Normalized MEP changes are compared across the four interventions separately by assessment task. Stimulation is fixed open-loop: a left-M1 FDI motor hotspot, 5 Hz, 90% resting motor threshold, 600 pulses in 60 ten-pulse trains with one-second inter-train intervals, over three minutes. A behavioral instruction changes the experimental state; measured neural feedback does not control pulse delivery.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Does applying high-frequency rTMS while a person imagines movement change motor output or corticospinal physiology beyond either ingredient alone? This is a concrete test of the assumption that two individually plausible interventions necessarily reinforce each other.

### 2. What is the method?

A within-person, four-condition study over two days, with at least seven days between days. Each day places either control or imagery first and either rTMS or combined imagery/rTMS second; the pairing is randomized, but all four conditions are not fully counterbalanced. Motor-hotspot stimulation and surface EMG from the right first dorsal interosseous (FDI) and extensor carpi radialis (ECR) supply a peripheral response assay. Single-pulse tests target an approximately 0.5-mV resting FDI response.

### 3. What is the method motivation?

Imagery engages motor planning without overt execution, while TMS perturbs the corticospinal system. Concurrent delivery could therefore change the response to stimulation. Importantly, that hypothesis does not dictate that a larger MEP is better, or that a physiological change must improve performance.

### 4. What data does it use?

Fourteen right-handed healthy volunteers, four male and ten female, mean age 27 ± 7 years; all completed the study. Outcomes include 140-character typing time and error rate, imagined movement duration and vividness, EMG, MEP amplitude/latency, and pulse-level response occurrence during rTMS. There are no patients, symptom outcomes, developmental cohorts, imaging-derived networks, or long-term functional endpoints.

### 5. How is it evaluated?

Within-person pre/post changes across the four procedures. Neurophysiology is designated primary and behavior secondary. Assessments take place within 20 minutes before and after each intervention, with at least ten MEPs per assessment condition. For stimulation-phase analysis, pulses 1–300 are compared with 301–600 after excluding background-EMG trials. This is short-horizon perturbation evidence, not a treatment trial or out-of-sample prediction study.

### 6. What are the main results?

- **No demonstrated behavioral advantage:** Time × Intervention tests are nonsignificant for typing time (`p = 0.783`), error rate (`p = 0.760`), imagined movement duration (`p = 0.734`), and imagery vividness (`p = 0.631`). With this sample and no equivalence analysis, these nulls do not establish absence of all effects.
- **Raw versus normalized physiology diverge:** Raw MEP amplitudes have no significant Time × Intervention interaction in either muscle across the reported assessment states. The normalized FDI change during actual movement differs across the four procedures (Friedman chi-square 9.60, `p = 0.022`); the combined condition is lower than control and imagery alone (both adjusted `p = 0.026`). It does **not** differ significantly from rTMS alone, as the discussion explicitly acknowledges. The corresponding ECR contrast is nonsignificant.
- **Within-session occurrence:** FDI MEP persistence decreases early-to-late during combined imagery/rTMS (`p = 0.042`) but not rTMS alone (`p = 0.634`). A significant change in one condition and nonsignificance in another is not itself a significant between-protocol difference.
- There is no established clinical effect magnitude. The reported significance tests should not be converted into a treatment-response estimate or an assertion of meaningful behavioral improvement.

### 7. What is actually novel?

The authors position simultaneous high-frequency M1 stimulation during imagery as the extension beyond earlier low-frequency and sequential-pairing work. The useful contribution is the joint behavioral and state-dependent physiological assessment, not a new controller or proven rehabilitation mechanism. Priority relative to all predecessor studies was not independently audited.

### 8. What are the strengths?

Both constituent procedures and a resting control are included. Participant-level repeated measures, agonist/synergist muscles, raw and normalized responses, and measurements during stimulation create several opportunities to distinguish a broad excitability story from a restricted effect. The main text is appropriately explicit that the experiment is not a therapeutic intervention and that behavior did not improve.

### 9. What are the weaknesses, limitations, or red flags?

- **Combination specificity is unproven:** The combination does not outperform rTMS alone on the highlighted normalized contrast. Calling imagery necessary to “unlock” stimulation goes beyond that result. The persistence analysis likewise does not report the crucial protocol-by-time contrast.
- **Order is structurally constrained:** Stimulation conditions always follow nonstimulation conditions within a day. Randomized pairings and nonsignificant baseline tests cannot eliminate fatigue, practice, carryover, or time effects. There is no sham-rTMS control for sound and scalp/peripheral sensation.
- **Measurement is not mechanism:** The effect depends on a task/rest normalization while raw-amplitude interactions are nonsignificant. Resting MEPs did not significantly change, but noisy denominator estimates can still affect ratios; that is a sensitivity-analysis question, not proof of an artifact. MEPs reflect a corticospinal pathway, not a direct assay of cortical inhibition alone.
- **Limited precision and endpoint breadth:** Fourteen participants and roughly ten MEPs per assessment condition leave substantial uncertainty. Pairwise correction does not make the many outcomes, muscles, and derived measures one prespecified global confirmatory test. A confidence interval on the combination-specific contrast would be more informative than selected p-values.
- **No network or benefit validation:** Basal-ganglia, cerebellar, interhemispheric, and inhibitory-circuit explanations remain proposed. There is no paired-pulse inhibition assay or imaging confirmation. A healthy-participant performance ceiling was suggested, not measured. No patient/site generalization, response stratification, durable plasticity, or multi-session gain is shown.

### 10. What challenges or open problems remain?

Whether concurrent engagement adds anything to rTMS alone; whether the normalized effect survives better sampling and alternative statistical treatment of resting responses; and whether any physiological change predicts useful learning rather than simply a different output state. Coil positioning uses a motor hotspot without neuronavigation, and altered sensation or spinal contributions remain potential explanations.

### 11. What future work naturally follows?

Use a fully counterbalanced, sham-controlled factorial design and preregister the additivity contrast `Delta(combined) - Delta(rTMS) - Delta(imagery) + Delta(control)`. Report its magnitude and interval, rather than inferring interaction from two separate significance decisions. Collect sufficient raw MEPs to model task and rest jointly, test dose and timing, and distinguish simultaneous from sequential pairing. Add independent cortical/spinal assays and learning retention; only then test transport to a clinical rehabilitation population. A closed-loop successor would also need a validated state estimator and explicit feedback rule, neither present here.

### 12. Why does this matter for cabbageland?

It improves reasoning about state-dependent neuromodulation and hybrid intervention stacks. The transferable lesson for CBT plus stimulation, hypnosis plus ketamine, or other interventional-psychiatry combinations is experimental design—not evidence that these different treatments share a mechanism or response. Measure whether the second component adds benefit, identify the state it changes, and independently validate the desired outcome. “More modulation” is not synonymous with “better treatment.”

### 13. What ideas are steal-worthy?

Separate three claims in every hybrid-intervention protocol: ingredient-specific physiological effects, a true combination interaction, and functional benefit. Keep raw signals alongside normalized biomarkers. Analyze stimulus-response occurrence during delivery as well as before/after summaries, but test protocol differences directly. Budget observation reliability before introducing an adaptive controller, and include rest/sham and constituent-only baselines rather than comparing a complicated package only with nothing.

### 14. Final decision

**Preserve as Useful, chiefly for design and interpretation.** The main full-text evidence supports a limited normalized physiological contrast without demonstrated behavioral improvement or superiority over rTMS alone. It does not earn a causal circuit-inhibition, network-reorganization, closed-loop-control, or therapeutic-synergy label. Use it to sharpen the next experiment, not advertise the combination.
