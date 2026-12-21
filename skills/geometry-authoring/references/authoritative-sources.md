# Authoritative sources for geometry authoring

Read the bundled `SOURCE.md` first. The scientific references in `references/civita-schema/` are distribution copies from one `civita-schema` revision. The repository owns and maintains the specifications. Keep the bundle coherent and record the revision actually consulted.

| Bundled file or group | Use |
| --- | --- |
| `libraries/geometry/geometry_library.json` and `libraries/geometry/geometry_library.schema.json` | Approved generic types, global and validation conventions, and structural requirements for a candidate. |
| `libraries/geometry/geometry_standards.json` and `libraries/geometry/geometry_standards.schema.json` | The Geometry Standards controlled vocabulary of externally designated geometries. Each term references one existing generic type and version. Check it alongside the generic types for coverage. It is validated with the library, but this skill does not author its entries. |
| `metadata.schema.json` | Shared specification metadata used to compile the library and vocabulary schemas. |
| `libraries/geometry/geometry_figure_design_standard.json` | Frame, projections, layout, dimensioning, and style requirements for the figure. |
| `libraries/geometry/figures/tikz/civita_geometry_style.tex` | The official style used by `geometry.tex`. Copy it unmodified beside the candidate source for compilation. |
| `libraries/geometry/figures/tikz/{name}.tex` | Approved source examples. See [Authoring examples](authoring-examples.md). |
| `libraries/geometry/README.md` | Geometry conventions and the authoritative candidate validation procedure. |
| `scripts/geometry_library_validation.mjs`, `scripts/geometry_standards_validation.mjs`, `package.json`, `package-lock.json` | Official structural, semantic, and instance checks, the combined `validateGeometryResources` entry point, and their pinned dependencies. |
| `LICENSING.md`, `LICENSE`, `LICENSE-CC0` | Terms for CIVITA scientific, technical, and figure resources. |

Use the authoritative schema, conventions, and figure design standard for requirements. Individual source examples illustrate graphical choices such as offsets and arc construction. Resolve discrepancies against the relevant specification and record them. If a file is missing, try authorized retrieval from the same revision of [civita-schema](https://github.com/civita-network/civita-schema). If you locate a newer revision, report it and use one complete coherent reference set. Report missing evidence and any checks you could only complete in part.

## Running official candidate validation

Work from the extracted `geometry-authoring/references/civita-schema/` directory with Node.js 24 LTS. If the bundled `node_modules` is available, the locked packages can be resolved locally. Otherwise run `npm ci` there using the bundled lockfile. If your execution environment cannot install or resolve the dependencies, record the actual failure and mark official validation incomplete.

1. Follow **Candidate validation without figure files** in the bundled authoritative `libraries/geometry/README.md`. Run its exact Node command with the absolute path to `geometry.json`, outside the reference directory. Its `JSON.parse` step verifies syntax. It guards against an existing geometry name and calls `validateGeometryResources` with the candidate inserted into the Geometry Library in memory, together with the bundled Geometry Standards vocabulary. Save the command, runtime, exit status, and output. The [procedure for the earlier distribution](https://github.com/civita-network/civita-schema/blob/ec6e381f85d6ed24cbb9e47b8ed070616954d7e0/README.md#candidate-validation-without-figure-files) is preserved at its published revision.
2. After structure and semantics pass, call the official `validateGeometryInstance` with representative synthetic combinations. Cover valid and invalid values, including fractional integer values when applicable, bounds, and geometric constraints. Check inclusive constraint equality when it is admissible. Use one or more cases just outside the permitted domain and verify the expected diagnostic. Report any scientific invalidity that the approved model cannot express.
3. Save the actual inputs and results. Keep these checks separate from JSON/TikZ consistency, compilation, and visual inspection. The full `npm run validate:geometry` is a repository check that needs rendered figures and complete Git history. The distribution carries the candidate-validation module and its dependencies.

### Example of calling the official instance function

For this example, write a temporary JSON array of objects with a `label`, a `parameters` object containing the candidate's actual parameter names, and an expected `valid` Boolean. Include `errorCode` for each invalid case, such as `type_mismatch` for a fractional integer or `constraint_violation` for a comparison that fails. The case list is a way to record synthetic inputs and expected outcomes.

```bash
node --input-type=module - /path/to/geometry.json /path/to/instance-cases.json <<'JS'
import { readFileSync } from "node:fs";
import { readJson, validateGeometryInstance } from "./scripts/geometry_library_validation.mjs";

const [candidatePath, casesPath] = process.argv.slice(2);
const candidate = JSON.parse(readFileSync(candidatePath, "utf8"));
const cases = JSON.parse(readFileSync(casesPath, "utf8"));
const library = readJson("libraries/geometry/geometry_library.json");
if (Object.hasOwn(library.geometries, candidate.name)) {
  throw new Error(`Candidate name already exists: ${candidate.name}`);
}
library.geometries = { ...library.geometries, [candidate.name]: candidate };
for (const { label, parameters, valid, errorCode } of cases) {
  const result = validateGeometryInstance(library, candidate.geometry_type_id, candidate.version, parameters);
  const matches = result.valid === valid
    && (valid || result.errors.some(({ code }) => code === errorCode));
  console.log(JSON.stringify({ label, parameters, expected: { valid, errorCode }, result, matches }));
  if (!matches) process.exitCode = 1;
}
JS
```

The official validator reports the actual result for every combination. A rejected synthetic input that returns the expected diagnostic counts as a successful negative check. Keep the raw output and report what was exercised.
