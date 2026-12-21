# Ambient Music Generator

Browser-based ambient MIDI generator and player. Choose duration, tempo, key,
style, mood, variation and instrumentation; the app composes layered parts,
previews them with the General MIDI soundfont, and downloads a `.mid` file.

## Features

- **10 styles** — ambient, cinematic, lo-fi, classical, jazz, electronic, folk,
  minimal, drone and synthwave. Each style supplies its own progressions, chord
  extensions, swing, arpeggio/bass patterns, pad articulation, drum groove and
  reverb character.
- **4 moods** — peaceful, dreamy, nostalgic and mysterious alter the mode,
  melodic material and harmonic color.
- **Full General MIDI instrument catalog** — 128 melodic programs grouped by
  family plus a drum kit. Up to 15 melodic instruments can be layered at once
  (MIDI channel limit); the generator assigns roles automatically:
  keys, pads, bass, plucked arpeggios, bells, lead melody, texture,
  melodic percussion and drums.
- **Chordal writing** — pads and comping state full voiced chords; downbeat
  arpeggio hits, bell accents, held textures and sustained counterlines sound
  chord tones instead of single notes. Bass and melody stay single-note.
- **Variation control** — humanizes timing and velocity, adds ornaments,
  phrase fills, dropouts and octave doublings.
- **Stretch control** — lengthens sustained melodic notes (up to twice their
  length) for a smoother, more flowing texture; drum and percussion attacks
  stay short.
- **Optional rhythm** — off by default for slow, beatless background music;
  the toggle layers a style-appropriate drum groove and a rhythmic middle
  passage on top of the selected instruments.
- **Random stops** — optionally rests a sustained pad, texture or bass for a
  bar at a time, always on a bar line, to open small gaps in the texture.
- **Arrangement** — every piece is built from an intro, two verses and an
  outro. The intro holds the home harmony and layers parts in; verse one is
  the main statement; verse two lifts an octave (where the style suits it) and
  adds fills; the outro resolves the harmony to the tonic and fades. Section
  markers are written into the MIDI file. Completely empty bars at the start
  of the piece are trimmed.
- **Live preview** — piano roll, realtime playback, progress and volume.
- **Shareable links** — the configuration and seed live in the URL. Copy the
  share link from the result, and opening it restores the settings and
  regenerates the same piece automatically.
- **MIDI and MP3 download** — the generated piece can be saved as `.mid` or
  rendered offline to a 192 kbps `.mp3`, including a 2 s reverb tail.

## Development

```sh
npm install
npm run dev      # start Vite
npm run build    # type-check and build
npm run preview  # serve the production build
npm run lint
```

Playback uses `spessasynth_lib` with `GeneralUserGS.sf3`; the worklet processor,
soundfont and MP3 encoder wasm are synced into `public/` by
`scripts/sync-spessasynth.mjs`.

MP3 export renders the piece offline with `OfflineAudioContext` and encodes it
with `wasm-media-encoders`. Rendering keeps the whole stereo PCM buffer in
memory (~353 KB per second), so a 10-minute piece needs about 212 MB; mobile
browsers may not handle the longest exports.
