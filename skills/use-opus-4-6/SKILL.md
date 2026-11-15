---
name: use-opus-4-6
description: You think and investigate first, then a Claude Opus 4.6 subagent only rewrites your finished report for readability, and you present its rewrite to the user. Use when the user types /use-opus-4-6, says "use Opus 4.6", or asks for a clearer or more readable version of an answer, e.g. "give me a clearer review", "give me a better explanation", "explain that more clearly", "make this easier to read".
---

# Use Opus 4.6 for the final write-up

The user finds Opus 4.6's writing easier to read, but does not trust its reasoning or investigation. So the work is split strictly:

- **You** do all the thinking: investigating, reading files, running commands, checking facts and reaching the conclusions.
- **Opus 4.6** only rewrites the finished report you hand it. It never investigates, verifies, researches or decides anything.

## Steps

1. **Think it through yourself and write your draft.** If the skill was invoked with a task, do the task fully first, as you normally would. If the user asked for a clearer review or a better explanation of something already in the conversation, think it through again yourself and write a complete new version: you may fix gaps or add the missing step in your reasoning, because that content work is yours, not the rewriter's. The draft must be complete: every conclusion, number, caveat, file path, link and command the user needs. Do not show the draft to the user.

2. **Call the rewriter.** Use the Agent tool with `subagent_type: "opus-4-6-writer"`.
   - Send it only your finished draft to rewrite. Never send it the raw task, and never ask it to check, research, investigate, fill in or decide anything.
   - Do **not** pass a `model` parameter: it overrides the agent's own `model: claude-opus-4-6` setting.
   - In the prompt, give it: the user's question or request (one or two sentences, in their words where possible), and then your full draft verbatim between `<draft>` and `</draft>` tags.
   - If the draft is very long, write it to a file in the scratchpad and pass the absolute path instead.

3. **Check the rewrite against your draft.** Make sure no fact, number, path, link or command was dropped or changed. If something is wrong, fix only that spot. Do not otherwise edit the wording: the point is the user reads Opus 4.6's version.

4. **Present the rewrite** as your final message, as-is. Do not add your own summary before or after it. End with one short italic line: `_Rewritten by Opus 4.6._`

## If it fails

- If the `opus-4-6-writer` agent type is not available (for example, the session started before the agent file existed), run the rewrite through the CLI instead, which pins the same model:

  ```bash
  claude -p --model claude-opus-4-6 --system-prompt-file ~/.claude/agents/opus-4-6-writer.md < /path/to/draft-with-question.txt
  ```

  (Put the user's question and the `<draft>…</draft>` in that file.)
- If Opus 4.6 itself is unavailable (an error saying the model is not found or retired), tell the user in one line and show your own draft instead. Never quietly substitute a different model and call it Opus 4.6.
