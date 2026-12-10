# Reliability and stability of EEG features commonly used to predict neurodevelopmental outcomes

## Basic info

* Title: Reliability and stability of EEG features commonly used to predict neurodevelopmental outcomes
* Authors: Roman Kessler; Michael A. Skeide
* Year: 2026
* Venue / source: arXiv:2612.15354v1; submitted December 9, 2026; preprint, not peer reviewed
* Link: https://arxiv.org/abs/2612.15354
* Date surfaced: 2026-12-10
* Why selected in one sentence: It separates excellent within-session EEG repeatability from much weaker developmental stability and warns that repeatable data quality can masquerade as a person-specific neural marker.

Access: **full-text PDF** at [arXiv](https://arxiv.org/pdf/2612.15354). Inspected main results/discussion, Table 1, preprocessing/task definitions, ICC/selection/discriminability/rarefaction methods, and selected supplementary demographics in Table S1. Supplementary figure images and the full supplementary analysis were not independently audited. The linked [BEND code](https://github.com/kesslerr/BEND) and controlled-access HBCD recordings were not audited or executed. This is a measurement-methods note, not a reproduced biomarker result.

## Quick verdict

* Highly relevant

Preserve as a developmental measurement and evaluation baseline. Spectral power is substantially more repeatable than the tested ERP amplitudes and most more elaborate resting-state features, but even its median six-month consistency ICC is only 0.42. Reliability is necessary for some uses, insufficient for clinical validity, and potentially driven partly by nuisance; this paper does not test prediction of a later diagnosis, treatment response, or closed-loop benefit.

## One-paragraph overview

The authors use infant EEG from the multicenter Healthy Brain and Child Development study to compare three event-related paradigms with video resting-state recordings at roughly six and twelve months. They extract ERP amplitudes/latencies, spectral power, fitted microstate summaries, and catch22 time-series features. They then distinguish agreement between halves of the same session, consistency across the two visits, and whether repeated recordings resemble the same person's recordings more than other people's. Spectral features lead the overall comparison. However, the large gap between within-session and across-development reliability—and high reliability of features associated with signal quality—means a stable-looking feature is not automatically a useful biological trait. Feature selection is evaluated on held-out sites, but no downstream clinical predictor or intervention is evaluated.

## Model definition

### Inputs

Preprocessed HBCD release 2.0.1 EEG from face perception, auditory oddball, visual evoked potential (VEP), and video resting-state experiments. Inputs include fixed ROI/time-window ERP summaries, 1–50 Hz resting-state spectra, and resting-state scalp topographies/time series for additional feature extraction. Visit identity, participant identity, and site support reliability estimation and data partitioning; no clinical outcome is a training label.

### Outputs

Eight feature families: Face, MMN, VEP, Spectral, microstate parameters, microstate transition matrices, microstate information measures, and catch22/catch24 features. Learned microstate centroids yield discrete state labels; summaries yield feature-wise ICCs, selected feature lists, and feature-set discriminability. These are descriptive measurement outputs—not future diagnoses, biological-state ground truth, stimulation settings, or a feedback policy.

### Training objective (loss)

There is **no supervised clinical prediction loss**. The learned component is modified k-means clustering of scalp topographies, first within participants and then at group level. The inspected text names the algorithm but does not print a complete implemented clustering-loss expression; do not invent a neural-network training objective. Hungarian matching maximizes spatial correspondence to a naming template.

Feature selection is a rank-based rule, not outcome fitting: candidates require all three ICCs significantly above zero at uncorrected p<0.05 and both split-half ICCs above 0.4. A weighted Borda ranking combines six-month split-half, twelve-month split-half, and cross-visit ICC ranks with weights 1/4, 1/4, and 1/2. Up to eight features per family are retained and their reliability evaluated on held-out sites. Catch22 robust-sigmoid normalization parameters are estimated on discovery data and applied to both partitions.

### Architecture / parameterization

A fixed feature-engineering and reliability-estimation pipeline with a small unsupervised clustering stage—not a disease decoder. Microstates use five clusters at participant and group levels, fitted separately by session/split; group centroids use discovery participants. A template fitted using all data only aligns cluster names, according to the authors; it is not the fitted group dictionary used for validation. The pipeline includes 1–20 Hz zero-phase, non-causal filtering and smoothed state assignment, so it is not an implemented online estimator. Spectra use Welch estimation and log10(1+power); catch24 comprises 22 canonical features plus mean and standard deviation, calculated over seven ROI averages.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Which commonly available infant-EEG features are reproducible enough to warrant individual-difference research? Split-half repeatability, longitudinal trait stability, and person discriminability are different requirements; a headline prediction score would not answer all three.

### 2. What is the method?

Compute Spearman–Brown-corrected ICC(2,1), measuring absolute agreement between session halves; compute ICC(3,1), measuring consistency between full recordings at the two visits; and compute discriminability from Euclidean distances after feature-wise z-scoring. Compare full feature distributions, discovery-selected features on held-out sites, and best-of-m curves at matched feature budgets. The latter sample features without replacement over 5,000 iterations per budget. Cross-family comparisons are explicitly descriptive because of their complicated dependencies.

### 3. What is the method motivation?

Avoid choosing biomarkers only because they have a familiar ERP label or complicated dynamics vocabulary. Distinguish signal that can be measured repeatedly in a short session from signal that preserves individual differences across real development. Budget-matched comparisons also avoid giving a larger feature menu a free best-feature advantage.

### 4. What data does it use?

HBCD release 2.0.1, April 23, 2026. Depending on experiment, the paper reports 948–1,139 participants at the earlier visit and 442–512 at the later visit; median ages are 6.5 and 12.7 months, with a 6.2-month median interval. These are experiment/visit counts, **not** the paired sample size for every test. Twenty recording sites form discovery and eight form validation. Available preprocessed/QC-passing recordings are included; the session windows span ages 3–9 and 9–15 months. Resting-state data require at least 108 usable seconds; ERP minimum-trial rules differ by task.

### 5. How is it evaluated?

Reliability at two timescales, person discriminability, and site-held-out validation of feature selection—not clinical outcome prediction. The paper uses conventional ICC labels: poor below 0.4, fair from 0.4, good from 0.6, excellent from 0.75. Those labels are reporting conventions, not validated clinical acceptance thresholds. Discriminability asks whether same-person visits are closer than different-person measurements; it is not diagnostic accuracy or evidence that a latent state is biologically identified.

### 6. What are the main results?

Table 1 gives the following **discovery-set medians across features**, not held-out clinical prediction scores:

| Feature family | Split-half at earlier visit | Split-half at later visit | Cross-visit consistency |
| --- | ---: | ---: | ---: |
| Spectral power | 0.96 | 0.96 | 0.42 |
| Face ERP | 0.50 | 0.52 | 0.25 |
| Auditory/MMN ERP | 0.49 | 0.48 | 0.15 |
| VEP | 0.61 | 0.55 | 0.22 |
| Microstate parameters | 0.85 | 0.81 | 0.21 |
| Microstate matrices | 0.71 | 0.76 | 0.13 |
| Microstate information | 0.89 | 0.94 | 0.20 |
| catch22/catch24 | 0.66 | 0.72 | 0.10 |

All 35 spectral features exceed 0.75 for within-session ICC at both visits; 54% exceed 0.4 across visits. No tested ERP feature exceeds 0.4 across visits. Spectral features remain strongest after feature selection and lead person discriminability, followed by catch22, ERP features, and microstates. These rankings are descriptive, not a set of corrected pairwise superiority tests. The paper explicitly notes high reliability of signal-quality-related quantities, including ERP standardized measurement error, microstate template correlation, and signal standard deviation. It does **not** estimate what fraction of spectral reliability is artifact.

### 7. What is actually novel?

A large, common-cohort comparison across infant tasks and feature families, with separate timescales, held-out-site feature selection, and feature-budget controls. The transferable contribution is the measurement audit. It is not the discovery that reliability matters, proof that spectra are universally optimal, or validation of a new clinical biomarker.

### 8. What are the strengths?

Substantially larger developmental data than a typical small EEG pilot; public preprocessing conventions; explicit discovery/validation separation by site; simple spectral comparators alongside richer features; and unusually useful discussion of nuisance and unequal feature-set size. Distinguishing consistency from absolute agreement also prevents treating a shared age-related mean shift as the sole reason for longitudinal instability.

### 9. What are the weaknesses, limitations, or red flags?

- **Causal identification/mechanism:** No intervention, causal disease model, or biological ground-truth state. Reliable differences can reflect acquisition, movement, physiology, or behavior as well as neural traits. Nuisance sensitivity is not an identified artifact fraction.
- **Developmental timescale:** Six months is a large fraction of an infant's life. Low cross-visit ICC does not separate real rank-changing development from measurement error, and is not a universal rejection criterion for state-sensitive biomarkers.
- **Comparison fairness:** Features differ together with task, duration, trial balance, representation, and preprocessing. The authors explicitly allow that spectra extracted from ERP recordings could also be reliable. This is not a controlled claim that resting physiology intrinsically beats evoked physiology.
- **A concrete split confound:** The Face experiment's two blocks substitute inverted faces versus objects as controls. Its control/difference split-half comparison therefore changes condition as well as data half; it is not a clean repeated-identical-condition reliability test.
- **Selection/representation:** Candidate screening uses uncorrected p-values, feature families have unequal size, and some have almost no selection latitude. Held-out-site evaluation helps but does not confer outcome validity. A pooled template touches validation data for label alignment only, as described; a future predictive implementation should freeze all transformations explicitly.
- **Deployment/heterogeneity:** Non-causal filtering, participant/session-specific clustering stages, and smoothing are offline operations. QC selection, variable visit availability, task-specific paired samples, ages, and sites limit transport to other cohorts, devices, clinical populations, or horizons. Multimodal HBCD availability is not multimodal evidence integration in this analysis.

### 10. What challenges or open problems remain?

Disentangling genuine developmental change from measurement variance; testing whether a repeatable feature is specific to a useful biological process; and determining whether it adds outcome information beyond age, recording quality, motion, usable duration, and site. A stable trait representation and a rapidly responsive control-state estimate may need different features and different validation horizons.

### 11. What future work naturally follows?

Add short-interval repeated recordings to the long developmental interval. Compare spectra and temporal features from the same recordings under matched duration and preprocessing. Fit quality-only and age/site baselines, then test incremental clinical prediction with all selection nested inside held-out-site evaluation. For a neuromodulation application, freeze a past-only estimator and prospectively test whether it predicts independently measured perturbation responses before optimizing a feedback policy. These are proposed experiments, not this paper's results.

### 12. Why does this matter for cabbageland?

It supplies an inexpensive baseline and a sharper specification for developmental biomarkers, patient stratification, and future state-tracking work. Targeting logic and stimulation controllability are not measured here: the relevance is upstream measurement discipline. Infant observations do not establish adolescent-treatment efficacy, and no hypnosis, hypnotherapy, CBT-combination, or psychedelic-treatment conclusion follows.

### 13. What ideas are steal-worthy?

Give every candidate readout three separate report cards: within-session precision, stability over its intended horizon, and construct/decision validity. Include a fourth nuisance-only comparator. Use held-out sites and feature-budget matching before rewarding representational complexity. Predeclare whether the desired signal is a trait, a changing state, or an intervention response; optimizing reliability without that distinction can select the wrong feature.

### 14. Final decision

Keep as **highly relevant** developmental/methods work and a baseline-design reference. Reuse the timescale separation and nuisance audit, not a blanket “spectral power is the best biomarker” conclusion. Clinical prediction, causal state identification, and prospective feedback benefit remain separate tests.
