# Plan: Turning SKILL.md into a Native App for Premiere Pro, DaVinci Resolve, and Final Cut Pro

## Executive Summary

SKILL.md is an 11,680-line operational cookbook that encodes how an AI video editing agent thinks, decides, and acts. Today it runs inside Wideframe (a standalone app with its own sequence format and `caltools` CLI). The goal is to bring this same intelligence directly into the three major NLEs — Premiere Pro, DaVinci Resolve, and Final Cut Pro — as native extensions that operate on each editor's own timeline, media pool, and project structure.

This is not a port. Each NLE has a fundamentally different extension architecture, API surface, and data model. The plan decomposes the work into a shared core (the "brain") and three platform-specific adapters (the "hands").

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Shared Core ("Brain")                 │
│                                                         │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐ │
│  │  LLM Engine  │ │  Media       │ │  Workflow        │ │
│  │  (Opus/      │ │  Analysis    │ │  Engine          │ │
│  │   Sonnet)    │ │  Pipeline    │ │  (56 Parts →     │ │
│  │              │ │  (Gemini,    │ │   decision       │ │
│  │              │ │   Assembly,  │ │   trees)         │ │
│  │              │ │   ffmpeg)    │ │                  │ │
│  └──────────────┘ └──────────────┘ └──────────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐ │
│  │  Cloud       │ │  Generation  │ │  Project         │ │
│  │  Storage     │ │  (Sora, Veo, │ │  State           │ │
│  │  (Dropbox,   │ │   ElevenLabs,│ │  Manager         │ │
│  │   GDrive,    │ │   NanoBanana)│ │  (BRIEF.md,      │ │
│  │   Frame.io,  │ │              │ │   analysis cache) │ │
│  │   B2)        │ │              │ │                  │ │
│  └──────────────┘ └──────────────┘ └──────────────────┘ │
└───────────────────────┬─────────────────────────────────┘
                        │
            ┌───────────┼───────────┐
            │           │           │
   ┌────────▼──────┐ ┌──▼────────┐ ┌▼──────────────┐
   │  Premiere Pro │ │  DaVinci  │ │  Final Cut Pro │
   │  Adapter      │ │  Resolve  │ │  Adapter       │
   │               │ │  Adapter  │ │                │
   │  UXP Panel    │ │  Python   │ │  Workflow      │
   │  + ExtScript  │ │  Script   │ │  Extension     │
   │  + .prproj    │ │  + API    │ │  + FCPXML      │
   │    generator  │ │  Bridge   │ │    generator   │
   └───────────────┘ └───────────┘ └────────────────┘
```

### Core Principle: Two Integration Strategies Per NLE

Each NLE gets **two** integration paths because no NLE's live API is complete enough to do everything SKILL.md requires:

1. **Live API** — For operations the NLE exposes via its extension API (reading project structure, adding clips, setting markers, controlling playback). This is real-time and interactive.

2. **File-based interchange** — For operations the live API can't do (complex timeline construction, multicam layouts, transitions, captions). Generate the NLE's native interchange format (.prproj, .drp/.fcpxml, .fcpxml) and import it. This is batch and deliberate.

The agent decides which path to use based on the operation. Simple operations (add a marker, adjust volume) use the live API. Complex operations (build a 30-clip stringout with transitions and captions) use file interchange.

---

## Phase 1: Shared Core Extraction

### 1.1 Extract the Decision Engine from SKILL.md

SKILL.md's 56 Parts encode operational knowledge in natural language. This knowledge needs to be structured into a machine-consumable format while remaining LLM-interpretable.

**Deliverables:**
- A `core/` module containing:
  - `workflow_engine.py` — Orchestrates multi-step workflows (selects, ad creation, multicam sync, iterative editing)
  - `decision_trees.py` — Encodes Part 55's behavioral decisions (act vs ask, fit vs fill, ambiguous instruction interpretation)
  - `transform_calculator.py` — Part 26's formulas (fit/fill scaling, subject reframing with bbox, position calculations)
  - `brief_manager.py` — Part 42's BRIEF.md system (create, read, update, apply editing instructions)
  - `analysis_pipeline.py` — Parts 2, 25, 41 (content analysis, transcription, adaptive LUFS/luma/RGB analysis)
  - `job_manager.py` — Part 45's async job lifecycle (concurrency limits, retry with fallback, progress persistence)

**Key design decisions:**
- The core must be NLE-agnostic. It operates on an **abstract timeline model** (tracks, clips with trim points, transitions, captions, markers) that each adapter translates to/from the NLE's native model.
- The core communicates with the LLM (Claude) for reasoning, but all NLE operations go through the adapter layer.
- Analysis results, transcripts, and BRIEF.md are stored in a workspace directory structure identical to today's Wideframe layout — this is already well-designed and NLE-independent.

### 1.2 Abstract Timeline Model

Define a canonical data model that all three adapters translate to/from. This is essentially a cleaned-up version of the existing `.wfseq.json` format:

```
Timeline:
  - name, width, height, fps, sample_rate
  - tracks: [Track]
  - markers: [Marker]

Track:
  - id, kind (video|audio), index
  - clips: [Clip]

Clip:
  - id, source_path
  - position_seconds, duration_seconds
  - trim_start_seconds, trim_end_seconds
  - source_width, source_height, source_rotation
  - transform: {scale_x, scale_y, position_x, position_y, rotation, anchor_x, anchor_y}
  - volume_db, pan, speed, opacity
  - fade_in_seconds, fade_out_seconds
  - interpret_fps

Transition:
  - from_clip_id, to_clip_id
  - type, duration_seconds, alignment, easing

Caption:
  - text, start_seconds, end_seconds
  - font_family, font_size, font_weight
  - fill_color, stroke, background, shadow
  - cea_zone, offset_x, offset_y, alignment

Marker:
  - name, color, position_seconds, duration_seconds, notes
```

### 1.3 Bundled Binaries

The existing bundled binaries (ffmpeg, ffprobe, jq, yt-dlp) ship with each platform adapter. They're cross-platform (macOS for FCP, macOS/Windows for Premiere and Resolve).

---

## Phase 2: Premiere Pro Adapter

### 2.1 Extension Architecture

**Primary: UXP Panel** — Adobe has graduated UXP from beta in Premiere 25.6. CEP is being deprecated (support ends ~late 2026). All new development should target UXP.

**Fallback: ExtendScript bridge** — UXP's timeline manipulation API is still incomplete (no `insertClip` yet, no cross-track clip movement). For operations UXP can't do, call ExtendScript via UXP's `require("uxp").script.executeScript()` bridge. ExtendScript has `insertClip()`, `overwriteClip()`, and broader timeline manipulation.

**Complement: .prproj file generation** — For complex batch operations (build an entire stringout, multicam layout with 4 tracks, 30 clips with transitions and captions), generate a `.prproj` file and import it. This is already fully implemented in `caltools sequence-export-premiere` and the `prproj` command suite.

### 2.2 UXP Panel Design

```
premiere-adapter/
├── manifest.json              # UXP plugin manifest
├── index.html                 # Panel UI (HTML/CSS)
├── index.js                   # Panel entry point
├── src/
│   ├── api/
│   │   ├── premiere-bridge.js   # UXP + ExtendScript API wrapper
│   │   ├── project-reader.js    # Read current project structure → abstract model
│   │   ├── timeline-writer.js   # Write abstract model → Premiere timeline
│   │   └── prproj-generator.js  # Generate .prproj for complex operations
│   ├── ui/
│   │   ├── chat-panel.js        # Conversational UI (user ↔ agent)
│   │   ├── timeline-preview.js  # Visual preview of proposed changes
│   │   └── progress-panel.js    # Job progress (analysis, transcription)
│   └── core/                    # Symlinked/bundled shared core
├── backend/
│   ├── server.py                # Local Python server for LLM + analysis
│   └── adapters/
│       └── premiere.py          # Premiere-specific translation layer
└── bin/
    ├── ffmpeg
    ├── ffprobe
    └── jq
```

### 2.3 Capability Mapping

| SKILL.md Capability | Premiere Integration Path | Notes |
|---------------------|--------------------------|-------|
| Read project structure | UXP DOM API (`app.project`, `sequences`, `tracks`, `clips`) | Full read access available |
| Add clips to timeline | ExtendScript `insertClip()` / `overwriteClip()` | UXP doesn't have this yet |
| Move clips between tracks | Not possible via any API | Use .prproj generation + reimport |
| Set clip volume | ExtendScript `clip.components` | Access via audio component |
| Set clip speed | Not possible via API | Use .prproj generation |
| Add transitions | Not possible via API | Use .prproj generation |
| Add markers | UXP `sequence.markers.createMarker()` | Supported |
| Add captions | Not possible via API | Use .prproj generation (CEA-708) |
| Read/write metadata | UXP metadata API | Supported |
| Import media | UXP `app.project.importFiles()` | Supported |
| Export/render | UXP encoder API | Supported |
| Apply effects | ExtendScript `clip.components` | Limited |
| Create bins | Not possible via API | Use .prproj `create_bin` |
| Multicam | Not possible via API | Use .prproj `set_multicam` + `add_sequence_clip` |

**Strategy:** For any operation marked "Not possible via API," the agent:
1. Reads the current project state via UXP DOM
2. Generates the changes as a .prproj file
3. Imports the .prproj (Premiere supports importing sequences from other .prproj files via Media Browser)
4. Or: generates a fresh .prproj with the complete timeline and the user opens it

### 2.4 Premiere-Specific Considerations

- **Version targeting:** The .prproj generator already supports `--premiere-version` for targeting specific Premiere builds. The adapter auto-detects the installed version via `caltools premiere-versions`.
- **Media relinking:** When generating a .prproj, source paths must resolve on the user's machine. The adapter uses absolute paths from the workspace's `source/` symlinks.
- **Backup discipline:** Before any .prproj edit, backup the original. Already encoded in Part 38.
- **Validation:** Run `caltools prproj validate` after any generation to catch cross-reference errors before the user opens it.

---

## Phase 3: DaVinci Resolve Adapter

### 3.1 Extension Architecture

**Primary: Python script running as a local server** — Resolve's scripting API is accessed via Python (or Lua). The API requires a running Resolve instance and the paid Studio version. The script connects to Resolve via `DaVinciResolveScript` module, which communicates with the running Resolve process.

**Complement: FCPXML/OTIO import** — For operations the scripting API can't do (moving clips, complex timeline construction), generate FCPXML or OTIO and import via `MediaPool.ImportTimelineFromFile()`. Resolve supports both formats natively.

### 3.2 Adapter Design

```
resolve-adapter/
├── resolve_agent.py           # Main entry point, connects to Resolve
├── src/
│   ├── api/
│   │   ├── resolve-bridge.py    # Resolve scripting API wrapper
│   │   ├── project-reader.py    # Read Resolve project → abstract model
│   │   ├── timeline-writer.py   # Write abstract model → Resolve timeline
│   │   ├── fcpxml-generator.py  # Generate FCPXML for complex operations
│   │   └── otio-generator.py    # Generate OTIO as alternative interchange
│   ├── ui/
│   │   ├── web-panel/           # Web-based UI (Resolve has no native panel API)
│   │   │   ├── index.html
│   │   │   └── app.js
│   │   └── terminal-ui.py       # Fallback CLI interface
│   └── core/                    # Shared core
├── backend/
│   ├── server.py                # Local server for LLM + analysis
│   └── adapters/
│       └── resolve.py           # Resolve-specific translation layer
└── bin/
    ├── ffmpeg
    ├── ffprobe
    └── jq
```

### 3.3 Capability Mapping

| SKILL.md Capability | Resolve Integration Path | Notes |
|---------------------|--------------------------|-------|
| Read project structure | `GetCurrentProject()`, `GetCurrentTimeline()`, `GetItemListInTrack()` | Full read access (Studio only) |
| Add clips to timeline | `MediaPool.AppendToTimeline(clipInfo)` | Supports track index, start/end frame, record frame |
| Move clips | Not possible via API | Use FCPXML reimport |
| Create timelines | `MediaPool.CreateTimelineFromClips()` or `CreateEmptyTimeline()` | Supported |
| Set clip volume | Not reliably via API | Volume stored in binary EffectFiltersBA blob |
| Add transitions | Not possible via API | Use FCPXML import |
| Add markers | `Timeline.AddMarker()`, `MediaPoolItem.AddMarker()` | Supported |
| Add captions/subtitles | `Timeline.CreateSubtitlesTrack()`, `InsertSubtitleSegment()` | Supported in v18.5+ |
| Import media | `MediaPool.ImportMedia()` | Supported |
| Export/render | `project.AddRenderJob()`, `project.StartRendering()` | Full render queue access |
| Manage bins | `MediaPool.AddSubFolder()`, `MoveClips()` | Supported |
| Read .drp files | Unzip + parse XML (already in SKILL.md Part 48) | No Resolve needed |
| Multicam | `MediaPool.CreateTimelineFromClips()` with multicam settings | Limited API support |

### 3.4 Resolve-Specific Considerations

- **Studio requirement:** The scripting API only works with DaVinci Resolve Studio (paid). The free version has no API access. The adapter must detect this and inform the user.
- **Python version:** Resolve requires Python 3.10–3.12 specifically. Python 3.13+ causes crashes due to ABI changes with fusionscript. The adapter must bundle or validate the correct Python version.
- **No native panel UI:** Resolve doesn't have a panel/extension API like Premiere or FCP. The UI options are: (a) a web-based panel that opens in a browser alongside Resolve, (b) a standalone companion app, or (c) a terminal/CLI interface. Option (a) is recommended.
- **Frame-based timing:** Resolve's API uses frame numbers, not seconds. The adapter must convert all of the core's second-based timing to frames using the timeline's frame rate.
- **`fu.GetCurrentComp()` returns None** unless the Fusion page has been visited. Standard workaround: open Fusion page via script before accessing compositions.
- **First `AddRenderJob()` call can fail silently** in a new project. Add retry with short delay.
- **Mixed units in .drp files:** Start/Duration/In are in frames, MediaStartTime is in seconds. Already covered in Part 48.
- **Double-colon XML tags:** Resolve's XML uses `<ListMgt::LmVersionTable>` which breaks standard parsers. Use regex extraction (Part 48).

---

## Phase 4: Final Cut Pro Adapter

### 4.1 Extension Architecture

**Primary: Workflow Extension (Swift/SwiftUI)** — Apple's official extension mechanism for FCP. Built as a macOS app with a Workflow Extension target in Xcode. Appears as a panel inside FCP's interface. Can read timeline data via the ProVideo framework.

**Complement: FCPXML generation** — For all timeline construction operations, generate FCPXML and import into FCP via File > Import > XML. This is FCP's native interchange format and supports the full data model (clips, transitions, effects, captions, markers, roles, compound clips).

### 4.2 Adapter Design

```
fcp-adapter/
├── FCPAgent.xcodeproj          # Xcode project
├── FCPAgent/                   # macOS app target
│   ├── FCPAgentApp.swift
│   ├── ContentView.swift       # Main app UI (SwiftUI)
│   └── Backend/
│       ├── CoreBridge.swift     # Calls Python core via Process/pipe
│       ├── FCPXMLGenerator.swift # Generate FCPXML from abstract model
│       └── AnalysisManager.swift # Media analysis coordination
├── FCPAgentExtension/          # Workflow Extension target
│   ├── ExtensionViewController.swift
│   ├── TimelineReader.swift    # Read FCP timeline → abstract model
│   └── Info.plist
├── Shared/
│   ├── AbstractTimeline.swift  # Swift model matching core's abstract model
│   ├── FCPXMLParser.swift      # Parse FCPXML → abstract model
│   └── FCPXMLWriter.swift      # Write abstract model → FCPXML
├── core/                       # Bundled Python core
└── bin/
    ├── ffmpeg
    ├── ffprobe
    └── jq
```

### 4.3 Capability Mapping

| SKILL.md Capability | FCP Integration Path | Notes |
|---------------------|----------------------|-------|
| Read timeline structure | ProVideo framework (workflow extension API) | Read-only timeline access |
| Add clips to timeline | FCPXML import | No live API for timeline mutation |
| Move/trim clips | FCPXML import (replace timeline) | No live API |
| Set clip volume | FCPXML `<adjust-volume>` element | Via FCPXML |
| Add transitions | FCPXML `<transition>` element | Full support in FCPXML |
| Add markers | FCPXML `<marker>` element | Full support |
| Add captions | FCPXML `<caption>` element | Full support |
| Import media | Workflow extension media exchange API | Supported |
| Export/render | Apple Compressor integration or `fcpxmld` | Limited |
| Manage events/libraries | FCPXML `<event>`, `<library>` | Via FCPXML import |
| Roles (audio lanes) | FCPXML `<audio-role-source>` | FCP-specific concept |
| Compound clips | FCPXML `<mc-clip>`, `<sync-clip>` | Full support |
| Multicam | FCPXML `<mc-source>`, `<mc-clip>` | Full FCPXML support |

### 4.4 FCPXML Deep-Dive

FCPXML is the critical technology for FCP integration. Unlike Premiere (where .prproj is already implemented) and Resolve (where the live API handles most operations), FCP's entire write path goes through FCPXML.

**FCPXML version targeting:**
- v1.10+ required for object tracking and Cinematic mode (FCP 10.6+)
- v1.11 is current (FCP 11.0+)
- Target v1.10 for broadest compatibility, v1.11 for latest features

**FCPXML structure:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fcpxml>
<fcpxml version="1.11">
  <resources>
    <format id="r1" frameDuration="1/30s" width="1920" height="1080"/>
    <asset id="r2" src="file:///path/to/clip.mp4" start="0s" duration="120s"
           hasVideo="1" hasAudio="1" audioSources="1" audioChannels="2"/>
  </resources>
  <library>
    <event name="My Event">
      <project name="My Project">
        <sequence format="r1" duration="60s">
          <spine>
            <asset-clip ref="r2" offset="0s" duration="10s" start="5s">
              <adjust-volume amount="-6dB"/>
              <adjust-transform position="0 100" scale="1.5 1.5"/>
            </asset-clip>
            <transition name="Cross Dissolve" duration="1s"/>
            <asset-clip ref="r2" offset="10s" duration="15s" start="30s"/>
          </spine>
        </sequence>
      </project>
    </event>
  </library>
</fcpxml>
```

**Key FCPXML concepts that differ from .prproj:**
- **Spine-based model:** FCP uses a `<spine>` (primary storyline) with clips laid sequentially. Connected clips (B-roll, titles) attach to spine clips, not to tracks. This is fundamentally different from the track-based model in Premiere/Resolve.
- **Rational time:** All durations are expressed as fractions (`1001/30000s` for 29.97fps) rather than floating-point seconds. The FCPXML generator must convert the core's float seconds to rational time.
- **Roles instead of tracks:** FCP uses roles (Dialogue, Music, Effects, Video) rather than numbered tracks. Audio clips can have multiple roles. The adapter must map the core's track model to roles.
- **Assets as resources:** Media files are declared as `<asset>` elements in `<resources>`, then referenced by `ref` attribute in clips. This is similar to .prproj's media pool.
- **Connected clips:** B-roll and overlay clips connect to a point on the primary storyline clip rather than sitting on an independent track. The adapter must translate V2+ clips into connected clips.

### 4.5 FCP-Specific Considerations

- **macOS only:** FCP runs only on macOS. The adapter is a native macOS app (Swift/SwiftUI).
- **Workflow extension limitations:** The ProVideo framework provides read-only timeline access. All timeline modifications must go through FCPXML import. The extension can read the current timeline state, send it to the core for processing, generate FCPXML, and prompt the user to import.
- **Library/Event model:** FCP organizes media into Libraries > Events > Projects. The FCPXML generator must create a library structure. The adapter should detect the user's active library and event.
- **Magnetic timeline:** FCP's timeline is "magnetic" — clips snap together and ripple automatically. The FCPXML `<spine>` element handles this natively. The adapter doesn't need to manage gap clips the way Premiere/Resolve do.
- **App Store distribution:** FCP workflow extensions can be distributed via the Mac App Store, providing a natural distribution channel.

---

## Phase 5: FCPXML Generator (New Component)

This is the most significant new engineering work. The existing `caltools sequence-export-premiere` generates .prproj files. An equivalent FCPXML generator is needed.

### 5.1 Translation from Abstract Model to FCPXML

| Abstract Model Concept | FCPXML Element | Translation Notes |
|------------------------|----------------|-------------------|
| Timeline | `<sequence>` inside `<project>` | Map fps to `frameDuration` as rational |
| V1 clips | `<asset-clip>` in `<spine>` | Sequential in primary storyline |
| V2+ clips | `<asset-clip>` connected to spine clip | Use `offset` relative to parent clip |
| Audio clips | `<asset-clip>` with audio role | Map track to role |
| Trim points | `start` and `duration` attributes | Convert seconds to rational time |
| Transform | `<adjust-transform>` child element | Scale, position, rotation |
| Volume | `<adjust-volume>` child element | dB to FCP's dB format |
| Speed | `<timeMap>` or `rate` attribute | FCP uses time remapping |
| Fade in/out | `<adjust-volume>` with keyframes | Ramp from -96dB to target |
| Transition | `<transition>` between clips in spine | Name must match FCP's built-in list |
| Caption | `<caption>` element | FCP has native caption support |
| Marker | `<marker>` child of clip | Position relative to clip start |
| Crop | `<adjust-crop>` child element | FCP uses different crop model |

### 5.2 Rational Time Library

FCP uses rational time everywhere. Need a utility that converts:
- `5.0 seconds` → `"5s"` or `"150/30s"` at 30fps
- `0.033367s` → `"1001/30000s"` for 29.97fps
- Frame counts to rational durations

### 5.3 Validation

Build an FCPXML validator that:
1. Validates against the FCPXML DTD (Apple publishes these)
2. Checks all `ref` attributes point to declared resources
3. Verifies rational time values are correct for the format's frame rate
4. Tests import into FCP on a CI Mac (automated smoke test)

---

## Phase 6: UI/UX Design

### 6.1 Shared UI Principles

All three adapters share the same interaction model — a conversational panel where the user describes what they want and the agent executes it. The panel is adapted to each NLE's extension framework but the UX is consistent.

```
┌─────────────────────────────────┐
│  Agent                     ≡    │
├─────────────────────────────────┤
│                                 │
│  Agent: I analyzed your 12      │
│  clips. Found 8 usable takes,  │
│  3 B-roll shots, 1 unusable    │
│  (blown exposure). Ready to    │
│  build a stringout?            │
│                                 │
│  User: Yes, start with the     │
│  strongest hook                │
│                                 │
│  Agent: Built a 45s stringout. │
│  [View in timeline]            │
│  Strongest hook is the         │
│  product close-up from         │
│  clip_003. Want me to add      │
│  transitions?                  │
│                                 │
├─────────────────────────────────┤
│  ┌───────────────────────────┐  │
│  │ Type a message...     ⏎  │  │
│  └───────────────────────────┘  │
│  [Attach Media]  [Analyze All]  │
└─────────────────────────────────┘
```

### 6.2 Platform-Specific UI

| Platform | UI Technology | Panel Location |
|----------|---------------|----------------|
| Premiere Pro | UXP (HTML/CSS/JS) | Docked panel in workspace |
| DaVinci Resolve | Web app (HTML/CSS/JS) | Companion browser window or floating panel |
| Final Cut Pro | SwiftUI | Workflow extension panel (right side) |

### 6.3 Key UI Features

- **Chat interface** — Natural language input, agent responses with linked files
- **Progress indicators** — Analysis/transcription job progress bars
- **Timeline preview** — Before applying changes, show a miniature visual of what will change
- **Undo integration** — Each NLE has its own undo system. The agent's operations should be undoable:
  - Premiere: UXP operations participate in undo stack
  - Resolve: Script operations are undoable via Edit > Undo
  - FCP: FCPXML imports create new events/projects that can be deleted

---

## Phase 7: Testing Strategy

### 7.1 Core Tests

- Unit tests for every transform calculation (fit/fill/subject reframe)
- Unit tests for rational time conversion
- Integration tests for abstract model → .prproj / FCPXML / OTIO round-trips
- Workflow tests for complete selects/stringout/ad-creation pipelines

### 7.2 Per-NLE Tests

- **Premiere:** Generate .prproj, open in Premiere, verify clips/transitions/captions render correctly. Automate with ExtendScript.
- **Resolve:** Generate FCPXML, import via API, verify timeline structure matches. Automate with Python scripting API.
- **FCP:** Generate FCPXML, import via CLI (`fcpxmld` bundle), verify project structure. Automate with `fcpxml` command-line tools.

### 7.3 Cross-NLE Round-Trip Tests

- Build a timeline in the core → export to all three formats → import into each NLE → verify equivalent structure
- Test the same 10 representative workflows across all three NLEs

---

## Phase 8: Distribution

| Platform | Distribution Channel | Package Format |
|----------|---------------------|----------------|
| Premiere Pro | Adobe Exchange / direct download | .ccx (UXP plugin package) |
| DaVinci Resolve | Direct download / Resolve script install | Python package + launcher app |
| Final Cut Pro | Mac App Store | .app with Workflow Extension |

---

## Phased Delivery Roadmap

### Milestone 1: Core Extraction + Premiere Adapter
- Extract shared core from Wideframe/caltools
- Build UXP panel with chat UI
- Wire ExtendScript bridge for timeline manipulation
- Integrate existing .prproj generator
- Ship: Premiere users get the full SKILL.md intelligence as a native panel

### Milestone 2: FCPXML Generator + Final Cut Pro Adapter
- Build FCPXML generator (the biggest new engineering lift)
- Build rational time library
- Build Swift workflow extension with SwiftUI chat panel
- Wire FCPXML import flow
- Ship: FCP users get full agent intelligence via FCPXML interchange

### Milestone 3: DaVinci Resolve Adapter
- Build Python scripting bridge
- Build companion web UI
- Wire FCPXML/OTIO import for operations the API can't do
- Handle Studio-only requirement gracefully
- Ship: Resolve Studio users get full agent intelligence

### Milestone 4: Cross-NLE Features
- OpenTimelineIO (OTIO) as universal interchange format
- Cross-NLE project migration (Premiere → FCP, Resolve → Premiere, etc.)
- Shared workspace that works across all three NLEs
- Unified cloud storage integration across all adapters

---

## Risk Register

| Risk | Impact | Mitigation |
|------|--------|------------|
| Premiere UXP API still lacks `insertClip` | Can't add clips via live API | ExtendScript bridge as fallback; .prproj generation for complex operations |
| Resolve scripting requires paid Studio | Free Resolve users locked out | Clear messaging; offer FCPXML-only mode for free version |
| FCP workflow extension is read-only for timeline | Can't modify timeline live | FCPXML is the write path — this is by design |
| FCPXML spine model vs track model mismatch | Complex translation for multi-track timelines | V2+ clips become connected clips; audio tracks become roles; build comprehensive test suite |
| Python version sensitivity for Resolve | Wrong Python version crashes Resolve | Bundle correct Python (3.10-3.12); validate at startup |
| Adobe deprecates ExtendScript (Sept 2026) | Lose timeline manipulation fallback | Monitor UXP API releases; push Adobe for missing APIs; .prproj generation covers most gaps |
| Apple changes FCPXML DTD | Generated FCPXML may not import | Pin to stable DTD version; add DTD validation in CI |
| LLM latency affects interactive feel | User waits for agent response | Stream responses; use fast model for simple operations; cache analysis results aggressively |

---

## What Stays the Same vs What Changes

### Stays the Same (from SKILL.md)
- All 56 Parts of operational knowledge
- Workspace structure (source/, bins/, sequences/, analysis/, renders/)
- BRIEF.md system
- Media analysis pipeline (Gemini, AssemblyAI, ffprobe)
- Cloud storage integrations (Dropbox, GDrive, Frame.io, B2)
- Media generation (Sora 2, Veo, ElevenLabs, NanoBanana)
- Transform calculations (fit/fill, subject reframing)
- Behavioral decision trees (act vs ask, ambiguous instructions)
- Ad creation guidelines
- Selects/stringout workflow
- Multicam sync workflow
- Iterative editing patterns

### Changes
- **Sequence format:** Instead of `.wfseq.json`, the agent reads/writes the NLE's native format directly
- **Rendering:** Instead of `sequence-render-final`, the agent triggers the NLE's own render pipeline
- **Timeline viewer:** Instead of Wideframe's built-in viewer, the user sees changes in the NLE's own timeline
- **UI:** Instead of a standalone app, the agent lives inside the NLE as a panel/extension
- **Export:** Instead of "export to Premiere," the agent IS in Premiere (or Resolve, or FCP) — the timeline is the deliverable

---

## Summary

The core insight is that SKILL.md's intelligence is NLE-agnostic. The 56 Parts describe *how to think about video editing* — not how to operate a specific tool. The transform math, the selects workflow, the multicam sync logic, the ad creation guidelines, the BRIEF.md system — all of this transfers directly.

What's NLE-specific is the *hands* — how you physically add a clip to a timeline, how you set a transition, how you export. Each NLE exposes this differently (UXP + ExtendScript + .prproj for Premiere, Python API + FCPXML for Resolve, Workflow Extension + FCPXML for FCP), so each adapter translates the same core intelligence into the NLE's native operations.

The biggest engineering lift is the FCPXML generator — it's the new component that doesn't exist today and is critical for both FCP and Resolve. The .prproj generator already exists and is battle-tested. Once FCPXML generation works, all three NLEs are covered.
