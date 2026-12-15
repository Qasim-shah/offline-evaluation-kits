# Which line-end hyphens belong to the word?

For scan editors. Removing every hyphen before joining lines can turn a compound into another valid word. This exercise separates evidence for a repair from evidence for a review.

## Your task

Each space-separated pair in cuts is the left and right fragment of one word. The slash stands for a printed hyphen and a line break. Look up both the closed and the hyphenated form in the space-separated, case-sensitive lexicon. Emit the sole supported form. If both or neither occur, retain the hyphen and prefix the word with ?. Join results with commas in input order. A repeated entry adds no support.

## Work through the first case

`{"lexicon": "reform re-form canvas", "cuts": "re/form can/vas"}`

The expected answer is `?re-form,canvas`. The alternative `reform,canvas` fails. Both spellings of re-form occur. The scan alone cannot decide whether they formed something again or made a reform. Only the closed spelling of canvas is supported. Check the two candidates separately at every cut.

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
| `absent` | `?river-bank` | A failed lookup of the closed form alone cannot justify a compound. Look up the second form as well. |
| `duplicates` | `sunlight` | Count supported spellings, ignoring the number of times each was listed. |
| `capital` | `Rose-bud,rosebud` | Case folding can turn two unambiguous lookups into two ambiguous ones. |

## Interpretation

A question mark calls for context. Dictionary membership cannot choose between two valid meanings or detect a misread letter.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
