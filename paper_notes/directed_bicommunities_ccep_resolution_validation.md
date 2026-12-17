# Directed brain connectomics revealed by bicommunity structure

## Basic info

* Title: Directed brain connectomics revealed by bicommunity structure
* Authors: Alexandre Cionca; Chun Hei Michael Chan; Francesca Saviola; Maciej Jedynak; Yasser Alemán-Gómez; Saina Asadi; Arthur P. C. Spencer; Olivier David; Ileana O. Jelescu; Patric Hagmann; Maria Giulia Preti; Dimitri Van De Ville
* Year: 2026
* Venue / source: Science Advances; published online December 16, 2026; earlier bioRxiv version posted February 26, 2026
* Link: https://doi.org/10.1126/sciadv.aef9614
* Date surfaced: 2026-12-17
* Why selected in one sentence: It tests inferred directed pathways against independent intracranial stimulation responses and exposes the resolution at which cross-modal agreement appears, rather than treating every effective-connectivity arrow as validated causation.

## Quick verdict

* Highly relevant

Preserve for network representation and validation design, not immediate clinical targeting. Its useful result is moderate cross-modal agreement after aggregating directed edges into pathways, beside weak single-edge correspondence. The population-level construction, anatomy-dependent representation, and lack of therapeutic or prospective control tests sharply limit individual intervention claims.

## One-paragraph overview

The authors put resting-fMRI-derived effective directionality onto an anatomical white-matter scaffold, then group directed edges according to their sending and receiving patterns. These “bicommunities” can connect different node sets rather than requiring conventional densely interconnected modules. The resulting pathway aggregates are compared with independent cortico-cortical evoked potentials (CCEPs) from intracranial electrical stimulation in epilepsy patients. Agreement is weak for individual edges but improves for the pathway summaries. Anatomical bundle and functional-network annotations make the representation interpretable; they do not establish that the inferred pathways implement the proposed cognitive functions or predict a useful stimulation response in an individual.

## Model definition

### Inputs

A population structural-connectivity atlas from diffusion MRI in 66 healthy HCP participants; previously estimated whole-brain regression dynamic causal modeling (rDCM) matrices from resting-state fMRI in 100 HCP participants; and atlas-overlap mappings from 414 Schaefer/subcortical regions to 129 Lausanne regions. Structural connections require at least five streamlines. Negative effective-connectivity weights, reported as 4% of edges, are discarded. Independent F-Tract CCEP measurements validate the representation; they are not used to train a therapeutic predictor.

### Outputs

A 129-node, 7,906-edge graph carrying relative outgoing-versus-incoming directionality; edge-cluster assignments with corresponding sending and receiving node sets; pathway directionality, assortativity, and send/receive summaries; and cross-modal validation statistics. The system emits no symptoms, patient-response probabilities, stimulation settings, or control actions.

### Training objective (loss)

For paired positive effective weights, relative direction is the outgoing weight divided by the sum of both directions, e.g. r(i→j) = e(i→j)/[e(i→j) + e(j→i)]; 0.5 denotes balance. This is a transformation, not a learned loss. The graph partition uses K-means in a singular-vector embedding, i.e. within-cluster dispersion, followed by consensus and Ward hierarchical clustering. The paper imports previously estimated rDCM matrices and delegates their fitting details to the reference study; it does not specify a new rDCM loss, full inference objective, or prior configuration here. Do not invent one. No symptom-prediction or intervention-reward objective is fitted.

### Architecture / parameterization

An anatomical mask plus model-derived directional ratios; singular value decomposition of a directed modularity matrix; K-means over K = 10–80 with 50 initializations each; consensus clustering and Ward linkage to identify stable partitions. Reported stable examples include K = 13, 19, and 35. This is a graph-analysis pipeline, not a recurrent neural controller. F-Tract preprocessing also inherits machine-learning-assisted bad-channel detection with human supervision; its classifier architecture/loss is not detailed in this paper.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Conventional undirected or node-modular connectomes obscure asymmetric sending–receiving organization. The harder question is whether a directional organization inferred from slow noninvasive imaging corresponds to independently measured electrical propagation, and at which scale.

### 2. What is the method?

Constrain fMRI-derived effective directionality by a binary tractography scaffold. Cluster edges using the bicommunity framework, allowing distinct source and destination node sets. Test preferred direction by swapping paired edge directions in 10,000 permutations, with Bonferroni correction. Compare edge-wise and cluster-median directionality against CCEP delay and amplitude asymmetries; use 4,999 cluster-assignment shuffles and FDR correction for the cross-modal validation tests. Finally annotate pathway clusters with anatomical bundles and resting-state networks.

### 3. What is the method motivation?

A dense within-module definition misses pathways linking distinct systems. Edge clusters may provide an intermediate resolution that suppresses unreliable single-edge detail while retaining directed anatomy. Independent perturbational recordings are a more demanding check than anatomical plausibility alone. Whether averaging reveals shared biology or mainly improves signal-to-noise still requires careful baselines.

### 4. What data does it use?

Previously published HCP diffusion and resting-fMRI estimates, plus F-Tract recordings from 21 centers: 10,551,456 recordings from 90,653 stimulations across 1,307 implantations in 1,236 patients with drug-resistant epilepsy. These are dataset totals, not counts of independent validation subjects per edge. Retained region-pair connections require at least 50 recordings from at least three implantations. Structural and fMRI HCP samples overlap in source cohort; invasive validation is from a separate clinical population. There is no same-person multimodal therapeutic cohort.

### 5. How is it evaluated?

Cluster stability across initializations/granularity; direction-swap nulls; Spearman agreement with CCEP relative onset, latency-start, peak-delay, and amplitude measures; edge-cluster shuffle nulls; and anatomical/functional annotation. CCEP responses must exceed a baseline-relative z-score threshold of 5 within 0–50 ms, a window intended to reduce indirect propagation. The window does not guarantee monosynaptic specificity. No held-out clinical outcome, prospective target selection, state tracking, or closed-loop control evaluation is reported.

### 6. What are the main results?

- At K = 35, **14/35 bicommunities (40%)** have significant preferred direction after Bonferroni correction. Do not repeat the discussion's broader “majority” wording as a numeric result.
- Single-edge cross-modal correspondence is weak: **Spearman |ρ| < .2**. Aggregated bicommunity correspondence is moderate: **|ρ| > .4** in the main-text description. These are scale-level summaries, not a universal effect size or patient-level accuracy.
- Relative direction correlates negatively with delay asymmetry and positively with evoked amplitude asymmetry, consistent with stronger inferred directions having shorter delays/larger responses.
- Some granularity/feature combinations exceed shuffled-cluster nulls; the coarser K = 13 configuration has significant agreement for more CCEP features than K = 35. Do not claim every metric at every K survives correction.
- Directed clusters map onto recognizable association and other fiber pathways. Compressing 7,906 edges into 35 summaries is about 225-fold fewer descriptors, not 225-fold better prediction.

### 7. What is actually novel?

The integration of structural support, relative effective directionality, bicommunity organization, and invasive validation at the pathway scale. Directed connectivity, rDCM, edge communities, and bicommunity methodology predate this application. The paper is not a new clinical biomarker or a demonstration of network controllability.

### 8. What are the strengths?

Independent perturbational validation; explicit exposure of weak edge-wise agreement; a biologically interpretable representation that permits bipartite/core-periphery organization; transparent multiscale clustering and permutation comparisons; and public artifact pointers. The useful multimodal integration is concrete: anatomy constrains possible edges, fMRI supplies inferred asymmetry, and intracranial responses test correspondence.

### 9. What are the weaknesses, limitations, or red flags?

**Causality:** CCEPs measure stimulation-evoked responses, but correspondence of aggregate ratios does not identify every resting-fMRI edge as causal. Evoked amplitude is not an information-theoretic measure of transmitted information.

**Representation:** Relative ratios lose absolute gain; weak bidirectional connections can have the same ratio as strong ones. Discarding negative effective weights removes signed model information, not a proven set of inhibitory axons. The graph is not a calibrated dynamical operator or stimulation-input map.

**Sampling and transport:** Epilepsy implant coverage is clinically selected and uneven. Different measurement timescales, atlas mapping, tractography false positives, underrepresented projection fibers, and group averaging constrain interpretation. Multiple recordings are not independent people. Individual heterogeneity is not modeled as a therapeutic decision problem.

**Baselines and granularity:** Random cluster-assignment shuffling is useful but does not settle comparisons with geometry-, degree-, size-, and coverage-matched pathway summaries. Better correlations after aggregation alone cannot prove all discarded detail was noise. Consensus stability establishes numerical robustness, not biological truth. Suggested cognitive functions remain interpretations, not task-manipulation results.

### 10. What challenges or open problems remain?

Can subject-specific bicommunities be estimated reliably? Does the preferred scale replicate under different parcellations, preprocessing, effective-connectivity estimators, sites, and signed-network treatments? Can pathways predict new perturbation responses beyond conventional anatomy and distance? There is no result here on changing state, delayed therapeutic effects, or symptom-linked controllability.

### 11. What future work naturally follows?

Lock the representation and granularity in discovery data, then test unseen patients/sites and stimulus–response pairs. Compare anatomy-only, undirected, single-edge, and matched-aggregation baselines. Quantify directionality uncertainty and retain signed-model alternatives. For intervention, measure an input–response model and safety constraints separately; only then test whether pathway-level predictions improve target engagement and clinical outcomes. These are proposed extensions, not reported experiments.

### 12. Why does this matter for cabbageland?

It sharpens the interface between network neuroscience and intervention design: choose a representation that survives independent validation at the resolution of the intended decision. A mesoscale map may prioritize candidate pathways; it cannot license precise individual stimulation targets. Pair this with perturbation-identified cortical control and sham-aware psychiatric sEEG testing rather than promoting a graph into a controller by vocabulary.

### 13. What ideas are steal-worthy?

- Report validation curves across resolutions instead of presenting one attractive partition.
- Treat weak fine-scale agreement as a boundary on downstream claims, not an inconvenient side result.
- Separate anatomical feasibility, inferred directionality, measured input gain, state estimation, and clinical utility into independently testable modules.
- Preregister geometry/sampling-matched aggregation baselines before evaluating a proposed directional biomarker.
- Test pathway summaries as prospective readout coordinates, not assumed therapeutic targets.

### 14. Final decision

Preserve as **directly relevant network/methods work**. Reuse the representation and validation logic; require independent patient-level and perturbation-prediction evidence before using it for individualized neuromodulation.

Inspection basis: published [PMC full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13876595/), obtained as NCBI article XML. Main results, methods, discussion, relevant figure captions, and artifact availability were inspected. Separate supplementary text/figures, figure pixels, raw data, and code were not audited or reproduced. Artifact pointers: [Bimodularity repository](https://github.com/MIPLabCH/Bimodularity), [release/data archive](https://zenodo.org/records/20435410), and [source effective-connectivity estimates](https://zenodo.org/records/14034721). Artifact availability is the paper's report, not a fresh reproducibility check. No listening audio was generated or required.
