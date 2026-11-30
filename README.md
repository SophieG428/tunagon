# Tuneagon

Tuneagon is a modular electronic instrument made of hexagonal tiles called
**petals**. Each petal has six force-sensing keys and an ESP32-C3, and petals
snap onto a central hub (a Daisy Seed) that shows up on a computer as a USB MIDI
device. This repo is the web app that plays it.

**Live app:** https://sophieg428.github.io/tunagon/ (Chrome)

## What the app does

- Shows which petals are connected and lights each key as it's pressed, with
  brightness following pressure.
- Lets you pick an instrument for each petal and any note for each of its six
  keys, either by hand or by filling from a scale preset.
- Plays everything in the browser with a General MIDI SoundFont, so no DAW is
  needed.
- Applies **Ensemble tuning**: small, note-by-note pitch offsets measured from
  recordings of a professional string quartet (see [Research](#research)). A
  switch flips between equal temperament and Ensemble tuning, and a scale slider
  (×0.5–×5) exaggerates the effect so it's easy to hear.
- Shows a live readout of every sounding note's offset and what it's made of
  (part role, step-down, long-note, drift).
- Includes a virtual hub (computer keyboard plays the petals), a MIDI monitor,
  an event-log CSV export and an ET/Ensemble A-B take recorder.

## How it works

The hub polls every petal over I²C about once a millisecond and sends note-on,
note-off and pressure messages over USB MIDI. The app reads them with Web MIDI,
maps each one back to a petal and key, and applies that petal's settings.

MIDI pitch bend is per channel, but every note needs its own tuning offset. So
the app gives each sounding note its own MIDI channel from a pool of 15
(skipping channel 10, drums), sets that channel's pitch bend to the note's
offset, and then plays the note. It's the same approach MPE controllers use.

## Run it locally

```bash
npm install
npm run dev
```

Then open http://localhost:5173 in Chrome. Click **Start audio** first; browsers
won't play sound until you interact with the page. The first load downloads the
SoundFont (~31 MB), and the browser caches it after that.

To build for production:

```bash
npm run build
npm run preview
```

## Code tour

| Path | What's there |
|---|---|
| `src/tuning/engine.ts` | The Ensemble tuning model: per-note offsets from part role, step-down approach, long-note flattening and slow drift |
| `src/tuning/roles.ts` | Assigns each petal a part (top, inner or bass) from its note range |
| `src/engine/voiceEngine.ts` | Note lifecycle, per-note channel allocation, velocity and pressure mapping |
| `src/midi/hubTable.ts` | Maps the hub's (channel, note) messages back to (petal, key) |
| `src/audio/soundEngine.ts` | SoundFont synth setup and pitch-bend handling |
| `src/devhub/` | Virtual hub, MIDI monitor, event log and take recorder |
| `src/ui/` | Petal grid, editor, tuning controls and readout |
| `research/` | The tuning research behind Ensemble mode |

## Research

The [`research/`](research/README.md) folder has the analysis behind Ensemble
mode. In short: a professional quartet's 1st violin sits about 10 cents sharp
and the inner voices about 5 cents flat, notes approached by a step down land
about 3–4 cents sharp, and long held notes drift about 3 cents flat. Earlier
machine-learning models didn't beat plain equal temperament note by note, which
is why the app uses these measured rules instead of a trained model.

## Built with

- [spessasynth_lib](https://github.com/spessasus/spessasynth_lib) for the
  in-browser SoundFont synth
- [GeneralUser GS](https://github.com/mrbumpy409/GeneralUser-GS) 2.0.3 as the
  sound bank (license in `public/soundfonts/`)
- Vite, TypeScript and React
- Claude (Anthropic's AI assistant) helped write much of the app and analysis
  code. I designed and built the instrument and directed the research and the
  app.
