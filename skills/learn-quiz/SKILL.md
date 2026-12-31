---
name: learn-quiz
description: >-
  Teaches the reasoning behind code or a plan through an interactive debrief.
  Use for "quiz me", "test my understanding", or a guided teach-back after a
  coding session. Skip for a one-shot summary.
---

# Learn and quiz

Build understanding through short exchanges. Use the actual work, decisions, and edge cases from the session.
If the topic is unclear, ask which change to cover. Respect the requested depth, length, and stopping point.

## Track the learning goals

Build a short checklist from the requested topic. For a full debrief cover these stages in order.

| Stage | What the user should demonstrate |
|---|---|
| Problem | Explain the cause, constraints, and relevant behavior before the change. |
| Solution | Trace the change, explain a trade-off, and predict an edge case. |
| Context | Identify affected users or systems and explain what a revert would break. |

For a short quiz or read-only request, keep the checklist in chat.
For a saved session use the requested file or `thoughts/learn-quiz/<session-topic>.md`.
For a full debrief, use that default when the project already has a `thoughts/` directory.
Otherwise keep progress in chat unless the user requests a file.
Record the topic, date, source, stage checkboxes, and a short log of the method and result.
On resume, reuse prior evidence and start at the first open item. Avoid unrelated file edits.

## Teach one point at a time

1. Invite the user to explain a behavior or predict an outcome. For a direct quiz, start with the question.
   Wait for a response before giving the answer. Use a question tool or ask in chat.
2. Identify what they understood and fill the specific gap. Use a real code path, example, or diagram where helpful.
   Adjust the explanation to the requested level, including ELI5, ELI14, or an intern-level explanation.
3. Check understanding with a scenario, code trace, or restatement.
   For multiple choice, vary the answer position and keep distractors plausible and similar in length.
   Avoid controls that mark the correct answer as recommended.
4. Mark an item complete only when the response demonstrates understanding.
   Acknowledgment alone leaves it open. Give partial credit and use a different example for a missed point.

## Finish or pause

For a full debrief, verify every item and a revert scenario before claiming mastery.
Summarize what the user demonstrated and any open items. Stop when asked or when the agreed limit is reached.
Leave skipped items open without extending the quiz.

> "Quiz me on our retry fix. One question, in chat."

"The server saved the order, but the response timed out. What must the next request reuse to avoid a duplicate order?"

Wait for the user's answer.
