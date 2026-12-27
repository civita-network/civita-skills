# CIVITA Test Auditing Skill

| Field | Value |
| --- | --- |
| Skill name | `test-auditing` |
| Version | 0.1.0, pre-release (public preview) |
| Package | [CIVITA Test Development Skill package](../test-development/) v0.1.1 |

The skill performs an optional, independent advisory audit of one Test candidate ZIP without access to the authoring session, and delivers a standalone report with separate candidate and authoring-process findings. Its instructions are in [SKILL.md](SKILL.md). It is the finalized form of the approved Test Master Prompt V4; see the [reconciliation record](../test-development/references/reconciliation.md).

Contributors use the package ZIP, in which this folder is self-contained: its `references/` holds the [package specification](../test-development/references/candidate-package-specification.md), the [authoritative sources guide](../test-development/references/authoritative-sources.md), the reconciliation record and unmodified copies of the authoritative CIVITA resources at the revisions recorded in the package `SOURCE.md`. On GitHub, the shared references are maintained once in [`skills/test-development/references/`](../test-development/references/). See the [package README](../test-development/README.md) for the workflow, platform requirements, distribution and assembly.

## Licensing

`SKILL.md` and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode). Attribution: *CIVITA Test Auditing Skill, CIVITA contributors, <https://github.com/civita-network/civita-skills>*. When you adapt the instructions, indicate your changes. Bundled CIVITA specifications and other bundled files keep their own terms, listed in the [package README](../test-development/README.md#licensing). Files that you generate with the skill are governed by the CIVITA contribution terms when you submit them. The CIVITA name and identity are not licensed; see the [CIVITA licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md).
