# Which side of a fixed reading point clips first?

For typography tests. A word can fit the whole viewport and still run past one edge if the reader keeps its focal letter at a fixed position.

## Your task

Budgets gives left and right space in that order. Frames gives space-separated left/right extents at 100 percent. Sizes lists allowed positive percentages. Scale both extents exactly, without rounding. Return the largest allowed size fitting every frame on both sides, or 0 if none. After a colon list every overflow at the next larger allowed size, or the smallest size if none fit. Use one-based frame number and L or R in frame order, left first, comma-separated. Use - if there is no larger size.

## Work through the first case

`{"budgets": "60 50", "sizes": "80 100 125", "frames": "60/10 30/40"}`

The expected answer is `100:1L`. The alternative `125:-` fails. At 100 percent the first frame uses 60 of 60 on the left. At 125 percent it needs 75. Frame 2 reaches exactly 50 on the right. The total width of frame 1 would still fit, so testing just the total conceals the clipped edge.

## Run the offline exercise

Use the six files in this folder. For a blind run give the reviewer only [tasks.json](tasks.json) and [answers.json](answers.json). Keep the guide, schema and both controls separate. Replace every null in a copy of the answer form with one exact string, using each key once. Save it as `attempt.json`.

With check-jsonschema already installed, run these commands from this folder. Any local Draft 7 validator can also check the same three objects against [score.schema.json](score.schema.json).

~~~sh
check-jsonschema --schemafile score.schema.json key.json
check-jsonschema --schemafile score.schema.json near-miss.json
check-jsonschema --schemafile score.schema.json attempt.json
~~~

The [answer key](key.json) should pass. Every entry in [near-miss.json](near-miss.json) is deliberately wrong. It should fail even if you copy just one of those answers into an otherwise correct attempt. For partial credit count exact answers out of 12. Inspect disagreements individually before comparing total scores.

## Diagnose a mismatch

| Case | Expected | What to inspect |
| --- | --- | --- |
| `fraction` | `90:1L` | Comparing rounded widths hides a fractional overflow. Multiply both sides by 100 before comparing integer products. |
| `unsorted` | `50:1L` | The next size is the next distinct numeric value. A repeated value is not a new step. |
| `many` | `50:1L,1R,2L,2R` | Report both sides of every failing frame. A single worst extent is insufficient to explain the layout. |

## Interpretation

These synthetic measurements assume proportional scaling. Actual glyph shaping, fallback fonts and hinting require new measurements.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
