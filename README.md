# civita-skills

The repository contains CIVITA skills used to perform various operations with users' LLM of choice.

Each skill lives in its own directory under [`skills/`](skills/) and follows the open [Agent Skills specification](https://agentskills.io/specification). Every skill is versioned independently. Contributors use self-contained ZIP packages in environments that can extract, inspect, and create ZIP archives.

This repository maintains each skill's instructions and templates. Distribution ZIPs add unmodified copies of relevant authoritative specifications and validation resources from a documented revision. Scientific definitions are maintained in their authoritative repositories, such as [`civita-schema`](https://github.com/civita-network/civita-schema).

## Skills

| Skill | Version | Status | Distribution |
| --- | --- | --- | --- |
| [Geometry Authoring](skills/geometry-authoring/) | 0.7.0 | Pre-release | [Package status](skills/geometry-authoring/README.md#use-the-zip) |
| [Test Authoring](skills/test-authoring/) | 0.1.0 | Pre-release | [Test Development package](skills/test-development/README.md#use-the-zip) v0.1.0 |
| [Test Auditing](skills/test-auditing/) | 0.1.0 | Pre-release | [Test Development package](skills/test-development/README.md#use-the-zip) v0.1.0 |

See each skill's `README.md` for use, installation, and how to assemble its contributor ZIP. The Test Authoring and Test Auditing skills are distributed together in one package assembled from [`skills/test-development/`](skills/test-development/), which holds their shared references, submission prompt and distribution; it is not itself a skill.

## Status

CIVITA skills are in pre-release development. The Geometry Authoring Skill and the Test Development Skill package public previews are available for scientific evaluation. Files generated with a skill are candidate contributions until CIVITA maintainers have scientifically reviewed and approved them.

## Licensing

Skill instructions and documentation are licensed under CC BY 4.0. Templates and scripts are licensed under MIT. See [LICENSING.md](LICENSING.md) for the file-specific terms.

## Contributing

See the CIVITA [contribution guidelines](https://github.com/civita-network/civita/blob/main/CONTRIBUTING.md) and [licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md). Development agents follow [AGENTS.md](AGENTS.md).
