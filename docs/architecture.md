# TouchDesigner Architecture

**in the digital shadow** is built as a distributed TouchDesigner installation. The system separates visual capture, sound playback and recording, and OpenCV recognition across three computers so the installation can run as a spatial environment rather than a single-screen patch.

## Distributed System

![Installation floor plan and system layout draft.](assets/installation_plan/Draft%20installation.png)

The installation uses three computers:

1. Main visual computer running `LOGIC.toe`.
2. Sound computer running `LOGIC.AUDIO.toe`.
3. OpenCV computer sending red-mark recognition events over OSC.

The TouchDesigner projects communicate through OSC and TouchDesigner Touch In/Out. In the inspected setup, the main visual computer uses `192.168.100.192` and the sound computer uses `192.168.100.193`. The sound computer runs in a subordinate role and sends onset data back to the main visual system. The OpenCV computer sends red-mark recognition events from the Allocate Station.

## Main Visual Computer

The main visual project is organized around the following modules.

### Kinect Input And Calibration

`/project1/AZURES_IN` receives three Kinect Azure sources:

- `kinectazure1_left`
- `kinectazure2_right`
- `kinectazure3_back`

The module also contains calibration and support components, including `cube_calibrate*`, `azure_autocalibrate*`, `calibrator/*`, and camera helper extensions. This layer brings multiple Kinect sources into a shared installation coordinate system before they are used by realtime and recorded visual processes.

### IO Layer

`/project1/IN` contains the main external input layer:

- `oscin1`
- `oscin2`
- `touchin1`
- `touchin2`
- `touchin3`
- `touchin4_onset_audio`

This layer receives OSC events and TouchDesigner network data from the companion systems.

`/project1/OUT` sends station, light, redline, and onset-related data back out of the main system.

The main project receives OSC on ports `9220` and `10001`. TouchDesigner data exchange uses the `9501-9505` port range for system state, shadow data, slot data, spatialization data, level controls, and audio onset return.

### State And Memory

The system has three Python-backed TouchDesigner modules:

- `/project1/Orchestrator`
- `/project1/ShadowDB`
- `/project1/SlotDB`

`Orchestrator` has a promoted extension `OrchestratorEXT`. The extension defines installation modes including `EMPTY`, `IDLE`, `COLLECTING`, `OVERLOADED`, and `FLUSH`. It coordinates timing, state updates, visitor presence, mode transitions, recording decisions, and performance-related state.

`ShadowDB` has a promoted extension `ShadowDBExt`. It stores shadow metadata in TouchDesigner tables. Confirmed fields include `shadow_id`, `created_at`, `lifecycle`, `play_count`, `played_slots`, `file_name`, `media_relpath`, and `deleted_at`.

`SlotDB` has a promoted extension `SlotDBExt`. It stores slot configuration and assignment state. Confirmed slot concepts include `screen` and `light` slot types, `primary` and `secondary` groups, and content states such as `none`, `realtime`, and `shadow`.

Together these modules form the installation memory layer: they decide what state the installation is in, which recorded or realtime material is active, and how content is assigned to visual or light slots.

### Modular Slots

`/project1/slots` contains 20 slot components. The inspected `slot_1` is a clone of `slot_2`, so the slot system is clone-based rather than a set of isolated one-off patches.

Slots contain DAT, CHOP, TOP, and COMP logic for:

- slot timers and lifecycle callbacks;
- DAT-to-CHOP conversion;
- realtime or recorded content selection;
- point-player behavior;
- audio-player behavior;
- light-player behavior.

Slot behavior is connected to `SlotDB` and `ShadowDB`, which provide the assignment and memory data used by the slots.

### Point Processing And Effects

`/project1/point_mixer` uses a replicator to create eight `point_slot*` components.

`/project1/point_effectors` contains point-cloud visual effect modules. Confirmed effect-related modules include `aria_explosion`, `geometry_blend`, `point_blast`, and `point_filler`.

### Spatialization

`/project1/spatialization` combines TOP, CHOP, DAT, and geometry components. It includes cloned geometry components for distributed poles and a station:

- `map/pole1`
- `map/pole2`
- `map/pole3`
- `map/pole4`
- `map/pole5`
- `map/pole6`
- `map/station1`

The pole components are clone-based, with `pole1` acting as a master for the other pole and station instances. This layer supports the spatial distribution of installation signals across physical light-pole positions and related spatial control views.

### Visual Output And Mapping

`/project1/visual_out` contains the layered visual output system. Confirmed layers include:

- `azure_cal`
- `test_image`
- `point_clouds`
- `spatial_overlay`
- `solid_blinks_nonotak`
- `main_mixer`
- `kantanMapper`

The `main_mixer` structure uses a four-sided screen split:

- `1_right`
- `2_top`
- `3_left`
- `4_bottom`

The visual output layer uses cloned mixers, croppers, face strips, overlays, sliders, and Kantan Mapper components. This is the main layered render pipeline for four-sided projection mapping.

The [extended documentation](hfk-bremen/extended-documentation.md#technical-architecture) records **two projectors** for the full-scale 3 × 3 × 3 m cube. The four logical face outputs belong to the rendering pipeline; they do not imply four physical projectors. Kantan Mapper is the mapping stage between the layered face output and projection onto the physical surfaces.

In the original installation, two 6,500-lumen short-throw projectors were placed diagonally opposite each other, approximately 3 m from the respective cube corners. Each projector covers two adjacent faces. The point-cloud rendering uses orthographic projection along a closed four-face perimeter, with the wraparound seam at one corner. The four logical faces are assembled into a shared, paired image; Kantan Mapper routes them into the linear output layout of the two projectors, two faces per projector.

Live point-cloud content is rendered across all four faces. A recorded shadow is assigned to an individual face or represented at a light-sound object, where audio amplitude and onsets primarily drive the light response. This distinction between live presence and stored traces is part of the slot architecture.

See the [draft floor plan](assets/installation_plan/Draft%20installation.png) and [technical rider](rider/in-the-digital-shadow-rider-en.pdf). Exact lens model, mounting heights, output resolution and calibration procedure are not specified here.

## Sound Computer

The sound computer runs a separate TouchDesigner project, `LOGIC.AUDIO.toe`.

Confirmed modules include:

- `/project1/IN`
- `/project1/AUDIO_IN`
- `/project1/audio_mixer`
- `/project1/slots`
- `/project1/OUT`

`/project1/IN` receives TouchDesigner network input through `touchin1` through `touchin5`.

`/project1/AUDIO_IN` contains an `audiodeviceinCHOP` and an audio devices table. This is the hardware audio input layer.

`/project1/audio_mixer` contains a replicator that creates 10 audio slot replicas. This matches the 10-channel spatial sound behavior.

Onset paths are present at:

- `/project1/AUDIO_IN/onset`
- `/project1/audio_mixer/onsets`
- `/project1/OUT/touchout1_onsets`

The sound project also has 20 slot components. The inspected `slot_1` is a clone of `slot_2` and contains a promoted `FolderPlayExt` extension for folder-based media playback.

## High-Level Data Flow

```text
Kinect Azure sources
  -> AZURES_IN calibration
  -> point-cloud / tracking processing
  -> SlotDB / Orchestrator state
  -> slots and point mixers
  -> point effectors
  -> visual_out layered mixer
  -> four-sided output split
  -> Kantan Mapper
  -> projection output

ShadowDB / SlotDB / Orchestrator
  -> installation memory
  -> mode transitions
  -> slot assignment
  -> recorded/realtime content state

Sound computer
  <- Touch In state from main computer
  -> audio mixer and 10-channel slot playback
  -> onset analysis
  -> Touch Out onset data to main computer

OpenCV computer
  -> red-mark detection
  -> OSC events to main visual computer
```

## Visitor interaction and state diagram

See the [visitor flow and system states](../installation/README.md#3-visitor-flow-and-system-states) for the diagram connecting visitor actions, audiovisual feedback and runtime states. The [original thesis state diagram](assets/thesis_figures/figure_12_logic_states.jpg) remains available as a research reference.

## Repository Notes

The repository separates the installation system from research, documentation, and publication material. For the TouchDesigner package, the useful split is:

- production `.toe` snapshots;
- externalized Python scripts and tables;
- required runtime media;
- local machine configuration;
- optional documentation and publication assets.

The current publication is a documented working state of the installation. Full portability requires a separate adaptation pass for paths, devices, network addresses, and content dependencies.

## Attribution

When adapting the documented architecture or its components, credit Slava Romanov and identify the original source and your modifications. See [Citation and attribution](citation.md).

## Topics for future technical notes

A more detailed architecture reference could cover the following reusable techniques, without making them requirements for the current documentation:

- Multi-camera point-cloud calibration and shared coordinates.
- Synchronized depth and audio capture; linked shadow identifiers and lifecycle.
- Slot-based playback, weighted-random selection, and autonomous state transitions.
- Orthographic perimeter rendering, face composition, and projector calibration.
- Ten-channel audio playback and onset/amplitude-driven DMX light behavior.
- OpenCV red-line recognition and OSC integration as a modular input.
- A reduced demonstrator and startup/configuration notes for adaptation.
