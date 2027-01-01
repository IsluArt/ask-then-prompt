# ask-then-prompt

A [Claude Code](https://claude.com/claude-code) skill that turns a quick, rough request into a complete prompt before any work starts. It asks you only what it can't work out by itself.

## What it does

1. Looks for the missing details in your conversation, memory and project files.
2. Asks up to 5 multiple-choice questions, all at once, about what is still unclear. If nothing is, it asks nothing.
3. Writes a prompt with a role, context, task, constraints, format and a check that proves the result is right. It states the goal and leaves the method open.
4. Tells you in a line or two how it understood the task, carries it out, and closes with the result and the full prompt.

If you ask for a prompt to use in another AI, you get only the prompt, with `[SQUARE BRACKETS]` around the parts to fill in each time.

You can also give it a prompt that doesn't work well. It removes what gets in the way, changes only what causes the problem, and tells you what it changed.

For prompts that will run on Claude, it uses Anthropic's current advice for Opus 5.6, Sonnet 5.6, Fable 5.2 and Haiku 5.5 ([references/claude-models.md](references/claude-models.md)).

It replies in the language you write in. Prompts for image, video and music generators are the exception: those come out in English.

## Example

You write:

> make me a prompt to turn my meeting notes into an email for the team

It asks about the team, the length, the tone, and what to include or avoid. Then it returns a prompt like this (shortened):

```
ROLE
You are a technical project manager, skilled at pulling decisions and actions out of messy notes.

TASK
Turn the notes below into a recap email for the team.

CONSTRAINTS
- At most 150 words, informal and direct.
- If the notes don't give an owner or a deadline, write "to be defined".

NOTES
<notes>
[PASTE YOUR NOTES HERE]
</notes>
```

The full version is at the end of [SKILL.md](SKILL.md).

## Install

In Claude Code, run these one at a time:

```
/plugin marketplace add IsluArt/ask-then-prompt
/plugin install ask-then-prompt@isluart
/reload-plugins
```

The plugin also reminds Claude of the skill at each message, so it runs on every task. You can call it yourself with `/ask-then-prompt:ask-then-prompt`.

### Turn on automatic updates

Claude Code keeps them off for plugins like this one until you turn them on, once: run `/plugin`, open **Marketplaces**, select **isluart** and enable auto-update.

From then on, new versions download in the background and load the next time you start Claude Code.

### If you installed it with git clone

Your copy doesn't update by itself. To switch:

1. Delete the `~/.claude/skills/ask-then-prompt` folder.
2. If you added the `ask-then-prompt` hook to `~/.claude/settings.json`, remove it: the plugin brings its own.
3. Install the plugin as above.

If you keep the clone, `git pull` now brings the reminder too. To use the skill only when you call it, run `claude plugin disable ask-then-prompt@skills-dir`.

### Uninstall

```
/plugin uninstall ask-then-prompt@isluart
```

## License

[MIT](LICENSE)
