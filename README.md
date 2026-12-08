# СПЕКТР-303

**Браузерный сэмплер и музыкальный инструмент, вдохновлённый классическими аппаратными сэмплерами.**

СПЕКТР-303 объединяет запись и загрузку звука, редактирование сэмплов, нарезку, эффекты, паттерн-секвенсор, микшер, маршрутизацию и сборку песни в одном веб-приложении.

**[▶ Открыть СПЕКТР-303](https://kolbasniyspray.github.io/spektr303/)**

> Независимый проект. СПЕКТР-303 не является продуктом Roland Corporation или BOSS и не связан с этими компаниями.

## Возможности

- **Сэмплирование:** запись с внешнего входа и Resample — запись звука пэдов и паттернов вместе с эффектами.
- **Банки и пэды:** четыре банка A–D, по восемь пэдов в каждом.
- **Редактирование:** волновая форма, START/END, масштабирование и точная настройка маркеров.
- **CHOP:** ручная нарезка сэмпла и назначение фрагментов на пэды.
- **Воспроизведение:** GATE, LOOP, REVERSE, настройки высоты тона и TIME MODIFY.
- **Эффекты:** 23 алгоритма MFX, а также отдельные режимы обработки FILTER, PITCH, DELAY, VINYL SIM и ISOLATOR.
- **Маршрутизация:** восемь FX-шин, мастер-выход, отправка сигнала с пэдов на несколько шин и группы CHOKE.
- **Секвенсор:** 32 паттерна, переменная длина, запись в реальном времени и редактирование сетки.
- **Микшер:** уровни каналов, панорама, мастер-громкость и множественный SOLO.
- **Song Mode:** последовательность паттернов с повторами и экспортом композиции.
- **Анализ звука:** осциллограф, XY и спектр.
- **Проекты:** сохранение и загрузка файлов `.spektr303.json` со звуками и настройками.
- **Экспорт:** MP3 320 kbps или WAV.

## Быстрый запуск

1. Откройте [веб-приложение](https://kolbasniyspray.github.io/spektr303/) в современном браузере.
2. Выберите банк и пэд.
3. Откройте **SOUND → SAMPLE** или раздел **ФАЙЛЫ**, чтобы загрузить звук. Для записи с внешнего входа разрешите браузеру доступ к микрофону/аудиовходу.
4. Нажмите пэд для прослушивания. В **РЕДАКТОРЕ** настройте START/END или используйте CHOP.
5. Создайте ритм в **GRID**, настройте каналы в **MIXER** и FX-маршрутизацию в **ROUTING**.
6. Сохраните работу в разделе **ПРОЕКТ**.

Подробные инструкции: [руководство на русском](docs/USER_GUIDE_RU.md) · [English user guide](docs/USER_GUIDE_EN.md).

## Android и компьютер

СПЕКТР-303 распространяется как веб-приложение — отдельный APK сейчас не предоставляется.

- **Android:** откройте ссылку в Chrome. Для быстрого доступа можно добавить страницу на главный экран. В Android Chrome для библиотеки звуков удобнее выбирать сразу несколько файлов: выбор целой папки может быть недоступен.
- **Компьютер:** используйте актуальную версию Chrome или Edge. Доступны клавиши **1–8** для игры на пэдах; выбор папки в библиотеке поддерживается Chrome/Edge.
- **Аудио:** браузер должен поддерживать Web Audio API. Для начала воспроизведения иногда требуется первое нажатие по интерфейсу — это ограничение браузерной политики запуска аудио.

## Сохранение и экспорт

Файл проекта `.spektr303.json` включает импортированные и записанные звуки, точки START/END, параметры GATE/LOOP/REVERSE, уровни, TIME MODIFY, паттерны, настройки эффектов, темп, громкость и параметры записи.

Не сохраняются: состояние HOLD, EXT SOURCE и запись, которая выполняется в данный момент. Храните резервные копии файлов проектов отдельно.

Экспорт сэмпла и песни доступен в MP3 320 kbps или WAV. Экспорт песни выполняется в реальном времени; максимальная длительность — до пяти минут.

## Документация

- [Руководство пользователя — русский](docs/USER_GUIDE_RU.md)
- [User guide — English](docs/USER_GUIDE_EN.md)
- [История изменений](CHANGELOG.md)
- [Авторские права и сторонние компоненты](COPYRIGHT.md)
- [Как сообщить об ошибке](.github/ISSUE_TEMPLATE/bug_report.yml)
- [Как предложить функцию](.github/ISSUE_TEMPLATE/feature_request.yml)

## Сообщить об ошибке или предложить идею

Перед созданием обращения укажите устройство и браузер, что вы делали, что ожидали увидеть и что произошло фактически, а также шаги для повторения проблемы.

Не прикладывайте личные аудиозаписи или другие приватные данные без необходимости.

## Лицензия и использование

Исходный код СПЕКТР-303 распространяется с сохранением авторских прав автора. **По умолчанию все права на оригинальный код защищены; разрешение на копирование, изменение, публикацию и коммерческое использование не предоставляется.** Для получения разрешения свяжитесь с автором через профиль GitHub.

Отдельные сторонние компоненты могут распространяться по собственным лицензиям. См. [COPYRIGHT.md](COPYRIGHT.md). Отсутствие файла `LICENSE` означает, что репозиторий не предоставляет стандартных open-source прав на повторное использование.

---

# СПЕКТР-303 (English)

**A browser-based sampler and music-making instrument inspired by classic hardware samplers.**

СПЕКТР-303 brings sampling, audio editing, chopping, effects, pattern sequencing, mixing, routing and song arrangement into one web app.

**[▶ Launch СПЕКТР-303](https://kolbasniyspray.github.io/spektr303/)**

## Highlights

- Audio recording from an external input and internal resampling with effects.
- Four sample banks (A–D), with eight pads per bank.
- Waveform editor with START/END markers, zoom and fine adjustment.
- Manual sample chopping and pad assignment.
- GATE, LOOP, REVERSE, pitch and TIME MODIFY controls.
- 23 MFX algorithms, plus separate FILTER, PITCH, DELAY, VINYL SIM and ISOLATOR processing modes.
- Eight FX buses, master output, pad routing and CHOKE groups.
- 32 patterns, variable pattern length, real-time recording and grid editing.
- Mixer with channel levels, pan, master volume and multi-selection SOLO.
- Song Mode for arranging patterns and exporting a full composition.
- Waveform, XY and spectrum analysis views.
- Project save/load using `.spektr303.json` files.
- MP3 320 kbps and WAV export.

## Getting started

1. Open the [web app](https://kolbasniyspray.github.io/spektr303/) in a modern browser.
2. Select a bank and a pad.
3. Open **SOUND → SAMPLE** or **FILES** to load audio. Allow microphone/audio-input access when recording from an external source.
4. Audition the pad, then edit START/END or use CHOP.
5. Build a beat in **GRID**, balance channels in **MIXER**, and configure FX sends in **ROUTING**.
6. Save your work from the **PROJECT** section.

See the [English user guide](docs/USER_GUIDE_EN.md) or the [Russian guide](docs/USER_GUIDE_RU.md).

## Android and desktop

СПЕКТР-303 is currently distributed as a web app; no standalone Android APK is provided.

- **Android:** open the app in Chrome. You can add it to your home screen. On Android, selecting multiple audio files is usually more reliable than selecting an entire folder.
- **Desktop:** use a current version of Chrome or Edge. Keyboard keys **1–8** trigger the pads. Folder selection in the file library is supported in Chrome/Edge.
- **Audio:** the browser must support the Web Audio API. A user interaction may be required before audio playback starts.

## Projects and export

Project files use the `.spektr303.json` extension and include imported/recorded audio, sample markers, playback settings, TIME MODIFY, patterns, effect settings, tempo, volume and recording settings.

HOLD state, EXT SOURCE state and an active recording are not saved. Keep backups of important projects.

Sample and song export are available as MP3 320 kbps or WAV. Song export is rendered in real time and is limited to five minutes.

## Copyright and permissions

The original СПЕКТР-303 code is **all rights reserved**. No permission to copy, modify, redistribute or use the original code commercially is granted by default. Contact the author through the GitHub profile to request permission.

Third-party components may have separate license terms. See [COPYRIGHT.md](COPYRIGHT.md). The absence of a `LICENSE` file means this repository does not grant standard open-source reuse permissions.

---

Independent project. СПЕКТР-303 is not affiliated with or endorsed by Roland Corporation or BOSS.
