# SPEKTR-303

**A browser-based lo-fi sampler and beat-making workstation primarily inspired by the legendary BOSS SP-303.**

SPEKTR-303 brings a hands-on, hardware-inspired sampling workflow to your browser. Record or import sounds, chop samples, build patterns, shape them with effects, mix your pads, and arrange a track — without installing a desktop application.

**Open the app:** https://kolbasniyspray.github.io/spektr303/

> SPEKTR-303 is an independent project inspired by the BOSS SP-303. It is not affiliated with, endorsed by, or an official product of Roland Corporation or BOSS.

## Features

- **Pads and banks:** 4 banks (A–D), with 8 pads each.
- **Sampling:** record from an external input or resample the app's output; choose STANDARD (44.1 kHz), LONG (22 kHz), or LO-FI (11 kHz) quality, and mono or stereo.
- **Sample editing:** waveform view, start/end points, zoom, precise trimming, and sample chopping.
- **Playback controls:** GATE, LOOP, REVERSE, pitch, and TIME MODIFY.
- **Effects:** 23 MFX algorithms, plus FILTER, PITCH, DELAY, VINYL SIM, and ISOLATOR modes.
- **FX routing:** 8 effect buses, dry/bus routing, master processing, and choke groups.
- **Sequencer:** 32 patterns, 8–128 steps, real-time recording, step editing, velocity, probability, micro-timing, and quantization.
- **Mixer:** pad levels, panning, master level, and multi-pad solo.
- **Song mode:** arrange patterns and repetitions; export a song in real time.
- **Export:** MP3 (320 kbps) and WAV.
- **Projects:** save and load projects in `.spektr303.json` format.
- **Visual tools:** WAVE, XY, and SPECTRUM views.

## Getting started

1. Open the web app in a modern browser.
2. Import audio or record a sound using an available input.
3. Assign sounds to pads, then edit their start and end points.
4. Create patterns in GRID mode and shape your sounds with the effects.
5. Arrange patterns in SONG mode and export your track.

For detailed instructions, see the user guides:
- [English user guide](docs/USER_GUIDE_EN.md)
- [Руководство на русском](docs/USER_GUIDE_RU.md)

## Saving and exporting

Use the project save/load controls to store a session as a `.spektr303.json` file. Audio exports are available in MP3 and WAV formats. Song export is performed in real time and supports arrangements up to 5 minutes.

Project files include imported and recorded samples, sample markers, playback settings, levels, TIME MODIFY settings, patterns, effects, tempo, and master volume. Temporary states such as HOLD, EXT SOURCE, and an active recording are not saved.

## Keyboard and MIDI

On desktop, keys `1`–`8` can trigger the eight pads. MIDI input notes `36`–`43` are mapped to pads 1–8.

## Using SPEKTR-303 on Android

Open the app in Chrome. You can use the browser's **Add to Home screen** option for quick access. SPEKTR-303 is currently distributed as a web application; this repository does not provide a separate Android APK.

## Documentation

- [User Guide — English](docs/USER_GUIDE_EN.md)
- [Руководство пользователя — русский](docs/USER_GUIDE_RU.md)
- [Changelog](CHANGELOG.md)
- [Copyright and usage terms](COPYRIGHT.md)

## Русская версия

**SPEKTR-303 — браузерный lo-fi сэмплер и рабочая станция для создания битов, в первую очередь вдохновлённая легендарным BOSS SP-303.**

Приложение переносит характерный аппаратный подход к работе с сэмплами прямо в браузер: записывайте и импортируйте звуки, нарезайте их, создавайте паттерны, обрабатывайте эффекты, сводите пэды и собирайте композиции.

**Открыть приложение:** https://kolbasniyspray.github.io/spektr303/

### Возможности

- 4 банка (A–D) по 8 пэдов — всего 32 пэда.
- Запись внешнего сигнала и ресэмплинг; режимы качества STANDARD (44,1 кГц), LONG (22 кГц), LO-FI (11 кГц), MONO/STEREO.
- Импорт аудио, библиотека файлов и редактор сэмплов с waveform, START/END, масштабированием и CHOP.
- Режимы GATE, LOOP, REVERSE, изменение высоты тона и TIME MODIFY.
- 23 алгоритма MFX, а также FILTER, PITCH, DELAY, VINYL SIM и ISOLATOR.
- 8 FX-шин, маршрутизация DRY/BUS, мастер-обработка и choke-группы.
- GRID: 32 паттерна длиной 8–128 шагов, запись в реальном времени, VELOCITY, PROB, MICRO и квантование.
- MIXER: громкость, панорама, мастер-уровень и одновременное солирование нескольких пэдов.
- SONG: сборка композиции из паттернов и экспорт в реальном времени.
- Экспорт MP3 320 kbps и WAV.
- Сохранение и загрузка проектов `.spektr303.json`.
- Визуализация WAVE, XY и SPECTRUM.

### Начало работы

1. Откройте веб-приложение в современном браузере.
2. Импортируйте аудио или запишите звук с доступного входа.
3. Назначьте звуки пэдам и отредактируйте границы START/END.
4. Создайте паттерны во вкладке GRID и обработайте звуки эффектами.
5. Соберите композицию в SONG и экспортируйте результат.

Подробности — в [руководстве на русском](docs/USER_GUIDE_RU.md).

### Android

Откройте приложение в Chrome. При желании добавьте его на главный экран через функцию браузера «Добавить на главный экран». Сейчас SPEKTR-303 распространяется как веб-приложение; отдельный APK в этом репозитории не предоставляется.

## License and rights

SPEKTR-303 is an independent project. All rights are reserved unless explicitly stated otherwise. See [COPYRIGHT.md](COPYRIGHT.md) for usage terms.
