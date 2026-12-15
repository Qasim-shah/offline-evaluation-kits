# Which word should carry a standalone mark?

For paced text display. Attaching every isolated punctuation mark to the previous frame can show the beginning of a parenthesis on the wrong side of a pause.

## Your task

Tokens are space-separated uppercase words or individual marks. Start a frame per word. Queue opening ( and [ for the next word. Append any of ) ] ! ? . , to the previous frame. If there is no previous word, a pending opening still needs its word, or a closing bracket mismatches the most recent unmatched opening, return bad and the one-based position of that offending closing or trailing mark. At end return open and the position of the earliest still unmatched opening if any. Otherwise join frames with /, keeping punctuation order, or return - for empty input.

## Work through the first case

`{"tokens": "BLUE ( SKY ) ."}`

The expected answer is `BLUE/(SKY).`. The alternative `BLUE(/SKY).` fails. The opening parenthesis after BLUE travels with SKY. The closing parenthesis attaches to that same frame before the period. A purely leftward attachment policy changes when the reader sees the start of the phrase.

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
| `dangling` | `open3` | An opening mark cannot be sent back to a previous word when the paragraph ends. Report its original position. |
| `nested` | `[(UP)]` | Preserve the opening order on the way into a frame and the closing order on the way out. |
| `crossed` | `bad4` | Check the top of the opening stack before accepting each close. Even balanced totals can contain a mismatched pair. |

## Interpretation

This grammar omits quotation marks, inline punctuation, bidirectional text layout and sentence detection. It tests the order of already separated marks.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
