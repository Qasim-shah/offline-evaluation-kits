# Can every review role have a different reviewer?

For editorial workflows. Seeing a name in every column does not prove that separate people can cover the roles. A short witness pinpoints where another reviewer is needed.

## Your task

Each space-separated group is one role in order. Letters are eligible reviewer IDs, with - for nobody. Deduplicate within a group. Assign one different ID per role. Return the number of valid assignments followed by a colon and the alphabetically first assignment in role order. With zero roles use 1:-. If impossible, return 0: and the shortest comma-separated list of increasing one-based role numbers whose combined eligible pool is smaller than the list. Break ties by numeric lexicographic order.

## Work through the first case

`{"roles": "AB AB AB C"}`

The expected answer is `0:1,2,3`. The alternative `0:1,2` fails. Roles 1, 2 and 3 collectively have only A and B. Every pair could get two different reviewers, so no shorter list explains the shortage. Role 4 has its own reviewer and is irrelevant to this bottleneck.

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
| `greedy` | `1:BA` | Let the flexible first role take B so the second role can use its sole choice. |
| `repeats` | `1:AB` | Counting the same candidate twice creates spurious assignments even if each complete assignment uses different people. |
| `distant` | `0:1,4` | A shortage can span nonadjacent roles. Searching only contiguous columns can miss the shortest witness. |

## Interpretation

An ID represents one fictional person. This checks separation of assignments only. It cannot verify independence, credentials or completion of review.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
