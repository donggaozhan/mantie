[README.md](https://github.com/user-attachments/files/36881427/README.md)
# 小蛮贴 (StickyDesk)

A lightweight, playful sticky-note widget for the Windows desktop. It is a single local HTML file — no install, no account, no server. Notes are saved in your browser's local storage.

## Features

- Create notes with **＋ New note** or `Ctrl + N`; drag them by the top bar and rotate with the corner handle (double-click to straighten)
- Give each note its own look: 7 pastel colors, a face, and a pin or paperclip decoration
- Built-in to-do checklist: press `Enter` to add a line, check items off, remove single lines
- Collapse a note, tidy up the layout, or search across Chinese and English notes
- **Export** / **Import** notes as a JSON backup
- Switch between 中文 / English with the 🌐 button; titles and items keep both languages
- Two-click delete confirmation with a 5-second **Undo**

## How to run

Download `StickyDesk.html` and open it in a borderless Edge app window so it feels like a desktop widget:

```bash
msedge --app="file:///C:/path/to/StickyDesk.html" --window-size=1200,800
```

Double-clicking `StickyDesk.html` also works in any modern browser. To pin it to the desktop, create a Windows shortcut with the command above and use `StickyDesk_RoundPin.ico` as its icon.

## Data & backup

Everything is stored locally in browser `localStorage`. Use **Export** to save a JSON backup and **Import** to restore it on the same or another computer.

## Files

| File | Description |
| --- | --- |
| `StickyDesk.html` | The complete app: HTML, CSS, JavaScript, and inline icons |
| `StickyDesk_RoundPin.ico` | Desktop shortcut icon |
