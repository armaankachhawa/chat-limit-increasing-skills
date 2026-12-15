# Fewer rewrites in Claude

Open your last long chat. Find the first time you had to say “No, I meant…” and pull that instruction into your opening request. These three small Claude skills help you do that, decide what to attach, and continue work in a cleaner chat.

**[Read the five-page guide](Claude-Quick-Guide.pdf)** · [Compare two setups](#compare-two-setups)

## Pick one skill

| What happened? | Download | Read the instructions first |
| --- | --- | --- |
| Claude rewrote my whole post when I wanted one change. | [Prompt Fix](downloads/prompt-fix.zip) | [Source](skills/prompt-fix/SKILL.md) |
| I have a 30-page report and need help with one section. | [Setup Check](downloads/setup-check.zip) | [Source](skills/setup-check/SKILL.md) |
| My chat has three different tasks in it and I want to keep just one. | [Fresh Chat](downloads/fresh-chat.zip) | [Source](skills/fresh-chat/SKILL.md) |

If GitHub opens a file preview, select **Download raw file**. If you downloaded the entire project, extract it once. Keep the individual ZIPs in the downloads folder intact.

## Install in Claude

1. Review the source for the skill you want. Each ZIP contains a single Markdown instruction file and no scripts.
2. Enable code execution and file creation in Claude if needed. In the sidebar, choose **Plugins → Add → Upload plugin**. If your sidebar shows **Customize**, go to **Skills → + → Create skill → Upload a skill**.
3. Upload one individual ZIP from the downloads folder and check that it is enabled. Try the matching example below. See [Anthropic’s installation instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude) if your menu differs.

## Try it without installing anything

These prompts also work as ordinary chat messages. Replace anything in brackets with your own text.

### Prompt Fix

> Take my first request and the corrections I made in this chat. Combine them into one reusable prompt. Preserve what I approved, remove rejected ideas and tell the next assistant exactly which part to change. Return only the prompt.

For example, “make it better” followed by “keep my hook” and “only fix the last line” can become this request.

> Replace only the last line with a question a first-time founder can answer in one sentence. Keep the rest unchanged. Return just the new line. [Paste post]

### Setup Check

> I need to [task]. I already have [available material]. Tell me whether to stay in this chat, what to include, and which tools or effort level would help. Suggest one change to test and one way to check the answer.

If an edit depends on an exception in a footnote, include the footnote. When the job is to check an entire document, keep the full source available.

### Fresh Chat

> Write a short first message for a new chat about [one task]. Keep only the goal, approved wording, decisions, missing inputs and next action. Mark open questions clearly. Omit personal or confidential information. Stay under 120 words.

Review the handoff, then paste it into a new conversation. Attach any necessary source excerpt that the new conversation cannot see.

## Compare two setups

For a small test, use an invented reminder such as “Registration closes 3 May. The workshop is on 8 May. Please bring a notebook.” Ask for a friendly rewrite under 40 words that preserves both dates and their meanings. Count a reply as a pass only if it meets all three requirements.

If your plan shows **Settings → Usage**, record the same percent-used meter before and after each group. Try three fresh chats per setup with exactly the same input. Change only one factor, such as the effort level. Avoid other activity and meter resets. Trials use your allowance, so skip extra trials if you are already close to the limit.

| Setup | Before | After | Change in percentage points | Passes out of 3 | What was missed? |
| --- | --- | --- | --- | --- | --- |
| Usual | | | | | |
| One change | | | | | |

Subtract the starting percentage from the ending percentage. A change from 14% to 17% is 3 percentage points. If you cannot see a difference, treat it as inconclusive. If a reply drops a date, the setup failed that run. A small test cannot establish typical savings. These skills offer advice and text only. They cannot change settings, read your meter, or raise your limit.

Use made-up data for tests. Keep passwords and private client information out of prompts. If usage changes sharply and repeatedly under similar conditions, record the time, model and anonymized observations for Claude support.

## Further reading

- Anthropic’s [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) and [usage limit guide](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Anthropic’s [custom skill instructions](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills), [authoring guidance](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) and [Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)
- Community examples reviewed for workflow ideas — [Prompt Improver](https://github.com/Sayemnyc/claude-skills-toolkit/blob/main/skills/prompt-improver/SKILL.md) and [Handoff](https://github.com/nicknisi/claude-plugins/blob/main/plugins/essentials/skills/handoff/SKILL.md)

This independent project has no affiliation with Anthropic.
