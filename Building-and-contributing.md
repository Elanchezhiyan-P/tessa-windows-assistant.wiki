# Building and contributing

Contributions are welcome: bug reports, fixes, new tools, characters, documentation and translations. For anything bigger than a small fix, open an issue first so we can agree on the approach.
The full rules and code of conduct are in [CONTRIBUTING.md](https://github.com/Elanchezhiyan-P/tessa-windows-assistant/blob/main/CONTRIBUTING.md).

## Ground rules

- **Safety first.** Anything that deletes, overwrites, installs, sends data off the PC or changes system settings must ask the user first (a tool declares this with its confirmation flag), and needs a test.
- **Privacy.** No telemetry. Anything that sends content to a cloud model goes through `ToolContext.AllowCloudAsync`.
- **No copyrighted characters.** Characters must be your own work, public domain / CC0, or licensed for redistribution under MIT; record the source in `Assets/Pets/CREDITS.md`.

## Build and run

You need Windows 10 or 11 and the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```
dotnet build
dotnet run
```

Start-up options for testing: `--show` (open the chat), `--settings`, `--flyout` (open the tray menu), `--pet <id>` (preview a character).
Set `WINCOMPANION_DEBUG_LLM=1` to log every request to and reply from the model in `%AppData%\WinCompanion\llm-debug.log`.

To make an installer: `build\build-release.ps1` publishes a self-contained build and runs Inno Setup 6 (`-Version` sets the number; it defaults to the current release). `build\sign.ps1` signs it.

## Tests

| Test | What it covers | How to run |
|---|---|---|
| **Unit tests** (`tests\UnitTests`, xUnit) | The PowerShell safety rules, atomic file writes, the chat, memory, reminder, routine and clipboard stores (on a temporary database), the focus, briefing and export logic, the reminder parser | `dotnet test tests\UnitTests\UnitTests.csproj`. They run in CI on every push and pull request |
| **ToolSuite.ps1** | Every tool through the real window, using a scripted fake model (`tests\fake_llm.py`) | `powershell -File tests\ToolSuite.ps1` (needs Python 3) |
| **UiSuite.ps1** | Every tray-menu item and Settings control | `powershell -File tests\UiSuite.ps1` |

The two PowerShell suites drive the real app, so run them on a PC you aren't using. They back up and restore your data folder and read the chat from the database with `tests\read_transcript.py`.
Add a unit test when you add logic, and a suite case when you add a tool or a setting.

## Where things are

| Folder | Contents |
|---|---|
| `Services/` | The AI clients (Gemini, local OpenAI-compatible), the database and its stores (chat, memory, reminders, routines, clipboard), focus and briefing services, voice, settings, logging |
| `Tools/` | Everything the assistant can do. One class per area; add a tool by adding a `DelegateTool`. `ToolExecutor` runs a tool with approval and logging; `ToolSelector` picks which tools a small local model is shown |
| `UI/`, `*.xaml` | Windows and styles. `MainWindow.Features.cs` holds the routine, focus, briefing and export wiring |
| `Assets/Pets/` | Characters (a sprite sheet and `pet.json` each) |
| `Tools/*.py` | Scripts that generate characters (`video_to_pet.py` cuts them out of video; needs Python 3 with Pillow and `rembg`) |
| `tests/` | Unit tests and the PowerShell suites |
| `installer/`, `build/` | Inno Setup script, release build and signing scripts |

## Adding a tool

1. Add a `DelegateTool` in the right class under `Tools/` (name, description, argument schema, whether it needs approval, the code).
2. Register its class in `BuiltInTools.All`.
3. If small local models should see it for certain phrases, add a rule to `ToolSelector`.
4. Add tests, and a line in [[Features]].

## Adding a character

Run `Tools/video_to_pet.py` on a short clip of an animal (instructions at the top of the script), or draw one and add a `pet.json`.
Check it with `dotnet run -- --pet <id>`.

## Sending a pull request

1. Fork, branch, make your change, and build with no warnings (CI uses `-warnaserror`).
2. Run the unit tests (and the suites if you touched tools or UI).
3. Describe what you changed, why, and what you tested. Screenshots help for UI changes.
4. By submitting a pull request you agree your contribution is licensed under the project's MIT licence.

## Releasing (maintainers)

1. Bump the version in `WinCompanion.csproj`, `app.manifest`, `installer\WinCompanion.iss` and `build\build-release.ps1`, and the README banner.
2. Merge to `main`, run `build\build-release.ps1`, and tag `vX.Y.Z`.
3. Attach `installer\Output\WinCompanion-Setup-X.Y.Z.exe` to a GitHub release and add the notes to [[Release notes]].
