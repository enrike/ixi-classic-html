# ixi classic html

Browser editions of classic ixi software instruments, originally built in Macromedia Director in the early 2000s.

| Instrument | HTML entry point | Status |
| --- | --- | --- |
| Connector | [connector.html](connector.html) | New reconstruction from the original Director archive. |
| Lauki | [lauki.html](lauki.html) | Existing HTML edition, retained without rewriting. |
| Slicer | [slicer.html](slicer.html) | Existing HTML edition, retained without rewriting. |
| SpinDrum | [spindrum.html](spindrum.html) | Existing HTML edition, using the original graphics, sounds and settings. |

Open [index.html](index.html) from a static web server, or open any instrument's HTML file locally. Each instrument is self-contained, uses Web Audio, and does not require Director, plugins, a backend or external JavaScript libraries. Browser audio may need a click to start. For Lauki and Slicer, import an audio file.

## Connector

The original `app` file from the Windows distribution is a big-endian Director RIFX/MV93 movie, not the projector EXE. This edition preserves the original 15 connector shapes, three palette headers and backgrounds, five PCM sounds, and four stored patterns. Its JavaScript implements the probabilistic connector network, eight independent actors, beat/sound/random timing, MIDI note/channel/velocity, import of custom sounds, and JSON session save/load.

- Click a component in the Pattern palette to create it. Drag it to a new cell; right-click to remove it.
- Select a connector to edit the sound, pitch, volume, MIDI properties and movement probabilities.
- Click an actor's coloured square to start it on the selected connector.
- Pattern 4 opens initially because it has assigned sounds; patterns 1–3 are MIDI-only until sounds are assigned.
- Enable MIDI in a browser that supports Web MIDI, and select an available output. MIDI is not a dependency for audio playback.
- Session files are new JSON files; binary Director session compatibility is not implemented.

This is a reconstruction, not an execution of the original compiled Lingo. Timing and probability implementation are approximations to be refined after listening tests. The original executable and proprietary Director runtime are not distributed here.

## Website integration

Each instrument can be placed in its own directory, or linked from the corresponding software page of ixi-audio.net. No changes to the main ixi website are included in this repository.

## Verification

The four HTML documents are self-contained and their executable JavaScript passes Node syntax checks. The new Connector data is extracted from the original RIFX resources. Interactive browser and physical MIDI tests remain pending; Chromium was not available in the build environment.

Original instruments: ixi software / ixi audio — https://www.ixi-audio.net/
