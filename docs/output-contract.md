# Output Contract

The evaluator reads one file at 20:06: **`output/output.json`**. It must be valid JSON. This page describes the fields it looks for, the shapes it accepts, and how to check your output before the pull.

For the rubric (what each field is worth and with what tolerance), see **[`scoring-rubric.md`](scoring-rubric.md)**.

## Required vs. optional fields

Fields are named here by their canonical key. The normalizer accepts common aliases — see `scoring-rubric.md` for the alias table.

| Field | Type | Unit | Required for a non-zero score? |
|---|---|---|---|
| `profile` | string | — | yes (e.g. `"IPE200"`) |
| `shape_code` | string | — | yes (DSTV letter: `"I"`, `"U"`, `"L"`, …) |
| `length` | number | mm | yes |
| `material` | string | — | yes (e.g. `"S275JR"`) |
| `angles` | list of numbers | degrees | yes — needs at least 2 entries |
| `height` | number | mm | yes |
| `flange_width` | number | mm | yes |
| `flange_thickness` | number | mm | yes |
| `web_thickness` | number | mm | yes |
| `holes` | list of hole records | — | yes |
| `contours` | list of contour records | — | yes |

Every "required" field is checked by the rubric and worth at least 1 point. Missing fields are not penalized as *errors* — they just don't score.

### Hole record

```json
{ "face": "o", "x": 250.0, "y": 40.0, "diameter": 18.0 }
```

- `face` — DSTV face code letter, lowercase (`"o"`, `"u"`, `"v"`, …)
- `x`, `y` — position in mm, in the face's local coordinate system
- `diameter` — hole diameter in mm

### Contour record

```json
{ "face": "o", "points": [ {"x": 0.0, "y": 0.0}, {"x": 10.0, "y": 0.0} ] }
```

- `face` — DSTV face code letter, lowercase
- `points` — list of `{x, y}` vertices; `{x, y, z}` is also accepted. Explicit `z` values or richly-sampled geometry help the rubric award the "coping detail" sub-score.

## Accepted input shapes

The normalizer auto-detects four shapes. All of them score the same rubric — pick the one that's easiest for your system to emit.

### 1. Flat JSON (recommended)

```json
{
  "profile": "IPE200",
  "shape_code": "I",
  "length": 3500.0,
  "material": "S275JR",
  "angles": [45.0, 45.0],
  "height": 200.0,
  "flange_width": 100.0,
  "flange_thickness": 8.5,
  "web_thickness": 5.6,
  "holes": [
    { "face": "o", "x": 250.0, "y": 40.0, "diameter": 18.0 }
  ],
  "contours": [
    { "face": "o", "points": [ {"x": 0.0, "y": 0.0} ] }
  ]
}
```

> The values above are an illustrative schema example, not the practice-drawing answer. Your real output should reflect what *your* extraction reads from the drawing PDF.

### 2. Nested dimensions

Header fields flat, geometry grouped under `"dimensions"`. Aliases (`h`, `b`, `tf`, `tw`) are accepted.

```json
{
  "profile": "IPE200",
  "shape_code": "I",
  "length": 3500.0,
  "material": "S275JR",
  "angles": [45.0, 45.0],
  "dimensions": { "h": 200.0, "b": 100.0, "tf": 8.5, "tw": 5.6 },
  "holes": [ { "face": "o", "x": 250.0, "y": 40.0, "diameter": 18.0 } ],
  "contours": [ { "face": "o", "points": [ {"x": 0.0, "y": 0.0} ] } ]
}
```

### 3. Holes-by-face

`holes` as a dict keyed by face letter. Each value is a list. Face on each record is optional — the dict key is used if the record doesn't set one.

```json
{
  "profile": "IPE200", "shape_code": "I", "length": 3500.0, "material": "S275JR",
  "angles": [45.0, 45.0],
  "height": 200.0, "flange_width": 100.0, "flange_thickness": 8.5, "web_thickness": 5.6,
  "holes": {
    "o": [ { "x": 250.0, "y": 40.0, "diameter": 18.0 } ],
    "v": [ { "x": 750.0, "y": 100.0, "diameter": 13.0 } ]
  },
  "contours": [ { "face": "o", "points": [ {"x": 0.0, "y": 0.0} ] } ]
}
```

### 4. Fact ledger

A richer research-style output is also accepted:

```json
{
  "facts": [
    { "field": "part.profile", "value": "IPE200" },
    { "field": "profile.shape_code", "value": "I" },
    { "field": "part.length_nominal", "value": 3500.0 }
  ]
}
```

Field paths follow dotted names. Use this layout only if your system already produces rich provenance-tagged facts; the `check_output.sh --normalize` tool cannot dry-run this layout. Prefer flat JSON unless your pipeline is already fact-ledger shaped.

## Minimum viable output

If you are running out of time, the fastest path to a non-zero score is the flat JSON above with just the header + dimension fields populated and `"holes": []`, `"contours": []`. That scores the header and dimensions categories (9 pts out of 20). Add holes next, then contours.

## Check before 20:05

The starter ships a self-check tool. Run it against your output during practice:

```bash
# structural sanity — valid JSON, top-level keys, shape of holes/contours
./scripts/check_output.sh

# dry-run the evaluator's normalizer — see which fields it found and what
# warnings the jury will see
./scripts/check_output.sh --normalize
```

Neither command scores you. Both are fast. Run them in your final seconds before 20:05 to catch "wrote to the wrong path" or "emitted a list where a dict was expected" failures.

## Notes

- **All numeric values are metric.** Lengths and positions are in **millimeters**, angles in **degrees**. The evaluator does not convert units — if your extraction produces inches, meters, or radians, every tolerance check will silently score zero. Both the practice drawing and the judged drawing follow European DSTV conventions.
- Unknown top-level keys are ignored. You will not be penalized for extra metadata you emit alongside the canonical fields.
- Units in strings (`"200mm"`, `"3500.0 mm"`) are stripped to the number.
- Mirror-symmetry flips are corrected automatically — don't worry about whether x goes left-to-right or right-to-left.
