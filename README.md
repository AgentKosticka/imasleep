# /imasleep

Give an AI a goal and let it work through the follow-ups without waiting for you. After each result, `/imasleep` tells the model to verify its work, find the next useful step, and take it. It makes reasonable assumptions, skips blocked items, and keeps going while there is useful work and the host allows it.

```text
/imasleep Fix the failing tests and follow up on related failures you uncover.
```

Send `/imasleep` by itself to continue the most recent actionable goal in the conversation.

## ChatGPT, Claude chat, and other assistants

Paste [imasleep.txt](imasleep.txt) into the conversation. To reuse it across chats, put it in a custom assistant's instructions, such as a custom GPT. Then send `/imasleep` with an optional goal. In these chats, the slash command works as a text trigger once the assistant has the prompt.

## Claude Code

Run the following from the repository root. Then type `/imasleep` with an optional goal in Claude Code. [Claude Code skills documentation](https://code.claude.com/docs/en/skills)

```sh
mkdir -p ~/.claude/skills
cp -R imasleep ~/.claude/skills/
```

## Codex

Run the following from the repository root. Then send `$imasleep` with an optional goal, or select `imasleep` from `/skills`. Load the plain-text prompt to use the literal `/imasleep` trigger in a chat that accepts it as text. [Codex skills documentation](https://developers.openai.com/codex/skills/)

```sh
mkdir -p ~/.agents/skills
cp -R imasleep ~/.agents/skills/
```

## Hosts with skill uploads

Upload `imasleep-skill.zip` and explicitly select `imasleep` or invoke it with `/imasleep`, depending on the host. To build the ZIP, run this from the repository root.

```sh
zip -r imasleep-skill.zip imasleep
```

## Run limits

At startup and after every chunk of work, `/imasleep` checks whatever usage limits the host exposes. It replans the next chunk around the latest reading and leaves room to verify, save, and report back. If the host provides no meter, the skill works in small chunks and adapts to any warnings it receives.

The host controls permissions, available tools, token limits, and turn duration. Each invocation runs for one turn. If the host ends it early, send `/imasleep` again to continue from the available context.
