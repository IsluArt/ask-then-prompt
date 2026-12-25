# ask-then-prompt

A [Claude Code](https://claude.com/claude-code) skill that turns a quick, rough request into a complete prompt before any work starts. It asks you only what it can't work out by itself.

## What it does

1. Looks for the missing details in your conversation, memory and project files.
2. Asks up to 5 multiple-choice questions, all at once, about what is still unclear. If nothing is, it asks nothing.
3. Writes a prompt with a role, context, task, constraints, format and a check that proves the result is right. It states the goal and leaves the method open.
4. Tells you in a line or two how it understood the task, carries it out, and closes with the result and the full prompt.

If you ask for a prompt to use in another AI, you get only the prompt, with `[SQUARE BRACKETS]` around the parts to fill in each time.

It replies in the language you write in.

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
[PASTE YOUR NOTES HERE]
```

The full version is at the end of [SKILL.md](SKILL.md).

## Install

macOS, Linux or Git Bash:

```bash
git clone https://github.com/IsluArt/ask-then-prompt ~/.claude/skills/ask-then-prompt
```

Windows PowerShell:

```powershell
git clone https://github.com/IsluArt/ask-then-prompt "$HOME\.claude\skills\ask-then-prompt"
```

Then start a new Claude Code session. You can call the skill with `/ask-then-prompt`, and Claude can also load it when it fits the request.

### Run it on every task

To have Claude reminded of the skill at each message, add this hook to `~/.claude/settings.json`. If the file already has a `hooks` section, merge it in.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo \"[ask-then-prompt] If this message is a task (not a short reply or an answer to your question), load and follow the ask-then-prompt skill.\""
          }
        ]
      }
    ]
  }
}
```

To stop it, remove the hook.

## License

[MIT](LICENSE)
