# Where does each nested section end?

For document navigation tests. A contents panel may show the right titles while clicking a chapter omits its children or includes the next sibling.

## Your task

Each character represents one source line. A dot is body text and digits 1 through 6 are heading depths. Give each heading a parent at the nearest earlier heading of strictly smaller depth, or 0 for a root. Its section includes its own line and ends just before the next heading of equal or smaller depth, or at the last line. Emit line/parent/end triples in encounter order, comma-separated. Lines start at 1, ends are inclusive, and no headings gives -.

## Work through the first case

`{"levels": "13.21"}`

The expected answer is `1/0/4,2/1/3,4/1/4,5/0/5`. The alternative `1/0/1,2/1/3,4/1/4,5/0/5` fails. Heading 3 at line 2 skips a depth. It still belongs to line 1. The heading on line 4 closes line 2 but remains inside the first chapter. The second root starts on line 5, putting the first root’s last line at 4.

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
| `rise` | `1/0/1,2/0/2,3/0/3` | A heading with smaller depth closes a previous root. Parent lookup must allow a new root even after the opening line. |
| `deep` | `1/0/3,2/1/3,3/2/3` | A chain with no siblings closes every open heading at end of input. |
| `peer` | `1/0/4,2/1/2,3/1/4` | A same-depth heading ends the preceding sibling one line before the new heading. |

## Interpretation

Depths are given. Deciding whether a line is a heading in the first place is outside this task. Never insert a synthetic parent for a skipped level.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
