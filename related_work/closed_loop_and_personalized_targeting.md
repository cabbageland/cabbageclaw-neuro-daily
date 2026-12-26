# Closed-loop and personalized targeting

## Current synthesis

The good neuromodulation papers are converging on a stricter standard than the field used to tolerate.

Add a **state-conditional propagation gate**: an anatomical pathway is not a permanently available input–response channel. The December 26, 2026 [neuromodulatory routing preserve](../paper_notes/neuromodulatory_gain_gates_cortical_routing.md) shows how gain timing and spatial support can change the influence of fixed edges inside a specified model. This motivates an interaction test, not a clinically validated target-selection rule.

For multisite designs, add an explicit **input-composition gate**: predict the simultaneous response from separately measured inputs before attributing wider recruitment to nonlinear synergy. This gate is upstream of useful state control and clinical benefit; passing it does not replace either.

Add an **end-to-end observation gate** as well: a sequential action rule does not establish causal sensing if preprocessing uses future samples or calibration depends on a retrospectively known event. In the [ECG-derived SKNA replay framework](../paper_notes/ecg_skna_event_detection_replay.md) (November 24, 2026 preserve), past-only trigger windows operate on an offline forward-backward-filtered envelope. The authors explicitly distinguish this from prospective real-time detection. Audit raw acquisition, filtering, calibration, trigger latency, and actuator artifacts together.

Also keep **event detection**, **state identification**, and **feedback benefit** separate. An imposed respiratory-event label is not ground truth for sympathetic discharge; triggers outside the event cannot automatically be called false positives. Before a detector guides treatment, validate its physiological meaning and false-alarm burden, then compare resource-matched closed-loop and fixed/yoked stimulation on an independent clinical or behavioral objective.

If a paper claims precision stimulation, it should specify:

1. **Target** — what circuit, tract, node, or state variable is being targeted?
2. **Readout** — what signal says the target is engaged or the patient state changed?
3. **Controller / selection logic** — how does the intervention decide where, when, or how to stimulate?
4. **Validation** — what evidence shows the stimulation changed the intended signal or circuit, not just a downstream clinical score?

## Readout-validity gate: reliability at the right timescale

The December 10, 2026 [infant-EEG reliability preserve](../paper_notes/infant_eeg_reliability_stability_nuisance.md) adds an upstream measurement gate. Spectral features have median within-session ICC 0.96 at both infant visits but cross-visit consistency ICC 0.42 over roughly six months. These are discovery-set feature medians, not clinical prediction scores. Repeatable signal-quality differences can also support person discriminability; the paper does not identify an artifact fraction or test stimulation.

Specify whether a readout represents a **stable trait**, a **changing state**, or an **intervention response**, and validate precision, nuisance specificity, and transport at the matching timescale. Real infant development makes low long-interval ICC ambiguous; it is not automatically a defect in a state marker. Pair this measurement gate with the existing [node-strength comparator for controllability](../paper_notes/controllability_strength_cognitive_specificity.md) and the [sham-controlled bipolar TBS clinical null](../paper_notes/bipolar_i_itbs_sham_null_trial.md): repeatable measurement, uniquely informative mechanism, target engagement, and clinical benefit are distinct claims. Their connection is a proposed evaluation framework, not a controller demonstrated by these papers.

## Comparator-validity gate: map replication is not target superiority

The December 16, 2026 [pgACC-versus-sgACC preserve](../paper_notes/pregenual_cingulate_connectivity_not_target_superiority.md) supports adding a network comparator, not replacing a treatment target. The prefrontal coupling pattern replicates across large resting datasets; the small uncorrected clinical association does not replicate in a second cohort. Clinical scores come from group-map connectivity sampled at individual stimulation coordinates, not individual-connectome prediction. Neither stronger coupling nor BOLD Granger directionality establishes intervention leverage. Compare candidate maps under matched seed reliability, preprocessing, anatomy, and electric-field exposure; then independently test target engagement and clinical benefit. A significant association for one map and a nonsignificant association for another is not a head-to-head statistical comparison. This evaluation gate is our synthesis, not a demonstrated controller.

## Resolution-validity gate: pathway agreement does not validate every edge

The December 17, 2026 [directed-bicommunity preserve](../paper_notes/directed_bicommunities_ccep_resolution_validation.md) adds a granularity gate. Inferred relative directionality agrees poorly with invasive CCEP measures at individual edges (Spearman |ρ| < .2), but better after pathway aggregation (|ρ| > .4 in the main-text summary). At K = 35, 14/35 bicommunities have significant preferred direction after Bonferroni correction. This supports a mesoscale representation, not edge-wise causal certainty or individual treatment selection. The MRI inputs are population summaries; the validation is a separate, clinically sampled epilepsy dataset.

Match the unit of validation to the unit of the proposed decision. Compare pathway summaries with anatomy-, distance-, size-, and sampling-matched aggregation baselines, not only shuffled edge assignments. Then separately estimate intervention gain and test patient benefit: a relative-direction graph lacks the absolute scaling and input map required by a controller. This gate and the proposed baselines are our synthesis; no therapeutic controller is demonstrated by the connectomics paper.

## Pattern from recent papers

### Stronger pattern

- Personalized target discovery tied to symptom-linked physiology.
- Explicit biomarker or state-estimation logic.
- Evidence of target engagement beyond anatomy.
- Closed-loop or adaptive rules that are actually implemented, not just proposed.
- Willingness to show what the controller is optimizing.
- Clear separation between **targeting** and **state tracking** as linked but distinct problems.
- Mechanism papers that identify directional parameter effects instead of reporting generic “modulation.”

### Weaker pattern

- “Network-guided” targeting that never demonstrates network engagement.
- “AI-guided” or “precision” branding with no real control logic.
- Small open-label studies with huge claims and no serious comparator.
- Reliance on average symptom change without state specificity or subgroup reasoning.
- Cross-treatment network stories that infer causality from retrospective convergence without direct perturbation evidence.

## Working judgment

Right now, invasive work is still ahead on mechanistic credibility because it can directly sense and perturb the relevant circuit. Noninvasive work is improving, especially when it uses online optimization or person-specific field/network modeling, but it still often lacks durable state readouts and sufficiently strong behavioral endpoints.

A useful distinction is emerging:

- **Targeting papers** tell you *where* you are probably stimulating.
- **Biomarker papers** tell you *what state variable may matter*.
- **Controller papers** tell you *how stimulation is adjusted online*.

The best future work will have all three. Most current papers have only one, occasionally two.

## Updated heuristic from recent papers

Prefer papers that make the following chain explicit:

**symptom or state -> biomarker/readout -> target selection -> stimulation -> measured circuit change -> clinical or behavioral effect**

And add one more filter:

**Can the paper tell you whether failure came from the wrong target, the wrong state variable, or the wrong control rule?**

If not, the paper is usually less useful than the title suggests.

## Recent examples informing this heuristic

- **Human multisite single-pulse study (2026-11-15 update):** [Sehgal and colleagues](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/#/paper_notes/multisite_direct_electrical_stimulation_human.md) show that most additional responsive channels are consistent with summed weak responses crossing a threshold. Nonlinear residuals have spatial and temporal structure, but richer anatomy-aware models scarcely improve held-out-participant magnitude prediction. Lower peak current at each site is not established lower total dose or better therapy. Compare with the [three-person depression-DBS composition study](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/#/paper_notes/combinatorial_multisite_stimulation_trd.md), without equating single-pulse voltage responses with train-induced band-power changes. The reusable baseline is additivity; the remaining tests are resource-matched state/behavioral control and clinical benefit.
- **OCD invasive mapping paper:** strong because it links symptom state, physiology, target search, and later implantation.
- **BNST-NAc depression DBS biomarker paper:** strong because it gives a candidate state variable and shows it changes with stimulation state.
- **Precision TMS modeling paper:** useful because it attacks the hidden assumption that a nominal cortical coordinate equals a stable network target across people.
- **Closed-loop tACS-fMRI paper:** useful because it makes the control objective explicit, even if the setup is still operationally heavy.
- **tFUS corticothalamic mechanism paper:** adjacent but valuable because it maps parameter regime to directional circuit effect.
- **TIS depression biomarker paper:** useful mainly because it separates deep-target rhetoric from response heterogeneity and asks whether baseline brain state predicts benefit.
- **iTBS plus fNIRS response-prediction paper:** useful because it shifts biomarker logic closer to perturbation-evoked target engagement rather than static baseline description.
- **Flexible ultrasound patch paper:** adjacent methods reminder that personalization and closed loop claims depend on physically credible field delivery, not just controller language.

## Implementation gate: latent geometry is not recurrent control

The [spinal autonomic-manifold paper](../paper_notes/spinal_manifold_autonomic_digital_twin.md), inspected November 13, 2026, adds a concrete gate between a state representation and a digital-twin claim. Its public FORCE example sets recurrent gain to zero and evaluates a direct nonlinear feature map on the training trial. This supports reconstruction, not the claim that the inspected implementation learned recurrent circuit interactions or an autonomous intervention-response model.

Keep four questions separate: **Does the representation describe state? Does the transition model predict held-out futures? Does an input-response model generalize to new stimulation? Does a deployed controller improve outcomes?** A circular embedding settles none of the later questions. Audit the active state equation, input availability, training-only preprocessing, comparator splits, and calibration labels before interpreting model architecture as mechanism. This is a targeted full-text/static-code judgment, not a numerical reproduction of the paper.

## State-conditional propagation gate: anatomy is not an effective input map

The [corticothalamic gain model](../paper_notes/neuromodulatory_gain_gates_cortical_routing.md), published December 23 and preserved December 26, 2026, separates sensory drive from gain modulation. Fixed long-range edges have little effect at low gain, greater effect at intermediate gain, and reduced long-timescale contrast when geometric propagation also becomes widespread. Spatially restricted gain can gate remote endpoint recruitment. These are in-model counterfactuals, not identified LC dynamics or patient-specific controllability. Most fast-edge comparisons use zero delay; stable-tonic localization and numerical gain thresholds are regime-specific.

For intervention work, compare geometry-only and long-range-augmented models across measured states and realistic delays, using both fast trajectories and slow summaries. Pair this with the [experimental cortex-wide perturbation/control ladder](../paper_notes/cortex_wide_perturbome_closed_loop_control.md) and the [confound-aware clinical EEG state-marker design](../paper_notes/cluster_free_eeg_topographies_pain_tracking.md): measured actuation, trustworthy observation, held-out response prediction, feedback benefit, and independent behavioral/clinical benefit remain separate gates. This connection is our synthesis; the cited papers do not demonstrate a combined controller.
