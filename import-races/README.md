# Should an arriving import replace the title too?

For asynchronous editors. A delayed import can discard a typed title. Blocking the entire import on any change also loses a useful body update.

## Your task

Title and body start at 0 with independent revisions. Each event has a letter and value. Sv starts import v and snapshots both revisions. Tv and Bv edit the named field, incrementing its revision even for a repeated value. Fv finishes that import. If the body revision changed, skip both writes. Otherwise write body v and also title v if its revision is unchanged. Every write increments its field revision. Output skip, body or both per finish, comma-separated, then a slash and final title and body concatenated. No finishes gives - before the slash.

## Work through the first case

`{"events": "SA TX FA"}`

The expected answer is `body/XA`. The alternative `skip/X0` fails. Import A snapshots both fields at revision zero. Typing X changes only the title revision. Finishing A can still write the body. Comparing a single document-wide revision would incorrectly discard that write.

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
| `revert` | `body/0A` | Returning to the same visible title still records two revisions. Comparing only final strings loses that history. |
| `first-finish` | `both,skip/BB` | A successful import is itself a body change for every earlier pending request. |
| `two` | `body,skip/XA` | A body-only finish must increment the body revision so the next completion notices it. |

## Interpretation

The same label stands for an import’s proposed title and body. This policy protects edits made after each start. No asynchronous file access is needed.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
