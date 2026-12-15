# Which controls moved to the wrong side?

For interface reviewers comparing left-to-right and right-to-left layouts. A centered control can mask a faulty reflection rule, and a fixed icon can be moved accidentally.

## Your task

Width is the common canvas width in pixels. Each token gives intent/oldLeft/oldWidth/newLeft/newWidth. For M reflect the original rectangle horizontally across the canvas center. For F keep the rectangle fixed. Both expect unchanged width. For each discrepancy emit one-based input position, a colon, observed minus expected left, a slash and observed minus expected width. Include both differences even when one is zero. Use no plus signs. Keep input order, separate with commas, and use - for an exact layout.

## Work through the first case

`{"width": "100", "items": "M/10/20/90/20 F/0/10/0/10"}`

The expected answer is `1:20/0`. The alternative `-` fails. The mirrored rectangle originally ends at 30, leaving 70 pixels on the right. Its expected left is 70. Seeing it at 90 means the implementation may have reflected only the starting point. The fixed second rectangle needs no correction.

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
| `fixed` | `1:85/0` | An unchanged visual can be correct. Read the placement intent before interpreting its coordinates. |
| `width` | `1:0/-2` | A matching left edge can hide a changed width. Check width independently of position. |
| `resize` | `1:-3/3` | Treat movement and resizing as separate discrepancies. Compute the reference edge from the original width. |

## Interpretation

Measurements use one shared coordinate space with no tolerance. The task checks geometry only. It cannot determine whether glyphs, reading order or gestures are correct.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
