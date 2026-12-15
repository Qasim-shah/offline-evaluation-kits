# What should light up when playback seeks into a pause?

For synchronized transcripts. Choosing the nearest cue can highlight a word before it is spoken, especially in long silences or after a backwards seek.

## Your task

Spans are ordered non-overlapping start/end pairs in milliseconds, one per word. Number from 1. Include the start and exclude the end. A zero-length span is never active. For each independent time query in given order return the active word number. In silence return wait followed by the next word with positive duration, or end if none remains. Ignore zero-length words as targets but still count them when numbering. Join with commas. No queries gives -.

## Work through the first case

`{"spans": "0/20 20/40 60/80", "times": "19 20 40 59 60 80"}`

The expected answer is `1,2,wait3,wait3,3,end`. The alternative `1,1,2,3,3,3` fails. The first word ends exactly where word 2 begins. At 40 neither word is active. The next word starts at 60, so both 40 and 59 are waiting times. A seek to the last exclusive end leaves nothing active.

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
| `marker` | `wait2,wait2,wait2,2` | A zero-length cue keeps its position in the transcript, even when it cannot be active or the next playable target. |
| `back` | `end,2,1,wait2` | A previous query at the end cannot prevent a later query from finding an earlier word. |
| `tail` | `end,end,end` | A future zero-length marker gives the player nothing further to highlight. |

## Interpretation

The timestamps and order are already aligned. This tests seek behavior and cue numbering without estimating word durations from audio.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
