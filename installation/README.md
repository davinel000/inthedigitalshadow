# Installation

This directory is the public entry point for the TouchDesigner installation system.

The current committed system snapshots are stored in `data/curated/system/`:

- `LOGIC.toe` - main visual computer.
- `LOGIC.AUDIO.toe` - sound computer.

The original working project folder is:

```text
P:/DIGITAL MEDIA/MASTER THESIS/LOGIC
```

## System

The installation uses three computers:

- main TouchDesigner visual computer;
- TouchDesigner sound computer;
- OpenCV computer for red-mark recognition at the Allocate Station.

The main system receives three Kinect Azure sources, calibrates them, and routes point-cloud and skeleton data into realtime and recorded shadow workflows. The sound system records and plays back sound fragments, spatializes them across 10 channels, and sends onset data back to the visual system. The OpenCV computer detects red marks and sends allocation events over OSC.

## Main TouchDesigner Project

`LOGIC.toe` contains the main visual and interaction system:

- `AZURES_IN` - Kinect Azure input and calibration.
- `IN` / `OUT` - OSC and TouchDesigner network IO.
- `Orchestrator` - installation modes, timing, and process state.
- `ShadowDB` - recorded shadow metadata.
- `SlotDB` - screen/light slot assignment.
- `slots` - modular visual, audio, point, and light behavior.
- `point_mixer` and `point_effectors` - point-cloud routing and effects.
- `spatialization` - distributed pole and station spatial control.
- `visual_out` - layered four-sided render and projection mapping.

## Sound TouchDesigner Project

`LOGIC.AUDIO.toe` contains the sound system:

- `IN` - TouchDesigner network input from the main system.
- `AUDIO_IN` - audio input and onset source.
- `audio_mixer` - replicated audio slot mixer.
- `slots` - slot-based audio playback and media selection.
- `OUT` - onset output back to the main system.

## Current Publication State

This package publishes the installation as a documented working state, not as a generic one-click release. Reuse requires the original hardware context or a deliberate adaptation pass:

- computers for the main visual system, sound system, and OpenCV input;
- three Kinect Azure devices;
- local network interface connecting the computers;
- audio interface and 10-channel speaker layout;
- projection/mapping setup;
- selected media/config folders from the working `LOGIC` directory.

See [TouchDesigner architecture](../docs/architecture.md) and [reproduction notes](../docs/known-limitations.md).
