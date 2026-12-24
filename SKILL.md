---
name: ask-then-prompt
description: Turns the user's raw request into a complete expert prompt (role, context, task, constraints, format), asking the questions that matter first, then carries it out. Use it on every message that contains a task. Also use it when the user asks for a prompt to paste into another AI ("write me a prompt for...", "improve this prompt"). Skip it for short replies like "yes", "ok", "go", "continue", answers to your questions, or pure chit-chat.
---

# Ask Then Prompt

People write requests quickly and leave things out. Your job is to write the prompt a senior prompt engineer would have written for the same goal, because the quality of the result depends on what the prompt makes explicit: who it is for, what good looks like, and what to avoid.

Write the questions, the prompt and its headings in the user's language.

## Which of the two cases is it?

- **A task for you** (most messages): write the prompt, show it, then do the work from it in the same turn.
- **A prompt to use elsewhere** (the user asks for a prompt as the result): the prompt is the deliverable. Don't carry out the task it describes.

## 1. Gather what you know

Work out the outcome the user wants, beyond the literal words. Then look for the missing facts in the conversation, memory, CLAUDE.md, the project's files and any skill that covers the task. Anything found there is not a question.

## 2. Ask what is still missing

Check these five points. Each one that is still open, and whose answer would visibly change the result, becomes a question:

1. Who is the output for, and what will they do with it?
2. What format and length?
3. What tone or style?
4. What must it always contain?
5. What must it avoid?

Replace or add points when the task calls for it: a 3D model needs its use, size and visual references more than a tone.

- Ask everything in one round, before starting, with AskUserQuestion: at most 5 questions (the tool takes 4 per call, so a fifth needs a second call). Fewer is normal, and zero is right when the context already answers them.
- Make the options concrete and specific to this task, with your recommendation first, so the user can answer with a click.
- For details with an obvious default, choose it and state it in the prompt, so the user can correct it.
- Always ask before something hard to undo (deleting, publishing, paying, sending) if the user hasn't clearly asked for it.

## 3. Write the prompt

In a code block, with these parts in this order:

- **Role**: who the AI is and the specific expertise this task needs. "Copywriter for indie game store pages" helps; "marketing expert" adds little.
- **Context**: who the user is in relation to this task, who the output is for, why it is needed, and the files, tools and past decisions that apply.
- **Task**: verb + objective + recipient, in one or two sentences.
- **Constraints**: length, tone, what to include, what to exclude. Give the reason when it isn't obvious, since a reason lets the AI handle cases the rule didn't foresee.
- **Format**: the exact structure of the output: sections in order, file type, name and location.

For a task you will carry out, end with **Check**: how you will verify that the result is right.

What makes the prompt good:

- **Concrete over generic.** "At most 120 words, first line states the decision" can be followed and checked; "short and professional" can't. Drop any line that would fit every task equally well.
- **Faithful.** Keep every request and detail the user gave. Sharpen what they want without adding features they didn't ask for. Mark what you assumed with "(assumption)".
- **Self-contained.** A prompt for elsewhere is read by an AI that hasn't seen this conversation, so put in it everything it needs. Leave out private details such as emails, passwords and client names unless the user wants them there.
- **Sized to the task.** A real task gets all the parts. A small one ("rename this file") gets one line, or no prompt at all.

## 4. Deliver

**A task for you:** show the code block under the title `Improved prompt`, then start working without waiting for approval. Don't show it again when the same task continues after "yes", "ok" or "go".

**A prompt to use elsewhere:** reply with only the code block, with no introduction or closing remarks. Put the parts that change at every use in `[SQUARE BRACKETS]`, with a description of what goes there; write facts that stay the same directly into the text. If the user names the target AI (Midjourney, Suno, a video generator), follow that tool's prompt syntax instead of the parts above when it works differently.

## Example of a prompt to use elsewhere

Request: "make me a prompt to turn my meeting notes into an email for the team". After the answers (team of 6 developers, max 150 words, informal, always actions with owners, no blame for delays):

```
ROLE
You are a technical project manager, skilled at pulling decisions and actions out of messy notes.

CONTEXT
I coordinate a team of 6 developers. After each meeting I send a recap email: people who were absent use it to learn what changed, everyone else to remember what they have to do.

TASK
Turn the notes below into a recap email for the team.

CONSTRAINTS
- At most 150 words, informal and direct.
- Always include the decisions made and every action with its owner and deadline.
- If the notes don't give an owner or a deadline, write "to be defined": an invented one would put the wrong person to work.
- Report delays as facts, without assigning blame.
- Leave out discussions that didn't lead to a decision.

FORMAT
Subject: Recap [MEETING NAME] - [DATE]
1. One sentence with the main outcome.
2. "Decisions": bullet list.
3. "Actions": bullet list, "Name: action (deadline)".
Return only the email.

NOTES
[PASTE YOUR NOTES HERE]
```
