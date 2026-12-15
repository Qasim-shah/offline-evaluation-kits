# Can the reader resume at every occurrence of a phrase?

For search and playback interfaces. A search confined to one visible frame misses phrases on boundaries. Reporting a single hit per frame also loses repeated occurrences.

## Your task

Every letter stands for one word token. A slash advances to the next frame. Empty frames count toward frame numbers but add no tokens and do not interrupt a phrase. Search the concatenated token sequence for the nonempty exact query. Include overlapping matches. For each, emit start:first-last using the one-based global token start and the inclusive frame numbers containing its endpoints. Separate matches by commas. Use - for no matches.

## Work through the first case

`{"frames": "A/BA/BA", "query": "ABA"}`

The expected answer is `1:1-2,3:2-3`. The alternative `1:1-2` fails. The first ABA starts at the first token of frame 1 and ends in frame 2. The second begins at the last token of frame 2 and ends in frame 3. Advance one token at a time after a match to retain both.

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
| `same` | `1:1-1,2:1-1,3:1-1` | Track the start token separately from the frame. Several matches may share exactly the same frame range. |
| `blanks` | `1:2-4` | Keep empty frames in the coordinate system even though they add no tokens. |
| `edges` | `3:2-4` | Count earlier unmatched tokens when translating a hit back to its source position. |

## Interpretation

Letters are already normalized token identities. A frame range tells a player where to display a match. The start token resolves two hits in one frame.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
