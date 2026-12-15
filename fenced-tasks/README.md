# Are the apparent tasks actually examples?

For editors extracting action items from teaching notes. Sample checklists inside long or unclosed code fences can become phantom assignments.

## Your task

Each space-separated symbol is one line. An o is unchecked, an x is checked and a dot is text. Runs of B represent backticks and runs of T represent tildes. Outside a fence, three or more of the same marker opens a fence, with optional trailing + for a language label. Close only with the same marker at least as long and no label. Ignore all other lines inside, including apparent openers. Return comma-separated one-based unchecked line numbers or -, checked count and final state clear or open, separated by slashes.

## Work through the first case

`{"lines": "o BBBB+ o BBB x BBBBB x"}`

The expected answer is `1/1/clear`. The alternative `1/1/open` fails. The three-marker line is too short to close a four-marker fence. Both sample tasks stay hidden until the five-marker line. The final checked line counts once. Keep the original opener length until a real close.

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
| `mixed` | `5/0/clear` | Remember which kind of marker opened the fence. Its width alone cannot identify the closing line. |
| `label` | `-/0/open` | A label is permitted on opening only. A labelled line inside the example does nothing. |
| `unfinished` | `2/1/open` | Reaching the end of input leaves the example open. Do not retroactively turn its content into live tasks. |

## Interpretation

These symbols isolate fence state from line classification. This exercise does not cover nested list indentation, block quotes or a complete Markdown grammar.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
