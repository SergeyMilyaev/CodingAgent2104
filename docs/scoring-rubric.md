# Scoring Rubric

> **DO NOT EDIT.** This file documents what the jury's evaluator measures. Editing it does not change the evaluator. Read it as a reference; write to `memory/` or `PROMPT.md` instead.

The evaluator runs once, at 20:06, against `output/output.json`. This page describes the full scoring surface so you can spend the 60-minute build budget in the right places.

The evaluator source itself is held by the jury. What follows is a complete, accurate description of what it measures — there are no hidden categories and no hidden weight multipliers.

## Totals

- **20 points total** across 4 categories
- Your percentage maps to a **level band** (see below)
- **Units are metric.** All lengths and positions in millimeters, angles in degrees. Tolerances below are in mm / °.

## Categories and points

| Category | Max points | What is scored |
|---|---:|---|
| Header | 5 | Profile designation, shape code, overall length, material, skew angles |
| Dimensions | 4 | Section height, flange width, flange thickness, web thickness |
| Holes | 6 | Total count, face assignment, diameters, positions |
| Contours | 5 | Section count, face codes, flange contours, web contour, coping detail |
| **Total** | **20** | |

### Header (5 pts)

| Field | Points | Match rule |
|---|---:|---|
| Profile designation | 1 | Exact string match (case-insensitive), e.g. `IPE200` |
| Shape code | 1 | Exact match against the DSTV shape letter (`I`, `U`, `L`, `M`, `RO`, `B`, …) |
| Length | 1 | Within ±5 mm of ground truth |
| Material | 1 | Exact match (case-insensitive), e.g. `S275JR` |
| Skew angles | 1 | Two angles, each within ±1° of ground truth (absolute value; order-independent) |

### Dimensions (4 pts)

| Field | Points | Tolerance |
|---|---:|---:|
| Height | 1 | ±2 mm |
| Flange width | 1 | ±2 mm |
| Flange thickness | 1 | ±1 mm |
| Web thickness | 1 | ±1 mm |

### Holes (6 pts)

| Sub-score | Points | How it is measured |
|---|---:|---|
| Total count | 1 | `len(team.holes) == len(gt.holes)` |
| Face assignment | 2 | Per-face count dictionary must match exactly (e.g. `{"o": 5, "v": 4}`) |
| Diameters | 1 | Proportional — matched holes with diameter within ±1 mm, divided by `max(team_count, gt_count)` |
| Positions | 2 | Proportional — matched holes with both `x` and `y` within ±5 mm, divided by `max(team_count, gt_count)` |

Holes are matched one-to-one between your output and the ground truth before diameter/position scoring. A hole that's off by more than the tolerance on either axis scores zero on positions; correct diameter can still score.

### Contours (5 pts)

| Sub-score | Points | How it is measured |
|---|---:|---|
| Number of sections | 1 | Correct contour section count for the drawing |
| Face codes | 1 | Correct DSTV face letters present (`o`, `u`, `v`, …) |
| Flange contours | 1 | Geometric similarity of `o` + `u` flange contours, measured as distance between your contour and the ground-truth contour (small-tolerance, millimeter scale) |
| Web contour | 1 | Web contour (`v`) present and geometrically similar |
| Coping detail | 1 | Coping represented either by explicit `z` values, richly-sampled contour geometry, or clear coping / weld-prep semantics in the payload. Partial credit is possible. |

## Level bands

Your final percentage maps to one of four bands:

| Band | Threshold | Total points |
|---|---|---|
| Excellent (full stack) | ≥ 80 % | ≥ 16 / 20 |
| Good (research + memory) | ≥ 60 % | ≥ 12 / 20 |
| Basic (CLAUDE.md only) | ≥ 40 % | ≥ 8 / 20 |
| Default (no configuration) | < 40 % | < 8 / 20 |

## Schema tolerance — what the normalizer accepts

The evaluator runs your JSON through a normalizer before scoring. You do not need to match an exact key layout. The normalizer accepts:

**Four input shapes**
- `flat_json` — all fields at the top level
- `nested_dimensions` — header fields flat, geometry under `"dimensions": { … }`
- `holes_by_face` — `"holes"` as a dict keyed by face letter, each value a list
- `fact_ledger` — a `"facts": [ {field, value}, … ]` array with dotted field paths

**Key aliases (auto-accepted)**

| Canonical | Also accepted |
|---|---|
| `profile` | `profile_designation`, `profileType`, `profile_type` |
| `shape_code` | `shapeCode`, `shape`, `profile_shape` |
| `length` | `total_length`, `beam_length` |
| `material` | `material_grade`, `steel_grade` |
| `angles` | `skew_angles`, `saw_angles`, `cut_angles`, or paired `angle_start`/`angle_end`, `angle1`/`angle2` |
| `height` | `profile_height`, `h` |
| `flange_width` | `width`, `b`, `flangeWidth` |
| `flange_thickness` | `tf`, `flangeThickness`, `t_f` |
| `web_thickness` | `tw`, `webThickness`, `t_w` |
| Hole `x` | `x_position`, `position_x` |
| Hole `y` | `y_position`, `position_y` |
| Hole `diameter` | `d`, `dia`, `size` |
| Hole `face` | `face_code`, `faceCode` |

**Units are stripped.** `"200mm"`, `200`, and `200.0` all parse to `200.0`.

**Unknown keys are ignored, not penalized.** Extra fields that the evaluator does not recognize do not hurt your score — but they do not help either.

**Missing fields show up as warnings.** Use `scripts/check_output.sh --normalize` to see which fields the normalizer found and which it didn't before 20:06.

## One thing not to worry about

Mirror symmetry (X/Y flips and axis swaps) is handled automatically — the evaluator tries several transforms and keeps the best score. Spend your time on *completeness and correctness*, not on guessing which orientation the ground truth uses.

## How to use this page

- Treat the point table as a **budget allocation tool** — Holes (6 pts) and Header (5 pts) together are 55 % of the score; Dimensions (4 pts) is small but strictly-tolerance-checked and usually cheap to get right.
- Use `scripts/check_output.sh` during practice to verify your JSON is at least structurally reachable by the normalizer.
- Do not try to memorize values from the practice drawing — the judged drawing is a different part.
