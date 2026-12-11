---
name: verify-source-repetition
description: Verify repeated output in live interpretation by comparing it with the current source passage and recent source–translation pairs. Use when a translation echoes an earlier line or the speaker genuinely repeats a sentence.
---

# Verify repetition against the source

- Compare the current source passage with the source attached to the matching earlier translation. Ignore superficial differences in casing, whitespace, and punctuation. Preserve repetition when the current speaker repeats the source.
- When the source changes and the output copies an earlier translation, retry the current passage once without previous speech in the prompt. Apply the same check when the output joins earlier replies or adds an earlier complete sentence to new text.
- A short word or reply can be a complete passage. Translate its actual meaning. A trusted glossary can supply the meaning when available. Leave the captured transcript intact.
- The same translation can be correct for different source phrases. Treat a match as a reason to check again and use the independent result rather than suppressing a turn based on duplication alone.

## Regression examples

| Current source | Earlier output | Expected action |
| --- | --- | --- |
| Slovak `Horčica` | “I hope you find something there. What is there?” | Retry the current word. The intended English is “Mustard.” |
| Slovak `Nie.` after `nie` | “No.” | Preserve the repeated reply. |
| A new question with an old complete sentence added | The old sentence appears inside the new output | Retry the current passage without previous speech. |
