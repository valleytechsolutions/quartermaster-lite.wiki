## Find the point where startup stops

| Symptom | First check |
| --- | --- |
| The HackberryPi panel is blank before the desktop | Power down and try the original card. Confirm the module has no eMMC and the boot slot worked before the test. A working original card isolates the issue to the preview boot path. |
| The image boots to a desktop without Lite | Run `quartermaster-lite --display sdl` from the desktop terminal. Check for `~/.config/quartermaster-lite-no-autostart`. An empty marker suppresses launch at login. |
| A desktop installation reports “command not found” | Start `"$HOME/quartermaster-lite-p1/start-lite"`. The per-user install intentionally leaves the system command directory unchanged. |
| The download fails the checksum | Do not extract or flash it. Check the filename against [SHA256SUMS.txt](https://github.com/valleytechsolutions/quartermaster-lite/releases/download/v0.1.0-cm5-preview.1/SHA256SUMS.txt). The ZIP, compressed disk and uncompressed disk each have a different hash. |
| The installer reports “File exists” | The guide protects an earlier preview folder. If the launcher is already present, use it. Otherwise rename that folder in your file manager, keep your data and restart the download step. |
| `No module named quartermaster` | The automatic GitHub source archive lacks the core. Use the release's **UI source ZIP** or a [recursive checkout](https://github.com/valleytechsolutions/quartermaster-lite/wiki/Development). |
| `Cannot open the screen or the keyboard` | Run from a local desktop terminal under your regular account. Exit any other copy. Confirm that the display works in another desktop application. |
| The uConsole footer is cut off | The window needs 720 usable pixels vertically. Auto-hide the desktop panel and hide the window border if supported. Use **Esc** to return. Keep your board's display settings. |
| A battery value is absent | Compare with the desktop power indicator. The HackberryPi fallback expects a specific gauge. A missing value on another board needs hardware verification. |
| The app reports no newer release | Preview 1 is a prerelease. Check the [releases page](https://github.com/valleytechsolutions/quartermaster-lite/releases) directly. |

## Recover without losing data

**Desktop app** — Close Lite and keep `~/quartermaster-lite-p1` until you have backed up the `profile` and `data` folders. Moving this entire preview folder out of the way allows a clean installation. Keep those files private.

**HackberryPi image** — Save your work, shut down fully, remove the preview card and restore your original media. Preserve the preview card if it contains data you need.

## Report a reproducible problem

[Open an issue](https://github.com/valleytechsolutions/quartermaster-lite/issues) with board and module, storage type, OS version, preview version, startup method, input device, expected behavior and what happened. Share only the relevant error line. Remove usernames, addresses, locations, account data, device identifiers and private files before posting.
