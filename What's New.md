# What's New

## V2.16 Beta

- D-pad Up now increases and Down decreases rotary values (large steps).
- Compressor rebuilt: it now pushes drums and makes everything heavier with
  automatic makeup gain, and each preset (drums, pads, lead, keys, arp, bass)
  shapes its own EQ. Drum samples with FX switched off in the drum mixer are
  now always compressed.
- Cleaner reverb and shimmer on all effect channels (no more crackle).
- PokeFM Attack/Decay/Sustain/Release now turn clockwise (0-100%) like
  Brightness, and Sustain no longer crackles.
- PokeFM now starts with Piano 1 from `rom1a.syx`; INIT Voice is removed. If
  that bank is missing, the first available voice is used. With no SysEx voices,
  PokeFM stays silent and reports that patches are missing.
- Piano roll: notes longer than 16 steps can be dragged across pages (the page
  follows) and sound as one note.
- Piano-roll audition starts on button press, and note velocity now controls
  PokeSynth bass volume as well as FM, granular and MIDI notes.
- Piano roll: hold B + D-pad Up/Down to set velocity in 5% steps; the velocity
  percentage is shown at the bottom and is copied with page/pattern copy-paste.
- Piano roll remembers the last note length and velocity until it is closed.
- Crashes are logged to a single file: `error logs/crash-log.txt` (device, OS,
  time and reason only).
- Granular: new flow mode Fixed Pitch (random flow that keeps your pitch,
  position and smartbeat).
- Granular Fixed Pitch: Wow/Flutter and Tracking remain user-controlled, and
  granular shimmer now has a stronger, octave-shifted reverb tail.
- Granular: rhythm presets replaced by a random button (X) for the chosen
  slice count (4, 8, 16, 32, 64).
- Granular and drumkits: press B on the sample/kit row for a list. Hold X in
  the sample list to preview. Hold B + left/right still switches directly.
- The drumkit list always includes Basic Synth Kit, including when it is the
  current startup kit. Granular reverb and shimmer returns are raised so they
  remain audible with the engine's quieter grain output.
- Drum presets: Dust Circuit and Glass Pulse are now Analog Boom and Digital
  Punch; added Studio Dry and Crystal Lab (bright, experimental).

## V2.15 Beta

- Added fullscreen KNULLI output with SDL logical-resolution scaling for the
  Anbernic RG40XXV and TrimUI Brick.
- Added the `make trimui` KNULLI ARM64 build target; it shares the Anbernic
  runtime build and checks the GLIBC compatibility limit.
- Added automatic mono/stereo built-in microphone recording when exposed by
  ALSA, without monitoring; USB input hotplug notifications remain available.
- Added CR-78 and Lo-Fi drum sample kits.
- Added quick SysEx voice browsing in the PokeFM menu with hold-B + left/right.
- Included all 13 factory SysEx banks in the package and made a missing bank
  library visible in the patch browser.
- Restored the bundled demo when project slot 1 is missing, without replacing
  an existing project.
- Restored fallback rotary knob rendering and replaced square beat shading
  with rounded shading on sequencer steps across all themes.

## V2.10

- Bundled the updated PANTA-DEMOLOOP V2 project and its factory backup.
- Replaced the bundled granular samples with the four current Anbernic samples.

## V2.08

- Added Options with MIDI/USB, theme, about and persistent A/B mirroring.
- Added drum swing and accented steps, and PokeSynth Noise.
- Replaced the PokeFM pitch envelope controls with eight sound-shaping macros.
- Replaced Random Smart with Random + Smartbeat and refined beat-aware grain sizes.
- Random + Smartbeat favours varied short and medium grid-aligned grains, with
  occasional long grains and dotted rhythms; rhythm presets
  adapt to each slice count, with four patterns and up to 64 steps.
- Made drum accents more audible while keeping normal steps at normal velocity.
- Added 50/150 ms grain-size adjustment and safer sample selection.
- Bundled PANTA DEMO-LOOP V2 without overwriting existing project saves.

- Added sidechain intensity selection and a drum-only British compressor mode.
- Improved compressor sensitivity and optical-style response, added a Bass
  preset, punchier Drums compression and subtle LA-2A-inspired saturation.
- Added piano-roll page copy/paste and manual page selection; full-pattern
  paste now includes the copied length.
- Corrected Performance Mode controls and pattern-progress lamps.
- Limited the track list to six visible tracks; drum FX controls remain in the mixer.
- Prevented an accidental B press from cycling drumkits.

## V2.06

- Added the audio-reactive Mirror EQ and reordered the seven screensavers.
- Reworked the oscilloscope as a frameless, aged curved CRT display.
- Cassette and reel-to-reel mechanisms gradually start and coast to a stop.

## V2.04

- Moved the header wordmark slightly closer to the page title.
