# Release seams in a stitched HCP lifespan reference can mimic patient abnormalities

## Basic info

* Title: Release seams in a stitched HCP lifespan reference can mimic patient abnormalities
* Authors: Alayar Kangarlu; Jure Demšar; Marta Moreno
* Year: 2026
* Venue / source: Frontiers in Neuroscience; main article published December 16, 2026; PMC13920290
* Link: https://doi.org/10.3389/fnins.2026.1993165
* Date surfaced: 2026-12-31
* Why selected in one sentence: A concrete audit shows how stitched reference releases can distort individual depression patients' structural/network scores, and why a convenient harmonization is not automatically a calibrated repair.

## Quick verdict

* Highly relevant

Preserve the reference-audit method and the failed thickness correction, not a new depression biomarker or TMS target. Release-associated discontinuities are supported by patient and reference-only analyses, but age and release do not overlap, so acquisition, processing, cohort composition, and nonlinear development cannot be causally separated. Full-text inspection used the Europe PMC main-article XML, covering methods, results, validation, and limitations; separate supplementary files, figures as images, code, and patient data were not independently audited.

## One-paragraph overview

The authors score pretreatment MRI from 144 depression patients against an age-binned reference built from 2,090 HCP participants. Development and Aging releases resemble the patients' acquisition/processing more closely than Young Adult does; entering and leaving the Young Adult age range therefore also changes reference provenance. Large thickness and some network-score differences appear at those seams, including in healthy-reference analyses without patients. A lightweight repair predicts Young Adult bin statistics from the other releases: it aligns several group-level connectivity contrasts under the primary specification but overcorrects thickness. The useful contribution is an auditable measurement failure and bounded repair evaluation, not validation of individual diagnoses, treatment recommendations, or intervention response.

## Model definition

### Inputs

Patient age and pretreatment structural/resting-state MRI features; HCP per-subject connectomes and structural summaries, aggregated into 11 age bins. Features include parcel-mean thickness, area, volume, BOLD amplitude, global brain connectivity, mean edge weight, efficiency, and modularity. The downstream network representation uses 360 cortical parcels plus 19 subcortical structures; metrics and graph conventions matter.

The primary scoring-time repair uses the eight Development/Aging bins' means and standard deviations to predict moments at the three Young Adult bin midpoints. Subject-level comparator models also use age, sex, and, for harmonization, release/batch.

### Outputs

Age-referenced deviation scores, z = (patient value − reference-bin mean) / reference-bin standard deviation; abnormality flags at |z| ≥ 1.96; reference-boundary jumps and release contrasts; and adjusted reference moments/scores. These are descriptive deviations, not calibrated disease probabilities, treatment-response predictions, target locations, or stimulation actions.

### Training objective (loss)

The bin-level repair fits mean as a quadratic function of age and log standard deviation as a linear function of age, using unweighted least squares across the eight matched bins. Thus it minimizes squared residuals of bin means and log standard deviations, with each bin weighted equally rather than by participant count. Boundary diagnostics fit local linear age trends; patient release-offset models regress z on age and release.

The subject-level comparator is an mgcv Gaussian location-scale GAM (gaulss family) with smooth age and sex terms for mean and log standard deviation. The main text identifies that model family but does not supply a bespoke loss or complete fitted smoothing configuration; this note does not invent them. ComBat-GAM and a penalized batch model are comparator harmonizations, not evidence that the primary quadratic repair learned a valid disease model.

### Architecture / parameterization

A statistical normative-scoring stack, not a neural network or controller: fixed graph summaries, bin-wise standardization, local linear seam diagnostics, low-order polynomial moment interpolation, and subject-level smooth location-scale/batch comparators. The primary repair preserves within-bin percentile ordering while changing reference location and scale. Its simplicity exposes its assumptions but does not make them true.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Can apparently individual brain abnormalities be artifacts of combining age-segregated datasets acquired and processed differently? A patient-specific number is not necessarily a patient-specific biological signal. This matters before such scores inform personalized treatment.

### 2. What is the method?

Compare patient scores in Young Adult versus protocol-matched bins; inspect reference-only jumps at ages 22 and 36 using two-direction extrapolated local trends; compare with placebo edges inside releases. Evaluate a repair that replaces Young Adult moments using matched-bin age trends. Benchmark against matched-only scoring, continuous-age models, and subject-level harmonization, with bin holdouts and sensitivity checks.

### 3. What is the method motivation?

Users may have deployed bin summaries rather than the resources to reprocess thousands of raw scans. Reference-only diagnostics can reveal trouble cheaply. The repair tests whether scoring-time information is sufficient, rather than assuming that sharing the HCP preprocessing family makes releases interchangeable.

### 4. What data does it use?

144 single-clinic patients aged 15–87 with major depressive disorder; all scans precede the first TMS treatment course. All patients took an antidepressant; about 30% also took adjunctive psychotropics. The reference contains 2,090 HCP participants: Development supplies ages 14–21 in the analyzed bins, Young Adult 22–35, and Aging 36–100. Fifty-three patients fall in Young Adult bins and 91 in matched bins. Acquisition and processing both change across releases; patient severity is available only through diagnostic coding. No treatment-response outcome is analyzed.

### 5. How is it evaluated?

Release-stratified contrasts; reference boundary versus placebo jumps; subject-level healthy-reference seam estimates; two-level bootstrapping of reference participants and patients; leave-one-matched-bin-out prediction; continuous scoring and ComBat-GAM comparators; and sensitivity to sex, motion, relatedness, run length, quality codes, and metric definitions. Exploratory analyses report nine measures; key p-values are compared with a Bonferroni threshold of 0.0056.

Repair success requires a 90% interval for the adjusted group contrast within ±0.5 z plus flanking-bin prediction errors below 0.5 SD. These criteria were set during revision with results partly known, not preregistered. Group equivalence is not an individual calibration test.

### 6. What are the main results?

- **Patient thickness:** +1.88 z in Young Adult bins versus +0.30 z in matched bins; difference +1.58 z, 95% Welch CI +1.20 to +1.96. These are different age-defined patient groups, not a randomized scanner contrast.
- **Network scores:** Efficiency differed by +0.87 z and modularity by +0.69 z between those groups. Directions and strength differed across metrics; amplitude and mean-weight contrasts were nominal rather than surviving the stated nine-measure threshold.
- **Reference-only evidence:** Mean thickness jumped −1.53 within-bin SD at Development→Young Adult and +1.31 at Young Adult→Aging. Six of nine measures met the authors' seam criterion at one or both boundaries. No averaged placebo edge met it, although one directional thickness placebo did.
- **Repair failure:** The adjusted Young Adult thickness mean became −0.22 z; its difference from matched patients flipped from +1.58 to −0.52 z. The adjustment replaced one error with a smaller error of opposite sign.
- **Flags are unstable, not adjudicated:** Among the 53 Young Adult-bin patients, thickness flags changed from 27 high to three low at |z| ≥ 1.96. This is not proof that 27 false positives were cured or that the remaining flags are accurate.
- **Bounded comparator performance:** Primary-specification amplitude/connectivity group contrasts were at most 0.16 z after repair, but some equivalence results failed under alternative fits. Continuous scoring and ComBat-GAM aligned thickness much better at group level; fold sensitivity remained for some connectivity metrics.

### 7. What is actually novel?

Not the existence of scanner effects, harmonization, or age confounding. The useful extension is from known HCP release differences to individual patient scores/flags using released derivatives, an inexpensive reference-only diagnostic, structural as well as functional measures, and a repair whose failure is explicitly visible. It does not establish a new causal neural mechanism.

### 8. What are the strengths?

Reference-only analyses reduce dependence on the clinical cohort explanation. Placebo boundaries, graph-definition checks, matched/continuous comparisons, bin holdouts, and uncertainty propagation challenge a seductive pooled result. Reporting thickness overcorrection and distinguishing a group-level repair from individual calibration are especially valuable.

### 9. What are the weaknesses, limitations, or red flags?

- **Identification:** Release is deterministic in age. Nonlinear age trajectories, recruitment, acquisition, and processing cannot be cleanly separated without overlap or bridging observations.
- **Validation:** Thresholds were chosen after preliminary results were known; leave-one-bin-out tests matched bins, not observed matched-protocol data at the missing Young Adult ages. Internal equivalence cannot certify individual percentiles.
- **Representation:** Few, unequal-width bins; coarsened Young Adult ages; a rigid quadratic mean; and unweighted parcel thickness summaries limit resolution. Efficiency depends on graph density and GBC on correlation conventions.
- **Cohort realism:** Single treated-clinic sample, medications, limited severity metadata, and nonpublic patient data constrain transport and reproducibility. Baseline sampling says nothing about response prediction.
- **Uncertainty:** Restricted Young Adult family information leaves some dependence unmodeled. Passing a broad ±0.5-z margin can conceal practically relevant residuals; only amplitude met the stricter ±0.3-z criterion, and it had no seam initially.
- **No intervention validation:** No causal disease biomarker, targeting benefit, symptom improvement, state estimator, or closed-loop policy was tested. Structural and functional modalities are audited in parallel, not integrated into a validated multimodal intervention model.

### 10. What challenges or open problems remain?

Separate acquisition from processing and nonlinear age effects; establish individual calibration with external matched-protocol participants; quantify uncertainty when release and age are confounded; and test whether alternative references actually change treatment decisions. A harmonized cohort average is not the endpoint.

### 11. What future work naturally follows?

Use overlapping-age bridging acquisitions or traveling participants, reprocess releases consistently, and validate on independent clinics with richer severity/outcome data. Compare calibrated site-aware normative models against transparent matched references. Predefine measure-specific acceptance criteria and assess false-positive rates, percentile coverage, and downstream recommendation stability.

### 12. Why does this matter for cabbageland?

Personalized targeting and adaptive intervention require a trustworthy observation model before a sophisticated control policy. A connectomic deviation may encode reference provenance rather than intervention-relevant biology. This paper sharpens the baseline: audit the measurement and reference, then ask whether the resulting representation improves perturbation prediction or clinical choice. That downstream utility is a proposed test, not a result here.

### 13. What ideas are steal-worthy?

- Plot reference-bin means, uncertainty, and provenance before reporting individual abnormalities.
- Compare real acquisition/release boundaries with within-release placebo boundaries.
- Validate repairs per metric and release; publish failures alongside successes.
- Keep reference-calibration, predictive-performance, and clinical-utility tests separate.
- Proposed extension: measure how often a targeting recommendation changes under plausible reference/processing choices, and abstain when that instability exceeds a predefined tolerance.

### 14. Final decision

Keep as a highly relevant measurement and evaluation note. Reuse the seam audit and the correction-failure example; do not adopt the primary polynomial harmonization as a general fix. Cite it when defending provenance-aware baselines and individual calibration, not as evidence that these scores diagnose depression or improve TMS.
