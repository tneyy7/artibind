# Artibind

Artibind is a Mac app for coding with the AI subscriptions you already pay for. Claude Code, Codex, Gemini (through Antigravity), Cursor, OpenCode and local models work in one chat, without API keys.

[Website](https://artibind.com) · [Live demo in the browser](https://artibind.com/#demo) · [What’s new](https://artibind.com/changelog) · [Support](https://artibind.com/support)

> **Closed source.** This repository has no source code. It is a public page for the app: a description, screenshots and a place to report problems.

![One Artibind chat: Claude writes the change, a Codex subagent reviews it, Gemini answers the next question](images/chat.png)

## What it does

- **Switches models in the middle of a chat.** The next model gets a shortened conversation, the changed files, the current plan and the git status.
- **Moves to another plan at a usage limit.** Set the order in Settings → Auto-Switch. It is off by default.
- **Runs subagents on your other subscriptions.** Each has its own chat and reports back to yours.
- **Lets models check each other.** In Debate two models argue and a third writes the verdict. In Red Team one builds and another looks for bugs. Delphi compares two separate answers. Pipeline gives each stage its own model.
- **Plans first.** In Plan mode the agent writes a plan without touching files. Comment on a line, ask for a rethink, then build it or give it to a subagent.
- **Shows every change.** Undo a file, a hunk or a few lines, then commit, push and open a pull request.
- **Runs scheduled tasks** in a separate copy of the project. You decide what to apply.

![A plan with a comment on one step](images/plan.png)

![A Codex subagent reports a race condition, and Gemini fixes it](images/subagent.png)

![The Changes panel with a diff and a drafted commit message](images/changes.png)

## Sign-in and privacy

You sign in to each provider’s own command-line tool, and that tool keeps the token. Artibind doesn’t read or store it. Chats and settings stay in a database on your Mac. Your messages go to the provider whose model you use.

Providers have their own rules about other apps, and OpenAI’s documentation restricts how commercial apps connect to Codex. Read [what each provider says](https://artibind.com/ai-subscriptions-without-api-keys) before you buy.

## Limits

- macOS 15 or later on Apple silicon only. There is no Windows or Linux version.
- $4.99 once, with every 1.x update and a 7-day refund. There is no trial download, but the [demo](https://artibind.com/#demo) runs in the browser.
- The app isn’t notarized by Apple yet, so macOS asks you to [confirm the first launch](https://artibind.com/support#install).
- You need at least one AI subscription or a local model in Ollama or LM Studio. AI usage isn’t included.

If you want an open-source app, see [the comparison with T3 Code, AionUi, Nimbalyst and Orca](https://artibind.com/compare).

## Report a problem

Open an issue here or write to support@artibind.com. In the app, **Help → Copy Diagnostics** gives the versions and the last log lines without chat text, project paths or tokens. Don’t post your license key.

## Author

Made by Yevhenii Bovsunovskyi, an independent developer. Artibind isn’t affiliated with Anthropic, OpenAI, Google or Cursor. Product names are trademarks of their owners.

© 2026 Yevhenii Bovsunovskyi. All rights reserved.
