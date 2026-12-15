# Does a review sample give each source a turn?

For audit sampling. Taking only the newest notes can crowd out quieter sources. Treating every uncited note as its own source creates another imbalance.

## Your task

Items are space-separated source/time pairs in original order. A single uppercase letter identifies a source. Group all uncited items marked - together. Within each group order by decreasing integer time, breaking ties by earlier input position. In each round visit groups alphabetically with the uncited group last, taking one remaining item per group. Skip exhausted groups. Stop at limit or exhaustion. Return one-based input positions in selection order, comma-separated, or - for none.

## Work through the first case

`{"limit": "2", "items": "A/8 A/9 B/1"}`

The expected answer is `2,3`. The alternative `2,1` fails. Source A contributes its newer second item first. Source B then contributes item 3 even though its timestamp is much older. Source A gets another turn only in the next round. Ranking all items globally would wrongly pick 1 before 3.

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
| `unnamed` | `3,4,2` | All uncited items take one collective turn, at the end of the round. |
| `partial` | `2,3` | A small sample can end in the middle of a round. Group order determines which sources appear first. |
| `exhaust` | `3,4,2,1` | An exhausted group creates no placeholder. Continue taking from the remaining groups. |

## Interpretation

This deterministic review order gives sources turns. It is not a probability sample and does not estimate population proportions.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
