# Is the playback clock actually late?

For playback engineers comparing timer traces. A pause can dwarf real scheduling errors, and measuring only the interval since the previous tick hides accumulated drift.

## Your task

Runs contains space-separated millisecond timestamps. A slash indicates a deliberate interruption and starts an independent sequence. The first timestamp in each nonempty sequence is an anchor. Starting one step after it, compare all further timestamps with their scheduled times on this fixed grid. Report actual minus scheduled for each non-anchor sample in order, comma-separated, then a slash and the largest absolute error. Give no plus sign for late ticks. No samples to score gives -/0.

## Work through the first case

`{"step": "100", "runs": "0 103 206/900 996"}`

The expected answer is `3,6,-4/6`. The alternative `3,3,-4/4` fails. The first two deadlines are 100 and 200. They are missed by 3 and 6. The new anchor at 900 makes 1000 the next deadline. A four-millisecond early tick contributes -4, leaving the six-millisecond miss as the peak.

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
| `catch-up` | `9,0/9` | The second observation returns to the grid. A short interval can therefore have zero deadline error. |
| `anchors` | `-/0` | Several anchors can contain no measurable ticks. Pauses themselves supply no errors. |
| `early` | `-3,-6/6` | Use signed values in the trace and magnitudes only for the peak. |

## Interpretation

This exercise assumes one observation per scheduled tick within a run. It cannot distinguish a lost frame from a delayed frame without sequence numbers.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
