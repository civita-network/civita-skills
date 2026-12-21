# Authoring examples from the approved CIVITA geometries

Check coverage first in the bundled Geometry Library and Geometry Standards vocabulary. The eight approved generic geometries in `references/civita-schema/libraries/geometry/geometry_library.json` and their sources in `references/civita-schema/libraries/geometry/figures/tikz/` show ways to parametrize and draw features. Use the authoritative schema, validation conventions, and figure design standard for requirements.

## Choosing a model

| If the candidate has... | Start from |
| --- | --- |
| A rectangular block with or without features | `prism` |
| One parameter controlling several equal dimensions | `cube` |
| A circular cross section or an axis of revolution | `cylinder` |
| A slot, notch, or groove with a defined tip | `notched_prism`, `notched_cylinder` |
| A constant planar profile extruded through a thickness | `ell_shape` |
| Several regions along an axis with transitions, or a categorical shape option | `dogbone` |

## The seven examples

### prism (`GLOB-GEO0001`)

- **Scientific:** the minimal complete parametrization, with three independent, strictly positive dimensions, each tied to one local axis. The origin is a corner, and all axes run into the solid.
- **Graphical:** the simplest complete four-panel source. One local points macro is projected in every panel, the occluded origin corner has hidden incident edges in the 3D view, and each independent parameter is dimensioned once in a different orthographic view.

### cube (`GLOB-GEO0002`)

- **Scientific:** one parameter (`length`) describes all three edges. When a dimension follows from another, the parametrization does not repeat it.
- **Graphical:** all four mandatory views are drawn even when the projections are identical squares. The standard requires every view for every geometry.

### cylinder (`GLOB-GEO0003`)

- **Scientific:** the origin is the center of a reference end face, and the longitudinal axis is z. `notes` states the plane in which the diameter is measured.
- **Graphical:** circles are drawn in their own planes and projected by the same affine map, so the isometric ellipses follow from the projection. The source places the silhouette generators where the projected circle reaches its extremes, and draws centerlines on the true axis only.

### notched_prism (`GLOB-GEO0004`)

- **Scientific:** a signed offset parameter (`notch_offset`, no lower bound) measured from a defined reference (midspan). A derived parameter (`notch_tip_radius = 0.5 * notch_width`). A prose `notch_convention`. Constraints keep the notch inside the specimen and ensure a strictly positive straight-sided segment. The origin lies at midspan, so coordinates may be negative.
- **Graphical:** the source checks every constraint with `\PackageError` and builds circular arcs as cubic Bézier segments, which affine projection preserves. It shows the derived relation as `notch_width = 2 notch_tip_radius`, dimensions the signed offset from the midspan centerline, and documents in comments why each surface is visible or hidden.

### dogbone (`GLOB-GEO0005`)

- **Scientific:** an optional categorical parameter (`transition_type`, with `enum` and `default`). Derived transition dimensions computed from the independent dimensions. Geometry-specific prefixes (`dogbone_`) for dimensions whose meaning differs from shared names.
- **Graphical:** the source states its illustrative choices, such as quarter-round transitions and an equal-extent fixture, and enforces them only for the drawing. The library leaves the curvature and some origin offsets unspecified, so these choices are not part of the definition. A candidate should not copy them as rules. It should define its own origin unambiguously in the JSON.

### ell_shape (`GLOB-GEO0006`)

- **Scientific:** the structured `profile_convention`: the profile plane (`x-z`), ordered vertices given as expressions, the reentrant corner, and the extrusion along the normal axis (`y`) through `thickness`. Strict-inequality constraints guarantee that the reentrant corner exists. The description explains how the overall and partial dimensions relate.
- **Graphical:** one profile macro is reused at different extrusion coordinates. The source shows the true-shape profile in the view normal to the profile plane, and places stacked dimensions that refer to the far end of a leg.

### notched_cylinder (`GLOB-GEO0007`)

- **Scientific:** an axisymmetric feature defined in an axial section. `notch_convention` states the axial and radial measurement directions and the center position (`length / 2`). Constraints keep the root radius positive and the straight radial portion strictly positive.
- **Graphical:** in the 3D view the solid is painted in order of increasing z, because a ray toward the viewer always moves toward larger z, so material can only be hidden by material above it. Meridian profiles are drawn on both sides of the axis, and the derived relation is labeled as in `notched_prism`.

## Common source organization

All approved sources share the following organization, which `assets/geometry-template.tex` reproduces:

1. A header comment with the identifier and version, the governing files, the build commands, and the local frame and dimension meanings.
2. `standalone` document class, T1 `lmodern` fonts, `tikz`, and `\input{civita_geometry_style.tex}`.
3. Commented representative construction values in their declared units, stated to be illustrative, with derived quantities computed by `\pgfmathsetmacro`.
4. Admissibility checks with `\PackageError`.
5. One local points or profile macro shared by all panels.
6. A shared orthographic scale and an isometric basis.
7. Four `CivitaPanel` blocks in the order (a) to (d), each commented with its viewing direction.

## Two procedural review scenarios

Use these prompts to review the workflow. They refer to geometry families and introduce no approved definitions or experimental data.

- **Hollow truncated cone.** Compare the shape with the generic cylinder and check the Geometry Standards vocabulary. Ask the researcher to confirm the axial section, reference planes, inner and outer dimensions, how wall thickness is defined, and whether ends are open or closed. Inspect limiting sections, vanishing wall thickness, coincident end dimensions, and possible self-intersections. If an angular or slant-length description would require unsupported functions, consider independent end dimensions and axial height as a scientifically equivalent parametrization only where the researcher confirms equivalence. Explain any relations the official validator cannot enforce.
- **Printed multiple layers.** Compare with the closest generic shape, and ask whether individual layers matter scientifically or only the outer envelope does. Where they matter, discuss what one layer means, the stacking direction and origin, interlayer gaps or overlap, and which cross section is repeated. Consider an integer count with unit `"1"`, a continuous layer dimension, and a numerical derived total that uses both. Describe repetition in prose, such as `stacking_convention`. Review the zero- and one-layer boundaries, fractional counts, and any inclusive upper limit against the confirmed definition.
