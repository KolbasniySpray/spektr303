# СПЕКТР-303 User Guide

СПЕКТР-303 is a browser-based sampler. This guide describes features present in the current app.

**Launch:** https://kolbasniyspray.github.io/spektr303/

## 1. Getting started

1. Open the app in a modern browser.
2. Tap a control or pad once to allow the browser to start audio.
3. Select a bank (**A, B, C or D**) and one of its eight pads.
4. Load audio through **SOUND → SAMPLE**, the audio import control, or the **FILES** library.

On desktop, keyboard keys **1–8** trigger the pads.

## 2. Loading and recording audio

Open the **SAMPLE** tab.

Three recording quality modes are available:
- **STANDARD 44.1** — 44.1 kHz.
- **LONG 22** — 22 kHz.
- **LO-FI 11** — 11 kHz.

You can choose MONO/STEREO and the destination pad.

### Recording sources

- **EXT IN** records from an external audio input. The browser may ask for microphone permission.
- **RESAMPLE** records audio played by the pads and pattern, including effects.

**AUTO START** starts recording when an input signal is detected.

An optional **31-second memory limit** can be enabled. With the limit disabled, a single sound can be up to five minutes; longer files are trimmed.

## 3. File library

The **FILES** tab lets you select multiple audio files or a folder, audition files and load them into the selected pad.

1. Choose files or a folder.
2. Tap a file in the list to audition it.
3. Select the destination pad.
4. Tap **LOAD TO PAD**.

On Android Chrome, selecting an entire folder may not be available. In that case, use **SELECT FILES** and choose multiple files. The app reads selected files while it is open; it does not copy the original files into a separate storage location.

## 4. Sample editor

The **EDITOR** tab displays the waveform of the selected sample.

- Select the **START** or **END** marker.
- Drag the marker along the waveform.
- Zoom in or out.
- Fine-adjust the selected marker in 1 ms or 10 ms increments.
- Use **FULL WAVE** to view the entire sample or **SELECTION** to focus on the selected region.

The editor also provides trimming and operations for the selected region.

### CHOP

In **CHOP**, tap the waveform to add a slice marker. Drag markers to adjust slice boundaries, then assign slices to pads. Auto-assign fills empty pads only; the original sample remains in place.

## 5. Playback and pitch

Each pad supports:
- **GATE** — playback follows the held pad/note.
- **LOOP** — loops the selected region.
- **REVERSE** — plays the sample backwards.

Pitch and duration can be controlled independently:
- **KEEP LENGTH** changes pitch while preserving duration.
- **TAPE-LIKE** links pitch and duration, like changing tape or record speed.

**TIME MODIFY** changes playback tempo independently of pitch. Modes: OFF, PTN and BPM.

## 6. Effects and routing

The app includes 23 MFX algorithms plus separate FILTER, PITCH, DELAY, VINYL SIM and ISOLATOR processing modes. There are eight FX buses and a separate master output.

In **ROUTING**, the selected pad can:
- send audio directly (**DRY**) or to one or more **BUS 1–8** buses;
- use a **CHOKE A–D** group;
- configure CUT ITSELF.

Advanced routing lets you assign FX buses to an entire bank. Routing changes apply to loaded pads and currently playing notes.

## 7. GRID — patterns

The sequencer provides **32 patterns**. Pattern length can be set from 8 to 128 steps.

Grid modes:
- **STEP** — add or remove hits;
- **VELOCITY** — edit hit velocity;
- **PROB** — edit trigger probability;
- **MICRO** — adjust micro-timing.

Quantization options are OFF, 1/8, 1/16 and 1/32. The grid can be zoomed and patterns can be copied.

Press **REC** to record pad hits in real time. A one-bar count-in runs before recording. You can also edit the grid manually.

### MIDI and keyboard

The GRID section includes a MIDI IN switch. MIDI notes **36–43** map to pads **1–8**. MIDI support depends on the browser and connected device. On desktop, keyboard keys **1–8** also trigger pads.

## 8. MIXER

The mixer displays the tracks of the selected bank. Adjust channel level and pan, as well as the **MASTER OUTPUT** level.

**SOLO** supports multiple selected pads: selected tracks continue playing together while the others are temporarily muted.

## 9. SONG — arranging a composition

A song is a sequence of steps. Each step contains a pattern and a repeat count.

1. Create patterns in GRID.
2. In SONG, select a pattern and its repeat count.
3. Press **ADD STEP**.
4. Add more steps to build the arrangement.
5. Use PLAY SONG and LOOP to audition it.

Song export is rendered in real time with effects and effect tails. The maximum export duration is five minutes.

## 10. Export

Sample and song export formats:
- **MP3 · 320 kbps** — default;
- **WAV** — uncompressed audio.

## 11. Projects: save and load

Open the **PROJECT** tab.

- Enter a project name.
- Press **SAVE TO FILE** to create a `.spektr303.json` file.
- To continue working, choose **OPEN PROJECT** and select the saved file.
- **SHARE / CLOUD** uses the system share sheet when supported by the browser and device.

Project files include recorded and imported audio, START/END markers, GATE/LOOP/REVERSE, levels, TIME MODIFY, patterns, effect settings, tempo, volume and recording settings.

HOLD, EXT SOURCE and an active recording are not saved. Stop recording and save the project before closing the app.

## 12. Oscilloscope and analyzer

The **OSCILLOSCOPE** tab has three modes:
- **WAVE** — waveform display;
- **XY** — XY/Lissajous display;
- **SPECTRUM** — frequency analysis.

The **STOP** button freezes the display. Sweep, gain and persistence controls adjust the visualization.

## 13. Android tips

- Use an up-to-date version of Chrome.
- In the file library, select multiple files if folder selection is unavailable.
- Save your project before closing or reloading the browser tab.
- Keep backup copies of `.spektr303.json` files in cloud storage or on another device.
- If audio does not start, tap a pad or PLAY control to activate the browser audio context.

## 14. Current limitations

- The app runs in a browser and requires Web Audio API support.
- MIDI and folder selection availability depends on the browser and operating system.
- HOLD, EXT SOURCE and an active recording are not included in project files.
- Song export is rendered in real time and is limited to five minutes.

When reporting a bug, include your device model, browser and the steps that reproduce the problem.
