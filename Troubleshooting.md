# Troubleshooting

## Voice

**Speech isn't turned into the right words.**
With Gemini selected she records each phrase and has Gemini turn it into text, which handles accents much better than Windows.
Keep *Settings, You and her, Use Gemini to understand my voice* on, and set the language box (for example `en-IN`).

**"I can barely hear the microphone."**
Raise the input level in Windows Settings, System, Sound, Input, and pick the right microphone in Tessa's *Settings, You and her, Microphone*.

**"I didn't hear anything."**
Check that the correct microphone is selected, and in Windows Settings, Privacy & security, Microphone, that *Let desktop apps access your microphone* is on.

**With a local model, or with the Gemini voice switch off.**
She uses Windows' own recognition. Turn on *Online speech recognition* in Privacy & security, Speech, and install your speech language under Time & language.
Push-to-talk (Ctrl+Alt+V) is more reliable than the wake phrase.

**The wake word ("Hey Tessa") is unreliable.**
It uses a small built-in recogniser and is English only. Use push-to-talk if it keeps missing.

Details of each attempt are in `%AppData%\WinCompanion\speech.log`.

## Shortcuts

**Nothing happens on Ctrl+Alt+Space, V or N.** Another program may own the shortcut. Tessa shows a message when she can't register one; use the tray icon instead.

## Models

**"Can't reach the local model server."** Start Ollama or LM Studio, then press **Detect** in Settings.

**The local model is slow or ignores tools.** Use a model that supports tool calling and has enough memory. 3B models work but are limited. Tessa sends small models only the tools that look relevant to your request.

**"You've used today's free Gemini quota."** It resets daily. Try tomorrow, or switch to a local model.

**"Slow down: the free tier only allows a few requests per minute."** Wait the time shown and try again.

**"Gemini rejected the API key."** Open Settings and paste a new key.

## Features

**The briefing has no weather or headlines.** She couldn't reach wttr.in or DuckDuckGo (offline, or the service is busy). The reminders part still works. Try again later.

**"Clipboard history is off."** Turn it on in *Settings, Safety*. It only records copies made after you turn it on.

**"I couldn't find any text on the screen."** Windows text recognition needs a language installed (Settings, Time & language, Language & region). Try the *active window* rather than the whole screen.

**A routine step asks for approval every time.** That is by design: routines never skip the approval a step would normally need.

**Reminders were missing after upgrading to 2.0.** Data from 1.x is not imported: see [[Your data]].

## When something breaks

- Errors are written to `%AppData%\WinCompanion\crash.log`; the tray menu opens the data folder. Remove anything private before sharing it.
- To start completely fresh, exit Tessa and delete `%AppData%\WinCompanion`.
- Report a problem: <https://github.com/Elanchezhiyan-P/tessa-windows-assistant/issues> (include your Windows version, what you did and what happened).
