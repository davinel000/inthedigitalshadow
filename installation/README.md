# How the installation works

*in the digital shadow* is a self-running audiovisual memory system that visitors can inhabit and influence. This page describes the full-scale 2026 presentation at Halle 1, HfK Bremen. It is an entry point for artists and creative technologists interested in the mechanisms behind the work.

![Installation view. Photo: Jimi Liu.](../docs/assets/photos/selected/1_ids_jimi_liu.jpg)

## 1. What is in the room?

- A **3 × 3 × 3 m Collection Chamber**: an aluminium-framed projection cube with three Azure Kinect depth cameras, projection surfaces and a resonating metal plate fitted with two piezo microphones.
- **Six light-sound objects**: aluminium frames, fabric diffusers, DMX LED PAR lights and individual audio channels.
- An **Allocate Station**: illuminated paper, a red marker, an under-camera recognition system and an ESP32-controlled LED layer.
- **Two projectors**, ten audio output channels (four in the chamber and six around it), and three interconnected computers.

[Draft spatial plan](../docs/assets/installation_plan/Draft%20installation.png) · [Technical rider](../docs/rider/in-the-digital-shadow-rider-en.pdf) · [Video documentation](../docs/assets/video_small/slavaromanov_in_the_digital_shadow_teaser.mp4)

## 2. What happens when someone visits?

![Collection Chamber with projected shadows. Photo: Slava Romanov.](../docs/assets/photos/selected/2_ids_slava_romanov.JPG)

The system is already active when a visitor enters the chamber. Three calibrated depth cameras provide a live point-cloud representation of the body alongside earlier recordings. Stepping onto or touching the resonating plate triggers a capture window of approximately 15 seconds. The system records a point-cloud fragment and corresponding contact or movement sound as a new shadow.

A shadow has a shared identifier linking its visual and sonic material. After recording, it may return on the cube, or its sonic and light representation may appear in one of the surrounding objects. The Orchestrator can recall these traces even after the visitor leaves.

![The red-line interface. Photo: Slava Romanov.](../docs/assets/photos/selected/3_ids_slava_romanov.JPG)

The Allocate Station offers another entry into the system. An under-camera OpenCV process detects newly drawn red lines and sends an OSC allocation event. A recorded shadow is assigned to an available slot; the selected slot flashes red and begins playback. The mark refers to a self-tracking practice from the preceding production, where each line represented a block of directed work.

## 3. Visitor flow and system states

The following textual flow summarizes the installed interaction. The state diagram below is the original research figure, not the separate visitor-flow graphic.

```mermaid
flowchart TD
    A["Enter the chamber"] --> B["Live point-cloud presence"]
    B --> C["Activate the resonating plate"]
    C --> D["Record a shadow: point cloud + sound"]
    D --> E["Store and recall shadow"]
    F["Draw a red line at Allocate Station"] --> G["OSC allocation event"]
    E --> H["Orchestrator assigns memory to slots"]
    G --> H
    I["Autonomous recall"] --> H
    H --> J["Projection / light / sound"]
    H --> K["Overload if capacity is exceeded"]
    K --> L["Return to circulation or Flush"]
    L --> I
```

![Installation state logic — thesis figure 12.](../docs/assets/thesis_figures/figure_12_logic_states.jpg)

The software states documented in the production patch are `EMPTY`, `IDLE` (wandering recall), `COLLECTING`, `OVERLOADED` and `FLUSH`. Brief overload can return to circulation; prolonged overload can initiate Flush. Slots are cleared, visual and sonic noise subside, and the system enters Empty before resuming autonomous recall.

Collect, Allocate, Delegate and Overload are the research lenses. They are related to the installation's states and interactions, but are not a one-to-one list of software states.

## 4. How is it implemented?

| Computational role | Responsibility |
| --- | --- |
| Visual computer (`LOGIC.toe`) | Depth-camera calibration, live and recorded point clouds, memory and slot assignment, state management, projection and spatial control |
| Sound computer (`LOGIC.AUDIO.toe`) | Recording and playback of corresponding sonic fragments, ten-channel output, onset analysis returned to the visual system |
| Allocate computer (OpenCV) | Under-camera red-line detection and OSC events |

The central `Orchestrator` manages system state and timing. `ShadowDB` tracks recorded shadows and their metadata; `SlotDB` manages limited screen and light slots. Cloned slot components provide reusable point, sound and light playback behavior.

### Projection on the cube

The full-scale setup uses two projectors across four vertical cube faces. The visual computer produces a layered image in TouchDesigner, split into four face outputs within `/project1/visual_out/main_mixer`. The layers include live and recalled point clouds, state-related overlays, blinks and calibration images. Kantan Mapper is used in the output pipeline to map the rendered content onto the physical surfaces.

The four virtual face outputs are not four separate projectors. For a new venue, the physical projector positions, optics, face-to-projector routing and mapping calibration must be checked against the actual installation geometry. Those optical and mounting details are not fully documented here; see [architecture notes](../docs/architecture.md#visual-output-and-mapping) and the [draft spatial plan](../docs/assets/installation_plan/Draft%20installation.png).

## 5. What can I reuse?

The [TouchDesigner system snapshots](../data/curated/system) contain the production visual and audio projects. They are useful for studying the separation of capture, memory, state, slots, visual rendering and sound. They are not a standalone demo; local paths, missing runtime media, devices and network configuration may require adaptation.

For a new experiment, a useful conceptual starting point is a small system that records a trace, stores its metadata and independently recalls it into one output slot. Additional inputs, slots, sound and light can be introduced as needed. This is a suggested adaptation, not a tested minimal build distributed in the repository.

- [TouchDesigner architecture and module reference](../docs/architecture.md)
- [Setup and known limitations](../docs/known-limitations.md)
- [Research reuse guide](../docs/reproduce.md)
- [Extended project documentation](../docs/hfk-bremen/extended-documentation.md)

The public package does not include all local scripts, runtime assets or the private research corpus. Do not assume that previously recorded visitor material can be shared or reused; see the [data policy](../docs/data-policy.md).
