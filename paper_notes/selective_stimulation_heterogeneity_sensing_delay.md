# Treatment heterogeneity and the limits of selective closed-loop neural stimulation: a simulation study

## Basic info

* Title: Treatment heterogeneity and the limits of selective closed-loop neural stimulation: a simulation study
* Authors: Faraz Shamim; Raziya Akhtar Hussain; Rohan Gurung; Durgadatta Bhattarai
* Year: 2026
* Venue / source: bioRxiv preprint, version 1 posted December 17, 2026; not peer reviewed
* Link: https://doi.org/10.64898/2026.12.10.772983
* Date surfaced: 2026-12-18
* Why selected in one sentence: It separates severity from stimulation benefit, locates the level of exploitable heterogeneity, and stress-tests calibrated allocation against sensing delay without disguising simulation as therapeutic validation.

## Quick verdict

* Useful

Preserve as an experimental-design and controller-validation note, not as an efficacy result or deployable allocation algorithm. Its strongest contribution is separating between-system personalization from within-system event selection, then showing why stable input features cannot certify a changed sensing–actuation loop. Numerical sensitivity, endpoint trade-offs, internal-only protocol provenance, and unvalidated monitors keep the evidence below a biological-mechanism claim.

## One-paragraph overview

The authors simulate detected high-activity events in a stochastic Wilson–Cowan-type rate system and a six-variable Epileptor. They train outcome models on randomized stimulated/unstimulated histories, rank events by untreated severity or predicted treatment benefit, and allocate a limited stimulation budget. Paired simulated futures provide reference treatment effects unavailable in real patients. Benefit ranking sometimes helps, but in Wilson–Cowan the usable variation is mostly between parameter regimes rather than between events in one regime. A sensing delay can turn a nominally beneficial controller harmful while leaving its six pre-action summary features nearly unchanged; a calibrated abstention gate therefore keeps treating. Delivered-input and outcome monitors expose some failures, but with delay and excess false alarms. This is a controlled simulator counterexample, not a fitted disease model or clinical safety certificate.

## Model definition

### Inputs

The learner receives six features from the two seconds before the decision: log RMS amplitude, log total power, relative 5–15 Hz power, relative 15–30 Hz power, spectral centroid, and 20 ms-lag autocorrelation. Training histories have randomized treatment assignment with probability 0.5 and one observed outcome. Regime identity groups cross-validation; hidden simulator parameters are not learner inputs.

The Wilson–Cowan controller senses a high-pass-filtered field proxy, `0.5 E − 0.4 I`. A 20 Hz phase-targeted filter, rectification, gain, and input caps determine stimulation. The Epileptor reuses the controller structure with inhibitory actuation. These controllers are engineered, not learned policies.

### Outputs

Two outcome regressions estimate `m0(x)` and `m1(x)`: restricted time to sustained low activity without and with stimulation. Estimated benefit is `tau_hat(x) = m0(x) − m1(x)`; larger positive values mean shorter treated events. A ranking and budget determine which events are enabled. Separate abstention gates can withhold stimulation; sequential monitors can alarm and suspend it.

### Training objective (loss)

The T-learner fits outcome prediction separately in the randomized untreated and treated arms, then differences the predictions; it is not directly trained on each history's privileged paired-future effect. Gradient-boosted regression is primary, ridge regression an alternative, with a fixed hyperparameter grid and regime-grouped cross-validation. The inspected main methods do not specify the exact gradient-boosting loss or tuning grid; these were not independently checked in supplementary material or code. Ridge is the squared-error/L2-regularized regression family, but its chosen penalty is not established here.

The policy objective is separately to reduce mean restricted duration under an allocation budget. Count matching treats the top half of eligible histories. Primary input matching uses realized integrated input retrospectively, so that comparison is not itself a deployable prospective budget rule.

### Architecture / parameterization

Standard heterogeneous-treatment-effect meta-learning around mechanistic simulators: two gradient-boosted outcome regressors or ridge regressions, score-based allocation, and optional point, bootstrap, isotonic, conformal, or Learn-then-Test (LTT) gates. The LTT gate tests positive mean benefit across five score slices with regime-level augmented inverse-probability-weighted pseudo-outcomes. Its approximate 0.10 error control is for certifying nonbeneficial slice means under exchangeability, not individual-event harm. Monitoring uses feature statistics, delivered input, outcome residuals, or an idealized phase-error signal in CUSUM charts.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

When detected events exceed a stimulation budget, severity does not tell us which events treatment will improve. Even a correctly calibrated selection rule can become harmful if the sensing-to-stimulation relation changes after calibration. The additional question is whether useful benefit variation exists within the subject/session where event selection would actually operate.

### 2. What is the method?

Generate randomized training histories and independent training/calibration/test regimes. At test time, branch each eligible history into treated and untreated continuations using common future noise. Independent future banks evaluate policies and construct privileged reference rankings. Compare learned benefit, severity, random, treated-outcome, and reference selection; then perturb sensing/actuation, decompose heterogeneity, and test monitors. Parameter regimes are numerical systems, only loosely analogous to subjects or sessions.

### 3. What is the method motivation?

Allocation requires a treatment contrast, not prognosis. Paired simulation supplies a low-variance reference for that distinction. Within/between-regime decomposition tests whether apparent personalization really supports moment-to-moment intervention. Delay tests conditional shift: feature distributions can look familiar while the controller delivers a different intervention.

### 4. What data does it use?

Only synthetic data; no patient, animal, or externally fitted recording dataset. The primary study has 20 independently seeded Wilson–Cowan cohorts and 12 per Epileptor controller, each with 1,024 training, 256 calibration, and 256 test regimes contributing four pre-action histories before eligibility filtering. Wilson–Cowan produces 9,066 eligible test histories. Later experiments include 16 histories per regime and longer horizons. The inferential replication unit is the independently seeded cohort, not each future branch.

### 5. How is it evaluated?

Primary endpoint: restricted time within a 10-second/model-time horizon until activity remains below threshold for 251 consecutive samples. Five internally prespecified contrasts use cohort-level 99% t intervals and Holm-adjusted tests. The ±0.25 Wilson–Cowan model-second practical-equivalence band is not physiologically grounded. Two subsequent exploratory suites examine within-regime selection, phase/input controls, horizons, numerical refinement, and stream monitoring. Their own test families are adjusted, but reported extension intervals are marginal, not simultaneous. A priori Epileptor controller A must be distinguished from development-selected controller B.

### 6. What are the main results?

- **Allocation is configuration-dependent.** In Wilson–Cowan, benefit rather than severity ranking shortens events by 0.055 model seconds at 256 training regimes with count matching (99% CI 0.012–0.097), 0.127 with retrospective input matching, and 0.123 at 1,024 regimes. These gains are small relative to the 0.535 model-second always-enable benefit. Epileptor A reverses the ranking advantage: severity is better by 0.023 second-equivalents. Its learned benefit score is nearly uninformative.
- **The baseline matters.** In the secondary Wilson–Cowan comparison at 256 regimes, learned benefit gains only 0.023 model seconds over random; predicted treated-outcome ranking gains 0.053. Beating severity is not proof of superior treatment-effect learning.
- **The level matters.** Exploratory Wilson–Cowan within-regime allocation is equivalent to matched random (duration difference +0.004; 90% CI −0.004 to 0.012; margin ±0.05 model seconds). In contrast, Epileptor B within-regime benefit selection shortens events by 0.154 second-equivalents versus random. Neither result generalizes to all controllers or biological subjects.
- **Calibration does not survive arbitrary loop changes.** At 25 ms sensing delay, nominally calibrated LTT lengthens events by 0.152 model seconds versus never stimulating (primary 99% CI 0.019–0.286). Only eight of 20 cohorts select any events; all eight selected sets become net harmful. The novelty filter flags about 0.71% of delayed histories versus 0.73% nominal.
- **Matching amount does not isolate phase.** Fixed-input pulse trains harm at every one of eight assigned phases, whereas a comparable-input amplitude-modulated controller helps. Timing, waveform, and state dependence remain incompletely separated.
- **Monitoring is not solved.** At a half-event treatment policy, a delivered-input monitor detects the large 25 ms shift quickly but rarely detects a harmful 10 ms shift. Outcome monitoring catches more small-delay failures but can take hundreds of events. All sequential monitors exceed their nominal 5% false-alarm target on fresh data.

### 7. What is actually novel?

The useful package joins budgeted allocation, the level of treatment-effect heterogeneity, controller-dependent benefit, and post-calibration operational failure in one simulator study. T-learners and calibrated abstention are existing machinery; feedback delay causing amplification is also prior knowledge. Treat the paper as an explicit stress-test design, not a new universal control law.

### 8. What are the strengths?

Independent regimes and future banks, cohort-level inference, randomized training assignment, reference rankings, and matched-budget baselines make several easy shortcuts harder. The authors distinguish primary from exploratory evidence, expose the disappointing treated-outcome comparator, experimentally fix delivered input in a follow-up, and report false alarms and numerical problems rather than suppressing them.

### 9. What are the weaknesses, limitations, or red flags?

- No external biological validation. Wilson–Cowan high-activity events are not clinically defined seizures; Epileptor second-equivalents are not physiological seconds or interchangeable with Wilson–Cowan units.
- The 10-second endpoint truncates 70.6% of untreated Wilson–Cowan futures. Longer horizons weaken the severity–benefit correlation. Shorter events coexist with increased activity burden and recurrence: optimizing the headline endpoint is not unambiguously beneficial.
- Wilson–Cowan is not step-converged at the primary 1 ms resolution. Refined simulations preserve important signs but alter effect sizes; agreement with the finest tested step does not establish its absolute convergence.
- The primary protocol has no external timestamp or public registration. Extensions were designed after primary results; the second follows the first and uses its results, including an equivalence margin. Their private-platform timestamps are not public preregistration.
- Input matching in primary comparisons uses realized future input; it is an analysis comparator, not an online energy budget. Integrated model input is not calibrated optical power, heat, or charge.
- LTT harm rests on eight selecting cohorts and a slice-average guarantee, not an individual guarantee. The idealized phase-error monitor assumes access to undelayed timing that may be unavailable. Other monitors are neither well calibrated nor validated safety devices.

### 10. What challenges or open problems remain?

Can real within-subject randomized data identify exploitable event-level benefit, distinct from stable between-subject differences? Can prospective dose budgets and multivariate outcomes be optimized without hidden future information? Can monitoring detect changes in intervention effect quickly enough while controlling false suspension on genuinely fresh subjects and devices?

### 11. What future work naturally follows?

Externally replicate the simulation with verified numerical convergence, then constrain it with perturbation recordings. Predefine the estimand, horizon, competing outcomes, controller, and within/between-subject validation split. Where justified, randomize stimulation among eligible events and estimate treatment-effect variation with adequate repeats. Log delivered commands, timing, and dose; compare monitors on new subjects/sessions with their actual false-alarm cost. These are proposed experiments, not results of this paper.

### 12. Why does this matter for cabbageland?

It sharpens what personalized or closed-loop stimulation must earn. A score can identify responsive systems without identifying responsive moments, and a useful representation can remain statistically stable while the intervention fails. This complements [experimental cortex-wide control](cortex_wide_perturbome_closed_loop_control.md), which measures input-to-state leverage, and the [individualized sEEG/DBS workflow](individualized_dbs_seeg_target_identification.md), which tests candidate benefit within patients. Neither state steering nor simulator allocation substitutes for symptom improvement.

### 13. What ideas are steal-worthy?

Partition benefit variation at the intended intervention level before investing in a selector. Keep random, severity, treated-outcome, and privileged-reference baselines visible. Separate calibration of decision scores from validation of the physical sensing–actuation pathway. Audit delivered interventions and competing outcomes, not feature novelty alone. Stress-test latency, sensor gain, waveform, budget realism, and numerical resolution separately rather than hiding them inside one robustness score.

### 14. Final decision

Keep as useful computational-control and neuroengineering methodology. Strong enough to improve experimental questions and baseline design; not strong enough to choose clinical stimulation settings or claim seizure control. Inspection used the full main-paper PDF, including methods, results, tables, figure captions, discussion, limitations, and availability statement. The separate supplement route returned HTTP 403; supplementary files, figure pixels, linked [analysis repository](https://github.com/faraz-shamim/closed-loop-optogenetics), and simulated outputs were not independently audited or reproduced. No listening audio requested or generated.
