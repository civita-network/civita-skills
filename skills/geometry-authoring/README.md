# CIVITA Geometry Authoring Skill

| Field | Value |
| --- | --- |
| Skill name | `geometry-authoring` |
| Version | 0.1.0 (pre-release; recorded in the `metadata.version` field of [`SKILL.md`](SKILL.md)) |
| Status | Preliminary functional implementation for manual scientific evaluation. Not a formal release. |
| Scope | Candidate **generic** geometry types for the CIVITA Generic Geometry Library. Standardized geometry authoring is out of scope. |
| Format | [Agent Skills](https://agentskills.io/specification) package and standalone Markdown |

The skill helps researchers use their preferred LLM to prepare a candidate CIVITA generic geometry: a geometry definition (`geometry.json`) that follows the existing entry structure of [`geometry_library.schema.json`](https://github.com/civita-network/civita-schema/blob/main/geometry_library.schema.json), and an editable four-view LaTeX TikZ figure (`geometry.tex`) that follows the [CIVITA Geometry Figure Design Standard](https://github.com/civita-network/civita-schema/blob/main/geometry_figure_design_standard.json) and imports the shared CIVITA TikZ style. When the environment can compile LaTeX, the skill also produces `geometry.pdf` and `geometry.svg`.

The skill guides the researcher through ten steps: interpret the input, check whether the geometry already exists, establish the parametrization, define the local reference system, obtain the researcher's scientific confirmation, generate the two files, inspect their consistency, compile and inspect the figure when possible, and deliver the files with a report of the checks.

> **Candidate contributions only.** Generated files use the provisional identifier `GLOB-GEO0000` and version `1.0.0`. They are not CIVITA definitions until CIVITA maintainers have scientifically reviewed and approved them. Maintainers assign the definitive identifier, version, name, and figure path. The skill does not modify the CIVITA libraries and does not submit anything.

## Contents

```
geometry-authoring/
├── SKILL.md                              Complete skill instructions (also usable alone)
├── README.md                             This file
├── references/
│   ├── authoritative-sources.md          The CIVITA files the skill relies on, and their roles
│   └── authoring-examples.md             What each approved CIVITA geometry illustrates
└── assets/
    ├── geometry-template.json            Structure of one candidate entry, with placeholders
    └── geometry-template.tex             Structure of a four-view TikZ source, with placeholders
```

The scientific specifications are not copied into the skill. The skill directs the LLM to the current files in [`civita-network/civita-schema`](https://github.com/civita-network/civita-schema).

## Using the skill

### Option A: standalone Markdown in any LLM conversation

This option works in any general-purpose LLM chat, whether or not it supports skills.

1. Download [`SKILL.md`](https://raw.githubusercontent.com/civita-network/civita-skills/main/skills/geometry-authoring/SKILL.md).
2. Start a new conversation and upload `SKILL.md`, or paste its contents.
3. Start the task, for example:

   > Use the attached CIVITA Geometry Authoring Skill. I want to define a new generic geometry for CIVITA: a hollow circular cylinder (tube) used for torsion tests. A sketch is attached.

4. Attach any material you have: a description, sketch, technical drawing, figure, photograph, or draft JSON or TikZ.
5. **If the LLM cannot access GitHub**, download these files from [`civita-schema`](https://github.com/civita-network/civita-schema) and upload them as well:
   - `geometry_library.schema.json`
   - `geometry_library.json`
   - `geometry_figure_design_standard.json`
   - `figures/geometries/tikz/civita_geometry_style.tex`
   - the TikZ source of the most similar approved geometry, from `figures/geometries/tikz/`

   The LLM reports which authoritative files it could and could not consult.

### Option B: Agent Skills package

Install the complete `geometry-authoring` directory in an environment that supports the open [Agent Skills](https://agentskills.io/) format. Not every LLM environment supports skill installation. Where it is not supported, use Option A.

To obtain the directory, download the repository (**Code → Download ZIP** on GitHub, or `git clone https://github.com/civita-network/civita-skills.git`) and copy `skills/geometry-authoring/`. Keep the directory name `geometry-authoring`, which must match the `name` field in `SKILL.md`.

Installation for specific environments, as documented by each provider when this version was prepared (December 2026). Check the linked documentation for current details.

- **Claude Code** ([documentation](https://code.claude.com/docs/en/skills)). Copy the directory to `~/.claude/skills/geometry-authoring/` (personal, all projects) or to `.claude/skills/geometry-authoring/` inside a project (shared with that project). Claude Code detects new skills automatically. If the skill does not appear, run `/reload-skills`.
- **Claude apps (claude.ai)** ([Help Center: Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)). Turn on code execution: on individual plans, go to Settings → Capabilities ("Code execution and file creation"). On Team and Enterprise plans, code execution is controlled by organization settings. Create a ZIP archive whose top level contains the `geometry-authoring` folder, not the bare files. Then open Customize → Skills, choose **+** → **Create skill** → **Upload a skill**, and upload the ZIP. Plan availability and menu names are described in the Help Center.
- **Claude API** ([documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)). Upload the skill through the Skills API (`/v1/skills`). Skills on the API run without network access, so provide the authoritative CIVITA files to the conversation.
- **OpenAI Codex and other Agent Skills clients.** Many agents support the Agent Skills format; see the [list of compatible clients](https://agentskills.io/clients). Install the directory where your client's official documentation specifies. For Codex, see the [Codex skills documentation](https://developers.openai.com/codex/skills). The installation locations of these clients were not verified for this version.

After installation, describe your geometry task. The skill activates when a request matches its description, or you can ask for it by name.

### Figure compilation (optional)

To compile `geometry.tex`, place [`civita_geometry_style.tex`](https://github.com/civita-network/civita-schema/blob/main/figures/geometries/tikz/civita_geometry_style.tex) in the same directory and run:

```bash
pdflatex -halt-on-error -no-shell-escape -interaction=nonstopmode geometry.tex
```

```bash
pdftocairo -svg geometry.pdf geometry.svg
```

This requires a LaTeX distribution with TikZ, `standalone`, and Latin Modern fonts, plus Poppler's `pdftocairo` for SVG conversion. Keep shell escape disabled. A successful build shows only that the source compiles. It does not establish scientific correctness.

## Validation and evaluation status

- The skill uses **LLM-assisted inspection** against the authoritative specifications. It contains no dedicated validation utility. Automated checks are reported only when they actually ran.
- Automated specification retrieval, revision pinning, compatibility management, and offline operation are deferred. The skill reads the current `main` branch of `civita-schema`.
- Version 0.1.0 has received only a basic manual check by its developers. The CIVITA project owner is conducting scientific evaluation with early researchers. Formal evaluation datasets and automated regression testing are deferred.

Feedback on generated definitions, figures, and difficulties is welcome through [issues](https://github.com/civita-network/civita-skills/issues) in this repository. Do not include unpublished or confidential research material in public issues.

## Versioning

The skill is versioned independently of the CIVITA geometry libraries and the figure design standard, using semantic versioning. The version is recorded in the `metadata.version` field of the `SKILL.md` front matter. Publication on the GitHub `main` branch is not a formal release and does not approve the skill for unrestricted community distribution.

## Licensing

| Material | License |
| --- | --- |
| `SKILL.md`, `README.md`, and `references/*.md` (instructions and documentation) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode) |
| `assets/geometry-template.json` and `assets/geometry-template.tex` (templates) | MIT, text below |
| Approved CIVITA geometry figures and TikZ sources referenced by the skill | [CC0 1.0](https://github.com/civita-network/civita-schema/blob/main/LICENSING.md), in `civita-schema` |
| CIVITA specifications referenced by the skill | Their own terms, in [`civita-schema`](https://github.com/civita-network/civita-schema/blob/main/LICENSING.md) |

Attribution for CC BY 4.0: *CIVITA Geometry Authoring Skill, CIVITA contributors, <https://github.com/civita-network/civita-skills>*. When you adapt the instructions, indicate your changes.

The CC BY 4.0 and MIT licenses cover the skill files only. Files that you generate with the skill are governed by the CIVITA contribution terms when you submit them. The CIVITA name and identity are not licensed; see the [CIVITA licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md).

MIT License for the templates:

```
Copyright (c) 2026-present CIVITA contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
