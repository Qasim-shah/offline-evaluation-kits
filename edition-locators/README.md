# Which lessons cite the same edition?

For reading-list editors. Grouping by title alone can send learners to the wrong page. Removing duplicate page references across lessons can also erase the reason a source appears.

## Your task

Each space-separated token contains kind/title/attribution/edition/lesson/locator. Only R entries are reading pointers. Ignore T and P entries. Title and attribution are single case-sensitive letters, edition a single digit. Group by the exact first three fields after kind. Emit the concatenation of those three fields, a colon, then lesson.locator pairs joined with +, preserving the original digits. Keep the first occurrence of each pair in a group. Use encounter order for groups and pairs and separate groups with commas. Return - if none.

## Work through the first case

`{"entries": "R/F/A/1/2/8 R/F/A/1/3/8 R/F/A/1/2/8"}`

The expected answer is `FA1:2.8+3.8`. The alternative `FA1:2.8` fails. Both lessons point to page 8 of the same edition. They require two entries. The final pointer repeats the first lesson and locator, so it adds no new link. Deduplicate only after forming the edition group.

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
| `edition` | `SB1:1.4,SB2:1.4` | A locator in a second edition gets a different group even when every other field matches. |
| `repeat` | `FA1:2.8+3.8` | Remove duplicate pointers within one lesson while retaining that locator in a different lesson. |
| `filter` | `-` | A directory entry can name a book without being a reading pointer. Filter the kind before forming groups. |

## Interpretation

These are opaque fictional identifiers. A shared title or page never establishes that two editions contain equivalent material.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
