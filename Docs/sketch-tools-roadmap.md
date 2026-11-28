# Sketch tools roadmap

Status: **Draft**. The design is waiting on maintainer feedback in [hjbaard/SolidWorks-MCP#19](https://github.com/hjbaard/SolidWorks-MCP/issues/19).

## Problem

Sketch geometry can currently be created in two ways:

- **Convenience wrappers.** `add_sketch` takes lines and arcs only.
- **Feature tools.** Tools such as `add_disc` and `cut_hole` create a sketch internally.

There is no general way to:

- create a sketch on a plane or face and then add entities one at a time
- add native circles, rectangles, slots, polygons, splines or construction geometry
- add relations or dimensions explicitly
- edit an existing sketch (fillet, offset, trim, mirror, pattern)
- read the sketch back with stable entity references

Real designs therefore get approximated (for example, circles built from two arcs), or they need direct COM scripts. On SOLIDWORKS 2026 SP4 those scripts can crash (`slduiu:001769B7`).

## Work done so far (fork)

The branch [`tomazc-microsoft-native-circle-sketches`](https://github.com/tomazcebul/SolidWorks-MCP/tree/tomazc-microsoft-native-circle-sketches) adds two tools:

| Commit | Tool | Notes |
|---|---|---|
| `9f0554e` | `add_circle_sketch` | Native circles, fully defined. No dedicated tests yet. |
| `dadb4dc` | `add_center_rectangle_sketch` | Centre rectangles with optional corner fillets. Uses `sketch_constraints.define_center_rectangle`. |

Both tools have been checked against a real part (the 12G940 head face).

## Design principles

1. **Small primitives first.** Keep the existing convenience wrappers and build them on top of the new primitives.
2. **Batch calls.** Each call takes a list of entities. Batch-local ids such as `"c1"` let later items refer to earlier ones.
3. **Explicit definition.** `define="full"|"none"` controls whether the tool adds relations and dimensions automatically.
4. **Stable references.** Every entity a tool creates is returned with a reference that later calls can use.
5. **Guarded execution.** Use the existing session guards only. Never use raw COM.
6. **Tests with every tool.** Add unit tests (`pytest -m "not solidworks"`) and at least one live test marked `solidworks`.
7. **Compact by default.** Return a concise outcome, stable references and essential verification state. Let callers opt in to selective detail (requested entities or fields) or full detail; do not echo the entire input or sketch by default.
8. **Keep actionable diagnostics.** Compact responses must retain errors, warnings, failed item references, partial-success state and the verification needed to decide whether the task succeeded. Never trade correctness or recovery information for fewer tokens.
9. **Reduce round trips.** Batch coherent entities, relations and dimensions where dependencies permit. Perform mechanical work server-side, including batch-local reference resolution, repetitive geometry generation and validation, rather than requiring the caller to enumerate or inspect every intermediate step. Report per-item outcomes and preserve guarded execution.

## Token-efficiency benchmarks

Measure **tokens per successful task**, not just response size. Compare the current workflow with the proposed tools using the same starting model, task requirements, client/model configuration and independent completion checks. Include compact, selective and full-detail response modes.

Representative tasks:

- Create a fully defined native circle and a centre rectangle with corner fillets.
- Rebuild the head-face sketch using Phase 1 entities, relations and dimensions.
- Edit a sketch using an offset or pattern, then read back only the affected entities.
- Recover from an invalid entity reference or conflicting dimension in a batch, checking partial-success diagnostics and the final sketch state.

For each task and response mode, record total input tokens, output tokens, tool-call count, completion rate and retries across repeated runs. Include all calls, readbacks, verification and recovery attempts, including failed runs. Record retry counts separately from tool-call counts and state the run count and completion criteria.

Calculate tokens per successful task as total input plus output tokens across all runs divided by the number of independently verified successful runs; report N/A when none succeed. Report input/output totals and call counts alongside this metric so smaller responses cannot hide additional round trips, retries or lower completion rates. Establish a baseline before setting reduction targets; accept efficiency changes only when essential diagnostics and verified completion are preserved.

## Phases

### Phase 0: Stabilise existing fork tools
- Tests for `add_circle_sketch` and `add_center_rectangle_sketch`
- Documentation in the README and `guide.md`
- Exit: tests pass, and the maintainer's feedback on upstream #19 is reflected

### Phase 1: Core sketch primitives
| Tool | Purpose |
|---|---|
| `create_sketch` | Open a sketch on a plane or face and return its reference |
| `sketch_add_entities` | Add lines, arcs, circles, rectangles, slots, polygons, points and splines. Supports `method`, `construction` and batch-local ids |
| `sketch_add_relations` | Add coincident, tangent, horizontal, vertical, equal and similar relations |
| `sketch_add_dimensions` | Add linear, radial, diameter and angular dimensions |
| `read_sketch` (enhanced) | Return entities, relations, dimensions, closed contours and definition state |

Exit: the head-face sketch can be rebuilt using only Phase 1 tools.

### Phase 2: Sketch editing
Tools for fillet and chamfer, offset, convert entities, trim/extend/split, mirror, linear and circular patterns, toggling construction geometry, deleting entities, and checking a sketch.

### Phase 3: Advanced
Ellipses and conics, text, move/rotate/scale, 3D sketches and blocks.

## Open questions for the maintainer
1. Should we add new tools, or extend `add_sketch`?
2. Should the API be one batched `sketch_add_entities` call, or one tool per entity type?
3. What format should entity references use (names, persistent IDs or indexes)?
4. Where should the live tests run, given that they need a SOLIDWORKS licence?

## Tracking

| Phase | Fork issue | Branch | PR | Status |
|---|---|---|---|---|
| 0 | [#1](https://github.com/tomazcebul/SolidWorks-MCP/issues/1) | `tomazc-microsoft-native-circle-sketches` | none | In progress |
| 1 | [#2](https://github.com/tomazcebul/SolidWorks-MCP/issues/2) | none | none | Waiting on upstream #19 |
| 2 | [#3](https://github.com/tomazcebul/SolidWorks-MCP/issues/3) | none | none | Not started |
| 3 | [#4](https://github.com/tomazcebul/SolidWorks-MCP/issues/4) | none | none | Not started |
