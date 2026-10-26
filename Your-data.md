# Your data

Everything Tessa keeps is in `%AppData%\WinCompanion` (type that into the Explorer address bar, or use the tray menu's **Data folder**).

| File or folder | Contains |
|---|---|
| `wincompanion.db` | A local SQLite database: your **chat history**, the **facts she remembers**, **pending reminders**, **saved routines** and the **clipboard history** (if you turned it on). `wincompanion.db-wal` and `-shm` next to it are normal while the app runs |
| `settings.json` | Preferences: model, local server address, privacy switches, character, briefing options. A `.bak` copy of the previous version is kept |
| `apikey.bin` | Your Gemini key, encrypted with Windows DPAPI (readable only by your Windows account on this PC) |
| `context.gemini.json`, `context.local.json` | The model's recent conversation context (a rolling window of the last 40 entries) |
| `actions.log` | Each action she ran, when, whether you approved it, and a short result |
| `crash.log` | Error details if something failed (no chat content). Starts over at 1 MB |
| `speech.log` | Voice diagnostics (levels and outcomes, never the words or audio). Starts over at 1 MB |
| `pets\` | Characters you added yourself |

Outside that folder, in `Documents\WinCompanion`:

| Path | Contains |
|---|---|
| `notes.md` | Notes and to-dos from quick capture and "note: ..." |
| `exports\` | Chats you exported as Markdown |

## Back up or move to another PC

1. Exit Tessa (tray menu, Exit) so the database is not in use.
2. Copy the whole `%AppData%\WinCompanion` folder. The key in `apikey.bin` only works for the same Windows account on the same PC, so on a new PC paste your Gemini key again.
3. Put the folder at the same place on the new PC before starting Tessa.

## Erase things

| To erase | Do this |
|---|---|
| The chat | Header, **New chat** (clears the on-screen chat, the history and the model's context) |
| The clipboard history | *Settings, Safety, Clear clipboard history*, or say *"clear my clipboard history"* |
| One remembered fact | *"Forget the project folder"* |
| A reminder or routine | *"Cancel reminder 2"*, *"delete the morning routine"* |
| Your Gemini key | *Settings, Remove saved key* |
| Everything | Exit Tessa and delete `%AppData%\WinCompanion` |

## Upgrading from 1.x

Version 2.0 stores chat, memory and reminders in `wincompanion.db` instead of the old `transcript.json`, `memory.json` and `reminders.json`.
**Those old files are not imported**, so you start fresh. They are not deleted: you can read them, or delete them when you no longer need them.
Settings and your saved key carry over.
