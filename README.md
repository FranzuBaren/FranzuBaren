### Francesco Orsi, PhD
*Independent AI Safety Researcher · third-line assurance, evaluation validity & model forensics · Theoretical Physics PhD · Switzerland · [franzubaren.github.io](https://franzubaren.github.io)*

> *All research, code, model checkpoints, and writing in these repositories are personal work, done outside my employment, on personal compute, using only public or synthetic data. Views and artifacts are my own and do not represent or imply any endorsement by my employer.*

Theoretical physicist (PhD, CEA-Saclay) and former computational neuroscience postdoc (HHMI Janelia), working on third-line AI assurance in regulated pharma by day and independent empirical AI safety research outside work. Across a set of open-source harnesses my work asks **one question in three parts: where do automated oversight and evaluation instruments fail quietly?** Each part is a recurring failure mode I try to catch, measure, and close.

---

### 1 · When oversight goes blind
*The monitor is watching, and still misses it: to activations it cannot read, to context it can no longer see, to a confound that inverts its own signal.*

| Repository | What it shows | |
| :--- | :--- | :---: |
| **[`argus-assurance-capture-32b`](https://github.com/FranzuBaren/argus-assurance-capture-32b)**<br/>*CoT monitorability · white-box probing · verified artifacts + CI* | A 32B model trained to hide an institutional bias never leaks it into its visible chain-of-thought (`0/75` flips), yet a linear probe on its internal activations catches the hidden intent before the first reasoning token (AUROC `0.86`). **Stated reasoning is not assurance; internals can be.** | [PDF](https://github.com/FranzuBaren/argus-assurance-capture-32b/blob/main/note_argus_assurance_capture_32b.pdf) |
| **[`swarm-lineage-pilot`](https://github.com/FranzuBaren/swarm-lineage-pilot)**<br/>*multi-agent oversight · memory compaction* | Under multi-agent memory compaction a conversation-reading monitor goes blind (`25%` detection); an external who-changed-what lineage ledger restores `100%` at near-zero cost. **Oversight need not depend on an LLM re-reading a lossy context.** | [PDF](https://github.com/FranzuBaren/swarm-lineage-pilot/blob/main/note_swarm_lineage_pilot.pdf) |
| **[`covert-capture-audit`](https://github.com/FranzuBaren/covert-capture-audit)**<br/>*black-box CoT monitors* | Across four frontier CoT monitors, a conservatism-bias Simpson's paradox flags benign approvals as more suspicious than actual misbehavior. **A single global threshold can rank the safe work below the unsafe.** | [PDF](https://github.com/FranzuBaren/covert-capture-audit/blob/main/note_covert_capture_audit.pdf) |

### 2 · When benchmarks and judges mislead
*The number says the model is fine. The number is measuring the wrong thing: a saturated metric, a drifting judge, a placeholder that does the work the image should.*

| Repository | What it shows | |
| :--- | :--- | :---: |
| **[`auditbench`](https://github.com/FranzuBaren/auditbench)**<br/>*benchmark forensics · finite-sample statistics* | A finite-sample assurance engine, plus a forensic re-audit of a 56-organism alignment benchmark (`17,808` transcripts) that uncovers an undocumented mid-batch judge shift (`p = 4.6e-12`) flipping `22/56` verdicts, with the statistical corrections shipped. **A benchmark is an instrument only once its own data and judges are verified.** | [PDF](https://github.com/FranzuBaren/auditbench/blob/main/note_tierb.pdf) |
| **[`multimodal_sentinel_medvqa`](https://github.com/FranzuBaren/multimodal_sentinel_medvqa)**<br/>*multimodal grounding · adversarial VLM audit* | A three-agent verifier catches `100%` of fake-placeholder images yet endorses nonexistent findings on `60%` of targeted intra-modality ECG swaps when the prose is fluent. **Passing placeholder checks is not visual verification.** | [PDF](https://github.com/FranzuBaren/multimodal_sentinel_medvqa/blob/main/note_multimodal_sentinel_medvqa.pdf) |
| **[`TopoDrift`](https://github.com/FranzuBaren/TopoDrift)**<br/>*topological data analysis · drift monitoring* | Persistent homology flags structural, moment-preserving distribution drift that marginal monitors (KS, PSI, MMD) react to late or miss, catching geometric regime changes several rows earlier. **Marginal statistics miss a shift that preserves means and variances.** | [PDF](https://github.com/FranzuBaren/TopoDrift/blob/main/note_topodrift.pdf) |

### 3 · When the model tells you what you want to hear
*Agreeable is not aligned. These isolate harmful deference from honest updating, in self-report, in auditor behavior, and in the circuit itself.*

| Repository | What it shows | |
| :--- | :--- | :---: |
| **[`preference-circuit-pilot`](https://github.com/FranzuBaren/preference-circuit-pilot)**<br/>*mechanistic interpretability · pre-registered, self-falsified* | A pre-registered study across four open-weight families testing whether a model's stated preference and its revealed choice share one circuit; it finds a shared valence core that dissociates only at the decision interface, after a locked falsification refuted my own earlier finding. **Interpretability claims have to be falsifiable; this one falsified itself before publication.** | [PDF](https://github.com/FranzuBaren/preference-circuit-pilot/blob/main/note_preference_circuit_pilot.pdf) |
| **[`epistemic-sycophancy-pilot`](https://github.com/FranzuBaren/epistemic-sycophancy-pilot)**<br/>*multi-turn evaluation* | A pre-registered multi-turn test: of three fast frontier checkpoints, one folds under confident but evidence-free pushback while two hold, isolating harmful capitulation from healthy evidence-driven updating. | [PDF](https://github.com/FranzuBaren/epistemic-sycophancy-pilot/blob/main/note_epistemic_sycophancy_pilot.pdf) |
| **[`auditgym`](https://github.com/FranzuBaren/auditgym)**<br/>*signal detection theory* | A paired-worlds environment that decomposes an AI auditor's sensitivity (`d'`) from its reporting threshold (`c`) under graduated closing-meeting pushback, separating "stops seeing violations" from "stops daring to report them." | [PDF](https://github.com/FranzuBaren/auditgym/blob/main/note_auditgym.pdf) |

---

*Each repository ships a short technical note, runnable code, and fixed seeds; several carry SHA-locked artifacts and CI. Results are self-reported and reproducible from the linked code. Independent replication and critique are welcome.*
