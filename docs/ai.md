# AI models

## Free models on your PC

Okapi runs open models through [Ollama](https://ollama.com). There is nothing to sign up for, and your code stays on the computer. The app reads how much memory you have and shows the matching command:

| Memory | Model | Download |
| --- | --- | --- |
| Under 8 GB | `qwen3.5:2b` | 2.7 GB |
| 8 to 16 GB | `qwen3.5:4b` | 3.4 GB |
| 24 GB | `qwen3.5:9b` | 6.6 GB |
| 32 GB or more | `qwen3-coder:30b` | 18.6 GB |

If Ollama isn't installed yet, this gets both. Change the model name to the one you want:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://ollama.com/install.ps1 | iex; ollama pull qwen3.5:4b"
```

To add another model later, run `ollama pull` with its name and pick it in the model menu.

These models are slower and make more mistakes than large paid ones. Read what they change before you keep it.

## Your own API key

OpenAI, Anthropic, Google Gemini and any OpenAI-compatible service are under **Other Providers** in the model menu. Requests go straight from your PC to that service, which bills you under its own terms.

## Inline suggestions

Okapi can suggest code as you type, using the model you picked. Turn this off in **Settings > Editor**.

## If something doesn't work

**The model isn't in the menu.** Run `ollama list` in the terminal. If the model isn't there, the download didn't finish, so run `ollama pull` again.

**Answers are very slow.** The model is probably too big for the memory that's free. Try the next smaller one.

**Okapi can't reach Ollama.** Start Ollama from the Start menu and try again.
