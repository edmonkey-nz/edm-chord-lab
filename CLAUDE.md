# EDM Chord Lab: constraints for Claude Code

- Single self-contained `index.html`, served by GitHub Pages from `main` at the repo root. No build step, no frameworks, no extra files at runtime.
- Never block, and stay diagnosable. MIDI is optional: with no Web MIDI, no permission, or no devices, the page still works with clicks and QWERTY, and the status line says why.
- Hot-plug: rebind inputs and outputs on `statechange`. Keep the chosen output id in storage even while that device is unplugged.
- Notes the page sends out are tracked in `sent` and ignored if they come back on an input (synths that echo MIDI). Panic sends note-offs plus CC123.
- Matching works on pitch classes in any octave or inversion. The optional 5th applies only to chords with 4 or more notes that contain a perfect 5th.
- Not tied to any specific keyboard: the size selector sets the drawn range; voicings use a window of at most 27 notes, starting near C3.
- localStorage key `edmchordlab`: keep existing fields compatible.
- NZ/British spelling in UI text.
