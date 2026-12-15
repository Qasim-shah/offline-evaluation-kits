# Can a stale save overwrite a newly created record?

For optimistic storage tests. When a record is deleted and its name reused, an old editor and the new record can both claim revision zero.

## Your task

One record starts absent at generation 0. C creates it, increments generation and sets revision to 0. D deletes it but keeps generation. E increments a live revision. R plus a label stores the current live generation and revision under that label. W plus the label attempts a save using that unchanged snapshot. Report gone if absent, new for a generation mismatch, old for a revision mismatch, otherwise ok and increment revision. Join write results with commas or use - if none. Append /generation.revision using - for an absent revision. All reads and ordinary edits are on live records.

## Work through the first case

`{"ops": "C Ra D C Wa"}`

The expected answer is `new/2.0`. The alternative `ok/2.1` fails. The editor captured 1.0. Recreating the record yields 2.0. The matching revision cannot authorize a save across generations. Check existence first and compare the generation before looking at the revision.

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
| `parallel` | `ok,old/1.1` | A successful write advances the revision even if another editor holds an identical snapshot. |
| `priority` | `new/2.1` | A recreated record can also have a different revision. The generation check explains the more fundamental change. |
| `refresh` | `ok/1.2` | Reading into a label again replaces the old snapshot. Distinguish an intentional refresh from a retry. |

## Interpretation

This is a serial trace over one fictional key. The evaluator supplies no persistence, locking or synchronization mechanism.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
