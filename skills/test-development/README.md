# CIVITA Test Development Skill package

| Field | Value |
| --- | --- |
| Package | `civita-test-development` |
| Version | 0.1.1, pre-release (public preview) |
| Skills | [Test Authoring](../test-authoring/) (`test-authoring` 0.1.0) and [Test Auditing](../test-auditing/) (`test-auditing` 0.1.0) |
| Scope | Candidate canonical test types of the CIVITA Experimental Database Tests entity |
| Contributor distribution | One self-contained ZIP holding both skills, compatible with the [Agent Skills specification](https://agentskills.io/specification) |

This directory assembles the two Test skills into one downloadable package. It is not itself a skill. The skills are finalized from the approved Test Authoring and Test Auditing Master Prompts V4 and reconciled with the CIVITA Test Figure Design Standard ([reconciliation record](references/reconciliation.md)). Files produced with them are candidate contributions until authorized CIVITA researchers have reviewed and approved them scientifically.

## Workflow

1. **Develop.** Use the **Test Authoring Skill** with a capable LLM to develop one candidate test type through an incremental scientific dialogue, with explicit confirmation of every consequential decision. The session produces one private candidate ZIP named `<lastname>_<YYYY>_<MM>_<DD>_<n>_<test_name>.zip` ([package specification](references/candidate-package-specification.md)).
2. **Audit (optional, strongly encouraged).** Give the unchanged candidate ZIP to the **Test Auditing Skill**, preferably in a separate session with another LLM. The auditor needs no access to the authoring session and delivers a standalone report.
3. **Resolve.** Return the report to the authoring session (or a fresh one with the ZIP and report). Test Authoring Stage 4 records a disposition for every finding, obtains your confirmation and produces a revised, newly numbered ZIP carrying `audit_resolution.md` and an unmodified copy of the report. The audited ZIP and the report stay unchanged. No re-audit is required.
4. **Submit.** Authorized CIVITA working group members submit the final candidate ZIP unchanged by pull request to `civita-test-contributions/submissions/` in the private [civita-contributions](https://github.com/civita-network/civita-contributions) archive. Use the [submission prompt](SUBMISSION_PROMPT.md) with a coding agent, or the archive's manual instructions. A candidate without an independent audit is eligible.
5. **Archival and review.** GitHub Actions runs common and Test-specific administrative validation. A designated maintainer verifies the submission with trusted code and merges manually, preserving the original ZIP. The merge acknowledges archival only: authorized CIVITA researchers subsequently review the science and approve it or request revisions, and approved contributions are integrated into the authoritative CIVITA resources through separate workflows.

## Use the ZIP

Download the package from the Tests page of the [CIVITA Browser](https://civita.network/explore#tests), or from the immutable URL in the distribution history below. Use it in an environment that can extract, inspect and create ZIP archives. Either attach the complete ZIP to a capable assistant and name the skill to use, or install the extracted `test-authoring/` and `test-auditing/` folders as your [Agent Skills client](https://agentskills.io/clients) directs. Each skill folder is self-contained and executes independently: it carries its own copy of the shared references and authoritative resources. Keep the folder names and all resources. In an LLM without Agent Skills support, provide the skill's `SKILL.md` as the instructions together with its `references/` files.

Start with `SOURCE.md` for the exact revisions, inventory and licensing.

## Platform requirements and limitations

The skills are written for any capable LLM environment and depend on no particular AI provider. What a session can complete depends on the environment, and the skills require these limits to be disclosed, never simulated:

- **File handling.** Reading the bundled references and producing the candidate ZIP require file access and ZIP creation. Without them, the skill delivers the files it could produce and marks the workflow incomplete.
- **Figure build.** The mandatory TikZ illustration is compiled with pdfLaTeX (TikZ, `standalone`, Latin Modern) without shell escape and converted to SVG with Poppler `pdftocairo`. Rendered inspection needs a way to view the output. Without these tools, the candidate cannot be completed.
- **Official validation (optional).** Isolated complete-record checks with the official Tests validator use Node.js 24 LTS and the bundled Ajv 8.20.0 ([procedure](references/authoritative-sources.md#official-isolated-candidate-validation-sd11-a07)).
- **Literature and standards verification.** Web or library access improves evidence verification. Inaccessible sources are recorded as such.
- **Persistence.** Incremental persistence of decisions and the interaction record needs writable storage; otherwise the skill provides recoverable checkpoints.
- **Submission.** Needs a coding agent or Git client with an authenticated GitHub account that has collaborator access to the private archive. An ordinary chat model cannot submit.

## Distribution history

| Version | Published | Status | ZIP | Size | SHA-256 | Skill source commit | Experimental schema commit | civita-schema commit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.1.1 | December 27, 2026 | Public preview, pre-release (current) | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/055ec692dbbaa51dde4a27b6394db4a2c4ed34f2/skills/test-development/distribution/civita-test-development-v0.1.1.zip) | 1,654,102 bytes | `069288b6e6ad2c5da7578075c95bccf681c977cd7d205559ddd15794169c7d84` | `d15dd610b559b1c6036da74921e513681df595ba` | `3bd8bdb17b4ab9bcaab65d69ac016602b51f9f63` | `92e94f07db167ffa8f2779a42e2611074d9aed20` |
| 0.1.0 | December 27, 2026 | Initial public preview, pre-release; superseded by 0.1.1 | [Download ZIP](https://raw.githubusercontent.com/civita-network/civita-skills/94da0c99714e55c29af210898f95081178caaf0e/skills/test-development/distribution/civita-test-development-v0.1.0.zip) | 1,653,314 bytes | `e62cc5c70f0727103aabc4ac941ca7e0b26af1da8603b4f5b74ab1bedd055cf2` | `8a4cdf1e342e5f73fe567ed40dee24154da6afb9` | `3bd8bdb17b4ab9bcaab65d69ac016602b51f9f63` | `92e94f07db167ffa8f2779a42e2611074d9aed20` |

Version 0.1.1 corrects the `validation_examples.json` key names of the machine-readable package specification (1.0.1), which in 0.1.0 disagreed with the Markdown specification and the skills, and notes that `synthetic_` terms are not admissible. Each row identifies the shipped ZIP by an immutable archive commit and records the source commits from its `SOURCE.md`. The package version is independent of the versions and revisions of the Tests schema, the vocabularies and the figure design standards.

## Assemble the distribution

1. Select published commits from the `main` branches of [civita-skills](https://github.com/civita-network/civita-skills), [civita-experimental-database-schema](https://github.com/civita-network/civita-experimental-database-schema) and [civita-schema](https://github.com/civita-network/civita-schema). For civita-schema, use the revision pinned by the Test Figure Design Standard (`references.inherited_standard.revision`). Confirm that the skills agree with the selected revisions.
2. In a clean staging directory create `civita-test-development/`. Copy this `README.md` and `SUBMISSION_PROMPT.md` into it. Export `skills/test-authoring/` and `skills/test-auditing/` from the selected skills commit into it, then copy every file of `skills/test-development/references/` into the `references/` folder of each skill.
3. In each skill's `references/`, create `civita-experimental-database-schema/` and `civita-schema/`, and copy into them, byte for byte from Git (for example with `git archive`), the files listed in [Authoritative sources](references/authoritative-sources.md#bundled-files): from the experimental schema `TESTS_ENTITY.md`, `tests.schema.json`, `database_hierarchy.json`, `build_tests_schema.mjs`, `tools/validation/tests.mjs`, `tests/tests.test.mjs`, `tests/fixtures/`, `concrete-experimental-database-vocab/` `test_types.json`, `conditioning_types.json` and `conditioning_purposes.json`, `test-figures/`, `LICENSE`, `LICENSE-CC0` and `LICENSING.md`; from civita-schema `libraries/geometry/geometry_figure_design_standard.json`, `LICENSE`, `LICENSE-CC0` and `LICENSING.md`.
4. In each `civita-experimental-database-schema/` copy, run `npm install --no-save --no-package-lock --ignore-scripts ajv@8.20.0` with Node.js and npm, keep `node_modules/` with the packages' license files, and delete the npm-generated `package.json`, `package-lock.json` and `node_modules/.package-lock.json`. Record the installed package versions.
5. Write `SOURCE.md` in `civita-test-development/` with the package and skill versions, the three repository URLs and full commits, the assembly date, the V4 prompt checksums, the complete relative-path inventory with SHA-256, the bundled npm packages and versions, and the licensing.
6. From the staging parent, create the ZIP with `zip -r -X civita-test-development-v<VERSION>.zip civita-test-development`. Extract it in a fresh directory and check its single root, inventory and checksums against `SOURCE.md`, byte-for-byte correspondence with the selected commits, ZIP integrity, license notices and the absence of unintended files. Run the official injection procedure from each extracted skill against a synthetic candidate. Record the ZIP size and SHA-256.

Publish approved ZIPs in `distribution/`. Add a history row with the immutable download URL, date, status, size, checksum and the source commits. Never modify or replace a published ZIP: a new version or refreshed reference bundle receives a new filename and row. Provide feedback through [GitHub issues](https://github.com/civita-network/civita-skills/issues) using material authorized for public sharing.

## Licensing

| Material | License |
| --- | --- |
| `SKILL.md`, `README.md`, `SOURCE.md`, `SUBMISSION_PROMPT.md` and the original Markdown references (instructions and documentation) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode) |
| `references/candidate_package_specification.json` and `references/manifest-template.json` (specification structure and template) | MIT, text below |
| Bundled civita-experimental-database-schema files | Their own terms in the bundled `LICENSING.md`: MIT for schemas, validation code, the Test figure standard structure and styles; CC0 1.0 for test illustrations and eligible vocabulary content |
| Bundled civita-schema files | Their own terms in the bundled `LICENSING.md` |
| Bundled npm packages (Ajv, fast-deep-equal, fast-uri, json-schema-traverse, require-from-string) | Their original licenses, included in each package (MIT; fast-uri BSD-3-Clause) |

Attribution for CC BY 4.0: *CIVITA Test Development Skill package, CIVITA contributors, <https://github.com/civita-network/civita-skills>*. When you adapt the instructions, indicate your changes.

The CC BY 4.0 and MIT licenses cover the skill files only. Files that you generate with the skills are governed by the CIVITA contribution terms when you submit them. The CIVITA name and identity are not licensed; see the [CIVITA licensing policy](https://github.com/civita-network/civita/blob/main/LICENSING.md).

MIT License for the specification structure and template:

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
