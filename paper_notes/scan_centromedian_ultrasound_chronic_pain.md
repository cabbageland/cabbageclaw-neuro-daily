# Non-invasive ultrasound modulation of the somato-cognitive action network reduces chronic pain

## Basic info

* Title: Non-invasive ultrasound modulation of the somato-cognitive action network reduces chronic pain
* Authors: Grace Attalla, Julian S. B. Ramirez, Ehsan Dadgar-Kiani, Kimberly Weldon, et al.; senior/corresponding authors Damien A. Fair and Keith R. Murphy
* Year: 2026
* Venue / source: medRxiv, version 1, posted December 5, 2026; not peer reviewed
* Link: https://doi.org/10.64898/2026.12.05.26369693
* Date surfaced: 2026-12-07
* Why selected in one sentence: It directly compares a SCAN-connected centromedian thalamic ultrasound target with VPL and unfocused ultrasound, while making the gap between symptom effects and network mediation unusually visible.

## Quick verdict

* Highly relevant

Preserve as an exploratory human target-comparison experiment, not as proof of SCAN-mediated analgesia. The early CM signal is interesting, but single blinding, nominal between-condition inference, incomplete crossovers, and tiny responder-selected physiology limit the claim. Full-text inspection used the main PDF and selected embedded supplementary methods/statistics/captions; participant data, code, registry history, and all figure/table details were not independently audited.

## One-paragraph overview

Thirty-three adults with chronic pain entered a counterbalanced crossover of low-intensity focused ultrasound aimed at centromedian thalamus (CM), ventroposterolateral thalamus (VPL), or an unfocused control. Each visit delivered one hour of ultrasound, followed by seven days of home pain ratings. CM was motivated by its connection to the somato-cognitive action network (SCAN), but 27 targets used a probabilistic atlas and only six used individual functional mapping. CM produced earlier pain relief than VPL and an early advantage over unfocused ultrasound; VPL improved later. EEG in four selected responders and usable longitudinal fMRI in two suggest candidate physiological changes, not validated predictive biomarkers or causal mediators.

## Model definition

### Inputs

T1-weighted MRI and PETRA-derived pseudo-CT for anatomy/skull acoustics; a probabilistic SCAN atlas or individual resting-state fMRI for CM localization; anatomical coordinates for VPL; treatment arm/order/day, baseline and daily pain ratings, ICD-10 pain classification and pain duration. The substudy adds pre/post eyes-closed EEG and fMRI before and 1/8 days after CM stimulation.

### Outputs

Neuronavigation coordinates, simulated acoustic/thermal exposure, estimated arm-by-day pain contrasts, exploratory subgroup effects, frontal relative EEG band-power changes, and descriptive CM-to-network connectivity maps. No learned symptom predictor, online state estimator, or adaptive stimulation policy is demonstrated.

### Training objective (loss)

No supervised predictive loss is central. Individual Precision Confidence Mapping bootstraps functional-network assignments to estimate target confidence; acoustic propagation and bioheat simulations estimate exposure rather than learn treatment response. Outcome linear mixed-effects models use restricted maximum likelihood (statsmodels, Powell optimization), with subject random intercepts and fixed arm/day/order terms. A treatment-random-slope sensitivity model is also reported. This is inferential modeling, not held-out predictive training.

### Architecture / parameterization

A staged mapping → acoustic simulation/neuronavigation → fixed stimulation → longitudinal measurement pipeline. Bilateral 64-element arrays operate at 500 kHz, 1 Hz pulse repetition, 60 ms pulses/6% duty cycle, 40 seconds on/20 off, 30 minutes per hemisphere. Visits are separated by at least seven days. The unfocused condition shuffles element delays while preserving delivered source energy. No feedback updates the stimulation based on EEG or fMRI.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Which deep circuit should be perturbed for chronic pain: a classical somatosensory relay or an action/arousal-linked thalamic region? The useful question is target specificity, not merely whether ultrasound can change a pain rating.

### 2. What is the method?

Compare CM, VPL, and unfocused sessions within participants, with participant blinding and counterbalanced order. Use daily baseline-relative numerical pain ratings to estimate temporal effects. Follow selected responders with EEG and longitudinal precision fMRI. The inspected passages do not specify randomized order allocation; investigators were unblinded during collection.

CM localization used atlas-based SCAN coordinates in 27 participants and individual functional maps in six. The active targets were roughly 9.3 mm apart on average. Individual anatomy/skull modeling is not equivalent to individualized functional target selection, and the study does not test whether the six personalized maps improve outcomes.

### 3. What is the method motivation?

SCAN interleaves with effector motor regions and connects strongly with CM. A network concerned with action, internal state, and arousal is a plausible pain-regulation target beyond primary sensory relay processing. Plausibility motivates the comparison; it does not establish that SCAN is necessary for analgesia or that CM-specific neurons were selectively engaged.

### 4. What data does it use?

Thirty-three participants, ages 22–80, mean 57.5 years, 26 female/7 male, with pain for at least three months and baseline NRS at least 3. Twenty-nine completed all three stimulation conditions; 28 had usable diaries for all three. Active-arm analyses include 30 CM and 32 VPL participants, with varying daily denominators. Stable medication was required; significant psychiatric illness was excluded, limiting direct psychiatric generalization.

The physiology substudy recruited four prior responders with greater than 30% pain reduction. All four contributed EEG; only two had adequate fMRI data. This enriched, tiny sample cannot estimate biomarker sensitivity/specificity across the trial population.

### 5. How is it evaluated?

Pain change is modeled relative to each session's baseline, accounting for repeated measures and order. Seven within-condition day tests receive Benjamini–Hochberg FDR correction because no single primary post-treatment day was designated. Between-target, active-versus-unfocused, and subgroup contrasts are exploratory with nominal p-values. Before–after significance alone is not a treatment–control difference; the paper additionally reports direct contrasts.

Sensory ratings, simulated dose adjustments, alternative day-1 tests, treatment random slopes, and a missing-control tipping-point analysis provide sensitivity checks. There is no formal sample-size calculation, held-out biomarker validation, or confirmatory causal mediation analysis.

### 6. What are the main results?

- CM pain reduction from its own baseline reached about 24% on day 1 (FDR p = .001), with significant days 1–4. VPL improvement emerged on days 5–7; day 7 was about 18% (FDR p = .019).
- The modeled CM–VPL difference on day 1 was about −13 percentage points of baseline-relative change (nominal p = .009); the advantage declined across the week. This is not a 13-point change on the raw NRS scale.
- CM versus unfocused: day 1 about −20 percentage points (p = .008); week-averaged −7 points, 95% CI −13 to −2 (p = .013). VPL's week-averaged contrast was −6 points, CI −12 to −0.2 (p = .041). These are nominal exploratory contrasts.
- Immediate post-session pain differences versus unfocused were not significant. Reported loudness/sensation ratings did not differ significantly; that does not by itself prove successful masking.
- Frontal relative delta power decreased after CM versus unfocused in four responders (BH p = .0124). Two fMRI cases showed increased SCAN/CM coupling alongside pain relief. Neither observation establishes prediction or mediation.
- Six of 33 reported mild transient adverse events; no serious adverse events were reported. Pre/post safety MRI in three individuals at an independent site showed no reported injury findings. Small, short-term observations do not establish long-term safety.

### 7. What is actually novel?

The value is a network-motivated active-target comparison with delayed symptom trajectories and exploratory cross-modal readouts. It is not the discovery of SCAN, the first general claim that motor systems modulate pain, demonstrated superiority of personalized functional mapping, or a closed-loop controller.

### 8. What are the strengths?

Within-person active and unfocused comparisons are more informative than an uncontrolled baseline change. The study follows delayed effects, reports sensory checks, distinguishes corrected from exploratory inference, and documents exact denominators and outcome-related missingness. Acoustic modeling and pressure sensitivity analyses make a genuine attempt to interrogate a dose confound rather than assuming equal source settings equal equal tissue exposure.

### 9. What are the weaknesses, limitations, or red flags?

- **Inference:** Small, single-blind, counterbalanced study with no single primary day or formal power calculation. Nominal multiple contrasts and heterogeneous pain diagnoses make this hypothesis-generating.
- **Missingness/carryover:** Two withdrawals were outcome-related, including the largest CM responder leaving before unfocused treatment. Likelihood-based mixed models do not automatically solve non-random missingness. Tipping-point analyses help under their specified assumptions; they do not recover the missing counterfactuals. Seven-day washout is not proof of absent carryover when some relief persists beyond a week.
- **Dose/localization:** VPL simulated peak pressure was 7.2% lower than CM. Adjusting for pressure left the estimated contrast similar, but near-collinearity, small samples, and simulation error prevent a clean experimental separation of location and effective dose. Adjacent targets also require careful off-target exposure characterization.
- **Mechanism:** fMRI used the bottom 20% of CM grayordinates ranked by pre/post connectivity-profile stability as a stimulation-responsive seed. Selection excluded behavioral outcomes and day 8, but reused pre/day-1 changes. Those maps are descriptive, not independent confirmation of network change. Two responder cases cannot adjudicate mediation or directionality.
- **Biomarkers/heterogeneity:** Four responder-only EEG recordings cannot distinguish CM engagement from general arousal or identify who will respond. ICD-10-based subgrouping is coarse. The approximately 25-year duration split comes from this cohort's upper tertile; the exploratory optimized cutoff was not significant against its permutation null (p = .36).
- **Independence:** Attune funded the study and supplied the device; authors disclose employment, equity, patents, and interests in targeting technology. Independent replication matters. Data are available on request rather than an openly rerunnable participant dataset.

### 10. What challenges or open problems remain?

Does CM retain its advantage under blinded, randomized, dose-characterized replication? Does individual functional mapping beat atlas targeting? Are physiological changes specific to analgesia, or to arousal, expectancy, or symptom relief itself? Do effects persist with repeated dosing, and do diagnosis-specific subgroups generalize beyond this sample?

### 11. What future work naturally follows?

Preregister a primary time window and clinically meaningful absolute pain/function endpoints; randomize order and blind operators where feasible. Cross target identity with well-characterized exposure and mapping strategy. Acquire pretreatment and early mediator measurements in responders and nonresponders, with independently defined seeds and prospective prediction. Test durability and repeated-dose safety rather than optimizing a best-day p-value.

### 12. Why does this matter for cabbageland?

It connects network neuroscience to an actual deep perturbation and a symptom trajectory, while exposing exactly where mechanism inference breaks. The transferable unit is not “increase SCAN connectivity.” It is a design that separately tests target choice, effective exposure, circuit engagement, state dependence, and clinical benefit.

### 13. What ideas are steal-worthy?

Measure the entire delayed response curve; neighboring targets can differ in timing rather than simply efficacy. Treat atlas versus individual mapping as a testable factor, not a branding distinction. Separate engagement markers from response predictors and mediators. Use pressure-aware target comparisons and explicit missing-counterfactual sensitivity analyses. Demand prospective device-response validation before a whole-brain model becomes a treatment policy.

### 14. Final decision

Preserve as a highly relevant, early clinical/network-neuroengineering experiment. The target-comparison signal merits replication; SCAN mediation, EEG prediction, individualized-target superiority, and a clinically portable duration cutoff remain unestablished.
