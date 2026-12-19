# EDM Chord Lab: constraints for Claude Code

- Single self-contained `index.html`, served by GitHub Pages from `main` at the repo root. No build step, no frameworks, no extra files at runtime.
- Never block, and stay diagnosable. MIDI is optional: with no Web MIDI, no permission, or no devices, the page still works with clicks and QWERTY, and the status line says why.
- Hot-plug: rebind inputs and outputs on `statechange`. Keep the chosen output id in storage even while that device is unplugged.
- Echo guard: an incoming note-on within 60 ms of the page sending that same note is an echo, and is ignored along with its note-off. Never drop a user's note-off (that caused stuck notes). Panic sends note-offs plus CC123.
- Re-press mode (`strict`, default on): only notes struck since the last accepted chord count. Held-over notes show grey, and the readout lists them under "lift and re-press".
- Matching works on pitch classes in any octave or inversion. With Bass root on, the lowest counted key must be the root and the keys above it must cover the chord (a plain triad without a separate bass doesn't count). The optional 5th applies only to chords with 4 or more notes that contain a perfect 5th, and draws as a hollow dot.
- Not tied to any specific keyboard: the size selector sets the drawn range; voicings use a window of at most 27 notes, starting near C3.
- localStorage key `edmchordlab`: keep existing fields compatible.
- NZ/British spelling in UI text.
