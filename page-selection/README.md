# Which pages survive overlapping selections?

For document extraction tests. Replaying selections in typed order can duplicate pages, restore excluded pages and erase the original numbering.

## Your task

Size is the page count. Each space-separated term is a one-based page or an inclusive ascending a-b range, optionally prefixed with ! to exclude. Reject the first reversed or out-of-bounds term as bad followed by its one-based term position, even if it would have no effect. Union all positive ranges, defaulting to the whole document when none exist. Subtract every exclusion last. Return original page numbers in increasing order without repeats, comma-separated, or - for no pages.

## Work through the first case

`{"size": "8", "spec": "1-4 !4 3-7"}`

The expected answer is `1,2,3,5,6,7`. The alternative `1,2,3,4,5,6,7` fails. The two positive ranges cover 1 through 7. Both contain 4, but the exclusion applies to their union. Excluding first and then adding another range would let 4 slip back into the result.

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
| `front` | `4,5` | An exclusion remains effective even when all positive terms come later. |
| `out` | `bad2` | Validate negative terms too. A page outside the document is an error even if it could remove nothing. |
| `repeat` | `3,6` | Return each included page once, in source order, regardless of term order. |

## Interpretation

The terms already follow the stated grammar. Page numbers refer to source order. Printed labels, bookmarks and page contents play no part.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
