# Release notes

## 2.0.0

**New**
- **Voice with Gemini.** Each phrase is recorded and Gemini turns it into text (better with accents). Pick your microphone and speech language. Windows recognition remains the fallback.
- **First-run welcome.** Tell her your name and what to call her (she answers to "Hey <her name>"), and choose a voice.
- **Quick capture** (Ctrl+Alt+N) for notes and `todo:` tasks.
- **Daily briefing:** reminders, weather and headlines, on request or at the start of each day.
- **Routines:** named sequences of actions, run by name or phrase, with every step still approved and logged.
- **Focus mode and pomodoro** announced by your reminder character, holding other reminders and muting speech while you work.
- **Clipboard history** (optional): ask "what was that link I copied this morning?".
- **Chat history without a limit**, **Show older messages**, history **search**, and **export to Markdown**.
- **Screen help:** copy the text on screen (Windows OCR, on your PC), plus **Explain this error** and **Summarize this** follow-ups.
- **Open apps by name**, a **Mute** button, and an **About** page with a "Report a problem" link.

**Safer**
- Read-only PowerShell detection now also rejects forward-slash network paths (`//host/share`).
- "Run freely" mode now asks before any command that moves, copies, creates, renames, edits, starts programs or scripts, or calls .NET file and process APIs.
- Settings and the model's context are written atomically and keep a `.bak` copy, so a crash can't corrupt them.
- Voice errors from Gemini now show the same clear quota and key messages as chat.

**Changed**
- Chat history, remembered facts and reminders now live in `wincompanion.db` (SQLite) instead of separate JSON files.
- Data from 1.x (chat, memory, reminders) is **not imported**. See [[Your data]].
- Unit tests now run in CI.

## 1.0.0

The first release: Gemini or a local model, reminders and timers, windows and media control, screenshots, clipboard helpers, files, notes and memory, web lookup, voice, and animated reminder characters.
