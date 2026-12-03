---
name: session-retrospective
description: Reflect on the current coding session, turn corrections and feedback into reusable agent guidance, organise it by topic, and add approved lessons to persistent Pi instructions. Use explicitly with /skill:session-retrospective after a session or review.
disable-model-invocation: true
---

# Session retrospective

Reflect on the current session's work, feedback and revisions. The goal is a small set of actionable, generalisable instructions for future sessions, not a chronological summary or a restatement of this project's technical details. An invocation starts the review; do not require the user to repeat feedback already present in the conversation. Optional arguments can narrow the portion of the session to review or request that an already-approved list be applied.

## 1. Collect evidence

- Review the available conversation: initial choices, user corrections, why they were made, and the agreed outcome. Inspect relevant code, docs, or PR text only when necessary to establish what actually happened. Do not infer invisible prior context or claim a fix succeeded without evidence; ask for missing context if it matters.
- Separate verified facts, user preferences, hypotheses and unresolved questions. Distinguish a genuinely reusable principle from a one-off project constraint. Do not turn an individual correction into an unjustified universal rule.
- Avoid copying secrets, private project details, session transcripts or incidental examples into global instructions.

## 2. Draft lessons for review

- For each substantive pattern, translate the mistake or preference into a positive, specific, actionable instruction. Keep the rationale brief where it is needed to avoid repeating the mistake.
- Group the lessons under useful headings (for example, system design and code, technical reasoning, documentation and PRs, editing and verification). Choose headings to fit the actual findings; omit empty categories.
- Remove redundant, conflicting, speculative or overly prescriptive items. Prefer guidance that will improve decisions in a new project without requiring knowledge of this session.
- Present the proposed list to the user and invite correction or approval **before changing persistent instructions**, unless the user has already explicitly approved the exact wording and asked you to apply it. If the user corrects a proposed lesson, revise it rather than defending an inaccurate generalisation.

## 3. Persist approved guidance

- Read the target instructions first. For cross-project guidance, use the user-level Pi context file `<agent-dir>/AGENTS.md` (normally `~/.pi/agent/AGENTS.md`); for lessons specific to one repository, use that project's `AGENTS.md` only if the user wants them there. Do not overwrite existing instructions, duplicate existing guidance, or silently convert project-specific rules into global ones. Ask when the destination is ambiguous.
- Preserve the file's structure and any existing instructions. Add the agreed lessons in appropriate sections, editing in place or creating the file if needed. Do not change Pi's system prompt, settings, credentials, or unrelated files. Do not commit or push changes unless explicitly asked.
- Read back the saved file and confirm that the additions are accurate, nonduplicative and in the intended scope. Report the path and a concise summary; for changes made during an active Pi session, mention `/reload` so updated instructions take effect here. Future sessions discover the user-level context file automatically.
