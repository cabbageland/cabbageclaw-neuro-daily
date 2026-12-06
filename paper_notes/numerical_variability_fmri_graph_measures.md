# Numerical variability of functional MRI graph measures

## Basic info

* Title: Numerical variability of functional MRI graph measures
* Authors: Mina Alizadeh, Yohan Chatelain, Gregory Kiar, Tristan Glatard
* Year: 2026
* Venue / source: PLOS One 21(12), e0363667; published December 4, 2026
* Link: https://doi.org/10.1371/journal.pone.0363667
* Date surfaced: 2026-12-06
* Why selected in one sentence: It isolates numerical uncertainty upstream of functional-network inference, a neglected prerequisite for trusting network-derived biomarkers or intervention choices.

## Quick verdict

* Useful

A concrete methods keep, not a new clinical biomarker or control algorithm. The empirical graph-measure sensitivity analysis is stronger than the downstream headline: the 17.7% significance-flip figure is model-based propagation over selected near-threshold configurations, not an observed failure rate across published studies. The steal-worthy move is to audit the measurement pipeline before optimizing decisions built on its output.

## One-paragraph overview

The authors hold participants' images, pipeline versions, and processing settings fixed while injecting tiny stochastic perturbations into mathematical-library function outputs during repeated fMRIPrep executions. They then construct functional-connectivity graphs and compare the resulting within-person numerical spread with between-person spread. Sensitivity varies by graph metric, brain region, correlation threshold, and motion-regression choice. First-order error propagation and a moment-matched Beta distribution translate those empirical variability ratios into illustrative probabilities that a nominal p-value crosses .05. This separates a measured computational perturbation effect from an assumed downstream statistical consequence; neither establishes treatment-response prediction or stimulation-target instability.

## Model definition

### Inputs

PPMI resting-state fMRI and anatomical images from 147 Parkinson's disease participants and 38 healthy controls; fixed fMRIPrep 23.2.1 settings; ten independent Monte Carlo Arithmetic realizations per participant. Regional extraction uses the 100-region, seven-network Schaefer cortical atlas, 6-mm smoothing, and time-series standardization. Two variants retain or regress six rigid-body motion parameters. Pearson correlations become binary undirected graphs at absolute-correlation thresholds .05, .1, .2, .3, .4, and .5.

### Outputs

Local degree, clustering, betweenness, and eigenvector centrality; global small-worldness and average shortest path length; their numerical and population variability; and the numerical–population variability ratio, NPVR = sigma_num / sigma_pop. A separate statistical propagation layer estimates uncertainty in test statistics/p-values and significance-crossing probabilities. No patient-response prediction, latent neural state, or stimulation action is emitted.

### Training objective (loss)

No new trainable predictor, decoder, or intervention policy is introduced. Nuisance regression removes six motion covariates; it is not trained against disease or treatment labels. NPVR is a descriptive variability estimator, not an optimized loss. The downstream Beta distribution is fitted by matching its mean to the nominal p-value and variance to propagated p-value uncertainty, rather than by learning from observed clinical or replication outcomes.

### Architecture / parameterization

A preprocessing–correlation–graph-statistics pipeline plus an analytic uncertainty model. Fuzzy libmath uses Verificarlo random rounding on elementary mathematical-library outputs such as exp/log/sin/cos, at native virtual precision of 24 bits for binary32 and 53 for binary64. This does not instrument every floating-point operation or exhaust all possible hardware/software differences. Numerical variance averages within-subject variance across ten runs; population variance averages between-subject variance across runs. The propagation layer uses first-order formulas for Cohen's d, two-sample t-tests, partial correlation, and ANCOVA; Beta-tail probabilities evaluate crossing alpha = .05.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Functional-network conclusions can change because of computation, even with identical acquired data. How large is that contribution relative to between-person variation, and what does it imply for marginal statistical decisions?

### 2. What is the method?

Run the same preprocessing ten times with independent least-significant-bit-scale mathematical-library perturbations, construct graphs identically downstream, and estimate NPVR for each metric/threshold. Compare pooled and separate PD/control analyses and motion-regression variants. Propagate NPVR through representative statistical tests rather than rerunning a large set of real clinical hypotheses.

### 3. What is the method motivation?

Matching software versions does not prove a complex numerical pipeline is stable. Controlled arithmetic perturbation probes sensitivity while holding acquisition and analysis choices constant. Comparing numerical spread with population spread makes the computational effect interpretable, but ties the ratio to the cohort denominator.

### 4. What data does it use?

185 PPMI participants: 147 PD and 38 controls, from a multicenter 3T dataset. Only RL acquisitions were retained to avoid mixing acquisition configurations: 240 volumes, TR 2.5 seconds, approximately ten minutes. This is cross-sectional resting fMRI, not longitudinal symptom tracking, an adolescent sample, or an intervention-response dataset.

### 5. How is it evaluated?

Empirical evaluation examines numerical/population variability across six graph thresholds, six metrics, regions, cohorts, and two confound strategies. Statistical illustrations use nominal sample sizes 30, 50, 75, 100, 300, 500, and 1000 with representative t/r/F values. Those larger sample sizes are propagation scenarios, not additional acquired cohorts. There is no prospective prediction, external cohort, actual target-selection experiment, or clinical endpoint.

### 6. What are the main results?

- Mean NPVR was approximately .04–.19 for local measures and .02–.18 for global measures. These are **standard-deviation ratios**, not percentages of variance explained or clinical error.
- Increasing thresholds tended to increase NPVR for clustering/betweenness and decrease it for degree/eigenvector centrality. Global metrics showed a different, nonmonotonic pattern. Regional sensitivity was heterogeneous.
- Omitting motion regression generally lowered NPVR, without establishing more accurate connectivity. A larger population-variability denominator can also lower a ratio; interpret components, not just NPVR.
- For 972 pooled-analysis configurations with nominal p-values between .01 and .09, mean modeled significance-flip probability was 17.7%. Supplement Section C explicitly identifies these as Beta-tail probabilities, not observed flips from a single rerun. They are neither classical Type I/II error rates nor the fraction of all neuroscience results that fail replication.
- Ten MCA executions cost approximately 12.9 times one ordinary execution in aggregate; each MCA execution took about 29% longer. Parallelism can shorten elapsed time, not remove resource cost.

### 7. What is actually novel?

The useful extension is empirical numerical-variability characterization for functional graphs downstream of fMRIPrep. MCA, NPVR, and the propagation framework come from earlier work; this is not a new theory of neural control or a new statistical-error law.

### 8. What are the strengths?

Fixed images/settings isolate sensitivity to the tested numerical perturbation model. Reporting regions, thresholds, graph metrics, separate cohorts, and nuisance-regression variants exposes heterogeneity instead of hiding it in one mean. The paper and supplement distinguish computational stability from biological accuracy and modeled significance instability from observed replication.

### 9. What are the weaknesses, limitations, or red flags?

One pipeline version, one cortical atlas resolution, one retained acquisition direction, ten realizations, and an imbalanced PD/control sample constrain transfer. Absolute-thresholded binary graphs discard connection strength and sign; their sensitivity does not automatically describe weighted networks, signed targeting, or learned whole-brain models. Mathematical-library perturbation is a sensitivity model, not an empirical distribution over all machines. The headline probability depends on first-order propagation, chosen statistics/sample sizes, a Beta approximation, and selection near .05. No direct evidence shows changed stimulation recommendations, disease classification, or clinical benefit. Group NPVR differences are not established disease mechanisms.

### 10. What challenges or open problems remain?

Separate numerical noise from acquisition/test–retest, atlas, nuisance-model, and biological uncertainty. Determine whether ten runs adequately characterize unstable tails. Establish robustness across sites, operating environments, weighted/signed graphs, longitudinal pipelines, and actual individual decisions. Low numerical variability alone does not identify a valid biomarker or controllable neural state.

### 11. What future work naturally follows?

Carry repeated preprocessing outputs through an actual targeting/policy workflow and measure target agreement, rank changes, spatial displacement, and predicted-response variation. Compare weighted and density-matched graph baselines, report numerator and denominator separately, and prospectively test whether robust choices improve measured target engagement. These are proposed experiments, not results of this article.

### 12. Why does this matter for cabbageland?

Network-guided intervention stacks can optimize an unstable representation very precisely. This paper motivates an upstream uncertainty budget before claiming personalized targeting or reliable state estimation. It offers a measurement audit; causal stimulation tests, realistic device models, and patient outcomes still have to supply the rest of the argument.

### 13. What ideas are steal-worthy?

- Distinguish arithmetic reruns, scan–rescan reliability, and preprocessing-choice multiverses instead of calling all three “robustness.”
- Evaluate decision stability, not only feature stability or held-out prediction error.
- Report per-person and per-region uncertainty beside target rankings; cohort averages can hide local failures.
- Keep accuracy and numerical stability as separate objectives. Never drop necessary nuisance correction merely to improve a stability score.

### 14. Final decision

Preserve as a useful network-methods and evaluation-baseline note. Full text acquired from publisher XML/HTML; main Methods/Results/Discussion passages and selected supplement scanner/cohort information and statistical-propagation sections inspected. Figure images, the complete configuration table, raw data, implementation, and cited derivations were not independently audited or rerun. Do not reuse its NPVR values or 17.7% figure as a universal targeting uncertainty prior.
