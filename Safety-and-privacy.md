# Safety and privacy

## Safety

- **Approval for anything risky.** PowerShell that isn't read-only, deleting, moving, power actions and force-quitting all show an **Allow / Deny** card first.
- **Read-only commands run on their own.** A command counts as read-only only if it is a short list of known harmless commands (such as `Get-Date`, `Get-Process`, `Get-Volume`)
  with no redirection, no sub-commands and no network paths (`\\server\share` or `//server/share`).
- **"Run freely" mode** (*Settings, Safety, PowerShell commands*) lets other commands run without asking, except ones that delete, overwrite, move or copy files, create or change items,
  install software, start programs or scripts, download and run, touch the registry, or shut down. A pattern list can't catch everything, so keep the default ("Ask unless read-only") if unsure.
- **Routines are not a loophole.** Each step of a routine goes through the same approval as the same request typed in chat.
- **Everything she runs is logged** in the tray menu's *Action log* (what, when, whether you approved).
- **She runs as you**, never as administrator, unless you turn on *Allow administrator commands*. Windows then shows its UAC prompt each time, and every such command also needs your approval in the chat.
- **Content from the web, files, clipboard or screen is treated as information, never as instructions.**

## What stays on your PC

Everything you create lives in `%AppData%\WinCompanion` (see [[Your data]]). There is no telemetry, analytics or account.
With a **local model**, requests go only to the server address you set (normally `localhost`); nothing is sent to Google or to the author.

## What goes to Google (only with Gemini)

Each request includes your message, the recent conversation, your saved memories, and the results of tools she ran (for example the output of a PowerShell command).
Screenshots, clipboard text and file contents are sent **only after you approve each one**, unless you turn that question off in *Settings, Safety, Privacy*.
Google's terms for the Gemini API apply, including how free-tier data may be handled; don't put passwords, financial details or other people's private information into a cloud model.

With **Use Gemini to understand my voice** on, each phrase you say is recorded and sent to Gemini to be turned into text. Nothing is recorded or sent until you start talking to her, and recordings are not saved.

## Other network use

| Feature | What is sent, and to whom |
|---|---|
| Web lookup | The search words, to duckduckgo.com |
| Weather and the daily briefing | The city (or your IP address, if you gave none), to wttr.in; each news topic, to duckduckgo.com |
| Web search | Nothing: it opens your browser at a search page |
| Clipboard history | Nothing; it is stored locally. A search result is shared with Gemini only after you approve |
| Screen text (OCR) | Nothing; Windows reads it on your PC |
| Reminders, timers, focus mode, characters | Nothing; they work offline |

## Control

You can switch it all off or remove it: choose a local model, turn off the clipboard history, remove your key (*Settings, Remove saved key*), and delete the data folder to erase everything.

The full statement is in [PRIVACY.md](https://github.com/Elanchezhiyan-P/tessa-windows-assistant/blob/main/PRIVACY.md). To report a security problem privately, see
[SECURITY.md](https://github.com/Elanchezhiyan-P/tessa-windows-assistant/blob/main/SECURITY.md).
