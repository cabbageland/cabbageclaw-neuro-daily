# The shape of relief: cluster-free EEG microstates, unlike band power, follow the analgesic course of neuromodulation within single patients

## Basic info

* Title: The shape of relief: cluster-free EEG microstates, unlike band power, follow the analgesic course of neuromodulation within single patients
* Authors: Daria Kleeva; Yulia Kochenkova; Anastasia Afonina; Gurgen Soghoyan; Olga Grigoreva; Nikita Kozulin; Artur Biktimirov
* Year: 2026
* Venue / source: medRxiv preprint, version 1 posted December 15, 2026; not peer reviewed
* Link: https://doi.org/10.64898/2026.12.14.26370456
* Date surfaced: 2026-12-19
* Why selected in one sentence: It combines a cluster-free EEG representation with opposite-course transitions and non-analgesic stimulation controls to ask whether a slow state marker tracks relief rather than amplitude gain or elapsed session time.

## Quick verdict

* Highly relevant

Preserve as a confound-aware state-estimation method and experimental-design reference, not a validated pain decoder. The most useful result is the combination of graded topographical geometry, cluster-count ablation, and controls that feel stimulation without obtaining relief. Six clinical participants, retrospective preprocessing, report-defined block endpoints, and a modest external dataset leave prospective monitoring and closed-loop utility unproven.

## One-paragraph overview

The authors replace discrete EEG microstate labels with the second moment of unit-norm, narrow-band scalp maps sampled at global-field-power peaks. This keeps spatial composition while removing each map's global amplitude and avoiding arbitrary cluster boundaries. They compare the representation with power, covariance, and discrete/graded microstate baselines in simulations, a public thermal-pain dataset, and six phantom-limb-pain patients receiving implanted peripheral-nerve or dorsal-root-ganglion stimulation. The core test asks whether feature trajectories reverse when pain returns versus subsides, rather than merely distinguish early and late recording blocks. Three clinically defined responders separate from three controls, including two useful ineffective-stimulation cases. This is evidence about retrospective measurement under specific protocols, not a stimulation policy, a universal pain signature, or identified cortical causal dynamics.

## Model definition

### Inputs

Artifact-cleaned EEG; theta 4–8 Hz, alpha 8–13 Hz, and beta 13–30 Hz; static resting anchors; and gradual stimulation-transition blocks. Clinical features use non-overlapping 20-second windows; the public thermal-pain analysis uses four-second windows within stepped plateaus. Intervention order supplies expected return/suppression directions. Clinical status and block endpoints come from patient reports recorded independently of EEG, rather than an EEG-derived outcome label.

### Outputs

Window-level feature matrices/vectors; block change vectors; a subject-level opposition index; held-out-block trajectory projections; and exploratory shared beta-topography expression. These are not calibrated pain scores, response probabilities, diagnostic classifications with established operating thresholds, or commands to a stimulator.

### Training objective (loss)

There is no end-to-end supervised clinical decoder loss for the core representation. Resting principal directions maximize captured peak-map variance; each feature's temporal slope is fit by ordinary linear regression. A Ledoit–Wolf shrinkage covariance of consecutive feature differences estimates noise for whitening. The opposition index is an evaluation statistic, not a control reward optimized online. Additional comparisons use shrinkage LDA; exploratory cross-person readout templates are derived from other responders' pain-signed changes. Thus “without decoder training” does not mean without estimated parameters, clinically supplied direction signs, or data-dependent templates.

### Architecture / parameterization

At each narrow-band GFP peak, normalize the scalp vector x to unit length and average P = mean(xxᵀ) within a window. P is polarity-invariant and retains second-order spatial structure, not amplitude. Project onto up to six resting principal topographies per band; concatenate upper-triangular entries, weighting off-diagonals by √2, across three bands. Scale coordinates by resting-anchor variability. For each gradual block, regress features on normalized time and whiten the slope with half the shrinkage covariance of successive feature differences, pooled across within-subject blocks. The opposition index is minus the mean cosine between return and suppression slope vectors: positive means reversing components dominate shared drift. Leave-one-block-out axes visualize individual trajectories. The separate leave-one-responder-out beta readout projects onto templates derived from the other responders.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Slow symptom changes unfold alongside vigilance, impedance, and session-time drift. Stimulation can also change EEG amplitude or sensation without providing benefit. A marker that separates ON from OFF can therefore identify the intervention or recording order rather than the therapeutic state. Discrete microstate classes add another problem: smooth spatial changes can remain invisible until a class boundary is crossed.

### 2. What is the method?

Compare opposite-course trajectories instead of trusting separated resting snapshots. Represent narrow-band spatial composition continuously through P, contrast it with amplitude-bearing and hard-clustered alternatives on the same recordings, and test clinical responders against controls lacking reliable relief. First-difference whitening is intended to avoid counting nonlinear state-trajectory curvature as noise, which can suppress the signal under residual-based whitening. That reasoning depends on smooth trends and appropriate short-timescale noise behavior; differencing is not automatically unbiased for arbitrary autocorrelated EEG features.

### 3. What is the method motivation?

Unit normalization removes global gain; a continuous second moment avoids a chosen cluster count; opposite-direction transitions distinguish shared time drift from state-linked reversal. None alone establishes symptom specificity: intervention-linked spatial artifacts or expectancy can also reverse. The non-analgesic stimulation cases are therefore important controls, not decorative additions.

### 4. What data does it use?

- Multi-source simulations varying state change, amplitude gain, drift, and trajectory shape.
- OpenNeuro ds008349: the first 12 participants by ID with all four required recordings complete. Rated/passive heat and rated/passive aversive sound use nine 44–64-second intensity plateaus per approximately eight-minute run. EEG was recorded from 63 channels; 51–60 survived cleaning per participant.
- Six adults with chronic phantom-limb pain: five upper-limb median-nerve PNS recipients and one lower-limb DRG recipient. Three PNS patients reliably improved; controls comprised an intermediate responder, a PNS patient sensing current without reliable relief, and a DRG patient with suboptimal coverage. Clinical transitions lasted 8–35 minutes, with ON/OFF/device-specific sham and two session orders.

The control group is heterogeneous and not a matched randomized cohort. All three responders are upper-limb PNS patients; broad cross-modality generalization is not demonstrated.

### 5. How is it evaluated?

Nine feature families, exact group partitions and block-direction assignments, held-out-block projections, cluster-count sweeps K = 4–8, matrix ablations, and robustness analyses. The six-person group comparison has only 20 three-versus-three partitions: its minimum one-sided p is .05. The primary responder direction test has 32 distinct assignments: minimum p is .03125. Public-data comparisons use exact within-subject/sign-flip tests, pain-to-confound distance ratios, drift classification, and scalp-map smoothness/dipolarity. Cross-person beta-template evaluation excludes the held-out responder from template construction, but remains internal to this small cohort.

### 6. What are the main results?

- Clinical P opposition values: +.17, +.21, +.30 in responders versus −.39, −.02, −.59 in controls. Exact group p = .05; predicted-direction p = .031; 8/8 informative responder blocks follow the expected direction versus 1/7 control blocks.
- Non-analgesic PNS sensation yields positive opposition for amplitude-bearing baselines but not P. This is a useful counterexample to equating stimulation detection with relief detection.
- Five-template graded metrics also separate groups, but only K = 5 preserves all six index signs across the tested cluster counts. Hard labels fail the clinical group/direction tests. The full/off-diagonal representation supports the spatial-geometry interpretation.
- In rated thermal pain, P is positive in 10/12 participants, median opposition .035, p = .023; hard labels fail. **Power baselines also track these heat steps.** This contradicts a universal reading of “unlike band power.”
- P reduces, but does not eliminate, confound information: median within-run drift AUC .900 versus .975 for absolute power; rated-versus-passive run AUC .978 versus 1.000. This is relative robustness, not drift invariance.
- Passive heat lacks consistent opposition. Rating/attention and subjective intensity therefore need disentangling. Shared beta templates preserve three-versus-three separation internally; that is not independent external validation of a fixed clinical template.

### 7. What is actually novel?

The useful combination is a cluster-free normalized peak-map second moment, opposite-course testing, difference-based whitening, and explicit stimulation-gain/drift controls. PCA, shrinkage covariance, continuous topographical representations, and held-out projections are not individually new. Spatial rotations describe the chosen scalp representation; they do not by themselves establish a neural state-space mechanism or identify a network input matrix.

### 8. What are the strengths?

Same-recording baseline comparisons; ineffective-but-perceptible stimulation controls; finite-sample p-value floors reported openly; separation of resting-basis estimation from gradual blocks; cluster-count and off-diagonal ablations; and an external non-implanted dataset. The main-paper full PDF was accessible and inspected, including selected methods/results, relevant figure captions, discussion, limitations, and availability text. This note is based on direct full-text inspection.

### 9. What are the weaknesses, limitations, or red flags?

- Six patients cannot establish population sensitivity, specificity, prevalence, or durable clinical utility. Three responders are not three independent validation cohorts.
- Block endpoints depend on reports of return/relief, without continuous clinical pain ratings. Neural-trajectory shape cannot be checked directly against symptom-trajectory shape.
- Sham is device/patient specific: responders receive active non-therapeutic settings, while some controls receive zero current. Sensation/expectancy are not uniformly matched; the protocol does not identify a clean causal analgesia mechanism.
- Offline ICA spans a patient's recordings, noise covariance pools transition blocks, and zero-phase filtering uses future samples. Held-out projection axes do not make the entire pipeline prospectively held out or deployable in causal time.
- Resting bases, preprocessing choices, temporal slopes, and exploratory templates are fitted despite the “no decoder training” framing. Multiple exploratory comparisons need prospective confirmation.
- Rated-versus-passive conditions alter task demands as well as the putative readout context. High residual drift/run AUCs rule out an invariance claim.
- Template-head dipole fits are not individualized source identification or causal localization. Clinical EEG cannot be shared publicly; the availability statement names the public dataset but provides no explicit analysis-code repository. Separate supplementary tables, raw data, and code were not audited.

### 10. What challenges or open problems remain?

Can a frozen representation retain symptom specificity in later sessions and unseen patients? Does it distinguish pain from attention, rating, expectation, movement, or changes in stimulation sensation? Is first-difference calibration stable under real temporal autocorrelation and device drift? Does a symptom-aligned feature change before benefit, or merely accompany the report? None is resolved by retrospective opposition.

### 11. What future work naturally follows?

Pre-register a fixed template and threshold; calibrate using past-only data; evaluate chronologically held-out sessions with causal filtering and automated artifact handling. Collect continuous symptoms and physiology, randomize safe block orders, and match sensations across effective/ineffective stimulation. Compare with competitive supervised and covariance decoders under identical splits. Only then test whether feedback using this readout improves independently measured outcomes over matched open-loop treatment. These are our proposals, not demonstrated extensions.

### 12. Why does this matter for cabbageland?

Adaptive neuromodulation needs state variables that survive intervention-induced confounds, not merely classify device settings. This paper improves the measurement question and offers a tractable alternative to hard EEG microstates. It does not establish controllability, the causal therapeutic target, or benefit from optimizing the marker. Keep state estimation, input-to-state identification, and symptom-linked target selection as separate modules.

### 13. What ideas are steal-worthy?

- Evaluate opposite-course change and ineffective-but-perceptible stimulation before trusting an ON/OFF biomarker.
- Benchmark normalized spatial second moments against discrete clustering, amplitude-bearing covariance, and competitive decoding on identical data splits.
- Measure remaining confound information rather than declaring robustness from normalization alone.
- Report the attainable exact-test floor and the number of independent people—not just many correlated windows.
- Treat retrospective sign consistency as a candidate-screening result; require frozen chronological validation before making it a controller objective.

### 14. Final decision

**Keep.** Highly relevant as a representation/validation-design paper with a useful negative-control argument. Do not cite it as proof of a universal pain signature, a causal cortical analgesia mechanism, population diagnostic accuracy, or working closed-loop therapy.
