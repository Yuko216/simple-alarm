# Simple Alarm

A tiny, minimal alarm clock that runs in a single HTML file. No build, no dependencies, no tracking.

![preview](preview.png)

## Features

- Live clock with seconds (`HH:MM:SS`) and current date
- One-tap alarm set / cancel via a single time picker
- Beep sound generated with the WebAudio API (no audio files needed)
- Pulsing red animation + blinking message when the alarm fires
- Alarm time persists across reloads via `localStorage`
- Single-file, mobile-friendly, dark theme

## Usage

1. Open `index.html` in any modern browser (Chrome, Edge, Safari, Firefox).
2. Pick a time with the time picker.
3. Click **セット** to arm the alarm. The badge turns red and shows the armed time.
4. When the alarm fires, click **止める** to stop the beeping.

To cancel an armed alarm before it fires, click **解除**.

## File layout

```
simple-alarm/
├── index.html   # The whole app (HTML + CSS + JS)
├── README.md
└── .gitignore
```

## Notes

- The alarm only fires while the page is open. Keep the tab visible (or at least running) for it to ring.
- Some browsers suspend audio until user interaction — clicking **セット** counts, so the first beep should always play.
- Tested on Chrome / Edge.

## License

MIT
