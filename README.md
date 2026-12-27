# ixi classic html

Browser recreations of the classic Macromedia Director instruments released by ixi software in the early 2000s. These are ports of the *Director versions*, not replacements based on the later implementations.

| Instrument | HTML entry point | Recovered original resources |
| --- | --- | --- |
| Connector | [connector.html](connector.html) | 15 connector shapes, three palettes, five PCM sounds, four patterns. |
| Lauki | [lauki.html](lauki.html) | Original Object, General and Pattern palettes; four stored 540-box layouts. |
| Slicer | [slicer.html](slicer.html) | Original General, Slices and Settings palettes; two settings; original flower2 PCM sample. |
| SpinDrum | [spindrum.html](spindrum.html) | Existing classic HTML reconstruction using original graphics, sounds and settings. |
| StockSynth | [stocksynth.html](stocksynth.html) | 2005 beta 0.9.1 Director movie: three original palettes, exact initial sprite coordinates, one original preset and whitenoiz PCM. |

Open [index.html](index.html) on a static web server, or open any instrument's HTML file locally. Each instrument is self-contained, uses Web Audio, and does not require Director, plugins, a backend or external JavaScript libraries. Browser audio may need a click to start.

## Original stage dimensions

The stage rectangle is taken directly from the DRCF configuration resource of each supplied Director movie:

| Instrument | Original stage |
| --- | --- |
| Connector | 800 × 600 px |
| Lauki | 800 × 615 px |
| Slicer | 800 × 600 px |
| SpinDrum | 800 × 600 px |
| StockSynth | 800 × 600 px |

Each web instrument has a fixed-size, centered workspace. The menu bar is additional to the stage, and palettes remain inside the workspace. Large browser windows do not enlarge the instruments; smaller windows can scroll without rescaling the stage. Canvas backing pixels are adjusted for device pixel ratio while the logical coordinates and displayed CSS-pixel size remain unchanged.


## Connector

The original `app` file from the Windows distribution is a big-endian Director RIFX/MV93 movie, not the projector EXE. This edition preserves the original 15 connector shapes, three palette headers and backgrounds, five PCM sounds, and four stored patterns. Its JavaScript implements the probabilistic connector network, eight independent actors, beat/sound/random timing, MIDI note/channel/velocity, import of custom sounds, and JSON session save/load.

- Click a component in the Pattern palette to create it. Drag it to a new cell; right-click to remove it.
- Select a connector to edit the sound, pitch, volume, MIDI properties and movement probabilities.
- Click an actor's coloured square to start it on the selected connector.
- Pattern 4 opens initially because it has assigned sounds; patterns 1–3 are MIDI-only until sounds are assigned.
- Enable MIDI in a browser that supports Web MIDI, and select an available output. MIDI is not a dependency for audio playback.
- Actors are drawn in the centre of their occupied cell; simultaneous actors form a centred group.

## Lauki

Based on the original Lauki beta 0.9.1 Director movie, including the recovered grid coordinates, layouts and palette artwork. Import a sound (the supplied archive has no playable sound sample). Click boxes to play up to eight simultaneous voices. Right-click stops a box. Hold Space and drag to reposition boxes; drag across empty space to select, and Shift adds to the selection. Object settings include the loop region, pause between repetitions, volume, mute, lock, loop and still/pause. Pitch and pan follow position.

## Slicer

Based on the Director movie, with the original two control nodes, eight coloured slice nodes, their connecting lines, the two stored settings and the embedded 8-bit flower2 sound. Press Space to start/stop. Drag the dark control node to vary length/pitch, the red control node to vary shift/start, and the coloured nodes to vary pan/volume. The Slices palette toggles individual layers. Import a sound to work with your own material.

## StockSynth

Reconstructed using the final classic Windows beta 0.9.1 archive (Director movie dated 26 January 2005). Press Space to start/stop, click the microphone to make it follow the pointer, drag or select the sixteen objects, and right-click to mute them. The original Settings, Object and General artwork and initial score coordinates are recovered from `app`. The original `set 1` is available; its external music_box and pipe samples are missing from the distribution, so the embedded whitenoiz sample is substituted unless you import those samples. The synthesis modes and auto-move behaviour are browser approximations. Sessions save imported audio as well as coordinates and settings.

## Compatibility

This is a reconstruction in HTML and JavaScript, not execution of the original compiled Lingo. Timing, sound parameter scaling and probability implementations are approximations to be refined after listening tests. Sampling in Lauki, Slicer and StockSynth captures the browser instrument's own internal stereo mix, rather than arbitrary system audio. New JSON session files include samples; binary Director session compatibility is not implemented. Web MIDI and browser decoding of imported audio formats depend on browser support. The original executable and proprietary Director runtime are not distributed here.

## Website integration

Each instrument can be placed in its own directory, or linked from the corresponding software page of ixi-audio.net. No changes to the main ixi website are included in this repository.

Original instruments: ixi software / ixi audio — https://www.ixi-audio.net/
