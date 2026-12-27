# ACID//WEB 4.0 Studio — Web Audio Loop-DAW

Eine komplett eigenständige, **Zero-Dependency Single-File Loop-DAW** auf Basis der Web Audio API ([index.html](index.html)) — offline-fähig, direkt im Browser lauffähig ohne Build-Step oder externe CDN-Abhängigkeiten.

## Screenshots

### 1. Hauptansicht — Multi-Track-Arrangement, Loop-Pool, Mixer & Spur-FX
![ACID//WEB 4.0 Studio — Hauptansicht mit Uplifting-Trance-Arrangement](screenshots/01-studio-timeline.png)

### 2. Mr338 Loop-Maker — TB-303 Acid Bassline & TR-808 / TR-909 Drum-Synthesizer
![Mr338 Loop-Maker — TR-808/909 & TB-303 Sequencer](screenshots/02-mr338-loop-maker.png)

### 3. Studio Synth & FX Maker — 16-Step Lead / Arpeggiator
![Studio Synth & FX Maker — Lead / Arpeggiator](screenshots/03-synth-lead-arp.png)

### 4. Studio Synth & FX Maker — FX / Riser & Transition Generator
![Studio Synth & FX Maker — FX / Riser Generator](screenshots/04-fx-riser-generator.png)

## Haupt-Features

### Arrangement, Mixing & DSP
- **Multi-Track-Timeline & Loop-Pool**: Paint-, Select- & Split-Werkzeuge, Drag & Drop aus dem Loop-Pool mit Ghost-Preview, `Alt + Drag` Clip-Klonen, Clip-Kontextmenü, Multi-Select, Undo/Redo, Zoom `Fit`, Kompakt-/Normal-Ansicht (`62px` / `90px`) und 1/4-Beat- bis 1-Bar-Snapping.
- **HQ Time-Stretching & Pitch-Shifting**: Automatischer `SLICE`-(Drums), `WSOLA`-(Melodisch) und `1-SHOT`-Modus inkl. ACID-Chunk-Erkennung und Hintergrund-Stretch-Caching.
- **Mixer, Automation & Master-Bus**: Pro Spur 3-Band-EQ, Filter (LPF/BPF/HPF), 4/4-Sidechain-Ducking, Delay-/Reverb-Sends, Mute/Solo, `FX`-Statuspunkt sowie Volumen-, Pan- und Filter-Automationskurven. Live-FFT-Spektrum, Master-VU-Meter und Clip-LED.
- **Echtzeit- & Offline-Export**: Resampling der Loop-Region direkt in den Loop-Pool sowie WAV-Export.

### Integrierte Studio-Generatoren (mit sample-genauem `🔗 Sync DAW`)
- **Mr338 Loop-Maker (TR-808 / TR-909 + TB-303)**:
  - Umschaltbare **TR-808** & **TR-909** Drum-Synthese (`BD`, `SD`, `CH`, `OH`, `CP`, `TM`) mit Level, Tone, Decay, FM, Einzel-Audition, Hi-Hat-Choke, Swing, Distortion, Groove- & Chaos-Randomizern.
  - Vollständiger **TB-303 Acid Synth** (Dual-Cascaded Filter, Saw/Square, Cutoff, Reso, EnvMod, Decay, Accent, Slide, 16-Step-Sequencer mit Swipe-Painting, Skalen-Randomizer & 20-Step-Undo).
  - Nahtloser Pre-Warm-Bounce (`Drums`, `303` oder `Both`) direkt in den Loop-Pool.
- **5-in-1 Studio Synth & FX Maker**:
  - **PAD**: Polyphoner 4-Slot-Akkord-Synthesizer (skaliert sauber auf 1T / 2T / 4T) mit Key/Scale-Lock und Akkord-Presets.
  - **SYNTH STABS**: 4-Slot-Akkordfolge kombiniert mit 16-Step-Rhythmus-Sequencer.
  - **BASS**: Skalen-gebundener 16-Step-Bass-Sequencer (Reese, UKG FM Sub, House Pluck) mit harmonisch sauberem Glide.
  - **LEAD / ARP**: 16-Step-Sequencer + voll steuerbarer Arpeggiator (`Up`, `Down`, `Up/Down`, `Random`, `1/8` & `1/16`, `1–2 Okt`, `GATE`/`ACC`/`SLD`/`OCT`) mit `⇄ 303 Sync`.
  - **FX / RISER**: 5 Transition-Typen (*Noise Up-Riser*, *Downlifter*, *Pitch Siren*, *Sub Impact*, *Laser / Tape*), bei denen alle 16 Voice-/Filter-/LFO-/ADSR-/FX-Regler, das Mini-Keyboard (Pitch-Audition) sowie der Kurven-Canvas inkl. Live-Playhead aktiv greifen (`1-SHOT`-Bounce).
- **ACID Chopper**: Retina-Wellenform-Editor mit Transienten-Slicing, Loop-Preview, HQ-Stretch, Zielspur-Auswahl und nahtlosem Slice-Insert.

### Projekte, Demos & Persistenz
- **Neues leeres Projekt** mit wählbarer Start-BPM (`60–180 BPM`, 8 Spuren).
- **3 lokal synthetisierte Demo-Projekte**:
  - **Acid Electro** (`128 BPM • A Minor`)
  - **Drum & Bass** (`172 BPM • F Minor` — Amen-Break, Reese & Sub, Liquid Pad, Top Shaker, Sweep Riser)
  - **Uplifting Trance** (`138 BPM • A Minor` — Trance Kick/Hats, Rolling Bass, Supersaw Pad, 1/16 Pluck Arp, Club Riser)
- **Auto-Save & Portabilität**: Lokale IndexedDB-Persistenz inkl. Audio-Loops sowie Self-Contained `.acidweb.json` Export/Import (mit Base64-WAV-Loops).

## Starten

Einfach [index.html](index.html) direkt in einem modernen Chromium-/Firefox-Browser öffnen — oder über einen beliebigen lokalen Webserver:

```bash
python -m http.server 8080
```

Anschließend im Browser `http://127.0.0.1:8080/index.html` aufrufen.
