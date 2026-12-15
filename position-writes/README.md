# When should a burst of reading positions be saved?

For offline readers. A single delay timer can discard the last position in one book when a second book opens, while immediate saves amplify rapid scrolling.

## Your task

Each token is time/event in nondecreasing milliseconds. A capital letter and a number set the current document and position. A new position replaces any pending one in that document and restarts the delay of interval milliseconds. Switching documents writes the pending position immediately. A ! flushes the pending position and never schedules a write. Run due timers before events at the same time. Process simultaneous events in given order and let the last timer expire. Report writes in order as time:position including the letter, comma-separated, or - for none.

## Work through the first case

`{"interval": "10", "events": "0/A1 4/A2 6/B4"}`

The expected answer is `6:A2,16:B4`. The alternative `16:B4` fails. The update at 4 postpones the first deadline to 14. Switching at 6 commits A2 immediately and starts a fresh timer for B4. A single global delay that drops the old document loses a useful checkpoint.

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
| `deadline` | `5:A1,10:A2` | When the next event arrives at the pending deadline, the old position has already earned a write. |
| `repeat` | `12:A1` | A repeated position is still activity. Its arrival postpones the deadline. |
| `simultaneous` | `0:A1,0:B2,3:A3` | A timestamp is not a unique event ID. Keep every switch at the same instant. |

## Interpretation

This simulates a trailing timer with ordered input. It assumes successful writes. Recovery from a storage error needs a separate policy.

These are original synthetic examples. The scoring schema grades this fixed exercise only. It does not run a model. The controls were checked locally with check-jsonschema 0.33.3.
