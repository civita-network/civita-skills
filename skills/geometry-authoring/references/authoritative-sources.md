# Authoritative sources for geometry authoring

This file lists the CIVITA resources that define generic geometry and what each one is responsible for. The skill points to these resources and adds no rules of its own. Read the current `main` branch of each repository. Revision pinning and compatibility management are not implemented in skill version 0.1.0, so the skill always reads the current files. If you know the commit you consulted, report it.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [`civita-network/civita-schema`](https://github.com/civita-network/civita-schema) | The authoritative geometry specifications: schemas, both geometry libraries, the figure design standard, the shared TikZ style, the approved figures, and the validators. |
| [`civita-network/civita-skills`](https://github.com/civita-network/civita-skills) | This skill. It contains instructions and templates and is not a source of scientific definitions. |
| [`civita-network/civita`](https://github.com/civita-network/civita) | Project-wide licensing, attribution, and contribution policies. |

Raw file base URL for `civita-schema`: `https://raw.githubusercontent.com/civita-network/civita-schema/main/`

## Files in civita-schema

| File | Responsibility | How the skill uses it |
| --- | --- | --- |
| `geometry_library.schema.json` | Structural JSON Schema (Draft 2020-12) for the Generic Geometry Library. `$defs/geometry` defines one geometry entry. | Defines the required and permitted fields of `geometry.json`. Its descriptions name the relationships that only the semantic validator checks. |
| `geometry_library.json` | The approved generic geometry types, `global_conventions` (coordinate system, default length unit, naming, identifier pattern, figure path base), and `validation_conventions` (parameters, defaults, bounds, constraints, derived parameters, expression syntax). | Shows existing coverage for the reuse check, existing parameter names and their meanings, and the normative interpretation rules. |
| `geometry_figure_design_standard.json` | The figure standard: coordinate conventions, the 2 × 2 layout, the four mandatory views with their viewing directions and screen axes, parameter labels, dimensioning, graphical style, TikZ implementation, validation rules, and scope. | Governs `geometry.tex` and the graphical inspection. |
| `figures/geometries/tikz/civita_geometry_style.tex` | Shared colors, line styles, panel dimensions, and macros (`\CivitaCanvas`, `CivitaPanel`, `\CivitaAxis`, `\CivitaOrigin`, `\CivitaHorizontalDimension`, `\CivitaVerticalDimension`, `\CivitaParameter`). | `geometry.tex` imports it with `\input{civita_geometry_style.tex}`. It must sit next to `geometry.tex` for compilation. |
| `figures/geometries/tikz/{name}.tex` | The approved TikZ sources, one per generic geometry. | Reference examples of source organization and construction techniques. See [authoring-examples.md](authoring-examples.md). |
| `figures/geometries/generated/{name}.svg` and `.pdf` | Rendered approved figures. SVG is for web applications and PDF is for LaTeX documentation. | Visual references for the graphical inspection. They also show the path convention behind the candidate `figure.path`. |
| `README.md` | Interpretation guidance: *Geometry library*, *Derived parameters and geometric constraints*, *Validation*, and *Standardized Geometry Library*. | Explains the expression grammar, the three validation layers, and the difference between generic and standardized geometry. |
| `standard_geometry_library.json` and `standard_geometry_library.schema.json` | Standardized geometries: external designations mapped to one generic type with fixed nominal parameters. | Checked during the coverage step. Standardized authoring is outside the skill's scope. |
| `metadata.schema.json` | Metadata of whole specification files. | Not used in a single candidate entry, which carries no specification metadata. |
| `scripts/geometry_library_validation.mjs` and `scripts/validate_geometry_library.mjs` | Reference implementation of the structural, semantic, and figure-file checks (`npm run validate:geometry`). | Read to interpret a rule exactly, for example the expression tokenizer. Running the validator on a candidate is not part of skill version 0.1.0. |
| `tests/` and `tests/fixtures/geometry_library_reference.json` | Validator tests and the scientific regression snapshot of the approved definitions. | Context only. The snapshot is never changed by contributors. |
| `LICENSING.md`, `LICENSE`, `LICENSE-CC0` | Licensing of the schema repository. The seven geometry figures and their TikZ sources are CC0 1.0. | Shows the terms under which approved figures can be reused as models. |

## Precedence

1. An explicitly approved specification file in `civita-schema` takes precedence over the README, the reference figures, and this skill.
2. The JSON definition and its figure must agree. When an approved figure seems to disagree with its JSON definition, follow the JSON and report the discrepancy. Do not copy it into a candidate.
3. Illustrative choices in an individual approved figure, such as representative values, label placement, arc approximations, or panel offsets, are examples and not requirements.

## When files are unavailable

Tell the researcher which files you could not read. Ask them to upload at least `geometry_library.schema.json`, `geometry_library.json`, `geometry_figure_design_standard.json`, `civita_geometry_style.tex`, and the TikZ source of the most similar approved geometry. If they cannot, continue with the essential rules in `SKILL.md` and report in the summary that the authoritative files were not consulted.
