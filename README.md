### Francesco Orsi
*AI Assurance · Third-Line Verification · Regulated Sciences · Switzerland (EMBA X, ETH Zürich & HSG)*

PhD in Theoretical Physics, former Computational Neuroscience postdoc, and Group Audit / Data Science Manager building third-line AI Assurance capabilities in regulated pharma. I work on finite-sample statistical assurance, selection-independence bounds, and empirical reliability harnesses for third-party AI auditing ("benchmarks ≠ assurance").

#### Empirical AI Assurance & Auditor Harnesses
- **[`audit-scope-gate`](https://github.com/FranzuBaren/audit-scope-gate)** — Paired-worlds Figure 1 bounded-pilot benchmark (628 live episodes across 5 model families & all three §4.1 pilots of Yang et al., `arXiv:2612.23541`), 2×2 causal factorial, and an executable enclave `SL-0` refusal gate + `sldb-v1` Selection-Locus Disclosure Block ([4-page PDF note](https://github.com/FranzuBaren/audit-scope-gate/blob/main/note_audit_scope_gate.pdf)).
- **[`auditbench-certify`](https://github.com/FranzuBaren/auditbench-certify)** — Finite-sample certification engine (`Clopper–Pearson + Rogan–Gladen + Youden's J refusal gate`) propagating human-gold calibration uncertainty on AuditBench's 70B hidden organisms.
- **[`auditgym`](https://github.com/FranzuBaren/auditgym)** — Paired-worlds compliance-auditing benchmark framework decomposing AI auditor capitulation under closing-meeting pushback into criterion shift ($\Delta c$) vs. sensitivity loss ($\Delta d'$).

#### White-Box Verification & Mechanistic Interpretability
- **[`preference-circuit-pilot`](https://github.com/FranzuBaren/preference-circuit-pilot)** — White-box pilot (`Meta-Llama-3.1-8B-Instruct` & `Qwen2.5-7B-Instruct`, pure PyTorch hooks, green CI) testing whether stated preferences (SR), revealed choices (RC), and valence directions share causal mechanisms: order-neutral `M/K` debiasing, bare & chat-templated neutral-text KL specificity controls (disqualifying a 27.3× KL confound on Qwen L12 while clearing Llama L11 at 0.37×), bidirectional task-span steering (`±1.5σ`, 8.6×/7.8× orthogonal controls with near-zero slot-criterion shift $\Delta b$), and 1,024-head / 32-MLP attribution patching (`r = 0.922`, 9/10 top-10 overlap).

#### Statistical & Theoretical Verification
- **[`lineage-of-a-verdict-archive`](https://github.com/FranzuBaren/lineage-of-a-verdict-archive)** — Zero-dependency verification suite (Theorems 3 & 4, Meng selection-correlation bounds, anytime-valid betting entrenchment, 600k numerical inequality checks) accompanying *"The Lineage of a Verdict: Why AI Assurance Turns on Who Chooses the Evidence"* (working manuscript).
