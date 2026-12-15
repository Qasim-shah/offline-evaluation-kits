# Which paragraph should the reader restore?

For scroll restoration tests. The first paragraph touching the viewport may be just a sliver. A tie on reload can make the page jump between equally visible passages.

## Your task

View gives top and bottom pixels. Each box in reading order is label/top/bottom. All intervals exclude their bottom edge. Choose the paragraph with the most visible pixels, preferring the prior label on a positive tie, then the earlier listed paragraph. Report label/visible/offset, where offset counts the pixels of that paragraph clipped above the view, never negative. Return - if no paragraph is visible. Empty prior means no preference.

## Work through the first case

`{"view": "90 150", "prior": "A", "boxes": "A/0/100 B/100/190"}`

The expected answer is `B/50/0`. The alternative `A/10/90` fails. A has only 10 pixels left above its bottom. B fills 50 visible pixels and wins despite the prior preference. Its top is below the top of the viewport, so there is no clipped portion to restore.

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
| `order` | `Z/5/5` | When the prior anchor is absent, use reading order. Alphabetical order can select a different paragraph. |
| `invisible` | `-` | Touching a viewport edge consumes zero visible pixels. No anchor is eligible. |
| `gap` | `A/3/0` | Compare intersection lengths. A long paragraph can have less visible text than a short one in the gap. |

## Interpretation

Use a single measured vertical column. This exercise cannot infer occlusion from overlays or adjust for a different font after a reload.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
