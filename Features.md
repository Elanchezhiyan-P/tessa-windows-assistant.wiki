# Features

Phrases in *italics* are examples; she understands plain language. Anything that changes something on your PC asks first: see [[Safety and privacy]].

## Ask about your PC, or have her do things
*"How much free space is on each drive?"*, *"which program is using the most memory?"*, *"what's my IP address?"*
She writes a PowerShell command, runs it and explains the real result. Read-only commands run on their own; anything that changes something shows an
approval card (**Allow / Deny**). For tasks no built-in tool covers (installing an app with winget, checking a service, network queries) she falls back to PowerShell.

## Reminders (work without AI)
*"Remind me in 10 minutes to stretch"*, *"at 5pm call mom"*, *"tomorrow at 9"*, *"on Friday at 14:30"*.
Reminders are understood by Tessa herself, so they work offline, survive restarts and cost no API calls. When one is due, your chosen character walks or flies onto
the screen with **Done** and **Snooze** buttons (it stays out of the way during full-screen apps). Ask *"what reminders do I have?"* or *"cancel reminder 2"*.

**Repeating:** *"every day at 9am to stretch"*, *"every weekday at 8:30am for standup"*, *"every Monday at 10"*, *"every 2 hours to drink water"*.
**Timers:** *"set a timer for 25 minutes"*, *"10 minute timer for pasta"*.

## Daily briefing
Say ***"briefing"*** for today's reminders, the weather and headlines for the news topics you choose. No AI model is involved, so it works with a local model too.

Set it up in *Settings, You and her, Daily briefing*: your city (empty means your approximate location), news topics separated by commas (for example `technology, cricket`),
and *Show my briefing when I start my day* to get it automatically the first time she starts each day. Headlines come from a web search, not a curated feed.

## Quick capture and to-dos
Press **Ctrl+Alt+N**, type a note and press Enter: it is saved to `Documents\WinCompanion\notes.md` without opening the chat. Start with `todo:` to save a task (`- [ ]`).
You can also say *"note: buy milk"* or *"add a to-do: call the bank"*, and ask *"show my notes"*.

## Routines
A routine is a named sequence of actions you teach her once, for example:

> *"Make a routine called morning: open Outlook, snap Teams to the left, set the volume to 30%, and run it when I say good morning."*

Then just say **"good morning"** (or *"run my morning routine"*). Every step goes through the same approval and logging as if you had typed it,
so a routine can never do something that would normally need your OK without asking. Manage them with *"list my routines"* and *"delete the morning routine"*.
A routine can't contain another routine. Creating one by chat needs a capable model; small local models may struggle.

## Focus mode and pomodoro
*"Pomodoro"* (4 rounds of 25 minutes with 5-minute breaks), *"focus for 45 minutes"*, *"start focus mode"*. The reminder character announces each break and the end.
While you work, other reminders are held until the work period ends and she keeps quiet. *"Stop focus"* ends it.
Break reminders are saved, so they still fire after a restart; the muting and holding only apply to the run that started the session.

## Clipboard history (optional)
Turn on *Settings, Safety, Remember the last 100 things I copy*, then ask *"what was that link I copied this morning?"*.
It is **off by default**, kept only on your PC, and skips copies that password managers mark as private. If a Gemini model searches it, you are asked before the matches are shared.
Say *"clear my clipboard history"* (or use the button) to erase it.

## Chat history, search and export
Your whole chat history is kept in a local database. The window shows the newest messages and a **Show older messages** button loads more.
Ask *"what did I ask about the invoice last week?"* and she searches it. Say ***"export this chat"*** to save it as a Markdown file in `Documents\WinCompanion\exports`.

## Windows and media control
Snap windows left or right, minimise, maximise, focus or close them; change the volume, play or pause media, switch dark mode, adjust brightness, put the PC to sleep or restart it
(power actions always ask first). *"Open Notepad"* opens apps by name.

## Screenshots and screen help
*"Take a screenshot and save it to my Desktop"* saves an image to a folder you choose. *"What's on my screen?"* lets the AI look at it, but only after you approve sending it.
After a screen question she offers one-click follow-ups: **Copy the text on screen** (read by Windows' own text recognition, so it never leaves your PC),
**Explain this error** and **Summarize this**.

## Clipboard helpers
Summarise, translate, fix the grammar of, shorten, or make more polite whatever you just copied.

## Files and folders
Find, read, move and rename files, create folders, tidy up Downloads, and send things to the Recycle Bin. Nothing is ever deleted permanently.

## Web lookup and weather
For current or unknown facts she can search the web (DuckDuckGo) and answer from the top results. Only the search words leave your PC, and she treats what comes back as
information, never as instructions. *"What's the weather in Chennai?"* uses wttr.in.

## Memory
Tell her a lasting fact (*"my project folder is D:\Work"*) and she remembers it for next time. *"What do you remember about me?"* lists them and *"forget the project folder"* removes one.
She never saves facts that came from your screen, clipboard or documents.

## Voice
Talk with push-to-talk (**Ctrl+Alt+V**) or the hands-free wake phrase, and she can read replies aloud with a Windows voice (the speaker icon mutes it).

- **With Gemini selected** (default) each phrase is recorded and Gemini turns it into text, which copes with accents far better than Windows. The recording is sent to Google and not saved. Turn this off in *Settings, You and her* to use Windows' own recognition.
- Choose your **microphone** and **speech language** (for example `en-IN`) in Settings.
- The mic is used only while the wake word is on or while you are talking.

## Reminder characters
Pick who delivers reminders: real-footage animals, cartoon animals, pixel-art animals, or three original superheroes (Captain Comet, Mecha Spark, Midnight Fox), or *None*.
**Preview** shows one. Add your own by dropping a folder with `pet.json` and `sheet.png` into `%AppData%\WinCompanion\pets\`.
