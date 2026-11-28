# Ahordian Guitar Practice App

Ahordian is a browser-based guitar practice app for exploring music theory, practising on a fretboard, and working with audio. It supports both Western note names and Bengali Sargam.

## Features

### Circle of Fifths and scales

- Explore key relationships with an interactive Circle of Fifths.
- Try Western modes, pentatonic scales, and selected Indian ragas.
- Practise identifying notes with the ear-training quiz.

### Fretboard practice

- View notes and scale degrees on the fretboard.
- Explore chord shapes and CAGED positions.
- Choose whether to display note names or scale degrees.

### Practice and audio tools

- Use the metronome, backing tracks, and drum patterns while practising.
- Play tabs and follow the notes on the fretboard.
- Record guitar and review detected notes.
- Analyze MP3 or WAV files and explore the resulting harmonic timeline.
- Follow lessons and track progress saved in the browser.

## Audio and samples

The app includes microphone-based note detection and audio-file analysis. Guitar and drum samples are included in the repository, so there is no separate download step. If a sample cannot be loaded, the app can use synthesized sound instead. See [`app/static/audio/LICENSES.md`](app/static/audio/LICENSES.md) for sample credits and license terms.

## Run locally

You need Python and a web browser. Create a virtual environment and install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS or Linux, activate the environment with `source .venv/bin/activate`.

Start the app:

```sh
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000> in your browser. Allow microphone access if you want to use live note detection.

## Tests

The browser test suites use Playwright and system Chrome. See [`tests/README.md`](tests/README.md) for setup, commands, and details about each suite. The suites expect the app to run on port `8123`.

## Project files

- `app/` contains the FastAPI app, audio engine, and browser interface.
- `app/static/audio/` contains the guitar and drum samples.
- `tests/` contains the browser test suites.
- [`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md) describes implementation status and verification results.

**Live demo:** [ahordian-noise2notes.onrender.com](https://ahordian-noise2notes.onrender.com/)
