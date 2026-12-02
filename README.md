# civita-skills

The repository contains CIVITA skills used to perform various operations with users' LLM of choice.

Each skill lives in its own directory under [`skills/`](skills/) and follows the open [Agent Skills specification](https://agentskills.io/specification). Every skill is versioned independently and can be distributed on its own, without installing other CIVITA skills. The `SKILL.md` file of each skill also works as standalone Markdown instructions that can be uploaded into a general-purpose LLM conversation.

Skills contain procedural instructions and templates only. The authoritative CIVITA scientific specifications remain in their own repositories, such as [`civita-schema`](https://github.com/civita-network/civita-schema). Each skill directs the LLM to read those specifications.

## Skills

| Skill | Version | Status | Purpose |
| --- | --- | --- | --- |
| [`geometry-authoring`](skills/geometry-authoring/) | 0.1.0 | Pre-release | Prepare a candidate CIVITA generic geometry definition (`geometry.json`) and its four-view LaTeX TikZ figure (`geometry.tex`). |

See each skill's `README.md` for usage and installation instructions.

## Status

The skills are in pre-release development. Publication on the `main` branch is not a formal release, does not scientifically approve the skills, and does not approve them for unrestricted community distribution. Files generated with a skill are candidate contributions until CIVITA maintainers have scientifically reviewed and approved them.

## Licensing

Skill instructions and documentation are licensed under CC BY 4.0. Templates and scripts are licensed under MIT. See [LICENSING.md](LICENSING.md) for the file-specific terms.

## Contributing

See the CIVITA [contribution guidelines](https://github.com/civita-network/civita/blob/main/CONTRIBUTING.md) and [licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md). Development agents follow [AGENTS.md](AGENTS.md).
