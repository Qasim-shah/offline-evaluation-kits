# Did playback reach every token?

For reading progress audits. A user who revisits the opening may accumulate a book’s worth of displayed text without reaching every position.

## Your task

The source has size distinct positions named A, B, C and so on. Each letter records one display of that position, including repeats in a single frame. Slashes separate frames and empty frames count. Return unique/repeated/completion. Count displays beyond the first at each position as repeated. Use the one-based index of the first frame by whose end every position has appeared, even if more frames follow. Use - if incomplete or 0 for an empty source.

## Work through the first case

`{"size": "4", "frames": "AB/BC/CD"}`

The expected answer is `4/2/3`. The alternative `4/2/2` fails. At the end of the second frame there have been four displays of just three positions. The last frame adds D after another display of C. Track set size after each frame as well as the total number of displays.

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
| `stall` | `1/2/-` | A display count can equal the source length while the seen set has one member. |
| `trail` | `2/3/1` | Once completion is known, freeze its frame number and keep counting repeats. |
| `blank` | `2/0/5` | An empty frame advances the clock without adding a position. |

## Interpretation

Positions are identifiers. Completion measures exposure only. It cannot show comprehension, time on screen or whether a reader skipped ahead deliberately.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
