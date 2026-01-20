# Claude Code Context

## Project Overview

Onichord is a browser-based interactive music application for playing and learning chord progressions. It's a self-contained single-file web app with no dependencies or build process.

## Architecture

### Single File Structure (`index.html`)

```
index.html
├── <style>        - All CSS (lines 7-92)
├── <body>         - HTML structure (lines 94-165)
└── <script>       - All JavaScript (lines 167-707)
```

### JavaScript Organization

1. **Canvas Contexts** (169-172) - Four canvas elements for visualizations
2. **Audio State** (175-182) - Web Audio API context, analyser, active sounds
3. **Constants** (185-222) - BPM, colors, note frequencies, chord definitions, drum patterns, tutorials
4. **Audio Functions** (225-407) - `initAudio()`, `playChord()`, `stopChord()`, drum sounds, loop control
5. **Tutorial System** (409-495) - Beat tracking, count-in, progression display
6. **Drawing Functions** (498-671) - Canvas rendering for strings, piano roll, spectrum, oscilloscope
7. **Event Listeners** (674-704) - Mouse and keyboard handlers

### Key Data Structures

- `CHORDS` - Maps chord names to arrays of frequencies
- `DRUM_PATTERNS` - 16-step patterns as arrays of [kick, snare, hihat, perc]
- `TUTORIALS` - Chord progressions with associated keyboard keys
- `activeChordSounds` - Currently playing oscillator nodes
- `noteHistory` - Recent notes for piano roll visualization

## Code Style Preferences

### JavaScript
- Vanilla JS only, no frameworks or libraries
- ES6+ features: `const`/`let`, arrow functions, template literals, destructuring
- Compact style for related operations (chaining, single-line conditionals)
- Descriptive names for main functions, short names for loop variables
- Audio nodes created inline and connected in chain

### CSS
- CSS custom properties not used (inline color values)
- Flexbox and Grid for layout
- Color palette: `#ff5722` (orange), `#00bfa5` (teal), `#ffeb3b` (yellow), `#7c4dff` (purple), `#1a1a1a` (dark)
- Font: Space Grotesk
- Soft shadows, rounded corners (12-16px border-radius)
- Button press effects with `box-shadow` and `transform`

### General
- Keep everything in single file unless it becomes unmanageable
- Prioritize real-time performance for audio and animations
- No comments unless logic is non-obvious
- Functional over object-oriented style

## Audio Implementation Notes

- Uses Web Audio API with `OscillatorNode` and `BiquadFilterNode`
- Chords use dual detuned sawtooth oscillators through lowpass filter
- Drums are synthesized (not samples): sine wave kick, noise snare/hihat, triangle perc
- All audio routed through `AnalyserNode` for visualizations
- 85 BPM, 16th note step time for drum sequencer

## Future Development Ideas

- Add more chord voicings
- MIDI input support
- Record and export loops
- Mobile touch optimization
- Additional drum patterns
- Tempo control
