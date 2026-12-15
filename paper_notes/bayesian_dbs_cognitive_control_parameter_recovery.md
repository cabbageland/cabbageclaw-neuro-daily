# Real-time Bayesian optimization of deep brain stimulation for personalized cognitive control enhancement

## Basic info

* Title: Real-time Bayesian optimization of deep brain stimulation for personalized cognitive control enhancement
* Authors: Evan M. Dastin-van Rijn; Elizabeth M. Sachse; Michelle Buccini; Bradley Angstadt; Jonathan Bennek; Megan E. Mensinger; Alik S. Widge
* Year: 2026
* Venue / source: Journal of Neural Engineering; publisher-hosted accepted manuscript, first-publication date December 14 in Europe PMC metadata
* Link: https://doi.org/10.1088/1741-2552/aece39
* Date surfaced: 2026-12-15
* Why selected in one sentence: It tests prospective amplitude optimization against space-filling search and separate follow-up behavior, while exposing the distinction between recovering an effective setting and improving on a standard one.

## Quick verdict

* Highly relevant

Preserve as translational optimization methodology, not clinical efficacy evidence. A behavioral readout changes quickly enough to support prospective search, and chosen settings work in separate sessions. The result is parameter recovery with performance comparable to a known default; six analyzed optimization animals, a scalar speed objective, and no psychiatric outcome sharply limit the personalization claim.

## One-paragraph overview

Rats perform an uncued rule-switching task while receiving unilateral mid-striatal DBS-like stimulation. The authors first establish that reaction-time effects can turn on and off within task blocks and vary with stimulation parameters. A separate cohort then receives amplitudes selected trial by trial by a Gaussian-process Bayesian optimizer, interleaved with sessions using a Sobol space-filling sequence. Separate OFF, standard 300-μA, and optimized-amplitude sessions test the selected settings. Both active conditions improve reaction time without a significant group accuracy effect, but optimization does not establish superiority over the standard setting. Post hoc response surfaces show why the objective matters: amplitudes that best improve reaction time need not best preserve accuracy or minimize initiation delay.

## Model definition

### Inputs

- **Online response model:** Per-rat pairs of stimulation amplitude and log reaction time, accumulated across trials. The searched amplitude range is 0–350 μA. Neural activity, symptoms, rule identity, and a latent patient state are not online predictor inputs described in the main methods.
- **Behavioral inference:** Trial choices, reaction times, cue/location values, and reward history for a reinforcement-learning drift-diffusion model (RLDDM).
- **Post hoc models:** Space-filling amplitudes paired separately with log reaction time, log initiation delay, and binary accuracy.

### Outputs

- A GP response surface with predictive uncertainty; the acquisition rule proposes the next amplitude. The final GP's minimum supplies the follow-up amplitude.
- RLDDM estimates of learning/decision variables and stimulation-related changes, including drift rate, boundary separation, bias, and non-decision time. These are inferred behavioral parameters, not measured neuronal mechanisms.
- Post hoc outcome surfaces and Pareto-optimal trade-offs. These were not deployed as an online multi-objective policy.

### Training objective (loss)

The online intervention objective is to minimize reaction time, modeled after log transformation. GP fitting updates a surrogate from observed amplitude–response pairs; acquisition balances exploration and exploitation rather than merely selecting the lowest observed trial. The main methods do not explicitly specify the online surrogate's likelihood-fitting objective, so do not silently substitute the separately documented post hoc objective.

For post hoc continuous outcomes, `SingleTaskGP` models with RBF kernels and optimized hyperparameters use `ExactMarginalLogLikelihood`; binary accuracy uses a Bernoulli `SingleTaskVariationalGP` and `VariationalELBO`. The RLDDM combines reinforcement-learning value updates with a drift-diffusion decision process and posterior predictive checks; full fitting details and statistical formulas rely on prior work/supplemental material not independently audited here. Mixed-effects outcome tests are evaluation models, not the optimizer's reward function.

### Architecture / parameterization

A per-animal black-box response GP, not a brain-network dynamics model. The online GP uses an iterated Brownian bridge kernel with boundary-avoiding behavior and a custom sigmoidal mean; the paper gives kernel parameters β = 20 and ε = 50. Search starts at 175 μA. Thirty percent of subsequent samples use GIBBON acquisition; seventy percent are sampled from a mean/variance Pareto front. That acquisition-space Pareto front is distinct from the later accuracy–speed trade-off analysis.

Amplitude changes occur during the inter-trial interval; computations typically take under one second. The methods specify an update 3 s into the interval, while the Results description says 3.5 s. Neither number denotes a neural-feedback sampling rate. The experiment optimizes amplitude, not contact, frequency, and pulse width jointly. The companion RLDDM maps learned light/side values to drift and bias with a decision boundary; it does not drive stimulation online.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Can noisy but rapidly measured task behavior support reliable within-subject stimulation programming? A group-average stimulation effect does not guarantee that an optimizer can find an effective setting for an individual, particularly when the per-trial effect is small.

### 2. What is the method?

Establish reversible block-based effects; test amplitude/frequency sensitivity; then prospectively search amplitudes in another cohort. Five optimization sessions of 155 trials each produce 775 BO observations per rat. Five Sobol space-filling sessions are interleaved, making ten search/comparator sessions. Afterwards, five sessions per condition compare OFF, standard 300 μA, and the selected individualized amplitude. This separates selecting a setting from testing its later effect, although the follow-up condition sequence is predefined rather than fully randomized.

### 3. What is the method motivation?

An optimizer is useful only if its feedback signal responds on the timescale on which settings change. Here, rapid reversibility and within-session parameter sensitivity make behavioral search plausible. The boundary-aware GP and mixed acquisition strategy address noisy, small effects and optima near a search boundary; they do not establish that reaction time is the right clinical utility function.

### 4. What data does it use?

Long-Evans rats, including both sexes, trained to alternate between light-cued and spatial rules after five consecutive correct choices. Each trial has a 3-s response limit and a 7-s inter-trial interval. The main methods list 26 animals obtained; the abstract reports 15 for acute effects. Optimization methods describe seven rats, but the reported optimization results and outcome surfaces use six; the inspected main article does not explicitly reconcile those counts.

Electrodes target the right mid-striatum, with anatomical localization by postmortem histology. Stimulation uses charge-balanced biphasic pulses, 50 μs per phase; the parameter-sensitivity experiment tests 20/130 Hz and selected 100–300-μA amplitudes. This is trained-animal behavior without a psychiatric disease cohort, simultaneous circuit recording, or clinical symptom endpoint.

### 5. How is it evaluated?

- Within-session ON/OFF blocks, continuous stimulation comparisons, and selected parameter contrasts; generalized linear mixed models account for repeated rats, sessions, and task protocols.
- RLDDM posterior predictive checks and stimulation-related latent parameter estimates.
- Interleaved BO versus Sobol search, bootstrap agreement between final amplitude recommendations, and convergence to each method's own eventual recommendation.
- Separate continuous OFF/standard/optimized follow-up sessions; accuracy checked alongside reaction time.
- Post hoc GP response surfaces for three outcomes to inspect trade-offs, not a prospective multi-objective intervention test.

The stated threshold is .0083 for six behavioral outcomes and .025 for the two-outcome optimization follow-up. Repeated trials are not additional independent animals.

### 6. What are the main results?

- Acute stimulation reduces reaction time by an estimated 59 ms; continuous stimulation by 61 ms. The Discussion places reaction-time effect sizes around Cohen's d = .13–.15 for the block/variable-parameter experiments: statistically precise does not mean a large trial-level effect.
- In the six reported optimization animals, selected amplitudes are nonzero and agree broadly with space-filling recommendations. Convergence toward the final recommendation is faster under BO, but the final GP minimum is not known ground truth.
- Follow-up standard and optimized stimulation both reduce reaction time versus OFF, with reported reductions exceeding 52 ms and p < .014. Effects are comparable; there is no demonstrated advantage of individualized settings over 300 μA. Neither shows a significant accuracy effect, which is not an equivalence or noninferiority test.
- RLDDM fits associate stimulation with greater drift and a lower decision boundary, without a substantial bias/non-decision-time effect. These support a model-based behavioral account, not circuit mediation.
- Post hoc multi-outcome surfaces suggest that maximal speed can come with slightly worse accuracy or initiation delay. The preferred amplitude depends on the objective.
- The variable-parameter Results call a 200-μA accuracy contrast significant at p = .031. That is nominal and does not meet the methods' stated six-outcome Bonferroni threshold of .0083. It should not be promoted as correction-surviving evidence.

### 7. What is actually novel?

The prospective experimental chain under low signal-to-noise: validate a fast response, run individualized adaptive search with an interleaved comparator, then test the selected setting separately. The GP and acquisition ingredients are established. The authors explicitly describe the main success as parameter recovery, not proof of superior cognition relative to standard stimulation.

### 8. What are the strengths?

Real online actuation rather than retrospective simulation; an active search comparator; explicit fast-on/fast-off testing; follow-up outside the search data; amplitude bounds; and a useful demonstration that different outcomes favor different settings. The authors disclose the comparable default performance, small effect size, and fixed-order design rather than hiding them behind a personalization headline.

### 9. What are the weaknesses, limitations, or red flags?

- **Small biological sample / reporting:** Six analyzed optimization animals; seven appear in the methods without an explicit reconciliation. Both sexes are included, but the inspected main text does not establish sex-stratified performance.
- **Order and drift:** OFF/ON/block and later OFF/ON/OPT sessions use predefined sequences. Pseudorandom task protocols and reversibility checks help, but do not eliminate practice, session, motivation, or adaptation confounding. Online amplitude-only GPs lack explicit state/time covariates.
- **Objective mismatch:** Reaction time is not an established psychiatric-benefit surrogate in these rats. Accuracy nulls do not certify preservation, and post hoc trade-offs show why a scalar speed objective is incomplete. Omissions are excluded from the principal RT analysis, making separate omission monitoring important.
- **Benchmark circularity:** Convergence is distance to the eventual fitted recommendation. Agreement between BO and space-filling GPs is useful corroboration, not proof of a unique global optimum or clinical optimality. The claimed five-day versus historical 48-day discovery contrast is not a randomized, matched-budget efficiency trial; five comparator sessions are also collected here.
- **Mechanistic limits:** No neural network state or mediator is recorded. RLDDM parameters are interpretation conditional on that model, not proof of a specific circuit change.
- **Translation:** Healthy trained rats, one implant region, one search dimension, no disease-specific symptoms, and limited follow-up. “Chronic” here concerns continuous stimulation in task sessions, not months of psychiatric care. Human carryover can break the rapid-response assumption.
- **Statistics / reproducibility:** A nominal .031 accuracy result conflicts with the stated correction; supplemental formulas and code were not audited. A study can be useful without accepting every inferential label.

### 10. What challenges or open problems remain?

Identify a clinical utility function with validated links to symptoms; handle delayed effects, drift, omissions, and safety; search contacts and multiple waveform parameters without exploding burden; and determine whether personalization beats a strong standard at a matched number of observations. Show that behaviorally effective settings engage the intended circuit rather than merely improving a convenient task score.

### 11. What future work naturally follows?

Prospectively compare a strong default, Sobol/random search, and BO under equal budgets and randomized schedules. Evaluate held-out sessions and delayed outcomes. Test constrained or multi-objective BO with prespecified accuracy, omission, tolerability, and energy limits. Add explicit time/state covariates, carryover-aware sampling, and neural recordings to link the behavioral response surface to circuit engagement. These are proposed extensions, not demonstrated results.

### 12. Why does this matter for cabbageland?

It makes the sensing–objective–search interface concrete. A good algorithm cannot compensate for a surrogate that reacts too slowly or rewards the wrong behavior. This is directly relevant to interventional-psychiatry programming and useful alongside sham-aware sEEG target search and experimentally identified network controllers. The paper does not test hypnosis, CBT augmentation, depression treatment, or neural state estimation.

### 13. What ideas are steal-worthy?

- Require a readout latency/reversibility experiment before designing the optimizer.
- Keep an interleaved, nonadaptive sampling arm so the response surface is not seen only through the optimizer's preferred samples.
- Retest the chosen setting separately and report whether it beats, matches, or merely recovers a known default.
- Distinguish acquisition uncertainty trade-offs from clinical outcome trade-offs.
- Show multiple outcome surfaces before declaring an optimum; use prospective constraints rather than relying on nonsignificant collateral outcomes.

### 14. Final decision

**Preserve as highly relevant optimization methodology with bounded translational claims.** Full-text inspection used the publisher's [accepted manuscript](https://iopscience.iop.org/article/10.1088/1741-2552/aece39/pdf): main methods, results, discussion, relevant captions, and disclosures. Separate supplemental tables, figure pixels, raw data, and the linked [data/code repository](https://github.com/tne-lab/Rat-Optimization-Paper) were not audited, and results were not reproduced. Industry consulting/nonfinancial device-company support and related patents are disclosed. Keep the contribution as validated behavioral feedback plus prospective parameter recovery—not an established neural biomarker, globally optimal controller, or superior personalized psychiatric therapy.
