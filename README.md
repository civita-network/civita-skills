# civita-skills

The repository contains CIVITA skills used to perform various operations with users' LLM of choice.

Each skill lives in its own directory under [`skills/`](skills/) and follows the open [Agent Skills specification](https://agentskills.io/specification). Every skill is versioned independently. Contributors use self-contained ZIP packages in environments that can extract, inspect, and create ZIP archives.

This repository maintains each skill's instructions and templates. Distribution ZIPs add unmodified copies of relevant authoritative specifications and validation resources from a documented revision. Scientific definitions are maintained in their authoritative repositories, such as [`civita-schema`](https://github.com/civita-network/civita-schema).

## Skills

| Skill | Version | Status | Purpose |
| --- | --- | --- | --- |
| [`geometry-authoring`](skills/geometry-authoring/) | 0.2.0 | Pre-release | Prepare a candidate CIVITA generic geometry contribution ZIP with a four-view TikZ figure, scientific provenance, and verification results. |

See each skill's `README.md` for use, installation, and how to assemble its contributor ZIP.

## Status

The skills are in pre-release development. Publication on the `main` branch is not a formal release, does not scientifically approve the skills, and does not approve them for unrestricted community distribution. Files generated with a skill are candidate contributions until CIVITA maintainers have scientifically reviewed and approved them.

## Licensing

Skill instructions and documentation are licensed under CC BY 4.0. Templates and scripts are licensed under MIT. See [LICENSING.md](LICENSING.md) for the file-specific terms.

## Contributing

See the CIVITA [contribution guidelines](https://github.com/civita-network/civita/blob/main/CONTRIBUTING.md) and [licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md). Development agents follow [AGENTS.md](AGENTS.md).
