# Which intervals did readers cross most often in reverse?

For reading analytics. Recording only where a rewind lands can miss a difficult passage crossed by several different backward jumps.

## Your task

Moves consists of tokens Jx>y for a manual jump from boundary x to boundary y or Ax>y for automatic movement. Count only backward manual jumps. Each contributes once throughout [y,x), including the landing boundary and excluding the departure boundary. Report peak depth followed by a colon and all maximal contiguous intervals of that depth in increasing order, written start-end with exclusive ends, comma-separated. Give 0:- if nothing counts.

## Work through the first case

`{"moves": "J9>2 J7>4 A10>0"}`

The expected answer is `2:4-7`. The alternative `3:4-7` fails. The jumps cover [2,9) and [4,7). Their intersection is the entire interval [4,7). The automatic jump is irrelevant even though it crosses both. Add a count at each landing and remove it at departure.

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
| `touch` | `1:1-5` | Departure is excluded, so a landing at the same point does not double the count. |
| `handoff` | `2:2-6` | Two adjacent stretches with equal peak depth merge even if the responsible jumps differ. |
| `islands` | `2:2-3,7-9` | A single long jump connects the peaks at a lower depth. Keep the peaks separate. |

## Interpretation

A frequently crossed interval is a review candidate. The data cannot distinguish deliberate study from navigation mistakes.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
