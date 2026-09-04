---
name: drive-pi
description: Delegate coding tasks to the pi CLI from the shell for second opinions, parallel implementations, and model-specific strengths. Use when the user asks to drive, orchestrate, or delegate work to pi or a non-Claude model as a sub-agent.
disable-model-invocation: true
---

# Pi CLI

Delegate coding tasks to [pi](https://pi.dev/docs/latest/json) by running its CLI through the Bash tool in JSON mode.

## Providers and models

| Provider | Models | Use for |
|---|---|---|
| `openai-codex` | `gpt-5.6-sol`, `gpt-5.6-terra` | GPT-family tasks |
| `cursor` | `kimi-k3` | Non-GPT model families |

## One-shot tasks

Run `pi` with the Bash tool. Append `< /dev/null` so a non-interactive run never blocks:

```
pi --mode json --model openai-codex/gpt-5.6-sol:medium "Add dark mode toggle to settings" < /dev/null
```

Set the Bash tool's `timeout` generously for longer tasks, and pass the working directory:

```
cd ~/project && pi --mode json --model openai-codex/gpt-5.6-sol:medium "Add dark mode toggle to settings" < /dev/null
```

## JSON mode output

The `--mode json` flag returns structured JSON. Parse the response to extract the result.

## Choosing a model

- Default to `openai-codex/gpt-5.6-sol:medium` for general coding tasks
- Use `gpt-5.6-terra` for tasks needing the larger GPT model
- Use `cursor/kimi-k3` when the user specifically requests a non-GPT model
