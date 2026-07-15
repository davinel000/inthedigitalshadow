# Reproduction Notes

This repository publishes a documented state of the TouchDesigner installation system. It is primarily useful for reuse, study, and future adaptation by the author, and secondarily as a public technical reference for how the installation was built.

The project was not designed as a self-contained demo that runs unchanged on any laptop. It belongs to a specific multi-computer installation setup.

## Required Context

Reproducing the full installation requires:

- main visual computer for `LOGIC.toe`;
- sound computer for `LOGIC.AUDIO.toe`;
- OpenCV computer for the Allocate Station;
- three Kinect Azure devices;
- local network interface connecting the computers;
- stable IP configuration for OSC and TouchDesigner Touch In/Out;
- audio interface and 10-channel loudspeaker setup;
- projection surfaces and projection mapping setup;
- light-pole or equivalent light/sound output positions;
- selected media, config, and state folders from the working `LOGIC` directory.

The working project inspected during this cleanup lives at:

```text
P:/DIGITAL MEDIA/MASTER THESIS/LOGIC
```

## Network And IP Setup

The original setup uses a local installation network. In the inspected project state, the main visual computer is configured around `192.168.100.192`, and the sound computer connects back to it from `192.168.100.193`.

The main project receives OSC on `9220` and `10001`. TouchDesigner network exchange uses ports in the `9501-9505` range for system state, shadow data, slot data, spatialization data, level controls, and audio onset return.

When the project is opened away from the installation network, OSC and Touch In/Out operators can show connection or binding warnings. Those warnings are expected in a partial setup. They indicate that the companion machines, local IP addresses, or network services are not currently available.

## Media And Content State

The installation stores and replays recorded shadows and sound fragments. Some of those files are content state rather than source code. When the recorded media folders are missing, player components may show missing-file warnings or placeholder paths.

For publication, content should be separated into:

- source files required to understand or maintain the system;
- optional sample media for demonstration;
- private recorded material that should not be published;
- generated or reproducible media that can stay out of Git.

## TouchDesigner Project Files

The `.toe` files are useful as system snapshots, but they are binary files and do not produce meaningful Git diffs. The repository should therefore keep important Python code and configuration tables visible wherever practical.

The current working folder already contains externalized Python and data files that should be reviewed for inclusion in `installation/`, especially:

- orchestration scripts;
- database extensions;
- slot/player extensions;
- `.tsv` and `.csv` configuration tables;
- projection mapping settings;
- reusable `.tox` components.

## Expected Warnings Outside The Installation

When the project is opened without the original hardware and content folders, TouchDesigner may report:

- missing Kinect or audio devices;
- unavailable local IP addresses;
- disconnected Touch In/Out peers;
- missing recorded audio or point-cloud media;
- placeholder paths such as `None`;
- warnings inside cloned slot/player components that depend on runtime media state.

These warnings should be read as setup-context warnings unless they are reproduced in the complete installation environment.

## Publication Direction

The clearest public framing is:

```text
final TouchDesigner installation state + selected technical documentation
```

The next cleanup step is to build a compact `installation/` package around the existing `.toe` snapshots:

- copy only the externalized scripts and config files required by the TD projects;
- keep backup `.toe` files, crash dumps, caches, and generated exports out of the public package;
- keep publication/thesis/portfolio generation assets separate from installation source;
- document startup order, network assumptions, and required hardware;
- decide whether the public release should use the full production `.toe` files or a reduced demonstrator.
