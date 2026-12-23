# Install, update and remove

## What you need

- Windows 10 or 11, 64-bit
- About 500 MB of free space for Okapi
- For the AI: 3 to 19 GB more, depending on [the model](ai.md)
- For version control: [Git](https://git-scm.com/downloads/win)

## Install

[Download Okapi-IDE-Setup.exe](https://github.com/yeahmituldesai/Okapi-IDE/releases/latest/download/Okapi-IDE-Setup.exe) and run it. You can install for yourself or for everyone on the PC, and choose the folder.

Okapi isn't code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**.

## Check the download

In PowerShell, from the folder with the file:

```powershell
Get-FileHash .\Okapi-IDE-Setup.exe
```

The result should match the SHA-256 in the [release notes](https://github.com/yeahmituldesai/Okapi-IDE/releases/latest). If it doesn't, delete the file and download it again from this page.

## Update

Okapi looks for a new version when it starts. When there is one, go to **Settings > Updates** and choose **Download**, then **Restart and Install**.

Copies installed before 23 December 2026 can't find updates by themselves. Download the current installer and run it over the old version.

## Remove

Uninstall Okapi IDE from **Settings > Apps** in Windows. Your projects aren't touched.

Settings, recent folders and chats stay in `%APPDATA%\okapi-ide`, so they are there if you reinstall. Delete that folder to start fresh.

Ollama and its models are separate. Remove Ollama from **Settings > Apps** too if you no longer need it.
