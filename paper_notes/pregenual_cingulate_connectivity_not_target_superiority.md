# The Overlooked Pregenual Cingulate: Stronger Prefrontal Connectivity and Implications for TMS Targeting in Depression

## Basic info

* Title: The Overlooked Pregenual Cingulate: Stronger Prefrontal Connectivity and Implications for TMS Targeting in Depression
* Authors: Na Zhao; Zhiyuan Tao; Yanbing Zheng; Feng Chen; Yu-Feng Zang; Zhenxiang Zang
* Year: 2026
* Venue / source: Research Square preprint, version 1 posted December 8, 2026; released in PMC December 16; not peer reviewed
* Link: https://doi.org/10.21203/rs.3.rs-11736537/v1
* Date surfaced: 2026-12-16
* Why selected in one sentence: It provides a replicated pgACC-versus-sgACC connectivity comparator while exposing the gap between stronger network coupling and a clinically better stimulation target.

## Quick verdict

* Useful

Preserve for baseline choice and the separation of network organization from treatment prediction. The large-sample connectivity comparison is more convincing than the small, uncorrected clinical association, which does not replicate in the second cohort. This is not evidence that pgACC-guided TMS outperforms sgACC-guided TMS or that BOLD Granger coefficients identify a causal neural pathway.

## One-paragraph overview

The authors compare resting-state coupling of equal-radius pregenual and subgenual anterior cingulate seeds with prefrontal cortex in REST-meta-MDD and an independent HCP sample. The pgACC has stronger, broader prefrontal connectivity across patients and healthy people. First-order Granger analyses in short-TR HCP data show a similar difference in directed temporal predictability, but volume-averaging downsampling attenuates it. The clinical extension samples group-level connectivity maps at previously used individualized TMS coordinates: pgACC scores correlate with improvement in one small cohort, not the second. The useful result is a candidate network comparator; the therapeutic selection rule remains unvalidated.

## Model definition

### Inputs

Resting BOLD time series; 5-mm spherical seeds at MNI pgACC (0, 42, 6) and sgACC (0, 16, −10); prefrontal time series; diagnostic group and demographic/motion/site covariates. REST-meta-MDD seed time series are voxel-overlap-weighted averages of Zalesky parcels; HCP uses direct seed voxels. Clinical analyses use group-derived FC at each person's stimulation coordinate plus symptom improvement, not that person's own FC map.

### Outputs

Pearson FC/Fisher-z maps; first-order Granger signed-path coefficients; paired seed contrasts; adjusted diagnostic Group × Seed contrasts; and exploratory FC–outcome correlations. There is no prospective response probability, learned stimulation policy, individualized electric-field solution, or validated target recommendation.

### Training objective (loss)

FC is an analytic correlation statistic, not a trained predictor. The GCA analysis estimates order-1 temporal relationships using a cited signed-path-coefficient method; the manuscript does not specify an explicit fitting loss or regularizer. Diagnostic contrasts regress each participant's pgACC-minus-sgACC FC on group with covariates. Clinical analysis is Pearson correlation, with no train/test clinical prediction objective or held-out performance evaluation. Do not invent a decoder or control loss.

### Architecture / parameterization

Seed-based correlation mapping, first-order Granger analysis, paired statistical maps, covariate-adjusted linear group comparisons, and univariate clinical correlations. Temporal comparisons use native 720-ms HCP data and volume-averaged effective TRs of 1440 and 2160 ms. This is not perturbational system identification or a closed-loop controller.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Whether the usual DLPFC–sgACC framing overlooks a pregenual cingulate node with stronger measurable prefrontal coupling, and whether that distinction helps explain stimulation outcomes. Those are separate network-description and clinical-utility questions.

### 2. What is the method?

Compare matched 5-mm midline seeds across datasets, repeat FC analyses with and without global signal regression (GSR), examine short-TR Granger coefficients and downsampling sensitivity, and quantify medial-to-lateral prefrontal gradients. Then relate group-map FC at published treatment coordinates to clinical improvement in two pre-existing rTMS cohorts. Anatomically defined DLPFC/mPFC ROIs support a diagnostic interaction analysis independent of its statistical results.

### 3. What is the method motivation?

The cited anatomical literature suggests that pgACC/area 32 may participate in routes linking lateral prefrontal and subgenual regions. A direct seed comparison tests a useful alternative to an sgACC-only map. Anatomy motivates the hypothesis; it does not turn resting BOLD relationships into demonstrated mediation of treatment.

### 4. What data does it use?

- REST-meta-MDD: 848 patients and 794 healthy controls across 17 sites.
- HCP: 110 healthy adults aged 22–35; resting fMRI at TR = 720 ms.
- Clinical Cohort I: 26 people completing sgACC-FC-guided high-dose accelerated rTMS; HAMD-17, MADRS, and BSI-CV outcomes.
- Clinical Cohort II: 27 left-sided PET-guided or standard-rTMS coordinates, of which 22 mapped to valid atlas parcels. Supplement Figure S2 reports n = 21 for the sgACC contrast after one Cook's-distance exclusion, versus 22 for pgACC and the difference score.

This integrates resting imaging with treatment coordinates and symptoms; it does not jointly model physiology, individual electric fields, and clinical state.

### 5. How is it evaluated?

Within-person pgACC-versus-sgACC comparisons; independent HCP replication; corrected spatial maps and descriptive top-ranked thresholds; GSR sensitivity; diagnostic interaction models adjusted for age, sex, motion, and site; and temporal-averaging sensitivity. Clinical correlations are exploratory, uncorrected, and analyzed by seed/outcome/cohort. Observations with Cook's distance > 1 are excluded per contrast. No prospective target randomization, held-out patient prediction, or matched perturbational engagement test is performed here.

### 6. What are the main results?

- **Network organization:** pgACC coupling is stronger and more extensive across prefrontal territories in patients, controls, and HCP. In supplementary Table S1, unadjusted DLPFC Fisher-z means are .2718 versus .1163 in MDD and .2827 versus .1171 in controls. These are group summaries, not patient-level prediction scores.
- **Diagnostic specificity:** neither Group × Seed interaction survives correction across the two ROI tests. The DLPFC interaction has Bonferroni-adjusted p = .0502 (.0523 with HC3 robust standard errors); mPFC adjusted p = .2238. This does not prove exact equality or diagnose MDD.
- **Temporal predictability:** prefrontal-to-pgACC Granger coefficients exceed prefrontal-to-sgACC at 720 ms; the contrast weakens with volume-averaging downsampling. Sampling and spectral filtering change together.
- **Clinical Cohort I:** pgACC FC correlates with HAMD-17 improvement at r = .396, 95% CI [.010, .679], p = .045; MADRS r = .390, p = .049; BSI-CV r = .406, p = .040. All are nominal, uncorrected exploratory results.
- **Clinical nonreplication:** Cohort II pgACC–MADRS r = −.239, 95% CI [−.600, .203], p = .284. Supplement S2 also reports nonsignificant sgACC and difference-score results.
- **Spatial organization:** ACC coupling is broadly medial-predominant rather than strictly monotonic with distance from the midline. This is not an efficacy comparison of medial and lateral stimulation.

### 7. What is actually novel?

The direct, cross-dataset pgACC-versus-sgACC mapping comparison and its temporal-sampling checks. The manuscript itself cites earlier pgACC connectivity/outcome work and pgACC-guided stimulation, so neither the node nor its targeting hypothesis is new here. Priority claims were not independently audited.

### 8. What are the strengths?

Large discovery dataset; independent healthy-sample replication; equal-radius midline seeds; parcel- and voxel-level implementations; preprocessing sensitivity; explicit negative clinical replication; and supplementary reporting of the diagnostic interaction and cohort-specific exclusions. The discussion correctly limits BOLD directionality and does not establish targeting superiority.

### 9. What are the weaknesses, limitations, or red flags?

- No causal identification of a neuronal pathway or pgACC mediation. Hemodynamic differences and common inputs can affect BOLD lags; stronger Granger coefficients are not greater controllability.
- Small clinical samples, multiple uncorrected outcomes, near-.05 positive results, and failed second-cohort replication. A significant pgACC correlation versus a nonsignificant sgACC correlation is not a tested difference between correlations.
- Group-map values at individualized coordinates are not individualized connectomic biomarkers. Cohort I coordinates were already selected by an sgACC-guided procedure, restricting the tested targeting space.
- Downsampling averages volumes, confounding temporal interval with spectral content. The high-pass-only HCP GCA pipeline differs from the band-passed REST FC pipeline.
- Matched seed radius does not equal matched signal quality, susceptibility, or measurement reliability. Stronger coupling alone need not mean better biological leverage.
- Some maps use top-percent thresholds and saturated color scales for visualization; they are not new multiplicity-corrected discoveries.
- There is no direct target engagement, optimized coil/electric-field comparison, behavioral state estimator, or intervention-benefit test. Preprint status adds uncertainty.

### 10. What challenges or open problems remain?

Does pgACC information add out-of-sample value over sgACC, anatomy, symptom burden, and measurement quality? Which signal is a stable circuit trait versus a changing treatment state? Can an individualized perturbation establish a useful route from cortical stimulation to cingulate engagement? Transport across scanners, preprocessing pipelines, protocols, and clinical cohorts remains unresolved.

### 11. What future work naturally follows?

Prespecified multisite validation comparing pgACC and sgACC models with matched preprocessing and uncertainty estimates; a direct statistical comparison of their outcome associations; independent patient-level prediction; and prospective randomized target comparison with matched dose/electric-field exposure. Use concurrent TMS-fMRI or intracranial physiology to test engagement rather than reading causality into a resting map. These are proposed next experiments, not results of this study.

### 12. Why does this matter for cabbageland?

It improves the baseline set for network-guided intervention without requiring a premature clinical pivot. It also makes the representation audit concrete: a population-derived coordinate score, an individual connectome, a perturbational response map, and a therapeutic controller are different objects. Hypnosis, CBT combinations, psychedelics, and adolescent treatment mechanisms are not tested here.

### 13. What ideas are steal-worthy?

Use equal-definition seed comparators; carry a negative replication alongside the discovery result; inspect whether apparent directionality survives matched temporal/spectral preprocessing; and explicitly separate network-map replication from individual treatment utility. Before selecting the strongest-connected node, ask whether its added information survives reliability, anatomy, and dose-matched intervention baselines.

### 14. Final decision

Preserve as **Useful** network/targeting-methods context. Add pgACC to comparative analyses, not to a clinically superior-target claim. Based on the full [23-page manuscript](https://www.researchsquare.com/article/rs-11736537/v1.pdf), including main methods/results/discussion and figure captions, plus [supplementary DOCX](https://assets-eu.researchsquare.com/files/rs-11736537/v1/8027fa49c908d2e800b21ee7.docx) text, captions, and Table S1. Figure pixels, raw data, and analysis code were not independently audited or reproduced. The accessible Research Square PDF supplied the full text after PMC PDF routes failed; the preserved analysis uses the full manuscript and supplementary text.
