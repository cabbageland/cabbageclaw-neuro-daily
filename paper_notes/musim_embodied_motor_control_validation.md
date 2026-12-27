# muSim: A goal-driven framework for elucidating the neural control of movement through musculoskeletal modeling

## Basic info

* Title: muSim: A goal-driven framework for elucidating the neural control of movement through musculoskeletal modeling
* Authors: Muhammad Noman Almani, John Lazzari, Andrea Chacon, Shreya Saxena (inspected February 2024 preprint)
* Year: 2024; newly relevant through a December 17, 2026 Nature Methods publication record
* Venue / source: bioRxiv preprint, version posted February 17, 2024; substantive assessment is of this version, not the final journal article
* Link: https://doi.org/10.1101/2024.02.02.578628
* Date surfaced: 2026-12-27
* Why selected in one sentence: It puts a recurrent cortical model inside an explicit muscle–body–sensory feedback loop and exposes why fitting neural trajectories is weaker evidence than predicting behavior and responses to perturbation.

## Quick verdict

* Highly relevant

Preserve as an embodied modeling platform and a validation-design reference, not a recovered biological controller. The useful move is to train a controller through a biomechanical plant, then ask separately whether it reproduces movement, neural activity, and feedback dependence. The strongest generalization evidence is condition-held-out cycling; same-condition alignment in other tasks and simulated ablations do not establish causal cortical mechanisms.

**Inspection basis:** Full-text preprint PDF accessed, with main results, feedback-ablation analyses, discussion, and Methods 3.1–3.17 inspected. The [accessible PDF](https://www.biorxiv.org/content/biorxiv/early/2024/02/17/2024.02.02.578628.full.pdf) identifies itself as the February 17, 2024 version. Europe PMC/Crossref identify a [December 2026 Nature Methods article](https://doi.org/10.1038/s41592-026-03395-1), but publisher HTML/PDF returned service errors and the current bioRxiv version was rate-limited. Journal metadata is not journal full-text verification; do not transfer this version's exact architecture, authorship, analyses, or performance to the final article without checking it.

## One-paragraph overview

The authors treat motor cortex as a recurrent controller whose commands activate muscles in anatomically informed macaque and mouse models. A physics simulator converts commands into movement and returns visual/proprioceptive feedback. Soft actor-critic training rewards tracking experimental kinematics while regularizing the controller. The resulting hidden activity is compared with recorded cortical activity; a second variant additionally fits selected neural units during training. Held-out cycling speeds test movement and neural reconstruction beyond the controller's training conditions. Feedback and recurrence are then removed in simulation to test what the fitted loop depends on. This is a concrete alternative to modeling cortical dynamics without the body, but it does not uniquely identify the animal's implementation.

## Model definition

### Inputs

The policy receives previous muscle activations, joint angles and velocities, hand/end-effector and target positions and velocities, the hand–target difference vector, and a scalar identifying task conditions. Its recurrent state carries history. Experimental kinematics specify the training target; the neurally constrained variant also receives recorded, condition-averaged single-unit activity as a training constraint. The explicit target trajectory is substantial information, not an autonomous high-level intention decoder.

### Outputs

A policy over muscle-excitation commands, which drives the simulated musculoskeletal plant. The recurrent hidden state is the candidate cortical representation. Post-hoc ridge regressors or population alignment transform model activity into reconstructed recorded activity; these fitted mappings are distinct learned components. The neurally constrained variant directly aligns selected recurrent units with recorded units. No stimulation settings, psychiatric response probabilities, or clinical outcomes are emitted.

### Training objective (loss)

The inspected version uses maximum-entropy soft actor-critic, with task reward favoring hand–target tracking and discount factor 0.99. Equation 18 gives the policy loss as `L = -J + alpha R_SW + beta R_FR + zeta R_SD`: negative soft return plus weight, activity/firing-rate, and state-space simplicity regularizers. Reported coefficients are 0.001, 0.01, and 0.1 respectively. The neural-data variant adds a squared-error constraint between selected recurrent units and recorded activity across training conditions (equation 19). Post-hoc single-unit mapping uses ridge regression, with reported regularization coefficient 0.05. A separate plant-calibration step approximates the OpenSim musculo-tendon model in MuJoCo by minimizing squared joint-position differences over training trajectories; the plant is therefore not entirely independent ground truth. These are optimization choices; they do not demonstrate that brains implement SAC or this loss.

### Architecture / parameterization

A feedforward sensory layer, recurrent cortical layer, and feedforward muscle-command output. The inspected policy uses 256-unit input/hidden layers with tanh nonlinearities; the critic is separately parameterized with two recurrent layers. Musculoskeletal dynamics form the plant, with MuJoCo/PyBullet supported and a 38-muscle macaque-arm model used in the principal demonstration. Controller, simulator, body model, training rule, and analysis modules are separable. Anatomical realism is concentrated in the plant; the recurrent network is not an identified cortical microcircuit.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How can a cortical dynamics model explain purposeful movement while respecting that cortex acts through muscles and receives the consequences as feedback? A network can resemble neural recordings yet implement an implausible or behaviorally useless computation if the plant is omitted.

### 2. What is the method?

Train a recurrent actor in a simulated sensorimotor loop to reproduce experimental movements. Compare its hidden activity with recorded cortex using CCA, ridge regression, jPCA, and Procrustes analysis. Evaluate withheld cycling speeds, fit a neurally constrained variant, and remove individual feedback channels or recurrence in simulation. Reaching and mouse alternation provide additional task/species demonstrations rather than a single cross-species transferred controller.

### 3. What is the method motivation?

Rotational cortical trajectories need not be generated by isolated recurrent circuitry. They may emerge from the coupled dynamics of controller, muscles, sensory feedback, and task. Modeling those components separately makes competing explanations experimentally addressable, although it does not resolve them just by producing a good fit.

### 4. What data does it use?

Previously recorded macaque cycling, macaque eight-direction reaching, and mouse forelimb alternation datasets: kinematics, cortical single-unit activity, and EMG where available. Cycling uses eight speed bins; four speeds train the controller and others test it. Cycling cortical activity includes sequential recordings treated as one population, Gaussian-smoothed and trial-averaged; stereotyped trials are aligned and aberrant trials excluded. These are not simultaneous, unaveraged clinical state streams. Reaching and alternation analyses likewise use averaged stereotypical behavior. The inspected text does not provide a consolidated animal/session count sufficient to treat the demonstration as a broad population validation.

### 5. How is it evaluated?

Movement error, reconstructed neural activity, population alignment, rotational structure, simulated feedback/recurrent ablations, and a delayed-feedback condition. The important split distinction is that **controller training and neural readout fitting have separate holdouts**: cycling ridge maps exclude the tested speed, while reaching/mouse ridge maps are fitted separately within each condition. Cycling CCA is also optimized separately on the analyzed condition. A high same-condition CCA or reaching reconstruction is therefore not equivalent to frozen-readout prediction on an unseen recording. Comparator families include simpler goal-driven networks and kinematics/EMG-based neural models.

### 6. What are the main results?

- The authors report successful tracking and stronger neural reconstruction than their selected comparators, including interpolated and extrapolated cycling speeds. The neurally constrained variant improves correspondence to individual recorded units. No single headline performance score is manufactured here from selected plots.
- Removing recurrence initially disrupts rotational activity, yet feedback can restore it later and preserve relatively good movement. Removing visual or proprioceptive feedback damages execution; removing both prevents successful task execution in the simulated test.
- The model can show stronger initial rotations while behaving worse after proprioceptive removal. **Rotational appearance is not a sufficient control-performance endpoint.**
- A 60-ms feedback-delay demonstration maintains tracking and shows hidden activity related to the current plant state. This is consistent with state estimation, not identification of a unique biological forward model.
- Reaching and mouse alternation extend the framework's applicability, but their neural fitting protocol is less stringent than cycling's condition-held-out readout test.

### 7. What is actually novel?

The integration of embodied recurrent control, realistic muscle/physics constraints, neural comparison, and optional neural supervision in an interchangeable framework. SAC, RNNs, biomechanical simulation, and rotational-dynamics analysis are established ingredients. Its relevance is their coupling and the resulting tests, not a claim that every neural-looking latent trajectory reveals a mechanism. This note does not adjudicate priority or the final journal version's novelty.

### 8. What are the strengths?

Explicit plant and feedback channels; a clear separation between purely goal-trained and neural-data-constrained models; condition-held-out cycling tests; interpretable ablation handles; and behavioral plus neural evaluation. The [code repository](https://github.com/saxenalab-neuro/muSim) is an artifact lead, not evidence of reproduction: only its README was checked, and the implementation was not executed or audited.

### 9. What are the weaknesses, limitations, or red flags?

**Identification:** many policies may match the same averaged behavior and neural subspace. Model-unit ablation is causal within the simulator, not proof about animal cortex. **Evaluation:** CCA deliberately maximizes correspondence; within-condition fitting and Procrustes alignment must not be sold as prospective single-trial neural decoding. The main cycling analysis selects an example controller from several successful fits; variation across seeds is important. **Information budget:** observed target positions/velocities and condition scalars can simplify generalization relative to real task inference. **Realism:** fixed bodies, cleaned stereotyped trials, coarse cortical architecture, and the chosen muscle/sensory model constrain transfer. Plant calibration to training trajectories adds another possible compensation mechanism; the mouse model also omits proximal muscles originating from the spinal segment. No clinical benefit, stimulation-targeting rule, or patient heterogeneity is tested. Calling the SAC critic a biological reward system remains an analogy, not an identified mechanism.

### 10. What challenges or open problems remain?

Separate equivalent controllers using held-out perturbations; predict unaveraged trials with noisy and incomplete sensors; quantify uncertainty across plant parameters and trained seeds; and establish animal/session-held-out validity. The relevant controllability is of the coupled body–controller system under specified observations and actuators, not a guarantee that arbitrary cortical states are reachable by stimulation.

### 11. What future work naturally follows?

Freeze preprocessing and neural readouts on training trials, then test novel loads, sensory delays, feedback removal, and neural perturbations in animals. Compare recurrence-versus-feedback explanations with equal input access, capacity, and training budgets. Include multiple controller seeds and alternative plausible plants. Require the model to predict both neural and behavioral consequences before treating its internal architecture as explanatory.

### 12. Why does this matter for cabbageland?

Closed-loop neuromodulation has the same decomposition problem: controller, biological plant, sensor, and outcome can compensate for one another. A cortical-state trajectory is not automatically the right therapeutic target. This framework supplies a motor-domain modeling baseline and a warning against equating representation similarity with intervention validity; extending that lesson to psychiatry is our interpretation, not a result of this paper.

### 13. What ideas are steal-worthy?

Keep plant, observation map, controller, and learning objective independently swappable. Maintain two evidence tracks: behavioral/clinical performance and neural-state fidelity. Use factorial perturbations of recurrence, feedback, delay, and target information to discriminate mechanisms. Score neural prediction with a frozen, genuinely held-out mapping; report condition-held-out and animal-held-out evidence separately. For stimulation work, add actuator limits and independently measured outcomes rather than optimizing latent resemblance alone.

### 14. Final decision

Preserve as **Highly relevant** computational/control methodology, with explicit version and validation boundaries. Revisit the final Nature Methods full text before using its exact results or authorship in a literature comparison. The transferable claim is that a closed-loop model should earn credibility through out-of-training behavioral and perturbational tests—not merely through a convincing neural trajectory plot.
