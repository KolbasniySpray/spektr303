# SPEKTR-303 — User Guide

## 1. Overview

SPEKTR-303 is a browser-based sampler and beat-making workstation primarily inspired by the BOSS SP-303. It combines sample playback and editing, effects, pattern sequencing, mixing, and song arrangement.

Open the app: https://kolbasniyspray.github.io/spektr303/

## 2. Banks and pads

The sampler has four banks (A–D), each containing eight pads. That gives you 32 pad slots for sounds. Select a bank and trigger its pads to play the assigned samples.

On desktop, keyboard keys `1`–`8` trigger pads 1–8. MIDI input notes 36–43 are also mapped to pads 1–8.

## 3. Loading and recording samples

You can import audio files through the sample library or record audio from an available external input. RESAMPLE records the output of the application.

Recording quality options:
- **STANDARD:** 44.1 kHz
- **LONG:** 22 kHz
- **LO-FI:** 11 kHz

Mono and stereo recording modes are available. A 31-second limit can be enabled; without that limit, a sample can be up to 5 minutes, subject to browser and device resources.

## 4. Editing samples

Open a pad's sample editor to inspect its waveform and adjust the START and END points. Use zoom and precise adjustment to set the playback region. CHOP lets you divide a sample into slices and assign them to pads.

Playback modes and controls include:
- **GATE** and **LOOP**
- **REVERSE**
- **Pitch**
- **TIME MODIFY**

## 5. Effects and routing

SPEKTR-303 includes 23 MFX algorithms and separate FILTER, PITCH, DELAY, VINYL SIM, and ISOLATOR modes.

The routing system provides eight FX buses. Pads can be routed dry or to a bus, and the mixer includes master processing and choke options. Use the routing controls to decide which sounds are processed together.

## 6. GRID — pattern sequencer

GRID provides 32 patterns. Pattern length can be set from 8 to 128 steps.

Available workflow and controls include:
- Step programming and real-time recording
- VELOCITY, PROBABILITY, and MICRO timing
- Quantization: OFF, 1/8, 1/16, or 1/32
- Pattern length adjustment

## 7. MIXER

Use the mixer to adjust pad levels, panning, and master volume. Multi-SOLO lets you solo more than one pad at a time.

## 8. SONG — arrangement

Build a song by arranging patterns and their repetitions. Song export is rendered in real time and supports arrangements up to 5 minutes.

## 9. Saving projects

Save and load sessions using the `.spektr303.json` project format.

Project files include imported and recorded audio, sample markers, playback settings, pad levels, TIME MODIFY settings, patterns, effects, tempo, and master volume.

The following temporary states are not saved: HOLD, EXT SOURCE, and an active recording.

## 10. Exporting audio

The app supports:
- **MP3:** 320 kbps
- **WAV**

Song export is performed in real time. Keep the app open while the export is being rendered.

## 11. Android and browser use

SPEKTR-303 runs in a modern browser. On Android, open it in Chrome and optionally use **Add to Home screen**. The project is distributed as a web app; a standalone Android APK is not currently provided.

Some file and folder selection options depend on browser and operating-system support.

## 12. Tips

- Allow microphone or audio-input access when recording from an external source.
- For reliable audio performance, close unnecessary browser tabs and applications.
- Save your project regularly, especially before changing devices or clearing browser data.
- Export a WAV copy when you want an uncompressed audio file.
