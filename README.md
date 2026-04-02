# Automated Music Generation (Emotion → Music)

This project is an **emotion-aware music generator** with a Streamlit UI. It can take:

- an **uploaded image** (or live camera photo) and detect facial emotion, or
- a **manual emotion selection**

…then generates a short music piece based on the detected/selected mood and chosen genre/instruments.

## Core of the project (what actually drives the result)

### 1) `app.py` (Streamlit UI + orchestration)
`app.py` is the entry point. It:

- Collects user input (image/camera/manual emotion)
- Maps emotion → valence/arousal (VA)
- Lets users choose genre + one or more instruments and per-instrument volume
- Calls the composition backend and plays the resulting WAV

### 2) `emotion_engine.py` (Emotion recognition)
Uses **EmoNet** (pretrained) to infer:

- **expression label** (e.g., Happy, Sad, Angry, Neutral)
- **valence** and **arousal** scores

The weights are expected at `emonet/pretrained/emonet_8.pth` (or `emonet_5.pth`).

### 3) `composition_engine.py` (Main audio generation engine)
This is the **actual audio generator used by the app**.

- It discovers available instruments from `music_dataset_sample/<Genre>/<Instrument>/*.{wav,mp3}`
- For each chosen instrument, it ranks audio clips by fast features (energy + zero-crossing density)
- It selects clips whose features best match the target emotion profile and concatenates/crossfades them
- It overlays all selected instrument tracks into a single master track and normalizes the final mix

### 4) `music_engine.py` + `audio_engine.py` (MIDI path, mostly auxiliary in the current UI)
These modules support a **Transformer (EMOPIA)** MIDI generation flow and a sample-based synthesis path:

- `music_engine.py`: generates MIDI tokens conditioned on VA quadrant (emotion tag)
- `audio_engine.py`: synthesizes audio from MIDI by placing short sample clips

In the current `app.py`, `MusicEngine` is mainly used for **displaying the VA→quadrant mapping**; the produced audio you hear comes from `CompositionEngine.compose(...)`.

## Running locally

### Install

```bash
pip install -r requirements.txt
```

If `pydub` cannot find ffmpeg, install ffmpeg and ensure it’s on PATH.

### Start the app

```bash
streamlit run app.py
```

## Notes on files and GitHub

- Large files (datasets, pretrained weights, generated audio) are intentionally excluded via `.gitignore`.
- A small runnable sample dataset under `music_dataset_sample/` is allowed so the demo can work.

