# First steps

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dark-welcome.png">
  <img src="images/light-welcome.png" alt="The welcome screen of a new installation" width="100%">
</picture>

## Open a project

Choose **Open Folder**, or **Clone Repository** to copy one from a Git address. Next time, Okapi reopens the last folder you used.

A new folder opens in Restricted Mode. Language servers and extensions that come with the project can run code, so Okapi waits until you say you trust the folder.

## Find your way around

The switch at the top has three views:

- **Code** is the editor. The icons at the top of the sidebar are files, search, Git, tests, notebooks, graph and extensions.
- **Autopilot** takes a description of a result and builds it.
- **Graph** maps the open project.

`Ctrl+J` shows the terminal. `Ctrl+Shift+L` opens the agent. `Ctrl+Shift+P` lists every command.

## Ask the agent

Set up [a model](ai.md) first. Then open the agent and ask something about the project, or select code and ask for a change. If you don't like an edit, use the checkpoint under the message to put the files back.

## Use Autopilot

Write what you want to end up with, including how you'll know it works. **Build** starts straight away. **Plan First** asks a few questions and shows a plan. When it finishes you can keep the changes or undo all of them.

Small local models manage small tasks. Ask for one page or one feature at a time.
