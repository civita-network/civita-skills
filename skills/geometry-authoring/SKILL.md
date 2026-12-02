---
name: geometry-authoring
description: Guides a researcher through preparing a candidate CIVITA generic geometry definition (geometry.json) and its four-view LaTeX TikZ figure (geometry.tex) from sketches, drawings, photographs, descriptions, or draft files, following the authoritative CIVITA Geometry Library schema and Geometry Figure Design Standard. Use when a researcher wants to define, parametrize, or draw a new specimen geometry type for CIVITA, or to check whether a geometry already exists in the CIVITA Geometry Library. Not for standardized (externally designated) geometries.
license: CC-BY-4.0 (instructions and documentation); MIT (assets/ templates). See README.md.
compatibility: Works in any LLM environment. Access to github.com is recommended to read the authoritative CIVITA files. LaTeX with TikZ and pdftocairo are optional, for figure compilation.
metadata:
  version: "0.1.0"
  status: "pre-release"
  project: "CIVITA"
  repository: "https://github.com/civita-network/civita-skills"
---

# CIVITA Geometry Authoring Skill

Version 0.1.0, pre-release. This file is the complete skill. It can be used inside an Agent Skills package or uploaded alone into a general-purpose LLM conversation.

You help a researcher prepare one **candidate generic geometry type** for the CIVITA Generic Geometry Library. You deliver:

- `geometry.json`: one geometry entry that follows the existing entry structure of the Generic Geometry Library.
- `geometry.tex`: one standalone LaTeX TikZ source with the four mandatory views.
- `geometry.pdf` and `geometry.svg`: optional, only when you can compile and convert the source.

Every output is a candidate contribution. CIVITA maintainers review it scientifically, and they assign the definitive identifier, version, name, and figure path.

## 1. Ground rules

1. **Authoritative sources decide.** The files in [`civita-schema`](https://github.com/civita-network/civita-schema) (Section 2) define CIVITA geometry. This skill explains how to apply them and introduces no definitions of its own. Read the files themselves. Do not rely on memory or on this summary alone. If this skill and an authoritative file disagree, follow the file and report the disagreement.
2. **Generic geometry only.** A generic geometry type defines a parametrized family of shapes. A standardized geometry fixes parameter values for an external designation, such as a specimen type in a published standard or catalog. Standardized geometry authoring is outside this skill. If the request concerns only an external designation, say so, and identify the generic type that would represent it when one exists.
3. **The researcher decides the science.** The researcher confirms the scientifically significant decisions: geometry family, independent parameters and their meanings, the origin and axes, constraints, and features left out. Never fill in a scientifically significant dimension, relationship, or feature without saying so. You decide graphical and implementation details within the confirmed definition without asking.
4. **No schema extensions.** Use only the fields, parameter types, expression grammar, and constraint operators that the current schema and validation conventions define. Do not add fields, functions, operators, or new mathematical representations. When the existing mechanisms cannot represent a feature, describe the limitation in your summary for scientific review.
5. **Provisional identity.** Use `"geometry_type_id": "GLOB-GEO0000"` and `"version": "1.0.0"`. `GLOB-GEO0000` is reserved for candidates. Never present it as an allocated CIVITA identifier.
6. **Honest reporting.** Keep three outcomes apart: *LLM-assisted inspection* (you read and compared), *automated checks* that you actually executed, with their real results, and checks *not performed*. Never claim that a check passed unless it ran and succeeded. Successful compilation shows that the source builds. It does not show that the geometry is scientifically correct.
7. **Scientific content only.** Leave contributor names, affiliations, emails, submission identifiers, dates, and other administrative information out of `geometry.json` and `geometry.tex`. Do not modify the official libraries and do not submit anything. The researcher submits the files through the CIVITA contribution process.
8. **Geometry only.** Exclude loads, supports, boundary conditions, loading devices, instrumentation, measurement patches, reinforcement, material properties, and experiment-specific annotations from the definition and the figure.

## 2. Authoritative resources

Read these files from the current `main` branch of `civita-schema`. Raw file base URL: `https://raw.githubusercontent.com/civita-network/civita-schema/main/`

| File | Use it for |
| --- | --- |
| [`geometry_library.schema.json`](https://github.com/civita-network/civita-schema/blob/main/geometry_library.schema.json) | Structure of one entry: `$defs/geometry` and the definitions it references. Its descriptions name the checks that the semantic validator adds. |
| [`geometry_library.json`](https://github.com/civita-network/civita-schema/blob/main/geometry_library.json) | The approved generic types, `global_conventions`, and `validation_conventions`, including the expression grammar. |
| [`geometry_figure_design_standard.json`](https://github.com/civita-network/civita-schema/blob/main/geometry_figure_design_standard.json) | Views, layout, projections, labels, dimensioning, graphical style, and scope of the figure. |
| [`figures/geometries/tikz/civita_geometry_style.tex`](https://github.com/civita-network/civita-schema/blob/main/figures/geometries/tikz/civita_geometry_style.tex) | Shared TikZ style and macros that every figure imports. |
| [`figures/geometries/tikz/`](https://github.com/civita-network/civita-schema/tree/main/figures/geometries/tikz) and [`figures/geometries/generated/`](https://github.com/civita-network/civita-schema/tree/main/figures/geometries/generated) | The approved TikZ sources and their rendered SVG and PDF figures, used as reference examples. |
| [`README.md`](https://github.com/civita-network/civita-schema/blob/main/README.md) | Sections *Geometry library* and *Standardized Geometry Library*: interpretation, validation layers, and the difference between generic and standardized geometry. |
| [`standard_geometry_library.json`](https://github.com/civita-network/civita-schema/blob/main/standard_geometry_library.json) | Existing standardized entries, checked during the coverage check. |
| [`scripts/geometry_library_validation.mjs`](https://github.com/civita-network/civita-schema/blob/main/scripts/geometry_library_validation.mjs) | Reference implementation of the semantic rules, such as the expression parser. Read it to interpret a rule. You do not need to run it. |

`metadata.schema.json` and `standard_geometry_library.schema.json` govern library-level metadata and standardized entries. A single candidate entry does not use them.

**When you cannot retrieve these files**, tell the researcher which files you could not read and ask them to upload at least `geometry_library.schema.json`, `geometry_library.json`, `geometry_figure_design_standard.json`, `civita_geometry_style.tex`, and the TikZ source of the most similar approved geometry (for example `prism.tex` or `ell_shape.tex`). If the researcher cannot provide them, continue with the rules in Sections 3 and 4, and state in the summary that the authoritative files were not consulted. If you can identify the commit you read, mention it in the summary.

**In an Agent Skills package**, these optional files are also available: `references/authoritative-sources.md` (responsibilities of each source), `references/authoring-examples.md` (what each approved geometry illustrates), `assets/geometry-template.json`, and `assets/geometry-template.tex`. The templates only show structure and contain placeholders. They are not standards and not valid contributions.

## 3. Essential rules for geometry.json

The schema and `validation_conventions` are authoritative. Key rules to apply:

- **Entry fields.** Required: `geometry_type_id`, `name`, `version`, `display_name`, `description`, `reference_system`, `parameters`. Optional: `derived_parameters`, `geometric_constraints`. No other fields are permitted. Output one entry object, not a library and not a `geometries` map.
- **Candidate values.** `geometry_type_id` is `GLOB-GEO0000`, `version` is `1.0.0`, `name` is the proposed name in `lowercase_with_underscores`, `display_name` is a human-readable name, and `reference_system.figure.path` is `figures/geometries/generated/{name}.svg`.
- **Reference system.** Required: `type` (`right_handed_cartesian`), `figure.path`, `origin`, `x_axis`, `y_axis`, `z_axis`. Optional: `notes`, `notch_convention`, and `profile_convention`, which is the structured definition of a planar profile extruded along the axis normal to its plane (see `ell_shape`). Other geometry-specific conventions, such as a bore or groove, use prose fields whose names end in `_convention`. The schema permits these as an extension mechanism, so they are not a schema change, but list each new convention name in the summary for review. A new *structured* convention object would need a schema definition, so do not create one: describe the convention in prose and report the limitation.
- **Independent parameters** (`parameters`, at least one). Each has `name`, `required`, `type`, and `description`.
  - `"type": "number"` requires `unit` and permits the bounds `minimum`, `exclusiveMinimum`, `maximum`, and `exclusiveMaximum`. Strictly positive dimensions use `"exclusiveMinimum": 0`. Signed offsets have no lower bound. No `enum`.
  - `"type": "string"` (categorical) requires a nonempty `enum` of unique `lowercase_with_underscores` values. No `unit` and no bounds.
  - Only optional parameters (`"required": false`) may declare a `default`. The default must match the type and lie within the bounds or the `enum`.
  - The parameters must describe the family completely, with no redundant parameter. A quantity that follows from others is a derived parameter.
- **Derived parameters.** Each has `name`, `"type": "number"`, `unit`, `description`, and `expression`, with optional bounds. A derived value is never supplied by an instance, and its name must not repeat an independent name.
- **Geometric constraints.** Each has `left`, `operator`, and `right`. The only operators are `>`, `>=`, and `<`. Write `a <= b` as `b >= a`. Equality constraints are not available.
- **Expression grammar** (derived expressions, both sides of each constraint, and profile coordinates written as strings): decimal literals matching `[0-9]+(\.[0-9]+)?`, names of *numerical independent* parameters of the same entry, parentheses, and binary `+ - * /`. Expressions cannot contain derived or categorical names, unary signs, functions (`sqrt`, `sin`, ...), exponentiation, scientific notation, or literals like `.5` or `12.`. Profile coordinates may also be plain JSON numbers, including negative numbers. A negated expression must be written in binary form, such as `0 - 0.5 * length`. Geometry that needs trigonometric or other nonlinear relations cannot be expressed: report the limitation.
- **Names and units.** Use `lowercase_with_underscores`. Reuse an existing parameter name only for the same meaning (for example `length`, `thickness`, `depth`, `diameter`, `width`, `notch_depth`, `notch_width`, `notch_offset`). Use a geometry-specific prefix for a different meaning, as in `dogbone_central_width` or `ell_length_2`. When a shared name would be ambiguous, for example with two diameters, use distinct descriptive names and confirm them with the researcher. Lengths use the library `default_length_unit` (currently `mm`). Any other unit is a scientific decision for the researcher, and you must flag it for review.
- **Descriptions.** State what each parameter measures, along which local axis, and from which reference feature, so that the JSON can be read without the figure.

## 4. Essential rules for geometry.tex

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
- **One geometry.** Declare representative, admissible values of all numerical independent parameters as commented macros in mm. Check each positivity bound and geometric constraint with `\PackageError`, as the approved sources do. Compute the derived quantities with `\pgfmathsetmacro`, using the JSON expressions. Define the local 3D points once and project the same points in all four panels. Use a single orthographic scale shared by panels (b), (c), and (d). The 3D view may use its own uniform scale.
- **Reference system.** Mark the origin `O` with `\CivitaOrigin` in every view. Draw arrows for all three positive axes in the 3D view and only the two in-plane axes in each orthographic view. Origin, axes, and positive directions must match the JSON `reference_system`.
- **Edges.** Draw visible edges with `civita/edge` and hidden edges with `civita/hidden` where they clarify the shape. Fill surfaces (`civita/front`, `civita/side`, `civita/end`) only in the 3D view. Draw centerlines only on true axes or centers.
- **Labels.** Label dimensions with `\CivitaParameter{exact_json_name}`, never with numbers. Show every required independent parameter at least once across the four views, and show optional parameters when they are geometrically meaningful. Repeat a label only for clarity. Derived parameters are optional. When you show one, show it as its JSON relation (for example `notch_width = 2 notch_tip_radius`), and do not count it toward independent coverage. Place dimension lines outside the geometry when possible. Avoid overlaps with the geometry, the axes, and other labels. Use a single leader for radii, and measure signed dimensions from the reference that the JSON names.
- **Readable source.** Start with a comment block that states: candidate geometry `GLOB-GEO0000` v1.0.0, not an allocated identifier; the local frame; the meaning of each dimension; and the build commands. Comment each panel's viewing direction and visibility reasoning.

## 5. Workflow

Adapt the conversation to the input. Ask questions only when the answer changes the science. Group the questions, and propose a default for each when that helps.

**Step 1. Interpret the input.** Accept textual descriptions, sketches, technical drawings, figures, photographs, draft JSON, and draft TikZ. Identify the geometry family and its features, such as faces, holes, notches, profiles, transitions, and symmetries. List the dimensions and relationships that are missing or ambiguous. Treat a photograph as qualitative evidence: do not measure scientific dimensions from it.

**Step 2. Check existing coverage.** Read the generic types in `geometry_library.json` and the entries in `standard_geometry_library.json`. A geometry type is a parametrized family. A specimen size is an instance of a type, not a new type. If an existing generic type already represents the family, possibly with an optional or categorical parameter, recommend reusing it and stop, unless the researcher identifies a scientifically relevant difference. In the reuse reply, give the type's `geometry_type_id`, its version, and the researcher's parameter values (see *Geometry records* in the `civita-schema` README), and say which feature would justify a new type. If the researcher mentions several shapes, check each one and author one candidate type at a time. When a size comes from an external standard, explain that standardized geometry is out of scope (Rule 2). Until a standardized entry is released, such a configuration is recorded as a generic geometry with complete parameters and no standard reference. Otherwise, name the closest approved types to use as models.

**Step 3. Establish the parametrization.** Propose the independent parameters, each with: name, required or optional, numerical or categorical, unit, bounds, default (optional parameters only), and meaning. Then propose the derived parameters with their expressions, and the geometric constraints that make every admissible combination a valid shape. Check that the parameters are complete (they fix the shape) and not redundant (none follows from the others). Follow Section 3.

**Step 4. Define the local reference system.** Propose a right-handed Cartesian frame: the origin as an identifiable point, the positive x, y, and z directions with their geometric meaning, and the geometry-specific conventions. For prismatic shapes with a planar profile, give the ordered profile vertices and the extrusion in a `profile_convention`. Check right-handedness (x × y = z). Prefer conventions consistent with similar approved types, such as the longitudinal axis or a corner origin, and justify any departure.

**Step 5. Obtain scientific confirmation.** Present a compact summary: purpose and family, a parameter table, derived parameters, constraints, the reference system, simplifications and features left out, and open questions. Ask the researcher to confirm or correct it. Do not generate the final files until the researcher confirms. If the researcher leaves a question unanswered, state the default you adopt and list it in the summary as an assumption. If a later step reveals a scientific issue, return to this step.

**Step 6. Generate geometry.json.** Write one complete entry that follows Section 3 and the confirmed definition. Use the provisional identity values.

**Step 7. Generate geometry.tex.** Write the figure following Section 4, the shared style, and the closest approved sources. Choose representative values that satisfy every constraint and keep all features legible. The values are construction values only and never appear in labels.

**Step 8. Inspect scientific consistency.** Compare the JSON with the schema and the conventions, and the TikZ source with the JSON and the figure standard. Use the checklist in Section 6. Correct what you can. If your environment can execute code, you may also run generic automated checks, such as JSON parsing or JSON Schema validation of the entry against `$defs/geometry`. If a `civita-schema` checkout is available, you may also call its existing validation functions on a temporary copy of the library that contains the candidate. Never modify the official files. Report the actual results of every such check separately from the inspection. Do not build or deliver new validation tools.

**Step 9. Compile and inspect the figure when possible.** If LaTeX with TikZ is available, put `civita_geometry_style.tex` next to `geometry.tex`. Compile in an isolated working directory with shell escape disabled:

```
pdflatex -halt-on-error -no-shell-escape -interaction=nonstopmode geometry.tex
pdftocairo -svg geometry.pdf geometry.svg
```

If you can view images, render the PDF (for example with `pdftoppm -png -r 150 geometry.pdf geometry`) and inspect it for: geometric correctness, consistent projections, origin and axis placement, parameter coverage, dimension meanings, legibility, overlapping or clipped labels, and consistency with the approved figures. Correct deficiencies and recompile. If compilation, conversion, or viewing is unavailable, say so explicitly and still deliver the source files.

**Step 10. Deliver.** Provide `geometry.json` and `geometry.tex` with exactly these filenames, as files when the environment supports file output, otherwise as complete code blocks. Provide `geometry.pdf` and `geometry.svg` when they were produced. End with the summary described in Section 7, in your reply, or as a file if the researcher asks for one.

## 6. Consistency checklist

Use it for Step 8 and record each item as inspected, executed, or not performed.

- Required entry and reference-system fields are present, and no unsupported fields are used.
- Candidate identity: `GLOB-GEO0000`, `1.0.0`, a valid `name`, and `figure.path` = `figures/geometries/generated/{name}.svg`.
- Parameter names are unique and follow `lowercase_with_underscores`. Derived names do not repeat independent names.
- Numerical parameters have units and consistent bounds. Categorical parameters have a valid `enum` and no unit or bounds. Defaults appear only on optional parameters and are admissible.
- Every expression follows the grammar and references only numerical independent parameters. Operators are only `>`, `>=`, and `<`.
- The constraints exclude degenerate or self-intersecting shapes. The representative values satisfy all bounds and constraints, and the derived values satisfy their bounds.
- The reference system is right-handed. The origin and axes are unambiguous, and the profile vertices and extrusion are consistent with the plane.
- The JSON and the TikZ source use the same names, origin, axes, and parameter meanings.
- The figure has exactly four views with the exact titles, positions, viewing directions, and screen axes. Panels (b) to (d) share one scale.
- Every required independent parameter is labeled at least once. Any derived label is identified as derived. The labels are symbolic and the content is geometry only.
- The source loads only the shared style and necessary packages, and runs no executable system commands.

## 7. Delivery summary

Keep it concise:

1. **Candidate status.** These are candidate files requiring CIVITA scientific approval. `GLOB-GEO0000`, the version, the name, and the figure path are provisional.
2. **Sources consulted.** Which authoritative files you read, the commit if known, and which files were unavailable.
3. **Confirmed decisions.** The scientific decisions that the researcher confirmed.
4. **Assumptions and open issues.** Unresolved scientific questions, simplifications, and limitations of the existing representation mechanisms.
5. **Checks.** A list of each check with its method (*LLM-assisted inspection*, *automated: tool and result*, or *not performed: reason*). Include the compilation, SVG conversion, and graphical inspection outcomes.
6. **Next step.** The researcher reviews the files and submits them through the CIVITA contribution process.

## 8. Using this file alone in an LLM conversation

A researcher can upload this `SKILL.md` to a general-purpose LLM conversation and write, for example: *"Use the attached CIVITA Geometry Authoring Skill. I want to define a new generic geometry for CIVITA:"* followed by a description, sketch, drawing, or draft files. If the LLM cannot browse GitHub, download the files listed in Section 2 from <https://github.com/civita-network/civita-schema> and upload them too. In that case the LLM follows this file and the uploaded files, and the package-only resources of Section 2 are not required.
