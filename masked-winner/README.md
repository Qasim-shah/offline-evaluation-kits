# Did a mask change the greedy winner?

For decoder reviewers. A changed identifier can be caused entirely by a tie, while blocking a very high score can force a much weaker alternative.

## Your task

Row contains distinct space-separated integer ID/score pairs. The largest signed score wins, with ties going to the smallest numeric ID. First select using the whole row. Remove all IDs listed in blocked, ignoring unknowns and repetitions, then select again. Report original ID, remaining winner ID and the original winning score minus the remaining winning score, separated by slashes. If all are removed, replace both final fields with -. Never add candidates absent from the row.

## Work through the first case

`{"row": "10/7 2/7 5/4", "blocked": "2"}`

The expected answer is `2/10/0`. The alternative `10/10/0` fails. IDs 2 and 10 share the highest score. Numeric order makes 2 the first winner. Blocking it changes the ID to 10 but costs zero score. Calculate the gap from the original maximum rather than from the runner-up after filtering.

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
| `negative` | `1/2/5` | A negative winning score can still exceed the next score. A negative gap suggests subtraction in the wrong direction. |
| `missing` | `7/7/0` | A blocked ID outside the row cannot supply a zero-score alternative. |
| `blocked` | `7/-/-` | With no survivor, a numeric gap has no defined comparison partner. |

## Interpretation

This is an exercise in deterministic selection on a synthetic row. It says nothing about sampling probabilities, vocabulary contents or the quality of generated text.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
