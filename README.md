<img src="docs/images/banner.jpg" alt="Okapi IDE" width="100%">

Okapi is a code editor with the rest of the workbench built in: terminal, Git, debugger, tests, a preview browser, and an AI agent that can work on your project with you. The AI uses open models on your own computer, so there is no account, API key or bill.

### [Download for Windows](https://github.com/yeahmituldesai/Okapi-IDE/releases/latest/download/Okapi-IDE-Setup.exe)

Version 1.2.0, 124 MB. For 64-bit Windows 10 and 11. [Release notes](https://github.com/yeahmituldesai/Okapi-IDE/releases/latest)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/dark-code.png">
  <img src="docs/images/light-code.png" alt="Okapi with a small JavaScript project open" width="100%">
</picture>

## Install

1. Run `Okapi-IDE-Setup.exe` and follow the steps.
2. The installer isn't code-signed yet, so Windows may say it protected your PC. Choose **More info**, then **Run anyway**. If you want to check the file first, compare its [SHA-256](docs/install.md#check-the-download).
3. Open Okapi and choose **Open Folder**.

Okapi starts empty. It doesn't open or scan anything until you pick a folder.

## Turn on the AI

The editor works without this step. To use the AI, paste this into the Okapi terminal, or press **Run** where the app shows it:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://ollama.com/install.ps1 | iex; ollama pull qwen3.5:4b"
```

It installs [Ollama](https://ollama.com) and downloads a 3.4 GB model. After that the AI works offline. The app suggests a different model if your PC has more or less memory; [the full list is here](docs/ai.md).

## What's inside

**Editor.** Tabs, split view, search across files, language servers, formatting, and extensions from Open VSX.

**Agent.** Ask about the code or have it make a change. Each edit is checkpointed, so you can roll it back.

**Autopilot.** Describe a result and Okapi plans it, builds it and checks it. One click undoes the whole run.

**Graph.** A map of how the files in your project depend on each other, with possible security problems marked.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/dark-graph.png">
  <img src="docs/images/light-graph.png" alt="The project graph" width="100%">
</picture>

## Documents

- [Install, update and remove](docs/install.md)
- [First steps](docs/first-steps.md)
- [AI models](docs/ai.md)
- [Keyboard shortcuts](docs/shortcuts.md)
- [Privacy](PRIVACY.md)
- [Changelog](CHANGELOG.md)

Found a bug? [Open an issue](https://github.com/yeahmituldesai/Okapi-IDE/issues) with your Okapi version and what you did before it happened. Leave out API keys and private code, because issues are public.

This repository holds the downloads and documents. Okapi IDE is released under the [MIT License](LICENSE).
