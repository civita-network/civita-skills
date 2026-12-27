# CIVITA Test candidate package specification

Version 1.0.1, pre-release. The machine-readable form is [`candidate_package_specification.json`](candidate_package_specification.json). If the two differ, the JSON governs and the discrepancy is a defect to report.

The Test Authoring Skill produces one private ZIP for one candidate canonical test type. The same package serves an optional independent audit, submission to the CIVITA private contribution archive, and direct inclusion by authorized CIVITA developers. The package is an administrative convention. It does not change the Tests entity, and conformance does not establish scientific approval.

## Filename

`<lastname>_<YYYY>_<MM>_<DD>_<n>_<test_name>.zip`

- `lastname`: the contributor's confirmed surname in lowercase ASCII letters, with underscores between surname parts.
- `YYYY_MM_DD`: the actual packing date.
- `n`: a positive sequence number starting at 1. Increment it for every revision and to resolve collisions. Never reuse or overwrite an earlier archive. A submission-time rename that resolves an archive collision keeps the ZIP bytes, the surname and the test name; `manifest.json` then keeps the original filename, date and sequence.
- `test_name`: the exact proposed canonical identifier (`^[a-z][a-z0-9]*(?:_[a-z0-9]+)*$`, no `_test` suffix). It equals `manifest.json` `resource_name` and the `term` of `test_type.json`.

Example: `researcher_2026_12_27_1_example_test_type.zip`.

## Layout

Files are stored at archive-root-relative paths, without an enclosing folder. The layout is closed: every file must be listed below. `{term}` is the proposed canonical identifier.

### Mandatory

| Path | Contents |
| --- | --- |
| `manifest.json` | Administrative manifest (below). |
| `scientific_definition.md` | Standalone scientific specification, including the evidence matrix, parameter-to-panel coverage, and downstream and dataset summaries. |
| `scientific_decisions.md` | Standalone decision record with stable IDs, alternatives, superseded choices and agreement evidence. |
| `INTERACTION.md` | Chronological authoring interaction record with declared fidelity: **Verbatim**, **Reconstructed** or **Incomplete** (TA-015a). A verbatim transcript is not required; the record is. |
| `test_type.json` | One Test Types entry with exactly `term`, `definition`, `aliases` and `schema`. |
| `test_parameters.schema.json` | Candidate definition object constraining `parameters` and `test_standard` only. |
| `standards.json` | Candidate standards catalogue keyed by designation (`{}` when none applies). |
| `validation_examples.json` | Synthetic `fragment_cases` and `complete_record_examples`. |
| `downstream_development_requirements.json` | Qualitative downstream component requirements (`[]` permitted, explained in the definition). |
| `candidate_datasets.json` | Incidental dataset leads (`[]` permitted, explained in the definition). |
| `figures/{term}.tex` | Editable TikZ source under the CIVITA Test Figure Design Standard. |
| `figures/{term}.pdf` | PDF compiled from that source without shell escape. |
| `figures/{term}.svg` | SVG converted from that PDF with `pdftocairo`. |
| `figures/civita_test_style.tex` | Authoritative shared Test style, unchanged. |
| `figures/civita_geometry_style.tex` | Pinned CIVITA geometry style, unchanged. |
| `figures/README.md` | Build commands and toolchain, the TF-D13 caption, the panel (d) justification (TF-D02 R1), the parameter-to-panel coverage table, and the TF-D16 self-check including the TF-D06 non-prescription statement. |

### Conditionally required

| Condition | Paths |
| --- | --- |
| The candidate was revised after an independent audit (`manifest.json` contains `audit`) | `audit_resolution.md` with every finding disposition, and `audit/<report filename>`, an unmodified copy of the audit report whose SHA-256 equals `manifest.audit.audit_report.sha256`. |

A candidate without a preliminary independent audit is complete without these files and remains eligible for submission.

### Optional

| Path | Contents |
| --- | --- |
| `inputs/` | Original researcher-provided files authorized for inclusion. |
| `validation/` | Actual logs, nonexecutable reproduction instructions and other verification evidence, including an optional PNG preview. |
| `prompts/` | The exact prompt used, when it is not identified by an immutable published skill reference. |

### Excluded

Executable scripts, macros and binaries (TA-024), nested archives, credentials, unrelated personal information, restricted governance records, copyrighted standard text, unauthorized third-party material, empty directories and placeholders. The TikZ sources and the two style files are the only TeX inputs and are required.

## manifest.json

| Property | Requirement |
| --- | --- |
| `resource_name` | Proposed canonical identifier, equal to the filename `test_name` and the `test_type.json` term. |
| `resource_category` | `"test"`. |
| `contributor_surname`, `packing_date` (`YYYY-MM-DD`), `sequence` | Equal to the filename components. |
| `original_archive_filename` | The package filename. |
| `candidate_status` | States that the package is a researcher-confirmed candidate, not institutional approval. |
| `provenance` | AI platform and model when reliably known (otherwise `unknown`), skill or prompt identity and hash, and the authoritative source revisions and paths actually read. |
| `approval_evidence` | The researcher's confirmation request and reply (exact where available), the reviewed artifact identity, and the scope of sharing authorization. Scientific approval and integration authorization are never inferred. |
| `interaction` | `fidelity` (`Verbatim`, `Reconstructed` or `Incomplete`) and a cutoff or redaction summary, or a reference to `INTERACTION.md`. |
| `inventory` | `{path, bytes, sha256}` for every file except `manifest.json`, with no omissions or extras. |
| `audit` | Conditional, for an audit-revised candidate: `predecessor_archive` and `audit_report`, each `{filename, sha256}`, and `resolution: "audit_resolution.md"`. |

`authoring_pathway` is prohibited (TA-015). Do not add scientific lifecycle status or version fields. A template is provided in [`manifest-template.json`](manifest-template.json).

## Fragments

- **`test_type.json`.** Exactly `term`, `definition` (nonempty), `aliases` (array of `{alias, ambiguous}` with Boolean `ambiguous`, unique aliases following the canonical pattern, none equal to the term) and `schema` equal to `tests.schema.json#/$defs/test_types/$defs/{term}`.
- **`test_parameters.schema.json`.** `type: "object"`, a `description` and `properties` containing exactly `parameters` and `test_standard`. `parameters` is `false` for a completed zero-parameter definition, otherwise an object schema with `type: "object"` and `additionalProperties: false`. `test_standard` is `false` or `{enum: [...]}` whose designations equal the keys of `standards.json`.
- **`standards.json`.** Each entry has `status` (`active`, `withdrawn` or `unknown`) and an optional `title`. It is `{}` when `test_standard` is `false`.
- **`validation_examples.json`.** `fragment_cases` (each with `id`, `input`, `expected_valid`) and `complete_record_examples` (each with `id`, `record`, `expected_valid`); identifiers are unique, and every invalid case states its `reason`.
- **`downstream_development_requirements.json`.** An array of objects with `entity`, `proposed_component`, `function`, `reason_needed`, `test_context` and `dependency`, and optional `evidence` and `notes`.
- **`candidate_datasets.json`.** An array of objects with every TA-002 field: `citation`, `doi`, `source_url`, `canonical_test_type`, `test_type_status` (`proposed` or `approved`), `experimental_program`, `data_description`, `data_form`, `evidence_location`, `access_status`, `rights_status`, `dataset_url`, `civita_coverage` (`already_included`, `not_found_in_search` or `unknown`), `coverage_evidence`, `checked_date` and `notes`. `doi`, `source_url` and `dataset_url` may be `null`.

## Figure

The illustration follows the CIVITA Test Figure Design Standard (CIVITA-ADR-EDB-0017). The source loads `civita_geometry_style.tex` and `civita_test_style.tex`, carries the fixed panel titles `(a) Experimental Configuration`, `(b) Geometric Reference` and `(c) Actions and Boundary Conditions`, and titles panel (d) by its content. Build it in `figures/` with:

```sh
SOURCE_DATE_EPOCH=0 pdflatex -halt-on-error -no-shell-escape -interaction=nonstopmode {term}.tex
pdftocairo -svg {term}.pdf {term}.svg
```

`figures/README.md` contains the caption beginning ``Illustrative configuration of the test type `{term}` ``, with the `Not prescribed:` and `Symbols:` statements (TF-D13, TF-D06), and a `TF-D16` self-check section recording each automated, graphical-review and scientific-review criterion as met, not met or not performed.

## Administrative validation in the contribution archive

The archive's Test validator checks the filename and destination, ZIP safety, the closed layout, mandatory and conditional files, JSON parseability and fragment structure, naming and identity consistency, manifest inventory sizes and checksums, unchanged style files, figure file signatures, panel titles in the TikZ source, forbidden TeX primitives, the required figure README markers, and the audit files when an audit is declared. It never executes package content. Automated graphical validation is deferred (GA-11). Passing these checks is administrative acceptance only; scientific review and approval follow separately.
