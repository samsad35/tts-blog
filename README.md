# Where Does the Noise Go?

An interactive article on what flow-matching text-to-speech decoders (Matcha-TTS, F5-TTS, CosyVoice 2) decide,
and what they leave to chance, measured in bits with their exact likelihood.

Open `index.html` in a browser through a local server (the page loads `data.json`):

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

or publish it with GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).

Code to reproduce the measurements on your own recordings (best temperature τ*, likelihood of real speech,
uncertainty maps): https://github.com/samsad35/tts-noise

Samir Sadok, independent researcher.
