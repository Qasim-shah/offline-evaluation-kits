# Offline evaluation kits

Small, hand-checkable tasks for people testing reading software, editors and assistant responses. Each folder stands alone. The exercises use invented data and deterministic rules. Nothing needs to connect to a model or a service.

## Try one in three minutes

1. Pick a question below. For a blind test give the respondent just the two files named **tasks.json** and **answers.json** from that folder.
2. Ask them to replace each null with an answer string. Preserve every label, even for empty results. Keep one copy of each key. Save as **attempt.json**.
3. Compare the answers with **key.json**, one point per exact match. Open the folder guide for a worked case and a table of common errors. Misses on different cases can have quite different causes.

For example, a reader may report perfect progress after presenting an opening word three times. [Reading coverage](reading-coverage/README.md) distinguishes the number of displays from the number of different positions visited. If progress is right but the timing feels off, [Clock drift](clock-drift/README.md) checks the schedule instead.

## Choose a task

### Recover text and structure

| Question | Exercise files |
| --- | --- |
| [Decide which printed hyphens to keep](line-end-hyphens/README.md) | [Task](line-end-hyphens/tasks.json) · [Form](line-end-hyphens/answers.json) |
| [Count equally short segmentations](word-boundaries/README.md) | [Task](word-boundaries/tasks.json) · [Form](word-boundaries/answers.json) |
| [Audit duplicate and missing scan numbers](scan-inventory/README.md) | [Task](scan-inventory/tasks.json) · [Form](scan-inventory/answers.json) |
| [Separate leading fields from the body](opening-block/README.md) | [Task](opening-block/tasks.json) · [Form](opening-block/answers.json) |
| [Reconstruct heading hierarchy and extents](chapter-extents/README.md) | [Task](chapter-extents/tasks.json) · [Form](chapter-extents/answers.json) |
| [Ignore sample checklists in code fences](fenced-tasks/README.md) | [Task](fenced-tasks/tasks.json) · [Form](fenced-tasks/answers.json) |

### Make reading and study tools predictable

| Question | Exercise files |
| --- | --- |
| [Find a phrase across frame boundaries](cross-frame-search/README.md) | [Task](cross-frame-search/tasks.json) · [Form](cross-frame-search/answers.json) |
| [Attach opening and closing marks](punctuation-frames/README.md) | [Task](punctuation-frames/tasks.json) · [Form](punctuation-frames/answers.json) |
| [Place definitions once per section](first-mention/README.md) | [Task](first-mention/tasks.json) · [Form](first-mention/answers.json) |
| [Choose vocabulary under a study budget](word-budget/README.md) | [Task](word-budget/tasks.json) · [Form](word-budget/answers.json) |
| [Group reading pointers by edition and lesson](edition-locators/README.md) | [Task](edition-locators/tasks.json) · [Form](edition-locators/answers.json) |
| [Balance a review sample across sources](source-balance/README.md) | [Task](source-balance/tasks.json) · [Form](source-balance/answers.json) |

### Check pace and playback

| Question | Exercise files |
| --- | --- |
| [Count exposure without inflating progress](reading-coverage/README.md) | [Task](reading-coverage/tasks.json) · [Form](reading-coverage/answers.json) |
| [Schedule whole paragraphs under a time cap](paragraph-pacing/README.md) | [Task](paragraph-pacing/tasks.json) · [Form](paragraph-pacing/answers.json) |
| [Separate pauses from accumulated timing error](clock-drift/README.md) | [Task](clock-drift/tasks.json) · [Form](clock-drift/answers.json) |
| [Locate all peak rewind intervals](rewind-peaks/README.md) | [Task](rewind-peaks/tasks.json) · [Form](rewind-peaks/answers.json) |
| [Seek through gaps and zero-length cues](transcript-seek/README.md) | [Task](transcript-seek/tasks.json) · [Form](transcript-seek/answers.json) |

### Test presentation and navigation

| Question | Exercise files |
| --- | --- |
| [Find the largest size that fits a fixed focus](focal-fit/README.md) | [Task](focal-fit/tasks.json) · [Form](focal-fit/answers.json) |
| [Recover a visible paragraph and clipped offset](visible-anchor/README.md) | [Task](visible-anchor/tasks.json) · [Form](visible-anchor/answers.json) |
| [Audit mirrored and fixed controls](directional-controls/README.md) | [Task](directional-controls/tasks.json) · [Form](directional-controls/answers.json) |
| [Resolve page ranges and exclusions](page-selection/README.md) | [Task](page-selection/tasks.json) · [Form](page-selection/answers.json) |

### Replay tricky editor histories

| Question | Exercise files |
| --- | --- |
| [Fork an exchange without carrying over a stale reply](exchange-fork/README.md) | [Task](exchange-fork/tasks.json) · [Form](exchange-fork/answers.json) |
| [Allocate batch names without stealing later originals](import-names/README.md) | [Task](import-names/tasks.json) · [Form](import-names/answers.json) |
| [Schedule saves during rapid document switches](position-writes/README.md) | [Task](position-writes/tasks.json) · [Form](position-writes/answers.json) |
| [Catch writes against a reused record identity](reused-record/README.md) | [Task](reused-record/tasks.json) · [Form](reused-record/answers.json) |
| [Protect separate title and body edits](import-races/README.md) | [Task](import-races/tasks.json) · [Form](import-races/answers.json) |

### Audit decisions and arithmetic

| Question | Exercise files |
| --- | --- |
| [Compare greedy winners across a mask](masked-winner/README.md) | [Task](masked-winner/tasks.json) · [Form](masked-winner/answers.json) |
| [Prove a reviewer assignment or explain the shortage](distinct-reviewers/README.md) | [Task](distinct-reviewers/tasks.json) · [Form](distinct-reviewers/answers.json) |
| [Sum measurements exactly or locate a unit conflict](exact-measures/README.md) | [Task](exact-measures/tasks.json) · [Form](exact-measures/answers.json) |

## Check answers offline

Each folder contains 12 cases and its own Draft 7 JSON Schema. With check-jsonschema installed, run the following from that folder. A failed validation reports the case label. The schema contains the correct answers, so keep it away from a blind run.

~~~sh
check-jsonschema --schemafile score.schema.json key.json
check-jsonschema --schemafile score.schema.json near-miss.json
check-jsonschema --schemafile score.schema.json attempt.json
~~~

The first command should succeed. The second should report an error at every label. The third checks your own response. Use a JSON reader that rejects duplicate keys before scoring if your input could contain repeated keys. A parser that silently discards earlier values can conceal contradictory answers.

## Use the scores carefully

A score of 12/12 means the response agrees with this exercise on these inputs. The cases isolate specific failure modes. They are too small and too deliberately selected to estimate production reliability. Record the cases that failed, the exact folder revision and whether the respondent saw a worked example. Do not combine unrelated tasks into a general ranking.

All examples are synthetic. The distribution contains text guides, question sets, answer forms, grading schemas and controls. It requires no model weights, personal records or executable project code.
