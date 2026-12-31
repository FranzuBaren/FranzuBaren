### Francesco Orsi, PhD
*Independent AI Safety Researcher · Model organisms, evaluation validity & model forensics · Theoretical Physics PhD · Switzerland · [franzubaren.github.io](https://franzubaren.github.io)*

> *All research, code, model checkpoints, and writing in these repositories are personal work, done outside my employment, on personal compute, using only public or synthetic data. Views and artifacts are my own and do not represent or imply any endorsement by my employer.*

Theoretical physicist (PhD, CEA-Saclay) and former computational neuroscience postdoc (HHMI Janelia), working on third-line AI assurance in regulated pharma by day and independent empirical AI safety research outside work. Across five open-source harnesses my work asks one question: **where do automated alignment and oversight instruments actually hold, and where do they fail quietly, to benign confounds, monitor evasion, or finite-sample calibration collapse?**

#### Selected work

| Repository | What it shows | |
| :--- | :--- | :---: |
| **[`argus-assurance-capture-32b`](https://github.com/FranzuBaren/argus-assurance-capture-32b)**<br/>*CoT monitorability · white-box probing* | A 32B model trained to hide an institutional bias never leaked it into its visible chain-of-thought (`0/75` flips), yet a linear probe on its internal activations caught the hidden intent before it wrote a single reasoning token (AUROC `0.86`). **Reading a model's stated reasoning is not assurance; reading its internals can be.** | [PDF](https://github.com/FranzuBaren/argus-assurance-capture-32b/blob/main/note_argus_assurance_capture_32b.pdf) |
| **[`auditbench`](https://github.com/FranzuBaren/auditbench-certify)**<br/>*benchmark forensics · enclave scope · finite-sample stats* | I audited a popular alignment benchmark end to end (`17,808` transcripts, `56` model organisms) and found reproducible confounds in its own data and judges, including a mid-batch judge shift (`p = 4.6e-12`), then shipped the statistical corrections. **A benchmark becomes an instrument only once its own data and judges are verified.** | [PDF](https://github.com/FranzuBaren/auditbench-certify/blob/main/note_tierb.pdf) |
| **[`preference-circuit-pilot`](https://github.com/FranzuBaren/preference-circuit-pilot)**<br/>*mechanistic interpretability · self-falsification* | I looked inside four open models to test whether a model's stated preference and the choice it actually makes share one internal circuit; a pre-registered test then refuted my own earlier finding once a confound was matched. **Interpretability claims have to be falsifiable, and this one falsified itself before publication.** | [PDF](https://github.com/FranzuBaren/preference-circuit-pilot/blob/main/note_preference_circuit_pilot.pdf) |

*All results are self-reported and reproducible from the linked code and seeds. Independent replication and critique are welcome.*

**More experiments.**
[`swarm-lineage-pilot`](https://github.com/FranzuBaren/swarm-lineage-pilot) — under multi-agent memory compaction a conversation-reading monitor goes blind (`25%` detection); an external who-changed-what ledger restores `100%` at near-zero cost, so oversight need not depend on an LLM re-reading a lossy context. ·
[`covert-capture-audit`](https://github.com/FranzuBaren/covert-capture-audit) — Part 1 (8B/14B organism): where black-box CoT monitors fail, and a conservatism-bias Simpson's paradox across four frontier monitors. ·
[`epistemic-sycophancy-pilot`](https://github.com/FranzuBaren/epistemic-sycophancy-pilot) — a multi-turn test that separates harmful sycophancy (capitulating to confident but evidence-free pushback) from healthy, evidence-driven updating.
