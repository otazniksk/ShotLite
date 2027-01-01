# ShotLite

**English** · [Slovak](README.sk.md) · [Website](https://otazniksk.github.io/ShotLite/)

A lightweight tool for screenshots and screen recording on Windows. It was created as a replacement for the no longer supported **Lightshot 5.5.0.7**. It works the same way (PrtScr → select an area → draw → copy/save), but **without telemetry and without uploading to prntscr.com**. On top of that it records the screen to MP4 or GIF.

<p align="center">
  <img src="docs/overview.gif" alt="ShotLite in action: select an area, add an arrow, highlight a sentence, black out a name, add a note and copy" width="800">
</p>

## Download

- **Installer (recommended):** [ShotLite-install.exe](https://github.com/otazniksk/ShotLite/releases/latest/download/ShotLite-install.exe). Installs for the current user, no administrator rights needed.
- **Portable:** [ShotLite-portable.zip](https://github.com/otazniksk/ShotLite/releases/latest/download/ShotLite-portable.zip). Unzip and run `ShotLite.exe`.
- All versions and release notes: [Releases](https://github.com/otazniksk/ShotLite/releases).

Windows 10/11 x64. The .NET runtime is included. Screen recording needs Windows 10 version 2004 or newer.

The installed app offers new versions in the tray menu. One click downloads the update (the menu shows the progress), a second click on Restart and update installs it and starts the new version. Or it all happens automatically if you turn that on in the settings. Every update is checked against a digital signature before it runs. The portable version links to the download instead.

## In action

Hide private data in three styles (hold the Black out button to pick one), and add text in the size you need (hold T).

<p align="center">
  <img src="docs/black-out.gif" alt="Black out, frosted glass and pixelate hide a password, an API key and a card number" width="400">
  <img src="docs/text.gif" alt="Text: hold T to pick the size, click and type" width="400">
</p>

## Controls

| Action | Control |
|---|---|
| Select an area | `PrtScr`, or left-click the tray icon |
| Save the full screen (to the folder) | `Shift+PrtScr` |
| Copy the full screen | `Ctrl+PrtScr` |
| Record the screen to MP4 or GIF, stop it the same way (Windows 10 2004+) | `Ctrl+Shift+PrtScr`, then press Record whole monitor, or select an area and press `Enter`; or the red button in the overlay (`Ctrl+R`). Hold the button for format and cursor |
| Aspect ratio of the selection (screenshots and recordings) | `V`, or the ratio button; hold it to choose. Ratios and the default are in the settings |
| Whole monitor under the cursor | `Ctrl+A` in the overlay |
| Move / resize the selection | drag inside the selection / drag the handles |
| Tools | `P` pencil, `L` line, `A` arrow, `R` rectangle, `B` black out, `M` highlighter, `T` text |
| Black-out style (black / frosted glass / pixelate) | hold or right-click the Black out icon; the choice is remembered |
| Line width / text size | mouse wheel (with the Text tool it changes the text size) |
| Text size | hold or right-click the Text icon (10–64 px); the choice is remembered |
| Straight line at 45° / square | hold `Shift` while drawing |
| Undo | `Ctrl+Z` |
| Copy | `Ctrl+C`, `Enter`, or click outside the selection |
| Copy the text in the selection (OCR) | `Ctrl+Shift+C`, or the OCR button |
| New selection | drag outside the selection (while nothing is drawn) |
| Save | `Ctrl+S` |
| Print | `Ctrl+P` |
| Upload (if configured) | `Ctrl+U` |
| Cancel | `Esc` or right-click |

Text: click inside the selection with the Text tool, type, confirm with `Enter` (`Shift+Enter` = new line, `Esc` = cancel).

`PrtScr` opens the Windows screen capture instead? Windows 11 uses the key for itself by default. ShotLite then asks whether to turn off the Windows setting *Use the Print screen key to open screen capture* (no administrator rights needed); until then the tray menu offers it in red. The setting is in Settings → Accessibility → Keyboard if you want it back.

## Screen recording

- A selected area or one whole monitor, without sound.
- MP4 (H.264, 30 fps) or GIF (15 fps, up to 800 px wide and 60 seconds long).
- Choose the format and whether to record the cursor by holding the red button; the default format is also in the settings.
- Recordings go to `Videos\ShotLite`, and the folder opens when you stop. Both can be changed in the settings, separately from screenshots.
- The frame and the bar with the time and stop button stay out of the recording.

## Aspect ratios

A selection can be locked to an aspect ratio, for screenshots and recordings alike. The presets are 9:16, 4:3 and 16:9. You can change the list and pick a default in the settings. **Full size** in the same menu selects the whole monitor the selection is on (or `Ctrl+A` for the monitor under the cursor).

## Text recognition (OCR)

The OCR button copies the text in the selection to the clipboard as plain text, one line per row. It uses the recognition built into Windows, so it works offline and nothing leaves your PC.

- It reads the languages installed in Windows (Settings → Time & language → Language & region). Without any, ShotLite tells you what to add.
- Works best on ordinary printed text: web pages, documents, error messages. Decorative fonts and logos are not recognized, and tables come out line by line.
- Black-outs are applied first, so hidden text is never copied.

## Languages

UI texts are in `languages\<code>.json` next to `ShotLite.exe`; the code is the ISO language and country name (e.g. `en-US`, `de-DE`, `sk-SK`). Included: English, Czech, Dutch, French, German, Hungarian, Italian, Polish, Portuguese (Brazil), Slovak, Spanish, Ukrainian, Chinese (Simplified), Japanese and Korean.

The settings offer every file found in the folder. On first start the language follows Windows (exact match first, then the same language, otherwise English). English is also embedded in the exe, so a missing key or file never breaks the UI.

To add a language: copy `en-US.json`, e.g. as `ro-RO.json`, translate the values and set `_language` (the name shown in the list). Do not change the keys. Translations other than English and Slovak were machine-assisted; corrections from native speakers are welcome.

## Support

ShotLite is free. If it helps you, you can buy me a coffee ☕

[![Buy me a coffee via PayPal](https://img.shields.io/badge/Buy%20me%20a%20coffee-PayPal-0070BA?logo=paypal&logoColor=white)](https://paypal.me/otaznik)

## License

ShotLite is open source under the [MIT License](LICENSE).

## Testers

Thank you for testing ShotLite ❤️

[Arduinak](https://github.com/Arduinak), [Spacesov](https://github.com/Spacesov)
