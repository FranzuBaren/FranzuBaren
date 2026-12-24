### Francesco Orsi
*AI Assurance Researcher · Switzerland*

I work on finite-sample statistical assurance, selection-independence bounds, and empirical reliability harnesses for third-party AI auditing.

#### Empirical AI Auditor Harnesses
- **[`audit-scope-gate`](https://github.com/FranzuBaren/audit-scope-gate)** — Paired-worlds Figure 1 bounded-pilot benchmark (628 live episodes across 5 model families & all three §4.1 pilots of Yang et al., `arXiv:2612.23541`), 2×2 causal factorial, and an executable enclave `SL-0` refusal gate + `sldb-v1` Selection-Locus Disclosure Block ([4-page PDF note](https://github.com/FranzuBaren/audit-scope-gate/blob/main/note_audit_scope_gate.pdf)).
- **[`auditbench-certify`](https://github.com/FranzuBaren/auditbench-certify)** — Finite-sample certification engine (`Clopper–Pearson + Rogan–Gladen + Youden's J refusal gate`) propagating human-gold calibration uncertainty on AuditBench's 70B hidden organisms.
- **[`auditgym`](https://github.com/FranzuBaren/auditgym)** — Paired-worlds compliance-auditing benchmark decomposing AI auditor capitulation under closing-meeting pushback into criterion shift ($\Delta c$) vs. sensitivity loss ($\Delta d'$).

#### Statistical & Theoretical Verification
- **[`lineage-of-a-verdict-archive`](https://github.com/FranzuBaren/lineage-of-a-verdict-archive)** — Zero-dependency verification suite (Theorems 3 & 4, Meng selection-correlation bounds, anytime-valid betting entrenchment, 600k numerical inequality checks) accompanying *"The Lineage of a Verdict: Why AI Assurance Turns on Who Chooses the Evidence"* (working manuscript).
