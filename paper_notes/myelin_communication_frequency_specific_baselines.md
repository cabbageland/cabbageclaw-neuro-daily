# White matter myelin shapes macroscale functional connectivity along the sensory–association axis

## Basic info

* Title: White matter myelin shapes macroscale functional connectivity along the sensory–association axis
* Authors: Mark C. Nelson; Wen Da Lu; Ilana R. Leppert; Golia Shafiei; Heather A. Hansen; Christopher D. Rowley; Bratislav Misic; Christine L. Tardif
* Year: 2026
* Venue / source: PLOS Biology 24(12), e3004157; published December 15, 2026
* Link: https://doi.org/10.1371/journal.pbio.3004157
* Date surfaced: 2026-12-25
* Why selected in one sentence: It tests what biologically enriched edge weights add beyond geometry and conventional structural communication, while exposing frequency- and operator-specific limits on a single-connectome explanation of brain function.

## Quick verdict

* Highly relevant

Preserve as a network-modeling baseline and hypothesis generator, not a causal myelin mechanism or personalized targeting result. Myelin-sensitive communication adds group-level explanatory value, particularly for alpha connectivity in association systems, but the direction of its topological effects depends on the communication operator. Independent functional datasets strengthen generality without establishing held-out individual prediction.

## One-paragraph overview

The authors build structural networks with identical binary topology but different tract weights: bundle caliber, MTsat-derived myelin density, g-ratio, and estimated conduction delay. They apply routing and diffusion communication operators, characterize their topology, and fit nested regressions of BOLD and MEG connectivity. The important comparison asks whether myelin-sensitive communication adds information beyond distance, binary communication, and caliber-weighted communication. It does, with frequency- and region-dependent patterns. This is a study of correspondence between group-level maps, not measured signal transmission, causal perturbation, or therapeutic response.

## Model definition

### Inputs

- Group-consensus Schaefer-400 cortical structural matrices derived from diffusion and quantitative MRI, plus interregional Euclidean distance.
- Tract caliber measures bundle-level intra-axonal contribution, not individual axon diameter. Myelin-sensitive weights use MTsat, g-ratio, and a simplified delay estimate that assumes a constant axon diameter of 2.5 μm.
- Regression targets are group-level resting BOLD Pearson correlations and MEG amplitude-envelope correlations in six frequency bands. Functional activity is an outcome here, not online controller feedback.

### Outputs

- Pairwise communication matrices, spectral summaries, and predicted functional-connectivity entries.
- Added explained variance, ΔR², globally, for resting-state-network pairs, and for individual cortical nodes; cortical maps of these fit gains.
- No stimulation action, patient diagnosis, clinical-response probability, or estimated patient-specific latent state.

### Training objective (loss)

The learned component is ordinary-least-squares multiple regression: minimize the sum of squared errors between observed FC entries and predictions from standardized communication/distance features. Nested comparisons quantify the extra explained variance after adding myelin main effects and/or interactions. This is not a loss on neural trajectories or intervention outcomes. Graph operators themselves are specified algorithms, not trained neural networks.

### Architecture / parameterization

Deterministic graph transforms followed by linear regression, with product terms representing selected nonlinear feature interactions. Six communication models are characterized: shortest-path efficiency, navigation efficiency, search-information efficiency, path transitivity, communicability, and diffusion efficiency. Main FC regression comparisons focus on shortest paths, navigation, communicability, and diffusion efficiency, individually and in routing–diffusion pairs. Communicability uses a matrix exponential with β = 1; diffusion efficiency uses inverse mean first-passage times. Delay acts as a cost and inverse delay as a weight; other weighted costs use a negative-log transform.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Conventional connectomes treat white matter too uniformly. The question is whether microstructural edge attributes improve accounts of functional coupling, and whether their contribution changes across communication rule, cortical system, and functional timescale.

### 2. What is the method?

Hold binary topology fixed while changing structural weights. Compute communication estimates and compare their spectral/spatial organization. Regress FC on distance, binary communication, and caliber communication, then add myelin-sensitive predictors and interactions. Compare models through ΔR² and nested tests rather than treating raw structure–function correlation as the entire result.

### 3. What is the method motivation?

Indirect paths matter because anatomically unconnected regions can be functionally coupled. Myelin and bundle caliber may constrain those paths differently. Testing both routing and diffusion avoids silently identifying one graph algorithm with actual neural communication.

### 4. What data does it use?

The main structural/quantitative-MRI cohort contains 30 healthy adults, mean age 29 ± 6 years, with resting BOLD. Independent HCP group-level BOLD and MEG maps come from 33 healthy adults aged 22–35. MEG includes delta, theta, alpha (8–12 Hz), beta, and two gamma bands. Main analyses use 400 cortical parcels and a 23%-density group-consensus structural graph. These are not 400 independent patients, and the HCP MEG is not paired with each main-cohort participant's MRI.

### 5. How is it evaluated?

Nested regressions measure fit gain above an explicit structural/geometric baseline. Tests use FDR correction within defined families; regional analyses include residual-permutation sensitivity checks, and hierarchy alignment uses 10,000 hemisphere-constrained spins. Communication contrasts also use participant bootstraps and distance-constrained nulls. Reported sensitivity analyses exclude delay, use Schaefer-200, and examine another multimodal dataset with an R1 myelin proxy. They are robustness checks, not a prospective patient-level forecasting trial.

### 6. What are the main results?

- Alpha FC shows the most consistent main-effect gains from myelin-sensitive communication, particularly for shortest-path/diffusion-efficiency combinations and attentional/association systems.
- Interactions contribute relatively more to BOLD and gamma FC, so the frequency ranking changes when interactions are included. “Alpha alone” is an incomplete account.
- Myelin-weighted routing and communicability emphasize more global structural modes relative to caliber. Random-walk diffusion efficiency shows the opposite relative redistribution toward finer modes.
- Myelin-density-weighted communication favors long-range efficiency relative to caliber across models except path transitivity; caliber favors short-range efficiency. These are differences between model-derived quantities, not measured changes in conduction or symptoms.
- The paper reports broadly consistent alpha effects across the stated sensitivity analyses. Exact heatmap ΔR² values are not transcribed here because figure pixels/source-data estimates were not independently audited.

### 7. What is actually novel?

The useful increment is a systematic combination of biological edge weighting, indirect communication, spectral characterization, and frequency-/region-resolved baseline comparisons. Graph communication algorithms and OLS are established. Novel biological weighting does not by itself turn an observational regression into a mechanistic simulator.

### 8. What are the strengths?

Common topology isolates the consequences of changing weights. Geometry, binary communication, and caliber provide meaningful baselines. Complementary BOLD/MEG targets expose timescale dependence; operator comparisons expose non-universal effects. The authors explicitly distinguish bundle caliber from axon diameter and acknowledge that their models cannot adjudicate cellular mechanisms.

### 9. What are the weaknesses, limitations, or red flags?

All central FC claims are correlational and group-level. Tractography has false-positive/negative edges; MTsat and g-ratio are incomplete biological proxies. Delay depends on a fixed axon-diameter assumption. Group averaging removes clinically important heterogeneity, and independent group FC does not establish frozen-model prediction in unseen individuals. Many edges share nodes, so regression significance is not equivalent to replication across thousands of independent observations; spatial nulls and robustness checks mitigate specific concerns without proving causal validity. Healthy static rest does not establish transfer to disease, tasks, development, or stimulation.

### 10. What challenges or open problems remain?

Can the added features improve individualized predictions beyond simpler models under matched complexity? Are observed effects attributable to conduction timing, metabolic support, geometry, or correlated tissue properties? Which communication operator predicts actual propagation under perturbation, rather than fitting another resting-state map?

### 11. What future work naturally follows?

Acquire structural MRI, quantitative myelin measures, BOLD, and electrophysiology in the same individuals. Freeze models before testing held-out participants and perturbations; compare caliber-only and enriched variants with matched flexibility. Add longitudinal/developmental and clinical cohorts. Those are proposed extensions, not analyses this paper already performs.

### 12. Why does this matter for cabbageland?

Network targeting and control claims depend on what their edges represent. This paper raises the baseline for whole-brain modeling: a generic tract-weight matrix may omit frequency-relevant information. It offers candidate priors for intervention models, but no validated stimulation target, controllability result, response biomarker, or reason to prescribe alpha stimulation.

### 13. What ideas are steal-worthy?

- Hold anatomical support fixed when comparing edge biology.
- Separate main effects from interactions and keep baseline definitions visible.
- Cross edge weighting with communication operator and functional frequency rather than choosing a favorable single pairing.
- Require perturbational prediction before interpreting improved FC fit as intervention leverage.
- Preserve the distinction between biological variability in a group map and a usable individualized estimator.

### 14. Final decision

Keep as a highly relevant modeling/baseline note. Pair with the existing [experimental cortex-wide control note](https://cabbageland.github.io/cabbageclaw-neuro-daily-web/paper_notes/cortex_wide_perturbome_closed_loop_control) to distinguish richer observational models from validated input–response control.

Primary full text was accessed through the [publisher XML](https://journals.plos.org/plosbiology/article/file?id=10.1371/journal.pbio.3004157&type=manuscript). Inspection covered the introduction, key results and relevant figure captions, sensitivity analyses, mechanistic interpretation/limitations, and acquisition, graph, communication, regression, and statistical methods. Supplementary files and figure pixels were not independently audited; no code was run. The paper provides [data](https://doi.org/10.5281/zenodo.24664955) and [code](https://github.com/TardifLab/myelin-communication-FC).
