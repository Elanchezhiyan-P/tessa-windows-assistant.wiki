# Getting started

## Install

Run `WinCompanion-Setup-<version>.exe`. It installs for your user only (no admin rights) and includes everything it needs, so you don't
have to install .NET. Windows SmartScreen may warn that the publisher is unknown, because the installer isn't signed with a paid certificate yet:
choose **More info, Run anyway** if you trust the source.

## First run

The first time she starts, Tessa asks a few quick things: your name, a short name she should call you, **her** name (it is also her wake word, so the
default is "Hey Tessa"), and whether you want a female or male voice. Closing the welcome window with the X does not count as a choice:
it appears again next time. **Skip** keeps the defaults. You can change all of it later in *Settings, You and her*.

## Choose a model

Open the window with **Ctrl+Alt+Space** (or click the tray icon), then open **Settings** (the gear).

### Gemini (cloud)
Paste a free key from <https://aistudio.google.com/apikey> and Save. It is stored encrypted for your Windows account only.
You can replace it, or use **Remove saved key**, at any time. A `GEMINI_API_KEY` environment variable also works.
With Gemini selected, your messages and tool results go to Google: see [[Safety and privacy]].

### Local model (nothing leaves your PC)
1. Install [Ollama](https://ollama.com) (or LM Studio, or llama.cpp).
2. Run `ollama pull qwen2.5:7b` (any model that supports tool calling works; 3B models run but are limited).
3. In Settings choose *Local*, press **Ollama**, then **Detect**, then **Save**.

An optional separate *vision model* can be set for screenshot questions.

## Shortcuts

| Shortcut | Does |
|---|---|
| **Ctrl+Alt+Space** | Show or hide the window |
| **Ctrl+Alt+V** | Talk (push-to-talk). Press again to send straight away |
| **Ctrl+Alt+N** | Quick capture of a note or to-do |
| "Hey Tessa" | Talk, hands-free (turn it on in the tray menu) |

If another program already owns a shortcut, a message tells you and the tray icon still works.

## Tray menu

Right-click the tray icon for **Start with Windows**, the **wake word** switch, the **Action log** (everything she ran, and when) and the **Data folder**.

## Your first questions

- *"What's the free space on my drives?"*
- *"Which program is using the most memory?"*
- *"Remind me in 10 minutes to stretch"*
- *"What's on my screen?"* (you approve sending the screenshot first)
- *"Briefing"*

Next: [[Features]].
