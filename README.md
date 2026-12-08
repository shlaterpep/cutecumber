# Cutecumber Board

A tiny soundboard. Tap a starburst, hear a sound.

## Add a sound
1. Put the mp3 next to `index.html` (name them `002.mp3`, `003.mp3`, ...).
2. Add its filename to the `SOUNDS` list near the bottom of `index.html`.

Buttons are numbered automatically.

## Convert a screen recording to mp3
```
ffmpeg -i recording.mov -vn -c:a libmp3lame -q:a 2 002.mp3
```

## Run it
Open `index.html` in a browser, or enable GitHub Pages (Settings > Pages > deploy from `main`, root) to get a shareable link.
