# How many shortest readings does an unspaced line have?

For text segmentation reviewers. A longest-prefix rule can strand the last character. A single successful split can also conceal another equally short reading.

## Your task

Cover the full line from left to right with words from the space-separated list. Reuse is allowed. Ignore duplicate entries. Minimize the number of words. Return count:ends where count is the number of distinct optimal splits and ends is the lexicographically smallest numeric vector of exclusive character end offsets among those splits, comma-separated. Start at offset zero. Include the final end. For an empty line return 1:-. For no cover return none.

## Work through the first case

`{"words": "a ab b c bc", "line": "abc"}`

The expected answer is `2:1,3`. The alternative `1:2,3` fails. The two shortest covers are a + bc and ab + c. Both use two words, but the first cut at 1 wins the numeric tie. A longer cover using b is irrelevant. Record the best suffix count at each offset before choosing a preferred path.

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
| `dead-end` | `1:2,4` | The longest opening word leaves a suffix that cannot be covered. Retain alternative prefixes until the suffix is solved. |
| `dedupe` | `1:2` | Repeated lexicon entries identify the same cut sequence and contribute no new path. |
| `long` | `2:2,11` | Compare end offsets as numbers. As text, 10 would sort before 2. |

## Interpretation

The tiny alphabet and supplied lexicon make ambiguity countable. No real language preferences, punctuation handling or locale defaults are assumed.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
