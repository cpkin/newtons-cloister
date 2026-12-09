# Newton’s Cloister manual

Newton’s Cloister is an echo and reverb effect that models an outdoor brick corridor, inspired by Newton's echo cloister at Trinity College, Cambridge. You choose which walls are there and how far away the end wall is; the plugin works out every echo from the geometry.

Version 1: VST3 for macOS 12 or later (Apple silicon and Intel), tested in Ableton Live 12.

## Install

1. Copy `NewtonsCloister.vst3` into `~/Library/Audio/Plug-Ins/VST3/` (in Finder: Go > Go to Folder, then paste that path).
2. Open Terminal and run this, so macOS will load a plugin that is not signed by a registered developer:

   ```bash
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/NewtonsCloister.vst3
   ```

3. Open Ableton Live. If it does not list Newton’s Cloister, open Settings > Plug-Ins, make sure "Use VST3 Plug-in System Folders" is on, and click Rescan.

The plugin is not notarised by Apple, which is why step 2 is needed. On your own Mac where it was built, step 2 is not needed.

## Quick start

1. Put Newton’s Cloister on an audio track.
2. Choose a preset. It opens on **Newton's Ear**, the cloister's own echo.
3. Click **Clap** in the Audition row under the corridor drawing to hear the corridor without playing anything.
4. Set **Mix** to taste.

## The corridor

The drawing shows the corridor and the walls you have chosen. The source and the listener stand together, and pulses run along the paths each echo takes.

| Control | What it does |
| --- | --- |
| End wall | Closed gives the main slapback echo. Open removes it. |
| Distance | How far away the end wall is, as echo time, metres or feet. Editing one updates the others. |
| Tempo sync | Sets the distance from a note value at Ableton's tempo, and follows tempo changes. |
| Back wall | The wall just behind the listener. Closed makes the echo repeat back and forth. |
| Left wall, Right wall | Closed, Columns (piers with openings) or Open. |
| Ceiling | Closed adds a brick ceiling 4 m up. |
| Listener position | Moves the listener across and along the corridor. Reset position puts it back. |
| Mix | How much of the corridor you hear, from dry to fully wet. |
| Power button | Bypasses the effect smoothly. Ableton can automate it. |

## Analysis drawer

Click **Analysis** in the title bar to open the drawer to the right. It holds:

| Setting or view | What it does |
| --- | --- |
| Distance loss | **Normalised** keeps long echoes audible by holding them at the level of a 20 m echo. **Physical** lets them fade as they would in real air. |
| Output mode | **Stereo** (two microphones 0.5 m apart), **Binaural** (a simple head, for headphones) or **Mono**. |
| Diffuse tail | **Auto** (recommended) adds the scattered reverb tail only when the corridor is fully enclosed (both side walls and the ceiling Closed). Without it, a closed brick tube rings so evenly that the separate echoes blur. **On** always adds it; **Off** never does. Presets use Auto. |
| Room modes, Wet impulse response, Metrics | Views of what the corridor is doing. "What these numbers mean" at the bottom explains each figure. |
| Undo and Redo | Step through your last 10 changes in the plugin. The History list sits at the bottom of the drawer. |

## Test sounds

The sounds in the Audition row under the drawing (Clap, Snare, Woodblock, Click and your own file) play through the corridor and come out with the track's audio, so you can record or bounce them. **Repeat** plays the chosen sound every 1 to 20 seconds. **Test sound level**, in the Wet impulse response section of the drawer, sets how loud they are.

### Playing them from MIDI

Click **?** in the title bar to see these steps in the plugin.

1. Create a MIDI track.
2. Set its **MIDI To** to the track the plugin is on, and the box below that to **Newton’s Cloister**.
3. Set the MIDI track's Monitor to **In** (or arm it), then play or draw notes.

| Note | Sound |
| --- | --- |
| C3 | Clap |
| D3 | Snare |
| E3 | Woodblock |
| F3 | Click |
| G3 | Your file |
| A3 | Mode tone, for as long as the note is held (up to 10 s) |

Velocity sets the level.

### Your own file

Click **File…** under the drawing to choose a sound (WAV, AIFF, FLAC or MP3, up to 30 s; stereo files are mixed to mono). After that, the button plays it and the small ▾ beside it lets you replace it.

The set remembers where the file is, not the audio itself. If you move or rename the file, the plugin shows **File not found** with the old path. Click **Relink…** and choose the file again. Nothing else is affected.

## Things to know

- **Mono playback of Stereo mode.** The two Stereo microphones are 0.5 m apart, so echoes reach them at slightly different times. If the track is later summed to mono, some echoes take on a slight hollow, comb-like colour. Choose Mono or Binaural if the result must fold to mono cleanly.
- **Out-of-phase stereo input.** With a stereo input, the corridor hears the left and right channels added together. Anything exactly out of phase between them cancels and makes no echo, although it still passes through dry.
- **Binaural with the listener centred.** With the listener in the middle and both side walls the same, the image stays centred. Move the listener or change one wall to widen it.
- **Very long echoes.** At 15 s (Canyon Mile) the air has removed most of the high frequencies, so the echo is dark. That is real. Normalised makes up the air's loss in level, not in brightness.
- **Renders.** Changing a wall or the distance makes the plugin work out a new set of echoes in the background, usually in well under a second. The old sound keeps playing until the new one is ready, and they crossfade.

## Limits of the model

- Sound does not bend round wall tops or column edges; the plugin treats them as sharp cut-offs. This matters most in the bass. Bending round edges is planned for version 1.1.
- Walls are treated as endless flat surfaces. That is close for long corridor walls and rough for the narrow column piers.
- The Binaural head is a sphere, with no ears, so it gives left-right direction but not height.

`docs/BRAS-REPORT.md` compares the plugin's physics with real measurements.

## Where to get updates

- Downloads, install steps and feedback: https://github.com/cpkin/newtons-cloister
- Try it in a browser: https://fv1tool.com/NewtonsCloister/

## The name

Isaac Newton estimated the speed of sound by timing echoes in a cloister at Trinity College, Cambridge, matching each echo against the swing of a pendulum. Tradition places it in the north cloister of Nevile’s Court. He reported the result in the first edition of the Principia (1687) and later adjusted his figures to fit his theory. The Institute of Physics tells the story and its problems here: https://spark.iop.org/newtons-experimental-fudges
