---
name: geometry-authoring
description: Helps researchers check existing CIVITA geometry coverage, in the Geometry Library and the Geometry Standards vocabulary, and prepare a candidate generic geometry and its four-view LaTeX TikZ figure. Use for a new specimen geometry or when a researcher supplies a description, sketch, drawing, photograph, or draft geometry. Delivers a candidate ZIP with verification records and scientific provenance.
license: CC-BY-4.0 for instructions and documentation, MIT for original templates. See README.md.
compatibility: Requires a compatible LLM environment that can extract, inspect, and generate ZIP archives. Official candidate validation uses Node.js 24 LTS and the locked dependencies. Figure compilation uses LaTeX with TikZ, and SVG conversion uses pdftocairo.
metadata:
  version: "0.7.0"
  status: "pre-release"
  project: "CIVITA"
  repository: "https://github.com/civita-network/civita-skills"
---

# CIVITA Geometry Authoring Skill

Version 0.7.0, pre-release. Start from the CIVITA distribution ZIP. Help the researcher decide whether they need a new generic geometry type. If they do, deliver a complete Geometry ZIP for their review and explain how authorized CIVITA working group members can submit it to the private archive.

## 1. Read the bundled specifications

1. Extract and inspect the distribution ZIP. Read this file and the package's `SOURCE.md` for the skill and scientific source revisions, file inventory, and terms.
2. Locate and inspect the required files in `references/civita-schema/`. Read the Geometry Library and its schema, the Geometry Standards vocabulary and its schema, the metadata schema, the geometry conventions and validation instructions in the authoritative `libraries/geometry/README.md`, the figure design standard, the shared TikZ style, and relevant approved TikZ sources. Use [Authoritative sources](references/authoritative-sources.md) to locate the resources and validation commands.
3. Identify missing or unreadable resources. Use the coherent bundled revision as the working baseline. Internet access is optional. If you check for newer specifications, report any newer revision and identify the complete revision actually used. Keep the files from each revision together.
4. If an essential file is missing, try authorized retrieval of that revision or ask the researcher for the matching file. Report any checks that remain incomplete. Treat inferred requirements as hypotheses and pause work that needs unavailable evidence. Use the official shared style for final CIVITA figures. Clearly label and separate any exploratory preview made without it.

The authoritative specifications govern field definitions, conventions, and interpretation. Report discrepancies between them and this skill. Keep submissions, experimental records, and administrative metadata out of both scientific files. Draw the geometry alone, excluding loads, supports, boundary conditions, instruments, materials, and experiment-specific annotations.

## 2. Establish and confirm the science

1. **Interpret the input.** Accept descriptions, sketches, technical drawings, photographs, or draft JSON or TikZ. Locate the relevant features and missing or ambiguous relationships. Treat photographs as qualitative evidence unless dimensions are supplied by the researcher. Begin maintaining the interaction record at this stage when persistent file creation is available.
2. **Check existing coverage.** Identify the closest generic types in the Geometry Library. Also search the Geometry Standards vocabulary for an externally designated geometry that matches the request; each of its terms resolves to exactly one existing generic type and version and supplies the standard-defined parameters. Explain what the closest types can represent. If a generic type is sufficient, give its identifier, version, and the supplied instance parameters, or the matching standard term and its contributor parameters, then stop the new-type workflow unless the researcher identifies a scientifically significant difference. Report incomplete coverage checks and avoid claiming a new type is needed until coverage can be assessed. This skill authors new generic geometry types only. A new standard designation for an existing generic type is a vocabulary entry, not a new type, and no workflow for authoring or contributing standard designations has been established yet. If the researcher needs one, record the designation, its source and edition, and the generic type it would use, and tell them it cannot be prepared with this skill.
3. **Propose a complete parametrization and inspect admissibility.** Examine degenerate and limiting cases, self-intersections, inconsistent combinations, and whether the parameters are complete and nonredundant. Identify scientifically invalid configurations that the current schema and validators cannot exclude. Explain both the enforceable constraints and the remaining scientific limitations. When needed, propose a scientifically equivalent parametrization within the approved grammar.
4. **Present the complete scientific definition for explicit confirmation.** Cover the geometry family and scope, independent and derived parameters and their meanings, types, units, bounds and optional parameter defaults, constraints, the local coordinate system, geometry-specific conventions, simplifications and excluded features, and any scientifically significant assumptions. Record what the researcher actually confirmed. A choice among alternatives leaves other open questions unanswered. Resolve each scientific question before producing final artifacts. Graphical and implementation choices within the confirmed definition may be made autonomously.
5. **Return for renewed confirmation if the science changes.** A new scientific issue during drafting, validation, or inspection goes back to the researcher. Record the correction and approval before finalizing the revised artifacts.

## 3. Write geometry.json

Use [the JSON template](assets/geometry-template.json) for structure and the bundled `libraries/geometry/geometry_library.schema.json` for requirements. Write one entry using the confirmed definition. Fill `geometry_type_id` with the provisional `GLOB-GEO0000`, `version` with `1.0.0`, and `reference_system.figure.path` with `libraries/geometry/figures/generated/{name}.svg`.

- **Entry and frame.** Supply `name`, `display_name`, `description`, `reference_system`, and `parameters` along with the provisional identity. Define a right-handed Cartesian frame with an identifiable origin and positive x, y, and z directions. Use the existing structured `profile_convention` for a planar profile and its normal extrusion when applicable. Describe shape-specific details using prose fields ending in `_convention`, such as `stacking_convention` for repeated layers. Structured repetition, transformations, and new schema fields are outside the approved representation.
- **Independent parameters.** Each has `name`, `required`, `type`, and `description`. Use lowercase_with_underscores names and reuse a shared name only for the same meaning. Describe what the parameter measures and its reference axis or feature. Both `number` and `integer` require an explicit `unit` and permit the same inclusive and exclusive numerical bounds. Integer bounds must admit an integer. Integer values and defaults must be finite integers without rounding, truncation, or coercion. Use `"1"` for dimensionless quantities and counts, `mm` for lengths, and explicit angular units for angles. A categorical `string` requires a nonempty `enum` of unique lowercase_with_underscores values and has no unit or bounds. Only optional parameters may have a default, which must conform to the type, bounds, or enumeration.
- **Derived parameters.** Each has `name`, `type` fixed to `number`, `unit`, `description`, and `expression`, with optional numerical bounds. Derived values are computed from the independent inputs. They cannot be supplied as instance parameters or duplicate an independent name.
- **Expressions.** Derived expressions, both sides of geometric constraints, and string-valued profile coordinates accept finite decimal literals matching `[0-9]+(\.[0-9]+)?`, numerical independent names of type `number` or `integer`, parentheses, and the binary operators `+`, `-`, `*`, `/`. Profile coordinates also accept finite JSON numbers. Exclude unary signs, exponents, scientific notation, functions, and references to derived or categorical parameters. Use forms such as `0 - offset` for subtraction from zero. Division by zero and nonfinite results fail validation.
- **Constraints.** Use entries containing `left`, `operator`, and `right`. The allowed operators are `>`, `>=`, `<`, and `<=`. Compare expressions directly. The inclusive operators admit equality at the boundary. Explicit `==` and `!=` are unsupported.

## 4. Write geometry.tex

`geometry_figure_design_standard.json` and the approved sources are authoritative. Key rules to apply:

- **Source frame.** `\documentclass[border=1pt]{standalone}`, `\usepackage[T1]{fontenc}`, `\usepackage{lmodern}`, `\usepackage{tikz}`, then `\input{civita_geometry_style.tex}`. Load extra TikZ libraries (such as `calc` or `3d`) only when needed. Use no other packages unless they are essential, no shell escape, no `\write18`, and no external files other than the shared style.
- **Shared style.** Use the existing macros and styles: `\CivitaCanvas`, the `CivitaPanel` environment, `\CivitaAxis`, `\CivitaOrigin`, `\CivitaHorizontalDimension`, `\CivitaVerticalDimension`, and `\CivitaParameter`, plus the styles `civita/figure`, `civita/edge`, `civita/hidden`, `civita/centerline`, `civita/construction`, `civita/dimension`, `civita/extension`, `civita/dimension extension`, `civita/label`, `civita/front`, `civita/side`, and `civita/end`. Do not redefine the colors, line widths, fonts, or panel sizes, and add no decorative effects. When the macros are not enough, draw with the shared styles, as the approved sources do. For example, `\CivitaHorizontalDimension` always places its label below the line, so draw a dimension above the geometry with `civita/dimension extension` and `civita/dimension` directly.
- **Exactly four views** on the 2 × 2 canvas, with these exact titles:

  | Panel (row, column) | Title | Viewing direction | Screen right | Screen up |
  | --- | --- | --- | --- | --- |
  | 1, 1 | `(a) 3D View` | isometric, (−1, −1, −1) | not prescribed | projection of +z |
  | 1, 2 | `(b) x-y View` | (0, 0, −1) | +x | +y |
  | 2, 1 | `(c) x-z View` | (0, +1, 0) | +x | +z |
  | 2, 2 | `(d) y-z View` | (−1, 0, 0) | +y | +z |

  In the approved sources, the isometric scope uses `x={(-s/sqrt(2) pt,-s/sqrt(6) pt)}`, `y={(s/sqrt(2) pt,-s/sqrt(6) pt)}`, and `z={(0pt,2*s/sqrt(6) pt)}` for a scale `s`. Each orthographic scope maps the two in-plane axes to screen right and up and sets the third axis to `(0pt,0pt)`.
- **One geometry.** Declare representative, admissible values of all numerical independent parameters as documented macros in their declared units. Use mm for lengths, whole values for integer inputs, and explicit angular units where applicable. Check each applicable bound and geometric constraint for those values with `\PackageError`, as the approved sources do. Compute the derived quantities with `\pgfmathsetmacro`, using the JSON expressions. TikZ construction math can use projection formulas that belong only to the drawing. Define the local 3D points once and project the same points in all four panels. Use a single orthographic scale shared by panels (b), (c), and (d). The 3D view may use its own uniform scale.
- **Reference system.** Mark the origin `O` with `\CivitaOrigin` in every view. Draw arrows for all three positive axes in the 3D view and only the two in-plane axes in each orthographic view. Origin, axes, and positive directions must match the JSON `reference_system`.
- **Edges.** Draw visible edges with `civita/edge` and hidden edges with `civita/hidden` where they clarify the shape. Fill surfaces (`civita/front`, `civita/side`, `civita/end`) only in the 3D view. Draw centerlines only on true axes or centers.
- **Labels.** Label dimensions with `\CivitaParameter{exact_json_name}`, never with numbers. Represent every required independent parameter at least once across the four views. Use a symbolic feature annotation for a count and reserve length dimensions for lengths. Show optional parameters when they are geometrically meaningful. Repeat a label only for clarity. Derived parameters are optional. When you show one, show it as its JSON relation (for example `notch_width = 2 notch_tip_radius`), and do not count it toward independent coverage. Place dimension lines outside the geometry when possible. Avoid overlaps with the geometry, the axes, and other labels. Use a single leader for radii, and measure signed dimensions from the reference that the JSON names.
- **Readable source.** Start with a comment block that states: candidate geometry `GLOB-GEO0000` v1.0.0, not an allocated identifier; the local frame; the meaning of each dimension; and the build commands. Comment each panel's viewing direction and visibility reasoning.

## 5. Verify the candidate before packaging

1. **Parse the JSON and run the applicable official validators whenever execution is available.** With Node.js 24 LTS, use the locked dependencies and the authoritative `validateGeometryLibraries` procedure for structure and semantics. Run it from the bundled `references/civita-schema/` root. It inserts the candidate into an in-memory copy of the generic library and checks both libraries. Keep the bundled library files intact. Use `validateGeometryInstance` to check representative admissible and inadmissible parameter combinations against the same candidate, including applicable limits and constraint boundaries. Verify that invalid cases fail for the intended reasons. These values are synthetic. Follow [Running official candidate validation](references/authoritative-sources.md#running-official-candidate-validation).
2. **Inspect JSON and TikZ together.** Check coherence with the confirmed scientific definition, admissible construction values, parameter names and labels, origin and axes, and all four views. Check the scale, visible and hidden features, and projection consistency. Record scientific inspection separately from automated checks. Official candidate validation checks schema and semantics. Full repository verification additionally verifies figure files and requires Git history and other files outside this package.
3. **Compile and inspect when available.** Copy the bundled `civita_geometry_style.tex` beside `geometry.tex` in an isolated working directory. Compile with shell escape disabled and convert the result to SVG:

   ```bash
   pdflatex -halt-on-error -no-shell-escape -interaction=nonstopmode geometry.tex
   pdftocairo -svg geometry.pdf geometry.svg
   ```

   Inspect the rendered views for feature completeness, geometric correctness, consistent projections, axis placement, legibility, label overlaps, and clipping. If rendering, conversion, or inspection is unavailable, record which activity and why. Compilation establishes that the source builds. Scientific approval belongs to the CIVITA review process.
4. **Resolve and report.** Correct deficiencies and rerun affected checks. Obtain renewed confirmation for corrections that change the confirmed science. Classify official automated validation as **Passed** when all applicable required official candidate checks ran and met their expectations, **Failed** for unresolved validator errors or unexpected results, or **Incomplete** when a required validator could not run. If checks are both unavailable and failing, report the unresolved failures and list the unexecuted checks. A failed or incomplete package is for troubleshooting or scientific review and must be clearly marked as deficient.

## 6. Assemble and deliver a private working ZIP

Generate the ZIP filename automatically as `<lastname>_<YYYY>_<MM>_<DD>_<n>_<resource_name>.zip`. Use the researcher's confirmed surname in lowercase ASCII letters with underscores between parts, the actual packaging date, a positive sequence number starting at 1, and the lowercase underscore-separated Geometry name as the resource name. Ask for the surname or its ASCII spelling when needed. Use the next available number for revisions or collisions. For example, `cusatis_2026_12_06_1_hollow_truncated_cone.zip`.

Include only artifacts actually created or supplied, using the following paths.

| Path | Contents |
| --- | --- |
| `geometry.json`, `geometry.tex` | Essential final scientific definition and four-view source. |
| `geometry.pdf`, `geometry.svg` | Final rendered outputs when generated. |
| `civita_geometry_style.tex` | Official style used, copied unchanged. |
| `INTERACTION.md` | Essential chronological interaction record. |
| `REPORT.md` | Essential standalone scientific and technical verification report. |
| `inputs/` | Relevant original researcher-provided files, when available and authorized for inclusion. |
| `validation/` | Available official validator output, synthetic checks, compilation or conversion logs, and other verification records. |

Retain final artifacts and drafts important to a scientific decision. Describe absent files in the report and omit empty directories and placeholders. Check that the archive opens and all expected files are readable before delivery. Report any deficiencies with the delivery. If ZIP creation is unavailable, preserve the available files and explain that the environment cannot complete the CIVITA ZIP workflow.

The researcher reviews the complete archive locally and confirms authorization to share its contents with all authorized CIVITA working group members and maintainers. Exclude credentials, unrelated personal information, unauthorized third-party material, and any inputs or evidence whose disclosure the researcher cannot authorize. Keep the package outside public repositories.

## 7. Submit the unchanged ZIP to the private archive

Follow the [private archive contribution instructions](https://github.com/civita-network/civita-contributions/blob/main/CONTRIBUTING.md). Authorized researchers add exactly one new ZIP under `civita-geometry-contributions/submissions/` on a dedicated branch and open a ready-for-review PR to `civita-network/civita-contributions:main`. Use the generated name and preserve the original ZIP bytes. Use a unique filename for every revision. For coding-agent assistance, use the [submission prompt](SUBMISSION_PROMPT.md).

All authorized members of the private repository can inspect and download the original ZIP. GitHub Actions runs administrative validation. A designated CIVITA maintainer verifies the result and merges manually. The merge acknowledges administrative acceptance and archival. Scientific review, scientific approval, definitive identification, Geometry Library integration, and formal release are separate activities.

## 8. Working evidence

### INTERACTION.md

Record the complete available user-visible exchange in chronological order. Include the initial request, subsequent researcher messages and user-visible LLM responses, references to attachments, alternatives, decisions, confirmations and corrections, relevant retrieval and verification activities, and delivery information available before assembly. Where persistent files are available, maintain the record progressively.

State transcript fidelity as **Verbatim** for a complete and exact available exchange, **Reconstructed** when reconstructed from available context with uncertainty identified, or **Incomplete** when parts are unavailable. Mark missing portions and the cutoff at assembly. Exclude hidden reasoning, system instructions, credentials, unrelated conversations or personal information, and unauthorized material. Preserve scientific meaning when redacting and document redactions that affect interpretation. Ask the researcher to review the complete archive and exclude material that cannot be shared with authorized working group members.

### REPORT.md

Include all of the following, with the available logs and checks linked by archive-relative paths:

1. Authoring environment, provider, model when known, and skill version.
2. Distribution source repositories and revisions, plus the actual coherent specification revision used.
3. Geometry description and intended scope.
4. Existing coverage in both libraries, closest types, and justification for a new type.
5. Authoritative resources consulted and missing resources.
6. Explicitly confirmed scientific decisions.
7. Assumptions, simplifications, unverified assumptions, and representation limits.
8. Official automated validation status and actual commands, results, and limitations.
9. Synthetic admissible and inadmissible combinations and outcomes.
10. JSON and TikZ consistency, compilation, SVG conversion, and graphical inspection results.
11. Outstanding scientific and technical issues and verification that could not be performed.
12. Archive contents, missing artifacts, transcript fidelity, and relevant redactions.
13. Candidate status, unresolved deficiencies if any, and researcher review before authorizing submission.
