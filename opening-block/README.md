# Where does the reading passage begin?

For text import reviewers. Treating every horizontal rule as the start of a header can hide paragraphs. Leaving header values in a reading transcript can also mislead listeners.

## Your task

Slashes separate lines, including blank ones. Only an exact --- on line 1 opens a possible header. Otherwise return body. Until a matching --- require one or more unique lowercase ASCII keys, each followed by a colon and a nonempty uppercase ASCII value on the same line. On the first malformed line, duplicate key or empty block return review followed by that one-based line number. If still open at end return unclosed. For a valid header report keys only, comma-separated in order, a slash and the first following line number or end if absent. Never repeat field values.

## Work through the first case

`{"text": "---/tone:SOFT/shape:ARC/---//story"}`

The expected answer is `tone,shape/5`. The alternative `tone,shape/6` fails. The two fields end at line 4. Report their names in encounter order and retain the blank line at 5 as the start of the passage. Skipping blanks would move the anchor to 6.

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
| `blank` | `body` | Even a blank first line prevents the second line from opening a header under this rule. |
| `duplicate` | `review3` | A repeated key is a review point. Keeping just the later value would hide a conflict. |
| `nested` | `m/4` | After the first valid close, later rules and fields are part of the passage. |

## Interpretation

This deliberately narrow recognition task uses invented letters. A review result withholds a decision. It provides no guarantee of removing private information or parsing arbitrary document formats.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
