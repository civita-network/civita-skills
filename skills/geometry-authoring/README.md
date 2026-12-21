# CIVITA Geometry Authoring Skill

| Field | Value |
| --- | --- |
| Skill name | `geometry-authoring` |
| Version | 0.7.0, pre-release |
| Scope | Candidate generic geometry types and four-view TikZ figures |
| Contributor distribution | Self-contained ZIP compatible with the [Agent Skills specification](https://agentskills.io/specification) |

The skill checks whether the CIVITA Geometry Library or the Geometry Standards controlled vocabulary already covers the request, asks the researcher to confirm the complete definition, and prepares a candidate geometry, four-view figure, and verification package. It uses the authoritative geometry rules and the official validator bundled at a recorded revision. The researcher reviews the complete ZIP and authorizes sharing with the CIVITA working group before submission. Scientific approval is separate from archival.

## Use the ZIP

Download the complete v0.7.0 preview ZIP from the CIVITA Browser and use it in an environment capable of extracting, inspecting, and generating ZIP archives. Attach the complete archive to a capable assistant or install the extracted `geometry-authoring/` folder as your [Agent Skills client](https://agentskills.io/clients) directs. Keep the directory name and all resources.

Start with `SOURCE.md` for the exact revisions, inventory, and licensing. [SKILL.md](SKILL.md) is the maintained source on GitHub. Contributor distribution uses the assembled archive containing the reference material and validator. Read [Authoritative sources](references/authoritative-sources.md) for the exact validation commands.

The complete ZIP includes the candidate definition, figure source, interaction record, and verification report. Authorized working group members submit it unchanged under `civita-geometry-contributions/submissions/` through a pull request to the [private contribution archive](https://github.com/civita-network/civita-contributions). See the [submission instructions](https://github.com/civita-network/civita-contributions/blob/main/CONTRIBUTING.md) and the [coding-agent prompt](SUBMISSION_PROMPT.md). GitHub Actions runs administrative checks. A designated maintainer verifies the submission and merges manually to acknowledge archival. All authorized repository members may inspect and download the package.

## Runtime and verification

- **Official validation.** Run the bundled candidate procedure when execution is available, using Node.js 24 LTS, Ajv 8.20.0, and ajv-formats 3.0.1. The package includes the locked JavaScript dependencies for local resolution without internet access. If the host omits them, use `npm ci` with the bundled lockfile when installation is available. Record any runtime or dependency failure as incomplete validation.
- **Figure verification.** The bundled style and approved TikZ sources are reference resources. Building a candidate requires LaTeX with TikZ, `standalone`, and Latin Modern fonts. SVG conversion uses Poppler's `pdftocairo`. Graphical inspection requires a viewer. Report which checks actually ran.
- **Scientific verification.** Confirm the complete definition with the researcher, inspect limiting cases and other admissibility requirements, and report what the current validators can enforce. Candidate structural and semantic checks work without rendered reference figures or Git history. Formal scientific approval follows CIVITA review.

## Distribution history

| Version | Published | Status | ZIP | Size | SHA-256 | Skill source commit | Scientific specification commit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | December 21, 2026 | Public preview, pre-release | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/75eea9ec9ff3035b23395ab683104ce3d1d004b1/skills/geometry-authoring/distribution/civita-geometry-authoring-v0.7.0.zip) | 623,545 bytes | `1b1542e47003ef18150567beef8af9b698f273ab07a3fe96b9a0967d4f178bf3` | `f147228c24d1fc11acadbb62bed9ce9ecfa1c926` | `92e94f07db167ffa8f2779a42e2611074d9aed20` |
| 0.6.0 | December 8, 2026 | Public preview, pre-release | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/d920d4a14ddc72b1f247c4fe08fb457ac2c3f5f1/skills/geometry-authoring/distribution/civita-geometry-authoring-v0.6.0.zip) | 705,984 bytes | `b8394c8ea461eeab34af3471faf60c2ec3ddeab44444bf8c9e7264531eb380a4` | `0375c960825c6cc221e7ebd49330d6c3ad4d7868` | `78d6ffdaebdac7e3896edf489207938094a579ac` |
| 0.5.0 | December 6, 2026 | Public preview, pre-release | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/95b88464367cb00383552df1454ba6ff7cb83ddf/skills/geometry-authoring/distribution/civita-geometry-authoring-v0.5.0.zip) | 653,453 bytes | `74aa329e2bad490568362b53769f5225bf79ecc3173b34d168a67785b9fb0056` | `a1dd3c7b64de69987b0e630e31a1c3cc5ba29488` | `e0e21e29d8258a8ff0195d29919364a439b12f21` |
| 0.4.0 | December 5, 2026 | Public preview, pre-release | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/6e20fe54b354fa3a72d71e20de6c1d67c59b6493/skills/geometry-authoring/distribution/civita-geometry-authoring-v0.4.0.zip) | 653,040 bytes | `4f6ef46e26c779a6004452dd9b893def823e22c94ff7b95526f48610ba5d4cfc` | `9f18cb6e94b860cf54c7f93d6d1c7abf502259a2` | `e0e21e29d8258a8ff0195d29919364a439b12f21` |
| 0.3.0 | December 4, 2026 | Public preview, pre-release | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/2089b24d5a978a67af407ed29a5ac6ee650e1a51/skills/geometry-authoring/distribution/civita-geometry-authoring-v0.3.0.zip) | 651,352 bytes | `5cdb7228a764dcc3a871c3d521f3408bf11221120ce38ff68135ea33c62c03d0` | [`79c9701`](https://github.com/civita-network/civita-skills/commit/79c9701e982c72554e8c95a9453f4cda39ee8f22) | [`e0e21e2`](https://github.com/civita-network/civita-schema/commit/e0e21e29d8258a8ff0195d29919364a439b12f21) |
| 0.2.0 | December 2, 2026 | Public preview, pre-release | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/a4847fb19e50a19cc17ef7d638d2cfe72e0af358/skills/geometry-authoring/distribution/civita-geometry-authoring-v0.2.0.zip) | 645,799 bytes | `c2a720948a2eef6461a9b78d4b8f8142334a140440405a28ff66b5be8d1260bf` | [`2cfbe8e`](https://github.com/civita-network/civita-skills/commit/2cfbe8ea5c2c58ea3756691895555cbfb6518d55) | [`ec6e381`](https://github.com/civita-network/civita-schema/commit/ec6e381f85d6ed24cbb9e47b8ed070616954d7e0) |

This public preview is available for broader scientific evaluation. Each row identifies the shipped ZIP by an immutable archive commit and records the separate source commits from its `SOURCE.md`.

## Periodically assemble the distribution

1. Select published commits from the `main` branches of [civita-skills](https://github.com/civita-network/civita-skills) and [civita-schema](https://github.com/civita-network/civita-schema). Confirm that the skill's guidance agrees with the selected schema revision, including the documented candidate command. Refreshing the references alone preserves the skill version when compatible.
2. Export the skill source files from `skills/geometry-authoring/` at the selected commit to a clean staging directory. Exclude `distribution/` itself, keeping `geometry-authoring/` as the archive root. Under it, create `references/civita-schema/`. From the selected schema commit, copy byte-for-byte the files in [the bundled file inventory](references/authoritative-sources.md), including the approved TikZ sources, the shared style, and license notices. Copy source bytes from Git, for example with `git archive`. The scope is limited to files needed for authoring and candidate validation.
3. With Node.js 24 LTS and npm, run `npm ci --include=dev --ignore-scripts` in the staged `references/civita-schema/` directory. Keep the six locked npm packages and their licenses in `node_modules/` for offline use. Omit the dependency maintainers' CI files, tests, and benchmarks from the ZIP. Keep the authoritative `package.json` and `package-lock.json` byte-for-byte.
4. Write `SOURCE.md` in the staged skill root with the skill version, both repository URLs and full commits, the assembly date, the complete relative-path inventory of authoritative files, and all applicable license and attribution information. Record the locked package names, versions, and notice locations when bundled.
5. From the staging parent, create a new ZIP using `zip -r civita-geometry-authoring-v<VERSION>.zip geometry-authoring`. Extract it in a fresh directory. Check its single root, inventory, license notices, ZIP integrity, and byte-for-byte correspondence with the selected commits. Check that only the approved scientific and technical resources are present, with source figures only. Execute official candidate and instance validation from the extracted ZIP. Record its path, size, and SHA-256.

Publish approved ZIPs under this skill’s `distribution/` directory. Add a history row with the immutable download URL, date, status, size, checksum, and both source commits. Keep earlier rows and their pinned URLs when versions change or scientific references are refreshed. The pre-release skill version is independent of the version and Git revision of the library, schema, and figure design standard. Provide feedback through [GitHub issues](https://github.com/civita-network/civita-skills/issues) using material authorized for public sharing.

## Licensing

| Material | License |
| --- | --- |
| `SKILL.md`, `README.md`, `SOURCE.md`, and original skill references (instructions and documentation) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode) |
| `assets/geometry-template.json` and `assets/geometry-template.tex` (templates) | MIT, text below |
| Bundled approved CIVITA TikZ sources and shared style | [CC0 1.0](https://github.com/civita-network/civita-schema/blob/main/LICENSING.md), in `civita-schema` |
| Bundled CIVITA scientific and technical specifications | Their own terms, in [`civita-schema`](https://github.com/civita-network/civita-schema/blob/main/LICENSING.md) |

Bundled npm dependency files retain their original license notices. Ajv, ajv-formats, fast-deep-equal, json-schema-traverse, and require-from-string are MIT. fast-uri is BSD-3-Clause. See the licenses inside the bundled packages.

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
