# Can an import preserve names requested later in the batch?

For note migration tests. Immediately assigning the first available suffix can steal a later file’s own requested name and cause an avoidable chain of renames.

## Your task

Existing and incoming are space-separated ASCII stems. Compare case-insensitively but preserve requested spelling in the output. Reserve every incoming original before allocating. In input order, take the original if unused, otherwise append -2, -3 and so on to the entire stem until the candidate is neither used nor reserved. Existing and previously assigned names are used. Report assigned stems in order, comma-separated, or - for an empty batch.

## Work through the first case

`{"existing": "leaf", "incoming": "Leaf leaf-2"}`

The expected answer is `Leaf-3,leaf-2`. The alternative `Leaf-2,leaf-2-2` fails. The existing leaf collides with Leaf. The original leaf-2 is reserved even though it has yet to arrive. Leaf-3 is available, leaving leaf-2 unchanged. Apply the same full-stem rule to names that already have a suffix.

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
| `suffix` | `red-2-2` | An existing numeric suffix belongs to the requested stem. Keep it when appending another suffix. |
| `hole` | `kit-2,kit-4` | Restart the candidate search at 2. Using the largest existing suffix skips a free name. |
| `case-reserve` | `z-3,Z-2,z-4` | Compare reservations and actual allocations under the same case rule. |

## Interpretation

This is an in-memory naming policy over declared stems. Filesystem normalization, path handling and writes are outside the exercise.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
