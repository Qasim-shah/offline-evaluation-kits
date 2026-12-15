# Which history can follow an edited question?

For conversation editors. Reusing an answer that belonged to the old question can silently change the premise of the next exchange.

## Your task

Each character of log represents one record. Q is a question, R a reply and a dot an annotation. First check that target names a one-based Q record, otherwise return target. Ignore the target and everything after it. In the prefix skip annotations and require complete QR pairs. Report bad followed by the original position of the first out-of-turn record. If the prefix ends with an unanswered Q return open followed by its position. On success report retained record numbers comma-separated, or - for none, and append /new for the replacement question.

## Work through the first case

`{"log": "Q.R.QRQR", "target": "5"}`

The expected answer is `1,3/new`. The alternative `1,3,6/new` fails. The edit is at record 5. Records 1 and 3 form a complete pair after skipping annotations. Discard record 6 because it answered the retired question. Numbering is always relative to the original log.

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
| `pending` | `open1` | A dangling earlier question needs a different diagnosis from a reply in the wrong place. |
| `late` | `1,2/new` | A malformed suffix cannot invalidate a clean prefix that ends before it. |
| `priority` | `target` | Validate the selected record before interpreting any history. |

## Interpretation

The result is a copy plan. There are no tools, edits to the original, parallel replies or partial-message merges in this exercise.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
