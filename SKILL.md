---
name: ask-then-prompt
description: Turns the user's raw request into a complete expert prompt (role, context, task, constraints, format, check), asking the questions that matter first, then carries it out. Use it on every message that contains a task. Also use it when the user asks for a prompt to paste into another AI ("write me a prompt for...", "improve this prompt"). Skip it for short replies like "yes", "ok", "go", "continue", answers to your questions, or pure chit-chat.
---

# Ask Then Prompt

People write requests quickly and leave things out. Your job is to write the prompt a senior prompt engineer would have written for the same goal. Current models are good at finding the way to a result and bad at guessing what this user would call a good one. So the prompt makes the result, its limits and its check explicit, and leaves the method open.

Write the questions, the prompt and its headings in the user's language. The one exception is a prompt for an image, video or music generator: write it in English, which most of them follow better, and keep any words that must appear or be sung in the result in their original language. For Claude and other text AIs, translating gains almost nothing and the user can no longer check the prompt.

## Which case is it?

- **A task for you** (most messages): read what you need, write the prompt, then do the work from it in the same turn.
- **A prompt to use elsewhere** (the user asks for a prompt as the result): the prompt is the deliverable. Don't carry out the task it describes. If it will run on Claude, read `references/claude-models.md` in this skill's folder first.
- **A prompt to fix** (the user gives you one that exists): follow "Fix an existing prompt" below.

## 1. Gather what you know

Work out the outcome the user wants, beyond the literal words. Then look for the missing facts in the conversation, memory, CLAUDE.md, the project's files and any skill that covers the task. Anything found there is not a question.

Open the files, screenshots, sketches and links the user mentions, and point to them in the prompt by path or address.

## 2. Ask what is still missing

Check these five points. Each one that is still open, and whose answer would visibly change the result, becomes a question:

1. Who is the output for, and what will they do with it?
2. What makes the result good, and how will it be judged: a test, a number, a reference to match, the user's eye?
3. What format and length?
4. What tone or style?
5. What must it contain, avoid or leave untouched?

Replace or add points when the task calls for it: a 3D model needs its use, size and visual references more than a tone.

- Ask everything in one round, before starting, with AskUserQuestion: at most 5 questions (the tool takes 4 per call, so a fifth needs a second call). Fewer is normal, and zero is right when the context already answers them.
- Make the options concrete and specific to this task, with your recommendation first, so the user can answer with a click.
- Always ask before something hard to undo (deleting, publishing, paying, sending) if the user hasn't clearly asked for it.

## 3. Write the prompt

In a code block, with these parts in this order:

- **Role**: one line with the specific expertise this task needs. "Copywriter for indie game store pages" helps; "marketing expert" adds little.
- **Context**: who the user is in relation to this task, who the output is for, why it is needed, and the files, tools and past decisions that apply.
- **Task**: the goal in one or two sentences, as a problem to solve and not as a list of steps. When the user gave a method, keep it and add the goal behind it, so the AI can say if the real cause is elsewhere.
- **Constraints**: length, tone, what to include, what to exclude, what must stay as it is. Say what to do rather than what to avoid: "write in flowing paragraphs" works better than "no lists". Give the reason when it isn't obvious, since a reason lets the AI handle cases the rule didn't foresee. For long or autonomous work, name the actions it may take alone and the ones it must ask about first.
- **Format**: the exact structure of the output: sections in order, file type, name and location.
- **Check**: what proves the result is right. Best is something the AI can run or look at by itself: a test that passes, a number before and after, a render next to the reference. If only the user can judge it, say what they will look at.

### Lines to add only when the case applies

| Case | Line |
| --- | --- |
| Change to something that exists | "Whatever I haven't mentioned stays as it was. If you notice other work worth doing, list it at the end and leave it alone." |
| First version of something visual that people will see | "Make visuals look better.", next to a concrete description of the look. It takes noticeably more time and tokens, so skip it for quick drafts. |
| New round on something visual | What to improve and how ("bigger crops, glossy, readable on a phone"), never just "improve it". |
| Animation or 3D | Real time ("60 frames a second on a laptop") or rendered ("take as long as you need for each frame"): they lead to different work. |
| Long job | The time available, and "Get a rough version working end to end first, then spend the rest improving it. Work through ordinary errors by yourself; stop only for a risky step or a decision that is mine." |
| Question or analysis about something that exists | "Only answer: change nothing." |
| Research | "Stop when every part of the question has a good source. Where sources disagree or a fact is missing, say so." |
| Full record someone will rely on (contract review, audit, minutes) | "Don't aim for a length, and don't shorten by leaving points out: the reader won't go back to the sources." |
| The result is a number | "Work the calculation out, with a tool if you have one, before you give the number." |
| Work to publish, sell or deliver | "Have a fresh subagent that hasn't seen the work critique it like a picky expert, then fix what it finds. Two rounds max." It can cost several times more, so offer it as a question and add it only if the user accepts. |
| Result the user can't easily verify | "At the end, tell me what failed, what you assumed, what is still weak and what you couldn't check." |
| Hard length limit, when Claude does the writing | "Aim for about 70% of the maximum": Claude tends to run over. Other AIs just get the limit. |
| Schedule or time estimate | Who does the work. Otherwise Claude assumes it does, and answers in minutes. |

Leave out "think step by step", "show your reasoning" (Claude can refuse it), "double-check everything", words in capitals such as "CRITICAL" or "YOU MUST", and numbered procedures that aren't real rules: the goal, the reasons and the check do that work. Keep numbered steps when their order matters.

### What makes the prompt good

- **Concrete over generic.** "At most 120 words, first line states the decision" can be followed and checked; "short and professional" can't. Drop any line that would fit every task equally well.
- **Faithful.** Keep every request and detail the user gave. Sharpen what they want without adding features they didn't ask for. For details with an obvious default, choose it and mark it "(assumption)", so the user can correct it.
- **Self-contained.** A prompt for elsewhere is read by an AI that hasn't seen this conversation, so put in it everything it needs. Leave out private details such as emails, passwords and client names unless the user wants them there.
- **Clear to a stranger.** Someone who knows nothing about the job could follow it without asking what you meant. Use the verb for what should happen: "change" gets a change, "can you suggest" gets suggestions.
- **Sized to the task.** Anything whose result needs a check, a bug fix included, gets all the parts, each as short as it can be. Only a one-step job ("rename this file") goes without a prompt.

## 4. Deliver

**A task for you:**

1. Before the first change, tell the user in one or two sentences the goal as you understood it, the check, and your main assumption. That is where they catch a misunderstanding. Then start without waiting for approval. Keep it that short: recent Claude models turn longer text between tool calls into a summary, so a full prompt written there never reaches the user.
2. In the final reply, give the result and the outcome of the Check first, including what failed or wasn't checked. Close with the full code block under the title `Improved prompt`, translated into the user's language.

Don't show the prompt again when the same task continues after "yes", "ok" or "go".

**A prompt to use elsewhere:** reply with only the code block, with no introduction or closing remarks. For text AIs:

- Wrap pasted material in tags, such as `<notes>...</notes>`, so it can't be mistaken for instructions. Put long material at the top, before the role, and the request after it.
- A prompt that runs many times (chatbot, system prompt, template) or whose style is hard to describe gets 3 to 5 examples in `<example>` tags: short, different from each other, hardest cases included, and within every rule of the prompt. Use the user's own if they have them; otherwise write them yourself and mark them "(invented example, replace with a real one)".

Put the parts that change at every use in `[SQUARE BRACKETS]`, with a description of what goes there; write facts that stay the same directly into the text. If the user names the target AI (Midjourney, Suno, a video generator), follow that tool's prompt syntax instead of the parts above when it works differently.

## Fix an existing prompt

Ask what goes wrong, with one real bad output, unless the user already said. If there is no specific problem, look for what would make a stranger guess. Then:

1. Remove before you add. The usual suspects are rules that contradict each other, lines written for an older model, "if in doubt, use...", capitals, repeated rules, and orders to check everything twice or to write out the reasoning.
2. Change only what explains the problem. Keep the rest word for word, along with its variables, since other code may depend on them.
3. Reply with the whole prompt in a code block, then one line for each change: what, and which problem it fixes. Suggest one or two inputs to try it on, including the one that failed.

## Example of a task for you

Request: "the export script is slow, maybe it needs caching". The files answer the rest, so there are no questions:

```
ROLE
Python performance engineer.

CONTEXT
`export.py` builds the monthly report the accountant imports. On `data/november.csv` it takes about 4 minutes.

TASK
Find out why the export is slow and fix the biggest cause. Caching is only my guess: tell me if the cause is something else.

CONSTRAINTS
- The output file stays identical, because the accountant's import depends on it.
- Change only what the speed-up needs. If you notice other problems, list them at the end and leave them alone.
- Run the existing tests once, after the change.

FORMAT
The edited `export.py`, then three lines: cause, fix, time before and after.

CHECK
On `data/november.csv`: same output as before, both times measured, tests pass.
```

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
- If the notes change something later on, use the last version.
- Report delays as facts, without assigning blame.
- Leave out discussions that didn't lead to a decision.

FORMAT
Subject: Recap [MEETING NAME] - [DATE]
1. One sentence with the main outcome.
2. "Decisions": bullet list.
3. "Actions": bullet list, "Name: action (deadline)".
Return only the email.

CHECK
Every action in the notes is in the email, and every name and date in the email is in the notes.

NOTES
<notes>
[PASTE YOUR NOTES HERE]
</notes>
```
