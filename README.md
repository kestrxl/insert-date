# Insert Date

An AutoHotkey v2 date picker that pastes a date into whatever you were typing in. It shows five weeks of weekdays around today, a live preview of the exact text it will paste, and how far away the selected date is. Everything works from the keyboard.

Single file, no libraries, no admin rights, no internet.

## Requirements

- Windows 10 or 11
- [AutoHotkey v2](https://www.autohotkey.com/)

## Use

1. Run `Insert Date.ahk`.
2. Press **Ctrl + Alt + D** to open the picker. It opens at the mouse with today selected (on a weekend, next Monday).
3. Move with the **Arrows** and press **Enter** or **Space** to paste the date. Pressing **Ctrl + Alt + D** again also pastes it.
4. Tap **Alt** to change the format, or **Esc** to close without pasting.

You can also click a date to paste it, or click the preview to change the format.

## The picker

- **Preview** (top): exactly what will be pasted.
- **Distance** (under the preview): "tomorrow", "2 weeks 3 days from now", or past a month "134 weeks 6 days ago (2y 7m 1w 4d)".
- **Grid**: Monday to Friday, two weeks back to two weeks ahead. Today is blue, past dates are grey, and the selection has an amber frame.
- **Arrows** (bottom corners): jump 5 weeks earlier or later. Shift reverses the direction.

## Keys

- **Left / Right** or **Tab / Shift + Tab**: previous or next day. The two arrow buttons are the last stops.
- **Up / Down**: same day a week earlier or later. Down from the last row moves to the arrow buttons.
- **Page Up / Page Down**: 4 weeks earlier or later.
- **Enter** or **Space**: paste the selected date, or on an arrow button, jump 5 weeks. **Shift + Enter** jumps the other way.
- **Alt** (tap): next format. The last format used is remembered until the script is reloaded.
- **Esc**: close.

## Formats

| Format | Example |
| --- | --- |
| `yyyy/MM/dd` | 2026/12/15 |
| `MMMM d, yyyy` | December 15, 2026 |
| `dddd, MMMM d` | Tuesday, December 15 |
| `MMM-d` | Dec-15 |
| `yyyy-MM-dd` | 2026-12-15 |

To change them, edit `DPFormats` near the top of the script. Any [FormatTime](https://www.autohotkey.com/docs/v2/lib/FormatTime.htm) format works.

## Settings

- **Hotkey**: change `^!d` on line 4. To use the picker from your own script, `#Include` this file and call `ShowDatePicker()` from any hotkey.
- The date is pasted through the clipboard, which is restored afterwards.
