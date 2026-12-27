# STUDIO X PRO — browser DAW

## Run it
Open `index.html` in a modern browser for a local preview. For microphone recording and installable PWA behavior, publish it over HTTPS.

## Publish from iPhone/iPad (no computer required)
A simple route is GitHub Pages:
1. Sign in or create an account at GitHub.
2. Create a new public repository named `studio-x-pro`.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` from this ZIP.
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL it gives you.

You can do those steps in Safari. GitHub's interface changes occasionally, but the repository Pages settings are the publishing control.

## Features in this first web build
- Responsive dark DAW workspace.
- Arrangement with addable audio/instrument tracks and editable track names.
- Track inspector with volume and pan controls.
- 16-step synthesized drum sequencer and metronome.
- Basic browser synth piano roll.
- Mixer with channel levels, mute and solo controls.
- Import audio, play media, record microphone takes (HTTPS + permission required).
- Local browser project save and JSON project export.
- PWA manifest and service worker for install/offline shell support.

## Current limitations — important
This is a real browser application prototype, not a complete commercial DAW yet:
- Mixer controls are currently interface/session controls; they do not yet implement independent audio routing or plugin inserts.
- The drum machine generates basic synthesized sounds; it does not yet load a full sample library.
- Imported/recorded media is kept in the active browser session; the JSON project backup does not embed the audio files.
- The piano roll plays simple oscillator tones; no full sampler/synth instrument or MIDI file export yet.
- No cloud accounts, collaboration, paid subscriptions, or server-side project storage are connected yet.
- Safari/iOS background audio, microphone permission, and PWA behavior have platform-specific restrictions.

Next engineering stages: real per-track Web Audio graph and gain/pan routing; persistent IndexedDB audio assets; waveform editing; AU-like effect rack (EQ, compressor, reverb, delay); MIDI instrument engine; cloud project storage and account system; billing for Pro.
