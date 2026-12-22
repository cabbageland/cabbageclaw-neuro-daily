# Impression of anatomical specificity in case-control Lesion Network Mapping of post-stroke networks: A reply to Petersen et al.

## Basic info

* Title: Impression of anatomical specificity in case-control Lesion Network Mapping of post-stroke networks: A reply to Petersen et al.
* Authors: Ilan Libedinsky; Luca Cocchi; Sebastian Quiroz Monnens; Martijn P. van den Heuvel
* Year: 2026
* Venue / source: bioRxiv preprint, version 1 posted December 18, 2026; not peer reviewed
* Link: https://doi.org/10.64898/2026.12.11.773241
* Date surfaced: 2026-12-22
* Why selected in one sentence: It stress-tests symptom-specific lesion-network claims by changing reference groups and comparing maps against unrelated lesion contrasts, with direct consequences for proposed stimulation targets.

## Quick verdict

* Highly relevant

Preserve as a targeting-methods stress test, not as a blanket dismissal of lesion network mapping. The strongest evidence is the empirical reconstruction and substitution of control-dependent maps, not the bare observation that projected maps depend on their connectome. Individual stroke lesions were unavailable to the authors, so the reanalysis does not settle patient-level prediction, causal circuitry, or clinical targeting performance.

## One-paragraph overview

The reply challenges the claim that a symptom-anchored case–control design by itself resolves anatomical specificity in lesion network mapping (LNM). Lesions are projected through a normative resting-state connectivity matrix; subtracting impaired and unimpaired groups changes their weighting, not the source of connectivity patterns. Using published aggregate maps from a 2,950-patient, 12-cohort stroke study, the authors reconstruct control maps, substitute other cognitive groups, and change the reference population. They also compare cognitive-domain maps with 2,211 pairwise contrasts from 67 other lesion datasets and regress maps on generic connectome features. The result is a concrete demonstration of substantial reference dependence and repeated spatial patterns. It does not test a new treatment or establish that shared circuitry cannot carry useful symptom information.

## Model definition

### Inputs

- Normalized lesion/group weights and a fixed normative connectivity matrix C. For the original stroke reanalysis, the available inputs are published sensitivity and contrast beta maps, plus t-statistic maps—not individual stroke lesions.
- The atlas implementation uses GSP1000 resting-state data, 1,000 Yeo–Schaefer cortical parcels, and 54 Melbourne subcortical parcels.
- The explanatory regression uses whole-brain and subcortical degree, four modular connectivity patterns, the first three principal components of C, and hemisphere.

### Outputs

LNM sensitivity maps, impaired-minus-control contrast maps, reconstructed control maps, spatial correlations, regression-fitted maps/R², and principal components of the collection of contrasts. There is no validated patient-response predictor, symptom decoder, stimulation policy, or state estimator.

### Training objective (loss)

LNM projection and group subtraction are deterministic, not learned. The regression fits generic connectome features to each spatial map and reports explained variance. The accessible methods do not specify an explicit loss, solver, regularization, or held-out fitting scheme; ordinary least squares should not be silently upgraded into a documented implementation detail. PCA summarizes dominant spatial variance rather than optimizing clinical prediction or control.

### Architecture / parameterization

A fixed linear projection plus group contrasts, with separate linear explanatory regressions and PCA. Writing A and B as normalized aggregate lesion weights, the unstandardized contrast is D = (A − B)C. The paper also describes equivalent group-coefficient formulations. T-statistic maps additionally involve voxelwise standardization; permutation procedures affect inference, not just the estimated contrast. Those distinctions matter before generalizing equivalence to every covariate-adjusted or nonlinear LNM pipeline.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Whether less overlap among selected case–control LNM maps demonstrates symptom-specific anatomy, or can instead arise from reference-group differences and generic normative-connectome structure. This matters when map peaks are used to nominate stimulation targets.

### 2. What is the method?

Reconstruct each control map as its sensitivity map minus its published contrast. Replace a domain's impaired-group map with the average of the other five domains while retaining its control map. Repeat the analysis with pooled or external fixed controls. Compare cognitive maps with all 2,211 pairwise contrasts among 67 other lesion datasets, and assess generic-feature reconstruction and shared dimensionality.

### 3. What is the method motivation?

A map can be statistically different from its comparator without being uniquely attributable to the named symptom. Varying the impaired and control contributions separately makes that ambiguity testable; unrelated contrasts widen the comparison beyond a handpicked set of six domains.

### 4. What data does it use?

- Public aggregate maps from the Meta VCI Map Consortium study of 2,950 stroke patients across 12 cohorts: attention/executive function, processing speed, language, verbal memory, visuospatial function, and visuospatial memory. The underlying comparison is [Petersen et al.](https://doi.org/10.64898/2026.02.16.26346377); map source: [OSF](https://osf.io/puq36/).
- GSP1000 normative resting-state connectivity, represented with 1,054 regions in the atlas analysis.
- More than 1,000 lesions/coordinates across 67 previously assembled neurological, psychiatric, and behavioral datasets; ATLAS stroke lesions supply an external control reference.

The authors report that individual lesion masks or standardized coordinates for the original stroke dataset were unavailable even on request. This is a group-map reanalysis, not a new 2,950-person patient-level validation study.

### 5. How is it evaluated?

Through spatial map correlations, impaired/control substitution, alternative references, in-sample explanatory R², and PCA. These are useful sensitivity and redundancy checks, not independent clinical endpoints. The 2,211 contrasts share source datasets and the same normative connectome; they are not 2,211 independent replications. There is no prospective target assignment, stimulation-engagement experiment, or held-out patient prediction benchmark.

### 6. What are the main results?

- Sensitivity-map similarity is reported as r = .98 in the opposing study and .99 in this reanalysis. Case–control similarity drops to .55 as originally reported, .48 in the reply's replication, and .26 at atlas level. These are different analysis summaries, not interchangeable estimates.
- Replacing a domain's impaired-group aggregate with the other domains' average while retaining its control map still resembles the original map: processing speed r = .92, attention/executive r = .96, mean r = .89 across six domains.
- Using one fixed reference restores substantial inter-domain similarity. Results text reports r = .84 for pooled reconstructed controls and .96 for the external ATLAS reference. Figure 3's caption instead gives a fixed-control summary of .86 without clearly reconciling it; retain this discrepancy rather than invent a single definitive number.
- Generic connectome features explain a reported average of 65% of cognitive contrast-map spatial variance: beta-map R² = .54–.82 and t-map R² = .52–.71. This is map reconstruction, not patient-level predictive accuracy.
- Cognitive maps resemble numerous unrelated contrasts. The attention/executive map has 98 alternative contrasts with absolute r > .7; the mean count across six domains is 94.
- Across 2,211 pairwise contrast maps, five PCs explain 89% of spatial variance. The generic-feature regression explains a reported mean 90%, SD 7%, of spatial variance across these maps. Both summaries concern a shared, dependent map collection.

### 7. What is actually novel?

The new contribution is the focused reanalysis of symptom-anchored case–control cognitive maps, especially the control reconstruction/substitution and broader contrast comparison. The general idea that normative-connectome projections inherit shared structure predates this reply. A debate response is not a new causal identification framework.

### 8. What are the strengths?

It turns a vague specificity concern into concrete operations on named public maps. It distinguishes within-study map separation from broader anatomical uniqueness and uses more than one reference-control strategy. The targeting implication is actionable: test whether a purported symptom circuit is stable under defensible changes to its comparator.

### 9. What are the weaknesses, limitations, or red flags?

- **Algebra is not enough.** Dependence on C is built into connectivity mapping; it does not itself prove that the resulting representation is clinically useless. Effective low dimensionality is an empirical property, not a universal consequence of the projection identity.
- **Missing patient-level data.** Without original lesions, symptoms, covariates, and preprocessing, the reply cannot fully reproduce individual-level modeling or test incremental symptom prediction.
- **Control dependence is not automatically bias.** Different contrasts can legitimately answer different questions. The problem is presenting a relative contrast as an intrinsic, comparator-independent circuit without testing that interpretation.
- **Related symptoms can share biology.** Similar maps across domains need not all be artifacts. Broadly shared cognitive substrates and correlated impairments require explicit competing models.
- **The reference space is dependent.** Pairwise contrasts reuse datasets; high maximum correlations across many comparisons need suitable spatial, anatomical, and selection-aware baselines before a uniqueness test is treated as calibrated inference.
- **In-sample reconstruction is limited.** Generic-feature R² does not measure held-out patient prediction, incremental clinical value, or target-selection accuracy.
- **Reporting and debate scope.** The fixed-control text/caption discrepancy needs clarification. This is an unreviewed reply; the opposing primary study and the authors' earlier analyses were not independently adjudicated in this reading.

### 10. What challenges or open problems remain?

How much symptom information survives beyond lesion anatomy and generic connectivity? Does it generalize across cohorts, atlases, normative datasets, and plausible controls? Which map features remain reliable enough to nominate targets? This reply does not test direct stimulation, directed pathways, neuronal mechanisms, state estimation, or controllability; those labels are not earned by a contrast map alone.

### 11. What future work naturally follows?

Release patient-level lesions and covariates where permitted. Compare lesion-only, generic-network-feature, and LNM models under external patient-level validation with spatially appropriate nulls. Quantify candidate-target location/rank stability across matched, pooled, and external controls and across connectomes. Freeze the resulting targeting rule before prospective active-controlled perturbation and clinical evaluation. These are proposed experiments, not completed results.

### 12. Why does this matter for cabbageland?

Network-guided psychiatry needs to separate a symptom-associated contrast from a reliable intervention target. The transferable lesson is not “stop using connectomes”; it is “show what the map adds, what the reference contributes, and whether the proposed target survives a change in design.” There is no adolescent-specific, hypnosis-specific, or treatment-combination evidence here.

### 13. What ideas are steal-worthy?

- A comparator-sensitivity panel beside every proposed circuit map.
- A retained-control/replaced-case audit to expose which group is driving the pattern.
- A prespecified alternative-map reference set rather than judging uniqueness from a few attractive figures.
- Separate scorecards for symptom discrimination, target robustness, observed engagement, and closed-loop control. Passing one is not passing all four.

These are methodological design ideas, not validated treatment recommendations.

### 14. Final decision

**Preserve as Highly relevant network/targeting-methods context.** Inspection used the primary [bioRxiv full-text PDF](https://www.biorxiv.org/content/10.64898/2026.12.11.773241v1.full.pdf), including introduction, results, discussion, methods, and figure-caption text. Figure pixels, original maps, individual lesions, and code were not independently audited; computations were not reproduced. Use it to strengthen specificity baselines, not to claim that all lesion-network results or connectome-guided interventions have been disproved.
