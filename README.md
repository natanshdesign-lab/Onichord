# Onichord

A browser-based interactive chord pad for playing and learning jazz/neo-soul chord progressions.

## Features

- **8 Chord Pads** - Play rich 9th and 7th chords (Dmaj9, Gmaj9, Bm9, Em9, A7, F#m7, Amaj7, C#m7) using mouse or keyboard
- **4 Drum Loops** - Lo-Fi, Boom Bap, Neo Soul, and Minimal patterns at 85 BPM
- **Tutorial Mode** - Guided chord progressions (Jazz ii-V-I, Neo Soul, Pop, Dreamy) with visual beat indicators
- **Real-time Visualizations** - Vibrating strings, piano roll, frequency spectrum, and oscilloscope

## Controls

| Action | Keyboard |
|--------|----------|
| Play chords | A, S, D, F, G, H, J, K |
| Drum loops | 1, 2, 3, 4 |
| Stop drums | 0 |
| Start tutorials | Q, W, E, R |
| Stop tutorial | T |

## Run Locally

Open `index.html` in any modern browser. No build step or server required.

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or just double-click the file
```

## Tech

Built with vanilla HTML, CSS, and JavaScript using the Web Audio API for sound synthesis and Canvas for visualizations.
