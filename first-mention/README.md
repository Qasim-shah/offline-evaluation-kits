# Where should a glossary interrupt reading?

For editors adding short definitions to narrated material. An early example in code or a mention in another chapter can suppress the first useful explanation.

## Your task

Terms and text are space-separated tokens. A slash token begins a fresh section. A token beginning with ~ is a literal example and never uses up a definition. Strip only trailing commas and exclamation marks before matching. Keep periods and case. Emit the first eligible occurrence of each exact term in each section as position:term, comma-separated in encounter order. Number all source tokens from 1 including separators and examples. Return - if none.

## Work through the first case

`{"terms": "UV", "text": "~UV UV, UV / UV"}`

The expected answer is `2:UV,5:UV`. The alternative `1:UV,5:UV` fails. The first token is an example. The second token counts despite its comma. The fourth token resets the section, so the fifth token deserves a new explanation. Keep a set of terms already explained in the current section.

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
| `internal` | `1:U.V.,2:UV` | Internal periods and the final period of an abbreviation can be part of the term. |
| `literal` | `-` | An example can look like a term after punctuation removal. Check the example marker first. |
| `twice` | `1:A,4:A` | Deduplicate the glossary entries separately from the set of terms seen in a section. |

## Interpretation

These are declared annotation markers for tokenized text. The evaluator does not infer abbreviation meanings or remove a final period from a name.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
