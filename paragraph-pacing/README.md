# Where should a timed reading stop?

For audiobook editors. Filling each listening block to the limit can leave an unusably short last block. Compare whole-paragraph schedules with a reproducible tie rule.

## Your task

Times are positive integer seconds per paragraph, in order. Partition into nonempty consecutive blocks each lasting at most cap seconds. Minimize block count, then total squared unused seconds over all blocks including the last, then the numeric list of block ends in lexicographic order. Report the comma-separated one-based last paragraph of every block, a slash and the total squared cost. Empty input gives -/0. If any paragraph exceeds cap, return long followed by the first such position.

## Work through the first case

`{"cap": "10", "times": "6 3 4"}`

The expected answer is `1,3/25`. The alternative `2,3/37` fails. Filling the first block to 9 leaves a second of length 4, for a cost of 37. Cutting after paragraph 1 gives 6 and 7 seconds, for 16 + 9. Compare complete schedules, including the last block.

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
| `tie` | `1,3/16` | Compare the first different cut only after confirming both the count and the cost tie. |
| `large` | `long2` | A paragraph over the cap is a feasibility failure. A separate oversized block cannot fix it. |
| `middle` | `1,4,5/22` | Grouping the middle three paragraphs costs 9 + 4 + 9. Taking the first two together costs at least 26. |

## Interpretation

Durations exclude the breaks themselves. Optimality is defined only under these explicit preferences. No judgment of narrative boundaries is implied.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
