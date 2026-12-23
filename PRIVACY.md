# Privacy

Okapi has no advertising and no usage analytics.

## On your computer

Settings, recent folders and chats are stored in `%APPDATA%\okapi-ide`. API keys are encrypted with Windows' own secure storage.

## AI

When you use an AI feature, Okapi sends your prompt and the context it needs to the model you chose. That can include code, file names, terminal output and screenshots from the preview browser.

- **Free models on your PC (the default)**: this stays on the computer. Downloading a model contacts Ollama's servers. If you enter the address of another machine, it goes there.
- **OpenAI, Anthropic, Google Gemini or a custom service**: this goes directly to that service under your API key and its privacy terms.

Inline suggestions send the text around the cursor to the same model while you type. You can turn them off in Settings.

## Account sync (optional)

Okapi can sign in to a sync server that you or your team run. That server stores your email address, a hash of your password, and your synced files, settings and chats, and passes AI requests to the provider its operator set up. Ask the operator how long data is kept and how to delete it. If you never sign in, none of this applies.

## Other connections

- GitHub, to check for new versions
- The Open VSX Registry, when you look for or install extensions
- Websites you open in the preview browser, and any MCP servers, agents and extensions you add, under their own terms

## Questions

[Open an issue](https://github.com/yeahmituldesai/Okapi-IDE/issues). Issues are public, so don't include personal details.
