# How the installation works

*in the digital shadow* is a self-running audiovisual memory system that visitors can inhabit and influence. This page describes the full-scale 2026 presentation at Halle 1, HfK Bremen. It is an entry point for artists and creative technologists interested in the mechanisms behind the work.

![Installation view. Photo: Jimi Liu.](../docs/assets/photos/selected/1_ids_jimi_liu.jpg)

## 1. What is in the room?

- A **3 × 3 × 3 m Collection Chamber**: an aluminium-framed projection cube with three Azure Kinect depth cameras, projection surfaces and a resonating metal plate fitted with two piezo microphones.
- **Six light-sound objects**: aluminium frames, fabric diffusers, DMX LED PAR lights and individual audio channels.
- An **Allocate Station**: illuminated paper, a red marker, an under-camera recognition system and an ESP32-controlled LED layer.
- **Two 6,500-lumen short-throw projectors**, ten audio output channels (four in the chamber and six around it), and three interconnected computers.

[Draft spatial plan](../docs/assets/installation_plan/Draft%20installation.png) · [Technical rider](../docs/rider/in-the-digital-shadow-rider-en.pdf) · [Video documentation](../docs/assets/video_small/slavaromanov_in_the_digital_shadow_teaser.mp4)

## 2. What happens when someone visits?

![Collection Chamber with projected shadows. Photo: Slava Romanov.](../docs/assets/photos/selected/2_ids_slava_romanov.JPG)

The system is already active when a visitor enters the chamber. Three calibrated depth cameras provide a live point-cloud representation of the body alongside earlier recordings. Stepping onto or touching the resonating plate triggers a capture window of approximately 15 seconds. The system records a point-cloud fragment and corresponding contact or movement sound as a new shadow.

A shadow has a shared identifier linking its visual and sonic material. The live visitor is represented across all four cube faces. Recorded traces, by contrast, are assigned to individual faces or to one of the six surrounding light-sound objects. At a light-sound object, the recorded sound is played back and the light responds primarily to its amplitude and onsets. The Orchestrator can recall these traces even after the visitor leaves.

![The red-line interface. Photo: Slava Romanov.](../docs/assets/photos/selected/3_ids_slava_romanov.JPG)

The Allocate Station offers another entry into the system. An under-camera OpenCV process detects newly drawn red lines and sends an OSC allocation event. A recorded shadow is assigned to an available slot; the selected slot flashes red and begins playback. The mark refers to a self-tracking practice from the preceding production, where each line represented a block of directed work.

## 3. Visitor flow and system states

Visitors can enter and observe, wander through the room, step into the Collection Chamber, or draw a red line at the Allocate Station. They encounter both their own live presence and traces left by previous visitors; they can repeat either interaction or leave at any point.

The visitor flow connects three levels: visitor interaction, audiovisual feedback and system state. Recorded depth and sound become a stored trace; allocation recalls a trace through weighted-random selection, either autonomously or following a red-line gesture. Playback takes place on a cube face (depth and sound) or in a light-sound object (light and sound). Sustained overload can lead to Flush.

![Visitor flow: visitor interaction, audiovisual feedback and system states. Diagram: Slava Romanov.](../docs/assets/installation_plan/user-flow.png)

[View the full-size diagram](../docs/assets/installation_plan/user-flow.png). The [original thesis state diagram (figure 12)](../docs/assets/thesis_figures/figure_12_logic_states.jpg) is retained as a research reference.

The software states documented in the production patch are `EMPTY`, `IDLE` (wandering recall), `COLLECTING`, `OVERLOADED` and `FLUSH`. Brief overload can return to circulation; sustained overload (over 20 seconds in the visitor-flow diagram) can initiate Flush. During Flush, active playback slots are released in sequence and sensing is disabled. The system then returns to Empty before resuming autonomous recall.

Collect, Allocate, Delegate and Overload are the research lenses. They are related to the installation's states and interactions, but are not a one-to-one list of software states.

## 4. How is it implemented?

| Computational role | Responsibility |
| --- | --- |
| Visual computer (`LOGIC.toe`) | Depth-camera calibration, live and recorded point clouds, memory and slot assignment, state management, projection and spatial control |
| Sound computer (`LOGIC.AUDIO.toe`) | Recording and playback of corresponding sonic fragments, ten-channel output, onset analysis returned to the visual system |
| Allocate computer (OpenCV) | Under-camera red-line detection and OSC events |

The central `Orchestrator` manages system state and timing. `ShadowDB` tracks recorded shadows and their metadata; `SlotDB` manages limited screen and light slots. Cloned slot components provide reusable point, sound and light playback behavior.

### Projection on the cube

Two short-throw projectors rated at 6,500 lumens each were positioned diagonally opposite one another, approximately 3 m from the respective corners of the 3 × 3 × 3 m cube. Each projector covers two adjacent vertical faces.

The point-cloud renderer uses orthographic projection along a continuous, closed four-face perimeter, with the wraparound seam at one corner. A live visitor is rendered across all four faces, while recorded shadows are assigned to individual faces or recalled through a light-sound object.

In TouchDesigner, four logical faces are assembled into a shared, paired image. Kantan Mapper maps the individual faces into a linear output layout for the two projectors, with two faces per projector. This separates the rendering geometry from the physical projector geometry and allows the mapping to be adapted to a new setup. See [visual output architecture](../docs/architecture.md#visual-output-and-mapping) for module names.

## 5. What can I reuse?

The [TouchDesigner system snapshots](../data/curated/system) contain the production visual and audio projects. They are useful for studying the separation of capture, memory, state, slots, visual rendering and sound. They are not a standalone demo; local paths, missing runtime media, devices and network configuration may require adaptation.

For a new experiment, a useful conceptual starting point is a small system that records a trace, stores its metadata and independently recalls it into one output slot. Additional inputs, slots, sound and light can be introduced as needed. This is a suggested adaptation, not a tested minimal build distributed in the repository.

- [TouchDesigner architecture and module reference](../docs/architecture.md)
- [Setup and known limitations](../docs/known-limitations.md)
- [Research reuse guide](../docs/reproduce.md)
- [Extended project documentation](../docs/hfk-bremen/extended-documentation.md)

The public package does not include all local scripts, runtime assets or the private research corpus. Do not assume that previously recorded visitor material can be shared or reused; see the [data policy](../docs/data-policy.md).

When using the installation's concepts or technical approaches in another project, publication or AI-assisted output, please credit Slava Romanov and link to the specific source. See [Citation and attribution](../docs/citation.md) for examples and permissions guidance.
