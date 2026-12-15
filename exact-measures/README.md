# Can the quantities be added without rounding?

For arithmetic evaluation. Converting each term to a rounded decimal before summing loses small components and can disguise incompatible dimensions.

## Your task

Terms are space-separated signed integer/unit pairs. Use these exact groups. One m equals 100 cm or 1000 mm. One kg equals 1000 g. One h equals 60 min or 3600 s. Target is always known. At the first unsupported unit return unknown and its one-based position without spaces. For a known unit outside the target group use mixed and the position instead. Otherwise add exactly and report a reduced fraction or integer, one space and the target. Use a positive denominator, omit /1 and treat no terms as zero.

## Work through the first case

`{"target": "min", "terms": "1/min 1/s"}`

The expected answer is `61/60 min`. The alternative `1.02 min` fails. The two terms are 60 and 1 seconds. Express their sum in minutes only after adding. Rounding 1/60 to two places prematurely produces 1.02, a different number. A whole base unit works for every input here.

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
| `large` | `9007199254740993007 mm` | Retain all integer digits before multiplying by the base-unit factor. Rounding the input first changes the last four digits. |
| `mixed` | `mixed2` | A zero quantity still carries a unit. It can make a sum incompatible. |
| `negative` | `-5/4 h` | Convert signed values before reducing. Check that the sign stays on the numerator. |

## Interpretation

The groups are linear and fixed. Calendar units, temperature scales, uncertainty, significant figures and unit inference are outside the exercise.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
