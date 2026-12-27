# Reconciliation of the Test Master Prompts V4 (T-05.1)

The Test Authoring Skill and Test Auditing Skill v0.1.0 are the finalized form of the approved CIVITA Test Authoring and Test Auditing Master Prompts, revised pilot development draft 4 (2026-12-26). The V4 prompts consolidate the Pilot 1–3 decisions TA-001 through TA-027, including the unconfined compression pilots.

| Source | SHA-256 |
| --- | --- |
| CIVITA Test Authoring Master Prompt V4 | `4382af3529017cb1d8fe348183f25da1550160b4e321897e766c7aae82ca5124` |
| CIVITA Test Auditing Master Prompt V4 | `0dc6ce2f13dde6f46c7fc7d45f37067e97e01131cc754310cfa52f07e9d04eef` |

The V4 prompts are preserved in CIVITA project-management evidence. The table below lists every change made in reconciliation. All other V4 text, including every TA decision, the eight interview questions, the SD01–SD13 and A01–A13 coverage requirements, the Tests contract and the interaction-record policy, is carried over unchanged. No scientific requirement was added.

| ID | Change | Authority |
| --- | --- | --- |
| R-01 | SD10 and A08 apply the implemented CIVITA Test Figure Design Standard (TF-D01 to TF-D16). Its four functional panels and role styles replace the four projection views (TA-014.1) and the pilot palette (TA-014.3). TA-014.2, TA-014.4 and TA-014.5 are retained. V4 itself applies an authoritative Test standard once it is implemented, and TA-021 retained the Version 3 rules only until then. | CIVITA-ADR-EDB-0017; T-03 inputs for SD10 and A08 |
| R-02 | Figure deliverables are named `figures/{term}.tex`, `figures/{term}.pdf` and `figures/{term}.svg` (V4 `figures/configuration.*`). Both styles are copied unchanged, and `figures/README.md` (V4 `figures/source/README.md`) carries the build record, the TF-D13 caption, the panel (d) justification, parameter coverage and the TF-D16 self-check with the TF-D06 non-prescription statement. A PNG preview moves to `validation/`. | CIVITA-ADR-EDB-0017 (TF-D13, TF-D14, TF-D16); T-03 inputs; T-05.3 |
| R-03 | The authoritative baseline is the coherent revision bundled in the distribution, recorded in `SOURCE.md`. Checking GitHub `main` is optional, and newer revisions are reported, following the Geometry Authoring Skill. | CIVITA-ADR-INF-0005 and ADR-INF-0006 precedent (GA-16, GA-17) |
| R-04 | The released skill version and distribution SHA-256 identify the prompt immutably. V4 already provides for this after formal skill release; it applies here to the published preview. Including the exact prompt is optional (`prompts/`). | TA-011, TA-023 |
| R-05 | Stage 3 follows the machine-readable candidate package specification: filename, closed layout, and mandatory, conditionally required and optional contents. | T-05.3 |
| R-06 | An audit-revised package carries an unmodified copy of the independent audit report under `audit/` with its SHA-256 in the manifest, besides `audit_resolution.md`. The audited ZIP and the original report remain unchanged outside it. | T-05.3 (preserve the audit report, dispositions and confirmation); TA-026 |
| R-07 | The Tests contribution category is registered. Submission goes to `civita-test-contributions/submissions/` of the private archive by pull request, assisted by `SUBMISSION_PROMPT.md`. V4's provisional wording ("once a Test category is registered") is updated. | CIVITA-ADR-0016; T-05.4, T-05.6 |
| R-08 | Nested archives are excluded with executable artifacts. | TA-024; common archive safety of CIVITA-ADR-0015 |
| R-09 | The "pilot" framing is replaced by the public-preview skill identity. The TA crosswalk rows for TA-014 and TA-021 record the supersession in R-01. | CIVITA-ADR-0004 pre-release conventions |
| R-10 | Optional independent auditing is stated as not being a prerequisite for submission. INTERACTION.md remains mandatory and a verbatim transcript optional, as confirmed by the project leader on 2026-12-27. | TA-015a, TA-026, TA-027 |
