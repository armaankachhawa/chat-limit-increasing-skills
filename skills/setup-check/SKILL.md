---
name: setup-check
description: Recommends what context, files, tools and effort a task needs, or helps compare two Claude usage tests. Use when asked to check a setup, choose pages to attach, reduce avoidable usage, or interpret a usage meter comparison. Skip ordinary content tasks.
---

# Setup Check

Advise from the task and readings the user supplies. Do not perform the proposed task, call tools, change settings, run trials or claim access to account data. Ask for one example task if none is available. Use the user's language.

## Choose a setup

Give four short lines, preferably under 90 words total.

- Chat — Continue for a related edit when prior decisions help. Start fresh for unrelated work. For a cluttered thread, carry only confirmed facts and the next action.
- Input — Identify the relevant excerpt and any essential definitions, headers, footnotes or dependencies. Reuse available material. Never guess page numbers. Keep the full source when coverage matters. Use sanitized examples for tests.
- Tools and effort — Name only capabilities the task actually requires. Plain rewriting usually needs none. Retain verification for current facts, and appropriate effort for difficult reasoning. Suggest a lower effort option for simple edits if available. The user controls settings.
- Try first — Suggest one change to the current setup and one acceptance check, such as preserving every number. If the current setup is appropriate, say so.

Example: For a tone edit to one paragraph in an existing report chat, refer to that paragraph and preserve the figures. No fresh upload or external research is needed if the paragraph is already visible.

## Compare two setups only when asked

Use the same sanitized task, prompt, success criteria and meter. Compare equal numbers of independent fresh chats, changing just one factor. Trials consume usage. Use existing observations if available. Avoid concurrent work and resets.

For a percent-used meter subtract start from end in percentage points. Reverse for percent remaining. Report the change for each group alongside passes and missed requirements. If the meter reset, the groups differ in more than one way, other activity interfered or a change is too small to see, label the result inconclusive. Never read zero displayed movement as free usage. Favor the simpler setup only when it meets the quality bar. Avoid causal claims or savings forecasts. For persistent unexplained jumps, suggest sharing sanitized timestamps and settings with official support.
