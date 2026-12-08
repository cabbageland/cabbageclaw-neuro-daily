# NeuroSync-Bench: A Leakage-Aware Benchmark for Simultaneous EEG-fMRI Representation Learning

## Basic info

* Title: NeuroSync-Bench: A Leakage-Aware Benchmark for Simultaneous EEG-fMRI Representation Learning
* Authors: Dongwook Kim, Gyutaek Oh, Hyungjin Chung, Byung-Hoon Kim
* Year: 2026
* Venue / source: arXiv:2612.10634v1 [q-bio.NC], December 7, 2026; preprint, not peer reviewed
* Link: https://arxiv.org/abs/2612.10634
* Date surfaced: 2026-12-08
* Why selected in one sentence: It makes multimodal state-representation claims compete with same-run negatives, nuisance-only signals, and timing controls instead of treating above-chance retrieval as evidence of neural alignment.

Access: full-text [arXiv HTML](https://arxiv.org/html/2612.10634v1). Inspected main methods, results, limitations, Tables 2–5, and selected appendix model/reproducibility details. Did not independently rerun preprocessing, models, or statistics, audit every supplementary result, or inspect figure pixels. The abstract says code, timing tables, and candidate definitions “will be released”; no benchmark-specific public repository was verified. Treat implementation availability as pending, not established reproducibility.

## Quick verdict

* Highly relevant

Preserve the evaluation design more than the encoder. Same-run retrieval remains modest, and a three-summary nuisance baseline recovers much of the above-chance margin. This is a useful constraint on multimodal biomarker and state-estimation claims, not a validated clinical decoder, causal neural-coupling estimate, or online control system.

## One-paragraph overview

The authors audit 16 public OpenNeuro EEG-fMRI datasets and build a source-aware preprocessing pipeline; eight simultaneous datasets supply 163 subjects, 1,024 runs, and 178.8 hours for a paired-segment retrieval benchmark. An EEG window must identify its contemporaneous, lag-adjusted fMRI counterpart among windows from the same run. That removes recording identity as an easy answer, while subject-held-out folds test generalization to new people. A small convolutional/Transformer dual encoder improves modestly over linear models, one frozen EEG backbone improves further, and frozen fMRI features underperform scratch encoders in this short-window setting. Nuisance, lag, planted-signal, and training-subject controls reveal why a positive retrieval result should not be equated with a neural state representation.

## Model definition

### Inputs

Default paired inputs are 30-second windows of 20-channel EEG at 200 Hz and atlas-level BOLD sampled on a 2-second grid, with EEG leading BOLD by 6 seconds. EEG is artifact-corrected according to source provenance, harmonized in units/montage, and standardized per window for the scratch encoder. BOLD ROIs are filtered and standardized within runs; missing-field-of-view ROIs are masked. The default atlas is Schaefer-400 plus Tian-50. Scanner markers and mean slice-acquisition time align the clocks. Linear models instead receive EEG band-power and ROI features in three 10-second bins.

### Outputs

Two L2-normalized 128-dimensional embeddings and their cosine similarity, used for EEG-to-fMRI and fMRI-to-EEG candidate ranking. The primary task has eight candidates, one positive and seven negatives. These are correspondence scores, not source-localized neural activity, symptoms, stimulation actions, or calibrated treatment-response probabilities.

### Training objective (loss)

Symmetric InfoNCE in both retrieval directions: increase positive-pair cosine similarity relative to admissible same-run negatives after temperature scaling. A batch samples 24 runs with 12 windows each. A negative must start at least window length plus 20 seconds away from the anchor; closer windows are masked, not relabeled negative. An anchor without an eligible negative contributes no loss. Temperature is learned, initialized at 0.07 and constrained to [0.01, 1]. Training uses AdamW; validation same-run AUROC selects models. Comparators include regularized CCA after PCA, ridge prediction of target principal components, and HRF-convolved ridge. Ridge minimizes squared prediction error with an L2 penalty; CCA optimizes regularized cross-modal correlation, not the encoder's contrastive loss.

### Architecture / parameterization

About 3 million trainable parameters for the scratch dual encoder. The EEG path has two strided Conv1d layers, four width-192 Transformer layers, mean pooling, and projection to 128 dimensions; a 30-second input becomes 300 tokens. The fMRI path maps each ROI vector to width 192, uses two Transformer layers on 15 volume tokens, and pools/projects similarly. Frozen-backbone variants substitute cached pretrained features plus a trainable head on one or both sides. They are not full fine-tuning comparisons.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Determine whether EEG-fMRI representation learning captures temporally specific correspondence rather than recognizing datasets, people, recordings, global physiology, or scanner artifacts. A second problem is making heterogeneous public simultaneous recordings usable without silently treating already-cleaned signals as raw data.

### 2. What is the method?

A provenance-aware pipeline plus bidirectional, same-run segment retrieval. Subject-wise five-fold evaluation assigns one fold to test, the next to validation, and three to training within each dataset. Negatives are non-overlapping and separated from the query by an exclusion zone. Fixed candidates and folds hold comparisons constant across models. Complementary controls measure nuisance-only retrieval, out-of-range lag, recoverability of a planted shared signal, and performance on training subjects.

### 3. What is the method motivation?

Matching a person's EEG to that person's fMRI can reward identity rather than state. Same-run candidates hold identity and acquisition context fixed. Matching the contrastive training negatives to that difficulty discourages a solution that merely learns arbitrary recording pairings. A physiological lag check and a nuisance comparator ask what the remaining score actually means; neither alone establishes neural specificity.

### 4. What data does it use?

Eight simultaneous OpenNeuro datasets, 163 subjects, 1,024 eligible runs, and 178.8 hours spanning rest/sleep and tasks such as decision, music, attention, imagery, and inner speech. The larger curation covers 16 datasets; do not mistake all 16 for simultaneous benchmark cohorts. Dataset sizes are uneven, including a three-subject dataset. Inputs are scalp EEG and ROI BOLD, not intracranial signals or a prospective psychiatric-treatment cohort.

### 5. How is it evaluated?

The primary setting uses 30-second windows, 6-second lag, and eight candidates, with roughly 38,600 queries per direction. AUROC is the fraction of negatives ranked below the positive, with ties half-weighted; chance is 0.5. Recall@1 has chance 0.125. Scores are averaged within datasets and then equally across the eight datasets. Confidence intervals use 1,000 subject-cluster bootstrap resamples and condition on the trained models; training variability is separately reported over three seeds. This is held-out-subject testing within represented datasets, not a held-out-site/dataset deployment trial.

### 6. What are the main results?

Table 3, seed 97, reports EEG-to-fMRI / fMRI-to-EEG AUROC:

| Model | EEG → fMRI | fMRI → EEG |
| --- | ---: | ---: |
| Nuisance summaries only | 0.585 | 0.584 |
| PCA-CCA | 0.609 | 0.606 |
| HRF-Ridge | 0.616 | 0.614 |
| Scratch dual encoder | 0.626 | 0.637 |
| Frozen LaBraM EEG + trainable fMRI path | 0.647 | 0.654 |

The scratch model's three-seed means are 0.620/0.633; LaBraM's are 0.647/0.658. Keep those distinct from the seed-97 table. Scratch Recall@1 is 0.235/0.244, not 63% eight-way accuracy.

The nuisance model sees broadband EEG power, global mean BOLD, and a DVARS-like BOLD-change summary, reaching about two thirds of the scratch model's above-chance AUROC margin. That is a score comparison, not a decomposition proving two thirds of a learned representation is artifact. At a 30-second EEG lead, mean dual-encoder AUROC falls to 0.561; slow shared states or artifacts can still support retrieval. A planted shared signal raises it to 0.974, while training-subject retrieval reaches 0.822 versus about 0.632 on held-out people. The latter contrast mixes memorized windows and subject-specific structure.

Standard all-batch contrastive negatives yield only about 0.54–0.56 on the hard test, versus roughly 0.63 with same-run negatives. Changing atlases from 64 to 1,000 ROIs produces little gain. Frozen fMRI/joint features underperform matched scratch paths; context mixing, coarse tokens, and input/pretraining mismatch constrain that comparison. Run-level task decoding is above chance, but fusion does not beat the better single modality; it is not a demonstration of multimodal synergy.

### 7. What is actually novel?

The useful package is source-aware curation, a tightly specified segment-level task, training/evaluation negative matching, and a control ladder that bounds easy explanations. It is not the invention of contrastive learning or proof that EEG and BOLD share a causally identified latent state. A formal priority claim would require a broader literature audit than this scout.

### 8. What are the strengths?

Identical test candidates across conditions; person-level separation; dataset-balanced reporting; simple competitive baselines; explicit seed variability; model-free timing validation; and a positive control that checks whether the pipeline can detect a known shared signal. The paper also reports inconvenient preprocessing and foundation-model limitations rather than burying them.

### 9. What are the weaknesses, limitations, or red flags?

Two datasets have uncertain marker-to-volume alignment, potentially off by seconds to 20 seconds. Three retain spectral evidence of gradient artifacts after correction; reported exclusion sensitivity is not an independent reanalysis here. Nuisance summaries do not exhaust motion, physiology, arousal, or artifact, and exceeding them does not isolate neural coupling. Overlapping query windows increase dependence, although subject-cluster bootstrapping addresses clustering better than window-level intervals. The training-subject control lacks held-out runs of those subjects. Frozen models receive mismatched temporal resolution/normalization and no full fine-tuning opportunity. Public implementation readiness remains unverified.

### 10. What challenges or open problems remain?

Separating delay-sensitive neural information from shared physiology; generalizing across sites, protocols, and patient populations; handling individual HRFs and unreliable clocks; and showing that improved retrieval produces a useful state estimate. Offline within-run normalization and long-context features are not automatically causal, streaming-safe inputs. No stimulation intervention, controllability test, causal mediator analysis, or clinical response stratification is supplied.

### 11. What future work naturally follows?

Proposed, not demonstrated: hold out whole datasets/devices; evaluate timing-uncertain datasets separately; add measured motion/respiration/cardiac nuisance controls; compare held-out runs of training subjects with wholly unseen people; and test locally tokenized or fine-tuned fMRI backbones. For closed-loop use, impose causal filtering and streaming normalization, measure latency, then test whether the inferred state predicts a held-out perturbation response beyond single-modality and physiology-only models.

### 12. Why does this matter for cabbageland?

An adaptive intervention needs a state estimate that tracks something actionable, not a recording fingerprint. This benchmark does not provide that estimate, but offers a valuable gate before claiming one. It complements active-control TMS targeting and node-strength comparisons in network control: each demands that an ambitious interpretation beat a simpler, experimentally plausible explanation on matched evidence.

### 13. What ideas are steal-worthy?

* Design hard negatives around the invariances the intended use requires, not whichever pairs fit conveniently in a batch.
* Freeze candidate tables and folds before comparing architectures, atlases, or modalities.
* Report a nuisance floor, a physiologically implausible lag, a planted-signal ceiling check, and a train-versus-new-person gap together.
* Match representation timescale to the decision timescale; a run/context embedding is not necessarily a local state token.
* Require incremental benefit over the best single modality before calling a fusion model useful.

### 14. Final decision

Keep as a high-value methods and computational-neuroscience note. Revisit when the implementation is publicly verifiable or when a model demonstrates site-held-out, nuisance-competitive gains that transfer to intervention-relevant prediction. Do not cite it as a clinical biomarker validation or evidence that frozen fMRI foundation models are intrinsically incapable.
