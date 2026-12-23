# Changelog

## 23 December 2026

First public release.

### Changed

- New interface in light and dark that follows the Windows setting.
- The AI is free by default. It uses open models on your PC, and the app shows the one command that installs them. Paid services moved to Other Providers.
- Autopilot is one screen: describe the result and choose Build. Questions are now optional, under Plan First.
- Electron 35 was replaced by Electron 45.

### Fixed

- Graph scanned the app's own folder when no project was open. It now stays empty until you open one.
- Updates were looked for in the wrong place.
- Opening the terminal could start two shells.
- Node tests did nothing on Windows, in the Tests panel and in Autopilot.
- A language or MCP server that closed at the wrong moment could raise an error in the whole app.
- Models on your own PC were limited to 50 requests in 5 hours.
- The agent's instructions were cut off by Ollama's small default context.
- Answers that failed partway now show the error instead of nothing.
