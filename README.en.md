# Coding Coach

[简体中文](./README.md) · **English**

Learn one idea from the code Codex just changed. After the work is done, Coding Coach draws a small diagram and shows where you could use the same idea again.

The skill teaches in Simplified Chinese by default. Ask for English in your request or use the English instruction below.

## Example

> **You**　Add autosave to my notes app. Save after I stop typing for a second, so we don't save on every keystroke.

**Example reply from Codex**

Autosave is in place. Type “hello” with less than a second between letters, and the app saves once, one second after the “o”.

```text
Type “h” and start a one-second timer
├─ Type “e” before time runs out → restart the timer
└─ A full second passes in silence → save the current draft
```

This is called **debouncing**. A search box can do the same thing to wait until you pause before sending a request.

<details>
<summary>What if I keep typing?</summary>

With this rule alone, you could type for ten minutes without saving if you never paused for a full second. One option is to add a second rule that saves any pending changes every 30 seconds.

That interval is a design choice. It depends on how much recent work you can afford to lose.
</details>

## Install

With Codex and Git installed, run this command in PowerShell, Bash, or Zsh.

```sh
git clone https://github.com/Bigesila-B/coding-coach.git "$HOME/.agents/skills/coding-coach"
```

Start a new Codex conversation and mention `$coding-coach` to try it. For automatic coaching across projects, **append** the following paragraph to your personal [`~/.codex/AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Create the file if needed and keep any existing instructions.

> For development, debugging, and refactoring, use the personal `coding-coach` skill at `~/.agents/skills/coding-coach/SKILL.md`. Finish the task first, then use a small diagram in English to explain one useful idea from the actual change. Skip the lesson for trivial edits, when there is nothing useful to teach, or when I ask to skip it.

In a fresh conversation, try “Write a function that keeps the first occurrence of each tag without changing the order.” If the diagram is missing, check that `coding-coach` appears in the skill list and review any project instructions. See [Codex skills](https://learn.chatgpt.com/docs/build-skills).

## How it works

```mermaid
flowchart TD
    A["Personal AGENTS.md or direct mention"] --> B["Codex reads SKILL.md"]
    B --> C["Do the work, verify it and report the result"]
    C --> D{"Is there something useful to teach?"}
    D -->|"No, or the user opted out"| E["Finish"]
    D -->|"Yes"| F["Choose one idea from the actual code"]
    F --> G["Draw the change, then name the technique"]
    G --> H["Use a new example or go deeper on request"]
```

[SKILL.md](./SKILL.md) guides the lesson. [The interface configuration](./agents/openai.yaml) provides the display name and description. Diagrams use plain text in the chat and need no extra tools.

| Say | What happens |
| --- | --- |
| “I didn't follow that.” | Walk through a smaller example. |
| “I know this one.” | Skip the familiar material. |
| “Show me the line that does it.” | Connect one or two lines of code to the example. |
| “Skip the lesson this time.” | Finish the task without a lesson. |

Occasional exercises are optional. You can move straight to your next request. The skill adapts to the current conversation without building a learning profile or changing Codex's chat history settings.

## Update or remove

If you installed with the command above, run `git -C "$HOME/.agents/skills/coding-coach" pull --ff-only` to update. Remove the paragraph you added to turn off automatic coaching. To uninstall, also move the `coding-coach` folder out of your personal skills directory and start a new conversation.

## License

[MIT](./LICENSE)
