# CADENȚA

**English** · [Română](README.ro.md)

Version: 2.2.0 · Last updated: 26 December 2026

Live in the browser: [cadenta.chiuta.ro](https://cadenta.chiuta.ro/)

**CADENȚA** is a single-file, offline generator of polyrhythmic melodies in the ratio **1:1 · 1:6 · 1:12**, with optional "beneficial" frequencies (Solfeggio, 432 Hz, OM 136.1 Hz, Schumann, theta, alpha and gamma pulsations). It was designed for **immersive theatre**, and works just as well for meditation, sound baths and relaxation.

One HTML file. No installation, no server, no account, no tracking. Free and trade-free.

## Quick start

1. Download [`index.html`](index.html) (or clone this repository).
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari), on a computer or on a phone.
3. Press **Play**. It keeps working with no internet connection.

The interface language (Romanian or English) follows your browser and can be switched inside the app.

## Three interface levels

Switch between them at any time (keys `1`, `2`, `3`). Your settings are kept when you change level.

| Level | For whom | What you get |
|---|---|---|
| **1 · Simple** | Anyone | Pick one of 11 ready-made atmospheres, then set the intensity, the duration (10 to 90 minutes, or endless) and whether you listen on speakers or headphones. Press Play. Switches for the beneficial frequencies, the brain-wave bed and the whole-show timeline, a gentle 8-second ending, and a one-click WAV download. |
| **2 · Medium** | Curious users, sound designers | Rhythm cycle and 1:N ratios, root frequency, scales and chord progressions, up to 8 layers with their own voice, density, contour and spatial position, brain-wave bed, frequency field, reverb, delay, EQ and compressor, a timeline of scenes, three visualizers, presets, WAV export, share link and code. |
| **3 · Complex** | Directors, composers, technicians | Everything above, plus multi-phone synchronisation, a diagnostics panel, Euclidean rhythms, swing and humanisation per layer, custom scales (ratios, cents, N-EDO), sample rate and bit depth, stems ZIP, MIDI, CSV cue sheet and JSON export. |

## The 1:1 · 1:6 · 1:12 idea

Every piece is built on a **cycle** (12 seconds by default). Three layers play inside it:

- **1:1**: one slow foundation tone per cycle (the "breath" under everything);
- **1:6**: the melody, six events per cycle;
- **1:12**: an arpeggio or pulse, twelve events per cycle.

With the default 12 s cycle that is one event every 12 s, 2 s and 1 s respectively, so the layers re-align exactly at the start of every cycle. The cycle length, the ratios, the number of layers (up to 8) and the roles (foundation, melody, arpeggio, chords, pulse/percussion) are all adjustable. The cycle can also morph slowly into another tempo during a scene.

The melody is generated deterministically from a **seed**: the same seed always gives the same music, on any device. Press `N` for a new one.

## Atmospheres

Eleven presets, each a complete patch (cycle, root, scale, harmony, layers, bed, field, reverb):

*Pragul* (threshold), *Respirația* (breath), *Inima* (heart), *Ascensiunea* (ascent), *Culminarea* (culmination), *Liniștirea* (calming), *Somn profund* (deep sleep, a delta ramp from 8 to 2 Hz over 20 minutes), *Concentrare* (focus, gamma 40 Hz), *Ritual*, *Cosmos* and *Tensiune* (dramatic, Phrygian).

## Sound

- **Voices**: pad, sine, bell, pluck, organ, Tibetan bowl, glass harmonica, FM electric piano, formant choir, heartbeat, breath, tick. All synthesised live with the Web Audio API, with no samples and no downloads.
- **Scales**: about 20 built in, mostly in just intonation (pentatonic, church modes, Hirajoshi, In-sen, Pythagorean, harmonic series, Fibonacci, golden ratio, literal Solfeggio, slendro, whole-tone, chromatic), plus your own as ratios or cents, or any N-EDO.
- **Harmony**: static, I–V, I–IV, I–V–vi–IV and other progressions, or your own, with triads, sevenths, suspended chords (sus2, sus4) and more.
- **Space**: alternating left/right, circular, orbiting or random placement, a convolution reverb generated on the fly, a tempo-synchronised delay.

## Beneficial frequencies

- **Frequency field**: a bed of eleven sine tones (OM 136.1 Hz, the Solfeggio set 174 to 963 Hz, 432 Hz) with a breathing level locked to the cycle.
- **Brain-wave bed**: isochronic (works on speakers), monaural (speakers or headphones) or binaural (headphones only), with presets from 1 to 40 Hz (delta, theta, Schumann 7.83 Hz, alpha, beta, gamma) and, at level 3, any value from 0.5 to 60 Hz. The beat can ramp over time, for example for falling asleep.

> The Solfeggio frequencies, 432 Hz, 136.1 Hz (OM) and the Schumann, theta, alpha and gamma pulsations belong to the wellness and relaxation tradition. **Therapeutic effects are not scientifically proven**, and this app is not a medical device and does not replace medical care. Keep the volume moderate, tell your audience it is a continuous sound experience, and set the brain-wave bed to *None* if it does not suit someone.

## Scenes and shows

The **Scenes** card turns the generator into a timeline: a list of atmospheres with a duration each, played one after the other (optionally in a loop), with a smooth crossfade of tempo and parameters. You can capture the current state as a new scene. Choose a show length and the music ends with a gentle fade-out when it is reached, or press *End gently* for an 8-second fade at any moment.

## Immersive theatre: phones as a sound fleet

At level 3 the **Synchronisation** card lets a whole audience, or a cast of phones hidden in the set, play one piece together, with no server and no network during the show.

1. Set the show up on one phone and press **Copy share code** (or open the share link).
2. On every other phone, **import the code**. All phones now generate the same music from the same seed.
3. Pick a **start time** (clock time, or "in 1 / 5 / 15 min") and turn on synchronised mode. Every phone starts at that second of its own clock, so make sure the clocks are set automatically.
4. Give each phone a **role**: choose which layers it plays (for example only the bass, or only the melody) and force its stereo position (left, right or centre). That way the music is spread across the room.
5. Fine-tune with the per-phone **offset (ms)** and the **clock test** (a click on every second) until the phones line up by ear.
6. Latecomers can **join mid-show**: the phone jumps straight to the right moment.

## Export

- **WAV**, 16 or 24 bit, 22.05 to 48 kHz, up to 90 minutes (the app warns you about memory limits);
- **Stems ZIP**: one WAV per layer plus the bed and the field (up to 5 minutes per track);
- **MIDI** (type 1, microtonality through pitch bend);
- **CSV cue sheet** of the scenes, for the stage manager;
- **JSON** configuration, and a **share code or link** that rebuilds the whole state.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / stop |
| `P` | Pause / resume |
| `F` | Full screen |
| `B` | Black screen (dim the display, the sound keeps playing) |
| `1` `2` `3` | Interface level |
| `N` | New seed (a new melody) |
| `Esc` | Close the accessibility panel |

## Accessibility

An **Aa** panel offers text size, line spacing, high contrast, a dyslexia-friendly text mode and reduced motion (it follows your system setting at first). A zoom bar and keyboard shortcuts are always available, and controls carry ARIA labels. The layout was checked on narrow phone screens (320 to 390 px) at large text sizes.

## Privacy

Everything runs locally in your browser. The app makes **no network requests on its own**, uses no analytics and sets no cookies. The one exception is the “Check for new version” button at the bottom of the page: only when you press it does the app read `app.json` from cadenta.chiuta.ro (that server sees your IP address), compare version numbers and show the answer. Nothing is downloaded or installed, the page is not reloaded and the sound keeps playing. Settings and presets are stored only in your browser's local storage, on your own device. The only links to the outside world are plain links that you have to click: the license, and an optional "Buy Me a Coffee" button that appears after a few minutes of use.

## Technical notes

- Plain HTML, CSS and JavaScript in a single file; the Web Audio API for all sound; no libraries, no build step.
- Live engine with look-ahead scheduling; the same deterministic generator and the same voices are used for live playback and for offline rendering (export).
- Automated checks in headless Chrome cover all three levels, live playback, scene changes, synchronisation and every export format (levels, clipping and silence were measured on all 11 atmospheres). It has not yet been field-tested on a large fleet of real phones, and phone clocks are never perfectly aligned, which is what the per-phone offset and the clock test are for. If you use it in a show, feedback is very welcome.

## License

Licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Alexandru-Ionuț Chiuță (Alexio).

## Support

If CADENȚA is useful to you, you can support its author with a coffee: <https://buymeacoffee.com/echo.of.the.strings>
