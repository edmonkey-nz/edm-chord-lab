# EDM Chord Lab

A browser chord trainer for any MIDI keyboard or synth. Pick a minor key and an EDM-style progression, and the page lights up each chord's voicing on an on-screen keyboard sized to match yours. Play it, and it moves on when you get it right.

**Live:** https://edmonkey-nz.github.io/edm-chord-lab/

## Features

- Seven progressions: Festival anthem, Trance build, Future bass, Deep house stabs, Dark techno, Outrun and Sus house, in any minor key
- Voice-led voicings: each chord moves as little as possible from the one before, with an optional left-hand bass root
- Re-press mode (on by default): every chord must be freshly struck, so keys held over from the last chord don't count. Turn it off to play legato
- Counts a chord in any octave or inversion. With the bass root on, the lowest key must be the root and the keys above it must make the full chord. The 5th can be optional on 7th and 9th chords (it shows as a hollow dot)
- A live chord namer for whatever you're holding
- A palette of every chord in the key, as triads or 7ths
- Previews through a built-in supersaw, or sent to a hardware synth over MIDI channel 1
- Keyboard sizes 25, 27, 32 (F–C), 37, 49 and 61; the drawing follows octave shifts
- No keyboard handy? Click keys to latch them, or use A W S E D F T G Y H U J K on your computer keyboard

## Use

Open the live page in Chrome or Edge (Firefox needs a MIDI add-on, and Safari has no Web MIDI). Plug the keyboard in, then allow "MIDI devices" when the browser asks. If you plug it in after the page loads, refresh.

Web MIDI doesn't work when the page is embedded in another site's frame. Open it at its own address, or open `index.html` locally.

On Linux, if `aconnect -l` lists the keyboard but the browser doesn't, and you're using Snap Chromium, run `sudo snap connect chromium:alsa`.

## Files

Everything is in `index.html`: no build step and no dependencies apart from Google Fonts.
