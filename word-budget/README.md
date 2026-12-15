# How much text does a short study list cover?

For reading tutors. Ranking all words by frequency can spend a limited study budget on familiar terms or count a repeated word as several learning targets.

## Your task

Inputs use space-separated case-sensitive tokens. Every occurrence of a known word counts as covered. Exclude known words and skip words from the study list. A known word that is also skipped still counts as covered. Choose up to budget distinct remaining words for the largest gain in covered occurrences. Rank by decreasing frequency, then earliest appearance. Return the chosen words in that order, comma-separated or -, followed by :before>after/total using occurrence counts. Total includes all tokens, even skipped ones.

## Work through the first case

`{"budget": "1", "known": "oak", "skip": "reed", "passage": "oak moss fern oak fern moss reed"}`

The expected answer is `moss:2>4/7`. The alternative `fern:2>4/7` fails. Both moss and fern occur twice. Moss appears first. Oak already contributes two covered occurrences and reed stays in the denominator. Learning moss brings coverage to four out of seven.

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
| `overlap` | `c:2>3/4` | A skipped term can already be known. Count its occurrences toward initial coverage while keeping it out of the study list. |
| `order` | `z,a:0>4/6` | Equal frequencies are resolved by first occurrence in the passage, even when that reverses alphabetical order. |
| `blocked` | `-:0>0/2` | The denominator includes skipped terms even when none can be studied. |

## Interpretation

This scores token exposure under a declared known list. Coverage is an upper bound under perfect recall of chosen words. It does not estimate a learner’s actual comprehension.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
