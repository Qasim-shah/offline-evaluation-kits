# Which scans are missing after numeric sorting?

For archive curators. Padded filenames can conceal duplicate scans, and a lexical sort may put page ten before page two. A missing page is different from an alternative scan.

## Your task

Names must be lowercase s, one or more ASCII digits giving a positive page number and the suffix .t. On the first invalid token return bad followed by its one-based input position. Otherwise sort numerically and report source positions, combining alternatives on the same page with + in input order. After a slash report maximal missing page runs from 1 through the largest page as a single number or an inclusive a-b. Separate entries on each side with commas and use - for an empty side.

## Work through the first case

`{"names": "s10.t s2.t s1.t s02.t"}`

The expected answer is `3,2+4,1/3-9`. The alternative `3,1,2,4/3-9` fails. Page 2 has copies at input positions 2 and 4. Keep both until someone can inspect them. The jump from page 2 to page 10 leaves pages 3 through 9 missing. Find gaps between adjacent page numbers without enumerating every missing page.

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
| `dupes` | `1+2+3/-` | Padded spellings refer to the same number but all three source positions must survive. |
| `sparse` | `2,1/2-999999` | A pair of distant numbers requires just one missing interval. Compare endpoints instead of building every page. |
| `zero` | `bad2` | A sequence of digits can still denote an invalid page. Check positivity after parsing. |

## Interpretation

Neither image quality nor completeness after the highest numbered scan can be established from filenames. The extension is fictional.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
