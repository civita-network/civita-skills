# Authoritative sources for Test authoring and auditing

Read the package `SOURCE.md` first. The files under `references/civita-experimental-database-schema/` and `references/civita-schema/` are unmodified distribution copies from the single revision of each repository recorded there. The repositories own and maintain the specifications. Keep the bundle coherent and record the revision actually consulted. When GitHub is accessible, report any newer revision of `main` and use one complete, coherent set.

## Bundled files

| Bundled file or group | Use |
| --- | --- |
| `civita-experimental-database-schema/TESTS_ENTITY.md` | Tests entity guide: record structure, responsibilities, standards, aliases, validation and the procedure for adding an approved test type (the fragment template). |
| `civita-experimental-database-schema/tests.schema.json` | Common Tests record schema, approved test-type definitions under `$defs/test_types/$defs/`, and the standards catalogue `x-civita-test-standards`. |
| `civita-experimental-database-schema/concrete-experimental-database-vocab/test_types.json` | Approved canonical test types and aliases (novelty and alias checks, SD01, SD04, A01, A03). |
| `civita-experimental-database-schema/concrete-experimental-database-vocab/conditioning_types.json`, `conditioning_purposes.json` | Approved conditioning vocabularies used by the common schema. |
| `civita-experimental-database-schema/database_hierarchy.json` | Experimental Database hierarchy and entity responsibilities (SD09, A05). |
| `civita-experimental-database-schema/build_tests_schema.mjs`, `tools/validation/tests.mjs` | Official generator, resource checks (`checkTestsResources`) and record validator (`createTestsValidator`). |
| `civita-experimental-database-schema/tests/tests.test.mjs`, `tests/fixtures/` | Technical references only: how the official tests inject isolated synthetic resources. |
| `civita-experimental-database-schema/test-figures/` | The CIVITA Test Figure Design Standard (`test_figure_design_standard.json` and `README.md`), the shared style `tikz/civita_test_style.tex`, the pinned geometry style `tikz/civita_geometry_style.tex`, and the approved reference illustration `unconfined_compression` (`tikz/`, `generated/`). |
| `civita-experimental-database-schema/LICENSE`, `LICENSE-CC0`, `LICENSING.md` | Terms of the bundled experimental schema resources. |
| `civita-experimental-database-schema/node_modules/` | Ajv 8.20.0 and its dependencies with their licenses, for offline use of the official validator. |
| `civita-schema/libraries/geometry/geometry_figure_design_standard.json` | The Geometry Figure Design Standard inherited by the Test standard, at the revision it pins. |
| `civita-schema/LICENSING.md`, `LICENSE`, `LICENSE-CC0` | Terms of the bundled civita-schema resources. |

The approved `unconfined_compression` definition (CIVITA-ADR-EDB-0015) and its illustration are the reference examples of a complete definition and figure. Do not copy their science into a new candidate.

## Official isolated candidate validation (SD11, A07)

The authoritative generator fails closed: an unapproved term is rejected, which is expected and not a candidate defect. To check complete records against a candidate, inject the candidate fragments into an in-memory copy of the authoritative resources. Never edit the bundled files.

Requirements: Node.js 24 LTS. The bundled `node_modules/` supplies Ajv 8.20.0. Without it, run `npm install --no-save --no-package-lock ajv@8.20.0` in the reference directory, as the repository README documents. If the runtime or dependency is unavailable, record the failure and mark official validation incomplete.

1. Write `records.json`, an array of `{ "id", "expected_valid", "record" }` complete synthetic records with expected outcomes and reasons specified before execution. Synthetic identifiers must follow the schema patterns (for example `TST9001`, `SRC9001`, `SPC9001`).
2. Save the following as `inject-candidate.mjs` in a working directory outside the candidate package, and run it from the extracted `references/civita-experimental-database-schema/` directory. It is a reproduction procedure for the author or auditor and must not be included in the candidate ZIP (TA-024).

```js
// node /path/to/inject-candidate.mjs /path/to/candidate-files /path/to/records.json
import { readFileSync } from "node:fs";
import { pathToFileURL } from "node:url";

const { loadAuthoritativeTestsResources, checkTestsResources, createTestsValidator, testTypeSemanticValidators } =
  await import(pathToFileURL(process.cwd() + "/tools/validation/tests.mjs").href);
const [dir, recordsPath] = process.argv.slice(2);
const read = (name) => JSON.parse(readFileSync(`${dir}/${name}`, "utf8"));
const entry = read("test_type.json");
const definition = read("test_parameters.schema.json");
const standards = read("standards.json");

const resources = structuredClone(loadAuthoritativeTestsResources());
if (resources.testTypes.entries.some(({ term }) => term === entry.term)) throw new Error(`Already approved: ${entry.term}`);
resources.testTypes.entries.push(entry);
resources.schema.$defs.test_types.$defs[entry.term] = definition;
for (const [designation, record] of Object.entries(standards)) {
  const existing = resources.schema["x-civita-test-standards"][designation];
  if (existing && JSON.stringify(existing) !== JSON.stringify(record)) throw new Error(`Conflicting catalogue entry: ${designation}`);
  resources.schema["x-civita-test-standards"][designation] = record;
}
const semanticValidators = { ...testTypeSemanticValidators, [entry.term]: null };

const issues = checkTestsResources(resources);
console.log(JSON.stringify({ resourceIssues: issues }));
if (issues.length) process.exit(1);
const { validateTestRecord } = createTestsValidator({ ...resources, semanticValidators });
for (const example of JSON.parse(readFileSync(recordsPath, "utf8"))) {
  const result = validateTestRecord(example.record);
  const matches = result.valid === example.expected_valid;
  console.log(JSON.stringify({ id: example.id, expected_valid: example.expected_valid, valid: result.valid, errors: result.errors, matches }));
  if (!matches) process.exitCode = 1;
}
```

3. Save the command, runtime version, exit status and complete output under `validation/` in the candidate package. Check that each invalid record fails for its intended rule (error `code` and `path`), not merely that it fails. Report proposed semantic rules that the injected `null` semantic validator cannot enforce; they are adoption tasks.

`checkTestsResources` also checks alias consistency against the approved vocabulary and that every catalogue standard is applicable to some type. Fragment-only checks of `test_parameters.schema.json` with any Draft 2020-12 validator complement, but do not replace, complete-record checks.

## Figure build (SD10, A08)

Work in an isolated copy of `figures/` containing only `{term}.tex` and the two unchanged styles:

```sh
SOURCE_DATE_EPOCH=0 pdflatex -halt-on-error -no-shell-escape -interaction=nonstopmode {term}.tex
pdftocairo -svg {term}.pdf {term}.svg
```

The reference build of `unconfined_compression` is documented in `test-figures/README.md` (recorded toolchain pdfTeX 1.40.25, TeX Live 2023, pdftocairo 24.02.0). Other toolchains produce visually identical but not byte-identical files; record the toolchain actually used. Inspect the rendered PDF and SVG, including in grayscale.
