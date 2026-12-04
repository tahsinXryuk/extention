# Voice Changer Pro - Web App

A complete, standalone web application for real-time voice transformation, audio effects, and text-to-speech, built with the Web Audio API.

## Features

### Sources
- **Microphone** — real-time mic input with permission handling
- **Audio File** — drag & drop or browse for MP3, WAV, OGG, FLAC, M4A, WebM; with play/pause/stop, seek bar, and volume control
- **Text-to-Speech** — speak text with voice selection and effect variants (Robot, Echo, Pitch Up, Pitch Down)

### Effect presets
- None (Clean)
- 🤖 Robot Voice (ring modulation + distortion)
- 🐿️ Chipmunk (pitch up)
- 🎭 Deep Voice (pitch down + formant shift)
- 👽 Alien (ring modulation + echo + reverb)
- 📻 Vintage Radio (lowpass + distortion)
- ☎️ Telephone (lowpass + highpass)
- 🌊 Underwater (lowpass + echo)
- 📢 Megaphone (lowpass + distortion)
- 👻 Ghost (pitch + echo + reverb)
- 🎤 Announcer (pitch down + reverb)
- 🎸 Distortion

Plus a **Custom** mode with sliders: Pitch Shift (semitones), Formant Shift (x), Echo Delay/Feedback, Reverb Mix, Distortion, Ring Mod (Hz), Lowpass, Highpass.

A **Global Intensity** slider scales the effect strength.

### Visualization
- Real-time audio frequency bar + waveform visualizer (canvas)

### Effect chain visualization
Live-updating diagram showing which effect nodes are active: Input → Pitch → Formant → Ring Mod → Distortion → Filter → Echo → Reverb → Output

### Recording & Export
- Record the processed audio (MediaRecorder → WebM/Opus), then download as WAV (manual WAV encoder)

### Toasts & keyboard shortcuts
- `Space` toggles processing, `R` starts recording, `Escape` stops processing

## Running
Open `index.html` directly in a browser (needs `microphone` permission in Chrome; use a secure context like `http://localhost` for mic).

Or serve with any static server:
```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Files
- `index.html` — complete app (HTML, CSS, JS)
- `manifest.json` — PWA manifest (for install as a web app)

## Notes
- Pitch shifting and formant shifting use simplified ScriptProcessor implementations. For production-grade results, replace with AudioWorklet modules (`pitch-shifter.js`, `formant-shifter.js`).
- File playback pause is simplified (BufferSource cannot be paused; pause stops and restarts from beginning).
