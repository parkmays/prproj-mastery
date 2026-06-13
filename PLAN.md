# Plan: Native NLE Plugins for Premiere Pro, DaVinci Resolve, and Final Cut Pro

## Executive Summary

SKILL.md is an 11,680-line operational cookbook that encodes how an AI video editing agent thinks, decides, and acts. Today it runs inside Wideframe (a standalone app with its own sequence format and `caltools` CLI). The goal is to bring this same intelligence directly into the three major NLEs — Premiere Pro, DaVinci Resolve, and Final Cut Pro — as **native plugins** that live inside each editor and operate on its own timeline, media pool, and project structure.

This is not a port. Each NLE has a fundamentally different extension architecture, API surface, and data model. The plan decomposes the work into a **shared core** (the "brain"), a **local backend server**, and three **platform-specific plugins** (the "hands"). The UI follows Apple's design philosophy — simple, intuitive, minimal chrome — with an agentic chat interface, collapsible sidebars, and contextual inspectors.

### Design Philosophy

**Simple but powerful.** The interface should feel like iMessage meets Finder — familiar interaction patterns, zero learning curve, progressive disclosure of advanced features. A first-time user types "organize my footage" and the agent handles everything. A power user pins workspace panels, customizes sidebar views, and chains complex workflows.

**Plugin-first, not standalone.** The agent lives inside the NLE. The user never leaves their editing environment. Every operation — from analyzing footage to building a stringout — happens through a panel docked in their workspace.

**Graceful degradation.** Every operation has a primary path, a fallback, and a last resort. If the live API can't add a clip, generate a project file. If project file generation fails, export OTIO. If the NLE isn't running, switch to offline mode. The user's work never stops.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                        Local Backend Server                          │
│                     (runs on user's machine)                         │
│                                                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌───────────────┐ ┌────────────┐ │
│  │  LLM Engine  │ │  Media       │ │  Workflow     │ │  Project   │ │
│  │  (Claude     │ │  Analysis    │ │  Engine       │ │  State     │ │
│  │   Opus /     │ │  Pipeline    │ │  (56 Parts →  │ │  Manager   │ │
│  │   Sonnet)    │ │  (Gemini,    │ │   decision    │ │  (BRIEF,   │ │
│  │              │ │   Assembly,  │ │   trees)      │ │   analysis │ │
│  │              │ │   ffmpeg)    │ │               │ │   cache)   │ │
│  └──────────────┘ └──────────────┘ └───────────────┘ └────────────┘ │
│  ┌──────────────┐ ┌──────────────┐ ┌───────────────┐ ┌────────────┐ │
│  │  Cloud       │ │  Generation  │ │  Abstract     │ │  Auth &    │ │
│  │  Storage     │ │  (Sora 2,   │ │  Timeline     │ │  API Key   │ │
│  │  (Dropbox,   │ │   Veo 3.1,  │ │  Model        │ │  Manager   │ │
│  │   GDrive,    │ │   Eleven-   │ │  (canonical   │ │  (Keychain │ │
│  │   Frame.io,  │ │   Labs,     │ │   interchange │ │   -backed) │ │
│  │   B2)        │ │   OpenAI)   │ │   format)     │ │            │ │
│  └──────────────┘ └──────────────┘ └───────────────┘ └────────────┘ │
│                                                                      │
│  REST API (localhost:PORT) + WebSocket (real-time updates)           │
└───────────────────────┬──────────────────────────────────────────────┘
                        │
            ┌───────────┼───────────┐
            │           │           │
   ┌────────▼──────┐ ┌──▼────────┐ ┌▼──────────────┐
   │  Premiere Pro │ │  DaVinci  │ │  Final Cut Pro │
   │  Plugin       │ │  Resolve  │ │  Plugin        │
   │               │ │  Plugin   │ │                │
   │  UXP Panel    │ │  Python   │ │  Workflow      │
   │  (HTML/CSS/   │ │  Script   │ │  Extension     │
   │   JS)         │ │  Module   │ │  (Swift/       │
   │               │ │           │ │   SwiftUI)     │
   │  ExtScript    │ │  Resolve  │ │                │
   │  Bridge       │ │  Scripting│ │  FCPXML        │
   │  (fallback)   │ │  API      │ │  Generator     │
   │               │ │           │ │                │
   │  .prproj      │ │  FCPXML / │ │  ProVideo      │
   │  Generator    │ │  OTIO     │ │  Framework     │
   │  (batch ops)  │ │  Import   │ │  (read-only)   │
   └───────────────┘ └───────────┘ └────────────────┘
```

### Core Principle: Three-Tier Fallback Per NLE

Every operation on every NLE has three integration tiers:

| Tier | Method | Speed | Capability | When to Use |
|------|--------|-------|------------|-------------|
| **Primary** | NLE's live API | Instant | Partial — limited by API gaps | Simple, single operations |
| **Fallback** | File interchange (.prproj / FCPXML / OTIO) | 2-5s | Full — complete data model access | Complex operations, batch work |
| **Last Resort** | Export + manual reimport | 10-30s | Full | When primary and fallback both fail |

The agent selects the tier automatically based on what the operation requires. The user never sees or chooses the integration path.

---

## Local Backend Server

### Why a Local Backend

The plugin UIs are thin clients — they handle presentation and NLE-specific API calls. The "brain" runs as a local server on the user's machine for three reasons:

1. **NLE plugins have restricted runtimes.** UXP can't spawn subprocesses, call system APIs, or run Python. Swift workflow extensions are sandboxed. Resolve scripts can only call Resolve API methods. A local server sidesteps all of these constraints.

2. **Shared state.** Analysis results, transcripts, BRIEF.md, workspace state, and job queues are shared across NLEs. A user can analyze footage in Premiere, switch to Resolve, and the analysis is already available.

3. **Long-running operations.** Media analysis, transcription, AI generation, and cloud uploads run for minutes. Plugin runtimes can be killed at any time (panel closed, NLE crashed). The backend survives and resumes.

### Server Architecture

```
backend/
├── server.py                   # FastAPI app, binds to localhost:PORT
├── api/
│   ├── chat.py                 # POST /chat — LLM conversation endpoint
│   ├── analysis.py             # POST /analyze, GET /jobs/{id}
│   ├── transcription.py        # POST /transcribe
│   ├── generation.py           # POST /generate/{type} (video, image, audio, music)
│   ├── workspace.py            # CRUD for workspaces, BRIEF.md
│   ├── timeline.py             # Abstract timeline operations
│   ├── cloud.py                # Cloud storage ops (Dropbox, GDrive, Frame.io, B2)
│   └── export.py               # Generate .prproj, FCPXML, OTIO
├── core/
│   ├── workflow_engine.py      # Multi-step workflow orchestration
│   ├── decision_trees.py       # Behavioral decisions (act vs ask, fit vs fill)
│   ├── transform_calculator.py # Fit/fill scaling, subject reframing with bbox
│   ├── brief_manager.py        # BRIEF.md CRUD + editing instruction enforcement
│   ├── analysis_pipeline.py    # Content analysis, transcription, adaptive analysis
│   ├── job_manager.py          # Async job lifecycle, concurrency, retry
│   ├── selects_engine.py       # Selects/stringout workflow logic
│   ├── ad_engine.py            # Ad creation workflow (hook/body/CTA, brand rules)
│   ├── multicam_engine.py      # Multi-camera pairing, sync, stringout
│   └── image_organizer.py      # Photo culling, deduplication, categorization
├── models/
│   ├── abstract_timeline.py    # Canonical data model
│   ├── workspace.py            # Workspace model
│   └── media.py                # Media metadata model
├── adapters/
│   ├── premiere.py             # Premiere-specific translation layer
│   ├── resolve.py              # Resolve-specific translation layer
│   └── fcp.py                  # FCP-specific translation layer
├── generators/
│   ├── prproj_generator.py     # Abstract model → .prproj
│   ├── fcpxml_generator.py     # Abstract model → FCPXML
│   └── otio_generator.py       # Abstract model → OTIO
├── auth/
│   ├── keychain.py             # macOS Keychain integration for API keys
│   ├── api_keys.py             # Key validation, rotation
│   └── cloud_auth.py           # OAuth flows for cloud services
└── bin/
    ├── ffmpeg                  # Bundled binary
    ├── ffprobe                 # Bundled binary
    ├── jq                      # Bundled binary
    └── yt-dlp                  # Bundled binary
```

### API Contract

The backend exposes a REST + WebSocket API on `localhost`:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/chat` | POST (streaming) | Send user message, receive streamed agent response |
| `/chat/history` | GET | Retrieve conversation history for session |
| `/analyze` | POST | Submit media for content analysis (returns job ID) |
| `/transcribe` | POST | Submit media for transcription (returns job ID) |
| `/jobs/{id}` | GET | Poll job status |
| `/jobs/{id}/cancel` | POST | Cancel running job |
| `/workspace` | CRUD | Create, read, update workspaces |
| `/workspace/{id}/brief` | GET/PUT | Read/write BRIEF.md |
| `/timeline/read` | POST | Read NLE timeline → abstract model (adapter-specific) |
| `/timeline/write` | POST | Write abstract model → NLE timeline (adapter-specific) |
| `/timeline/export` | POST | Generate .prproj / FCPXML / OTIO file |
| `/cloud/{service}` | Various | Cloud storage operations |
| `/generate/{type}` | POST | AI generation (video, image, audio, music) |
| `/settings` | GET/PUT | User preferences, notification settings |
| `/auth/keys` | GET/PUT/DELETE | API key management |
| `ws://localhost:PORT/events` | WebSocket | Real-time: job progress, agent typing, timeline changes |

### Communication Protocol

```
Plugin ←→ Backend: REST + WebSocket (localhost)
Backend ←→ LLM: Claude API (HTTPS, streamed)
Backend ←→ Analysis: Gemini API (HTTPS)
Backend ←→ Transcription: AssemblyAI / Gemini (HTTPS)
Backend ←→ Generation: Sora/Veo/ElevenLabs/OpenAI (HTTPS)
Backend ←→ Cloud: Dropbox/GDrive/Frame.io/B2 APIs (HTTPS)
Plugin ←→ NLE: Native API (in-process)
```

### Startup and Lifecycle

1. **Plugin opens** → Checks if backend is running on expected port
2. **Backend not running** → Plugin launches backend as a subprocess (or the backend is installed as a LaunchAgent for persistence)
3. **Backend starts** → Loads workspace state, analysis cache, API keys from Keychain
4. **Plugin connects** → WebSocket handshake, session initialization
5. **Plugin closes** → Backend keeps running (other NLE plugins may be connected)
6. **All plugins disconnect** → Backend shuts down after configurable idle timeout (default: 5 minutes)

---

## Abstract Timeline Model

The canonical data model that all three adapters translate to/from. This is the shared language between the core's intelligence and each NLE's native representation.

```python
@dataclass
class Timeline:
    name: str
    width: int              # e.g., 1920
    height: int             # e.g., 1080
    fps: Fraction           # e.g., Fraction(30000, 1001) for 29.97
    sample_rate: int        # e.g., 48000
    tracks: list[Track]
    markers: list[Marker]
    captions: list[Caption]

@dataclass
class Track:
    id: str
    kind: Literal["video", "audio"]
    index: int              # V1=1, V2=2, A1=1, A2=2
    clips: list[Clip]
    transitions: list[Transition]

@dataclass
class Clip:
    id: str
    source_path: str        # Absolute path to media file
    track_id: str
    position_seconds: float # Timeline position
    duration_seconds: float # Duration on timeline (after speed)
    trim_start_seconds: float
    trim_end_seconds: float
    source_width: int
    source_height: int
    source_fps: float
    source_rotation: int    # 0, 90, 180, 270
    transform: Transform
    volume_db: float        # 0.0 = unity
    pan: float              # -1.0 (left) to 1.0 (right)
    speed: float            # 1.0 = normal
    opacity: float          # 0.0 to 1.0
    interpret_fps: float | None
    fade_in_seconds: float
    fade_out_seconds: float
    color_correction: ColorCorrection | None
    link_id: str | None     # Shared ID for paired V/A clips

@dataclass
class Transform:
    scale_x: float          # 1.0 = 100%
    scale_y: float
    position_x: float       # 0.0 = center
    position_y: float
    rotation: float         # degrees
    anchor_x: float
    anchor_y: float

@dataclass
class Transition:
    id: str
    from_clip_id: str
    to_clip_id: str
    type: str               # "cross-dissolve", "dip-to-black", etc.
    duration_seconds: float
    alignment: str          # "center", "start", "end"

@dataclass
class Caption:
    id: str
    text: str
    start_seconds: float
    end_seconds: float
    font_family: str
    font_size: int
    font_weight: str
    fill_color: str         # hex
    stroke_color: str | None
    stroke_width: float
    background_color: str | None
    position_x: float
    position_y: float
    alignment: str          # "left", "center", "right"

@dataclass
class Marker:
    id: str
    name: str
    color: str
    position_seconds: float
    duration_seconds: float
    notes: str

@dataclass
class ColorCorrection:
    exposure: float         # EV
    contrast: float         # -100 to 100
    saturation: float       # 0.0 to 2.0
    temperature: float      # Kelvin shift
    tint: float             # Green/magenta shift
```

### Translation Rules

| Abstract Model | Premiere (.prproj) | Resolve (API / .drp) | FCP (FCPXML) |
|----------------|-------------------|---------------------|--------------|
| `position_seconds` | `InPoint` (ticks) | `Start` (frames) | `offset` (rational time) |
| `trim_start_seconds` | `ClipIn` (ticks) | `In` (frames) | `start` (rational time) |
| `duration_seconds` | `OutPoint - InPoint` (ticks) | `Duration` (frames) | `duration` (rational time) |
| `volume_db` | `10^((dB-15)/20)` internal scalar | Binary `EffectFiltersBA` blob | `<adjust-volume amount="XdB"/>` |
| `speed` | `<PlaybackSpeed>` | Speed ramp keyframes | `<timeMap>` or `rate` attribute |
| `V1 clips` | Track V1 clips | Track V1 clips | `<spine>` primary storyline |
| `V2+ clips` | Track V2+ clips | Track V2+ clips | Connected clips on spine |
| `audio tracks` | A1, A2, A3 tracks | A1, A2, A3 tracks | Audio roles (Dialogue, Music, Effects) |
| `transitions` | Plugin MatchName | N/A (via FCPXML import) | `<transition>` in spine |
| `captions` | CEA-708 caption track | Subtitle track | `<caption>` element |
| `markers` | Sequence markers | Timeline/clip markers | `<marker>` child of clip |
| `transform` | Motion effect properties | Inspector transform | `<adjust-transform>` |

---
## Premiere Pro Plugin

This section details the architecture, implementation, and edge cases for building a native UXP plugin for Adobe Premiere Pro that embeds the Wideframe AI video editing agent directly inside the NLE. The plugin provides a thin client UI panel while delegating all heavy processing (LLM inference, media analysis, transcription, sequence computation) to a local backend server communicating over REST and WebSocket on localhost.

### Extension Architecture

The plugin uses a three-tier execution model. Every editing operation attempts the highest-fidelity path first and falls back gracefully when an API is unavailable, incomplete, or would be unreliable for the specific operation.

#### UXP Panel (Primary)

Adobe graduated UXP (Unified Extensibility Platform) from beta status in Premiere Pro 25.6 (released Q1 2025). UXP replaces CEP (Common Extensibility Platform), which Adobe has deprecated with end-of-life scheduled for September 2026. All new extension development targets UXP exclusively.

UXP panels are built with standard web technologies (HTML, CSS, JavaScript) and run inside a Chromium-based rendering engine embedded in Premiere. Unlike CEP, UXP provides direct access to Premiere's host APIs through the `require("premierepro")` module without needing an intermediate Node.js runtime. UXP panels are sandboxed but can access the local filesystem through `require("uxp").storage` and make network requests to localhost.

Key UXP capabilities relevant to the plugin:
- **Project model read access**: `app.project`, sequence enumeration, track/clip inspection
- **Media import**: `app.project.importFiles()`, `app.project.importSequences()`
- **Marker manipulation**: `sequence.markers.createMarker()`, marker read/update/delete
- **Metadata read/write**: `ProjectItem.getProjectMetadata()`, `ProjectItem.setXMPMetadata()`
- **Export/render**: `app.encoder.encodeSequence()`, AME integration
- **Bin management**: `app.project.rootItem.createBin()`, item move, rename, delete
- **Event subscription**: `app.project.addEventListener()` for project change notifications

What UXP does **not** yet expose (as of Premiere 26.x):
- `insertClip()` / `overwriteClip()` — no timeline clip insertion API
- Per-clip effect parameter manipulation (effects can be applied but not parameterized)
- Per-clip speed/time-remapping
- Transition creation or removal
- Caption/subtitle track manipulation
- Clip transform (motion/position/scale/rotation) modification
- Audio clip volume/pan keyframing

These gaps are significant and motivate the ExtendScript bridge and .prproj generation fallbacks.

#### ExtendScript Bridge (Fallback)

ExtendScript is Premiere's legacy scripting engine (based on ECMAScript 3 with Adobe extensions). It has been part of Premiere since CS6 and exposes a broader, more mature API surface than UXP. While Adobe has announced plans to deprecate ExtendScript alongside CEP (target: September 2026), the timeline manipulation APIs it provides have no UXP equivalent today.

From a UXP panel, ExtendScript can be invoked via:

```javascript
const { script } = require("uxp");
const result = await script.executeScript({
  script: extendScriptCode,    // String of ExtendScript to execute
  engine: "main"               // Target the main ExtendScript engine
});
```

Critical ExtendScript APIs for the plugin:
- `sequence.insertClip(projectItem, time, trackIndex, overwrite)` — insert clip at timeline position
- `sequence.overwriteClip(projectItem, time)` — overwrite clip at timeline position
- `clip.start`, `clip.end`, `clip.inPoint`, `clip.outPoint` — read/write clip timing
- `clip.speed` — set clip playback speed
- `clip.components` — access effects, motion, opacity components
- `clip.components[0].properties` — read/write component properties (volume, position, scale, rotation)
- `ProjectItem.setScaleToFrameSize()` — auto-scale media to sequence dimensions

#### .prproj File Generation (Batch Fallback)

For complex batch operations where live API calls would be unreliable, slow, or impossible (e.g., 30-clip stringouts, full multicam layouts, sequences with transitions + captions + markers), the plugin falls back to generating a `.prproj` file using the existing caltools infrastructure. This is a battle-tested code path already handling production workloads.

The .prproj generation fallback works by:
1. Building the desired state as a Wideframe sequence JSON
2. Exporting to `.prproj` via `caltools sequence-export-premiere` or constructing via `caltools prproj create` + `caltools prproj edit`
3. Importing the generated `.prproj` back into the active project using Premiere's `app.project.importSequences()` (available in UXP) or ExtendScript's `app.project.importFiles()`
4. Relinking media paths as needed

This fallback is the only option for operations that neither UXP nor ExtendScript can perform, and it is the preferred path for batch operations where atomicity matters (all 30 clips land correctly or none do).

---

### Plugin Directory Structure

```
com.wideframe.premiere-agent/
├── manifest.json                       # UXP plugin manifest (plugin ID, version, host requirements)
├── plugin/
│   ├── index.html                      # Main panel entry point
│   ├── index.js                        # Panel bootstrap, backend connection, event loop
│   ├── styles/
│   │   ├── main.css                    # Core layout and theme
│   │   ├── chat.css                    # Chat interface styles
│   │   ├── spectrum.css                # Adobe Spectrum design system tokens
│   │   └── timeline-preview.css        # Inline timeline visualization
│   ├── components/
│   │   ├── ChatPanel.js                # Main chat UI component
│   │   ├── MessageBubble.js            # Individual message rendering (markdown, code, media)
│   │   ├── InputBar.js                 # User input with attachment support
│   │   ├── ConnectionStatus.js         # Backend connection indicator
│   │   ├── ProgressOverlay.js          # Job progress (analysis, render, generation)
│   │   ├── TimelinePreview.js          # Lightweight timeline strip visualization
│   │   ├── MediaBrowser.js             # Browse workspace bins/source inside panel
│   │   └── SettingsPanel.js            # Plugin preferences and backend config
│   ├── core/
│   │   ├── BackendClient.js            # REST + WebSocket client for localhost backend
│   │   ├── PremiereAPI.js              # UXP host API wrapper (read project, import, export)
│   │   ├── ExtendScriptBridge.js       # ExtendScript execution layer with error handling
│   │   ├── TimelineTranslator.js       # Abstract timeline model <-> Premiere native model
│   │   ├── CapabilityRouter.js         # Routes operations through 3-tier fallback chain
│   │   ├── MediaLinker.js              # Resolve workspace symlinks to absolute paths for Premiere
│   │   ├── ProjectSync.js             # Bidirectional sync: Premiere state <-> backend state
│   │   ├── EventBus.js                 # Internal pub/sub for decoupled component communication
│   │   └── Logger.js                   # Structured logging for debugging
│   ├── extendscript/
│   │   ├── insertClip.jsx              # Insert/overwrite clip on timeline
│   │   ├── setClipProperties.jsx       # Volume, speed, opacity, transform
│   │   ├── addTransition.jsx           # Apply transition between clips
│   │   ├── readTimeline.jsx            # Deep-read current sequence state
│   │   ├── clipTransform.jsx           # Position, scale, rotation, anchor point
│   │   ├── colorCorrection.jsx         # Lumetri/basic color parameters
│   │   ├── linkUnlink.jsx              # Link/unlink clip groups
│   │   └── utils.jsx                   # Shared ExtendScript helpers (error formatting, type coercion)
│   └── models/
│       ├── AbstractTimeline.js         # Canonical timeline data model (tracks, clips, markers, captions)
│       ├── Clip.js                     # Clip properties (timing, effects, transform, metadata)
│       ├── Track.js                    # Track model (type, index, name, clips)
│       ├── Transition.js               # Transition model (type, duration, alignment)
│       └── Caption.js                  # Caption model (text, timing, styling, zone)
├── icons/
│   ├── icon-dark.png                   # 23x23 panel icon for dark theme
│   ├── icon-light.png                  # 23x23 panel icon for light theme
│   ├── icon-dark@2x.png               # Retina variant
│   └── icon-light@2x.png              # Retina variant
├── backend/
│   ├── launch.sh                       # Backend subprocess launcher (macOS)
│   ├── health-check.js                 # HTTP health check for backend readiness
│   └── config.json                     # Default backend config (port, log level, workspace root)
└── tests/
    ├── unit/
    │   ├── TimelineTranslator.test.js  # Round-trip translation tests
    │   ├── CapabilityRouter.test.js     # Fallback chain tests
    │   └── MediaLinker.test.js          # Symlink resolution tests
    └── integration/
        ├── premiere-mock.js             # Mock Premiere host API for CI
        └── e2e-scenarios.test.js        # End-to-end operation scenarios
```

---

### Capability Mapping with Three-Tier Fallbacks

The following table maps every supported editing operation to its execution path across the three tiers. For each tier, the table specifies the API call used, what works, what does not, and when the fallback triggers.

| Operation | Primary (UXP API) | Fallback (ExtendScript) | Last Resort (.prproj) |
|---|---|---|---|
| **Read project structure** | `app.project.rootItem` traversal. Enumerate bins, sequences, project items. Fully functional — returns bin hierarchy, sequence list, media items, and project metadata. | `app.project.rootItem` (identical API surface in ExtendScript). Not needed as a fallback since UXP covers this. | `caltools prproj inspect --file <path>`. Returns full JSON of bins, sequences, tracks, clips, markers, captions. Used when Premiere is not running (offline analysis). |
| **Add clips to timeline** | **Not available.** UXP has no `insertClip()` or `overwriteClip()` method as of Premiere 26.x. This is the single most significant gap. | `sequence.insertClip(projectItem, time, videoTrackIndex, audioTrackIndex)`. Fully functional for basic clip insertion. Does not support setting trim in/out, speed, or transform at insertion time — those require follow-up property sets. Blocks the UI thread during execution. | `caltools prproj edit --operations '[{"op":"add_clip_with_media",...}]'`. Supports all clip properties at insertion (timing, trim, speed, volume, opacity, motion, scale, rotation). Best for batch placement (5+ clips). Import the generated project's sequences via `app.project.importSequences()`. |
| **Move clips between tracks** | **Not available.** UXP cannot reposition clips across tracks. Clip timing properties are read-only. | `clip.start = newTime` to move within a track. Cross-track moves require removing and re-inserting, which risks losing effects and properties. Partial support only. | `caltools prproj edit --operations '[{"op":"move_clip",...}]'`. Preserves all clip properties during cross-track moves. Preferred for complex rearrangements. |
| **Trim/split clips** | **Not available.** UXP exposes `clip.inPoint` and `clip.outPoint` as read-only. | `clip.inPoint.seconds = N`, `clip.outPoint.seconds = N` for trimming. Splitting requires razor-cut simulation: duplicate the clip, trim each half to the split point. Functional but fragile for multi-clip operations. | `caltools prproj edit --operations '[{"op":"update_clip_timing",...}]'`. Full trim support with ripple behavior. |
| **Set clip volume** | **Not available.** UXP does not expose audio component properties. | `clip.components[1].properties[0].setValue(scalarValue)`. The audio volume component is at index 1 (index 0 is the motion/video component). The scalar value follows Premiere's internal formula: `internal = 10^((dB - 15) / 20)`. Setting 0 dB requires passing `0.17783`, not `1.0`. Works reliably. | `caltools prproj edit --operations '[{"op":"update_clip_volume","volume_db":0}]'`. Accepts dB directly; conversion is handled internally. |
| **Set clip speed / slow motion** | **Not available.** UXP does not expose speed/time-remapping. | `clip.speed = multiplier`. Sets uniform speed (no time ramping). Handles are not auto-adjusted — the clip's timeline duration changes but surrounding clips do not shift, potentially causing overlaps or gaps. Agent must manage ripple manually. Reverse speed (negative values) is unsupported. | `caltools prproj edit --operations '[{"op":"update_clip_speed","speed":0.5}]'`. Rejects negative, zero, NaN, infinite values. Emits a warning if the speed change causes source material to run out before clip end. |
| **Add transitions** | **Not available.** UXP has no transition creation API. | `clip.setTransition(matchName, duration, alignment)` via components. ExtendScript can apply transitions between adjacent clips, but the available transition list depends on installed plugins. Error-prone: fails silently if clips lack sufficient handles (untrimmed source beyond trim points). Must pre-validate handles. | `caltools prproj edit --operations '[{"op":"add_video_transition",...}]'`. Supports 17 video transition types and 3 audio types. Validates handles before application. Rejects unregistered match names with allowed list in error. |
| **Add markers** | `sequence.markers.createMarker(time)`. Fully functional. Supports name, comment, color, duration. UXP marker API is one of the more complete subsystems. | `sequence.markers.createMarker(time)` (identical). Not needed as fallback. | `caltools prproj edit --operations '[{"op":"add_marker",...}]'`. Supports all marker types (Comment, Chapter, Segmentation, WebLink) with colors and URLs. |
| **Add captions/subtitles** | **Not available.** UXP has no caption track API. Caption tracks are a specialized data structure (CEA-708) separate from video/audio tracks. | **Not available.** ExtendScript also lacks caption manipulation. Captions are stored in a binary `FormattedTextData` blob within the .prproj XML that neither scripting layer can address. | `caltools prproj edit --operations '[{"op":"add_caption",...}]'`. Full support: text, timing, font, size, fill color, stroke, background (with padding and corner radius), shadow, alignment, vertical alignment, bounding box positioning. **This is the only available path for captions.** |
| **Read/write metadata** | `projectItem.getProjectMetadata()`, `projectItem.setXMPMetadata(fieldName, value)`. Fully functional for XMP metadata fields. Can read and write custom metadata schemas. | `projectItem.getProjectMetadata()` (identical API). | `caltools prproj inspect` for reading. Metadata writes require the live API — .prproj metadata editing is not exposed through caltools edit operations. |
| **Import media to project** | `app.project.importFiles(pathArray)`. Fully functional. Accepts absolute file paths. Auto-probes media metadata on import. Can target specific bins via `app.project.importFiles(paths, suppressUI, targetBin)`. | `app.project.importFiles(pathArray)` (identical). | `caltools prproj edit --operations '[{"op":"import_media","bin_uid":"...","paths":[...]}]'`. Auto-probes metadata. Deduplicates against existing project media. |
| **Create bins/folders** | `rootItem.createBin(name)` or `parentBin.createBin(name)`. Fully functional. Returns the new bin's project item for further operations (nested bin creation, media import targeting). | `rootItem.createBin(name)` (identical). | `caltools prproj edit --operations '[{"op":"create_bin","name":"...","parent_path":"FOOTAGE/A-Roll"}]'`. Supports slash-separated paths for nested bin creation. |
| **Export/render** | `app.encoder.encodeSequence(sequence, outputPath, presetPath, workAreaType)`. Functional — sends the active sequence to Adobe Media Encoder with a specified preset. Requires AME to be installed. UXP can also trigger in-app export via `app.project.exportAAF()` and `app.project.exportFinalCutProXML()`. | `app.encoder.encodeSequence()` (identical). | `caltools sequence-render-final` for Wideframe sequence rendering (bypasses Premiere entirely — uses CalAV/AVFoundation). Not equivalent to Premiere rendering (no Premiere effects applied), but useful for preview renders. |
| **Apply effects** | **Partial.** `projectItem.setScaleToFrameSize()` works. Generic effect application is not available — UXP cannot enumerate or apply effects from the Effects panel. | `clip.components` allows reading the component tree. Adding new effects requires `qe.project.getVideoEffectByName(name)` via the undocumented QE DOM, which is fragile and version-dependent. Modifying existing effect parameters (e.g., Lumetri) works via `component.properties[N].setValue()` once the effect is already applied. | Not available via .prproj for arbitrary effects. Effects in .prproj require matching the exact plugin `MatchName`, parameter structure, and serialization format, which varies per effect. The caltools surface covers basic motion/opacity/volume but not third-party or complex built-in effects. |
| **Multicam setup** | **Not available.** UXP has no multicam creation API. | **Partial.** ExtendScript can create multi-track sequences and nest them, but cannot set the `Source.Monitor.Multicam.Enabled` property or inject the 32-channel `AudioComponentChain` infrastructure that Premiere requires to recognize a sequence as a multicam source. | `caltools prproj edit --operations '[{"op":"set_multicam","sequence_uid":"...","enabled":true}]'`. Full multicam workflow: create multi-track source sequence, promote to multicam, create target sequence, place multicam clips with angle selection, link V/A pairs. **This is the only complete path for multicam.** |
| **Set clip transform** (position, scale, rotation) | **Not available.** UXP does not expose the Motion component. | `clip.components[0].properties` — Motion is component index 0. Properties: Position (index 0), Scale (index 1, or Scale Height index 2 if uniform scale is off), Rotation (index 4), Anchor Point (index 5). Setting values works: `clip.components[0].properties[1].setValue(scalePct)`. Scale is percentage-based (100 = native size). Position is in pixels from top-left. Reliable for uniform operations; keyframing is possible but complex. | `caltools prproj edit --operations '[{"op":"update_clip_motion","position":[x,y],"scale":s,"rotation":r}]'`. All transform properties in one atomic operation. |
| **Color correction** | **Not available.** UXP does not expose Lumetri or color components. | **Partial.** If a Lumetri Color effect is already applied to the clip, its parameters can be modified via `clip.components` traversal. Adding Lumetri requires the QE DOM (`qe.project.getVideoEffectByName("Lumetri Color")`). Parameters are deeply nested: Basic Correction > Exposure, Contrast, Highlights, Shadows, Whites, Blacks, Temperature, Tint, Saturation. Each is accessed by traversing the component property tree. Functional but brittle — property indices can shift between Premiere versions. | Not available via .prproj for Lumetri-level correction. The caltools sequence model supports `color_correction` (exposure, contrast, saturation, temperature, tint), which is applied during CalAV rendering but does not translate to Lumetri parameters in .prproj export. |
| **Link/unlink clips** | **Not available.** UXP has no clip linking API. | `clip.isLinked()` for read. Linking requires working with `clip.projectItem` references — ExtendScript can call `clip.link(otherClip)` on some Premiere versions, but the API is inconsistent. Unlinking is not reliably exposed. | `caltools prproj edit --operations '[{"op":"link_clips","clip_ids":["id1","id2"]}]'`. Fully functional. Critical for multicam workflows where V/A pairs must be explicitly linked to prevent drift. |

---

### ExtendScript Bridge Details

#### How UXP Calls ExtendScript

The bridge module (`ExtendScriptBridge.js`) wraps `require("uxp").script.executeScript()` to provide a clean async interface for the rest of the plugin:

```javascript
// ExtendScriptBridge.js
const { script } = require("uxp");

class ExtendScriptBridge {
  async execute(jsxFileName, params = {}) {
    const jsxSource = await this.loadScript(jsxFileName);
    const wrappedScript = this.wrapWithParams(jsxSource, params);

    try {
      const result = await script.executeScript({
        script: wrappedScript,
        engine: "main"
      });
      return this.parseResult(result);
    } catch (err) {
      throw new ExtendScriptError(jsxFileName, err);
    }
  }

  wrapWithParams(source, params) {
    // Inject parameters as a JSON string that ExtendScript parses
    // ExtendScript lacks native JSON.parse, so we use a polyfill
    return `var __params = ${JSON.stringify(params)};\n${source}`;
  }

  parseResult(raw) {
    // ExtendScript returns strings; parse as JSON if structured
    if (typeof raw === "string" && (raw.startsWith("{") || raw.startsWith("["))) {
      return JSON.parse(raw);
    }
    return raw;
  }
}
```

The `engine: "main"` parameter targets Premiere's primary ExtendScript engine. A shared engine is required because clip and sequence references are stateful — a clip object obtained in one execution context is invalid in another.

#### Common ExtendScript Operations the Bridge Handles

1. **Clip insertion** (`insertClip.jsx`): The most frequent bridge call. Accepts a project item path, timeline position, track indices, and optional trim in/out. Calls `sequence.insertClip()` or `sequence.overwriteClip()`, then optionally sets speed and volume as follow-up property writes.

2. **Clip property modification** (`setClipProperties.jsx`): Batch-sets volume (dB converted to internal scalar), opacity (0-100 as percentage), and speed (multiplier). Accesses properties through the component tree: `clip.components[1].properties[0]` for volume (audio component, first property), `clip.components[0].properties[N]` for motion/opacity.

3. **Transform manipulation** (`clipTransform.jsx`): Sets position, scale, rotation, and anchor point via `clip.components[0].properties`. Position is in pixels; scale is percentage; rotation is degrees. Handles Uniform Scale toggle (property index 3) to allow independent X/Y scaling.

4. **Timeline state read** (`readTimeline.jsx`): Deep-reads the current sequence into a JSON structure matching the abstract timeline model. Iterates all video and audio tracks, enumerates clips with their properties, reads markers, and captures sequence settings (resolution, frame rate, duration). This is the primary mechanism for syncing Premiere state to the backend.

5. **Transition application** (`addTransition.jsx`): Applies transitions using `qe.project.getVideoTransitionByName()` from the QE DOM. The QE (Quick Export) DOM is undocumented but stable for transition application. Requires the transition to be installed in Premiere's effects panel.

6. **Link/unlink clips** (`linkUnlink.jsx`): Traverses clip groups to link video and audio clips. Uses `clip.projectItem` matching to identify paired V/A clips for linking.

#### Error Handling When ExtendScript Fails

ExtendScript failures manifest in several ways:

- **Script syntax errors**: ExtendScript uses ES3 syntax. Common failures include template literals, arrow functions, `let`/`const`, and destructuring. All `.jsx` files must use ES3-compatible JavaScript (`var`, `function(){}`, string concatenation).
- **Runtime errors**: Null reference on clip that has been deleted, index out of bounds on empty track, property access on unsupported clip type. The bridge wraps all ExtendScript in try/catch and returns structured error objects.
- **Silent failures**: Some operations succeed from ExtendScript's perspective but produce no visible change in Premiere (e.g., setting a property on a locked track, applying a transition to clips without handles). The bridge includes post-operation verification reads.
- **Timeout/hang**: ExtendScript execution blocks the Premiere UI thread. A long-running script (iterating thousands of clips) can make Premiere appear frozen. The bridge enforces a 30-second timeout per call and breaks batch operations into chunks of 10-20 items.

The error handling flow:
1. ExtendScript throws -> bridge catches -> logs error with JSX filename and params -> rethrows as `ExtendScriptError`
2. `CapabilityRouter` catches `ExtendScriptError` -> falls through to .prproj tier
3. If .prproj tier also fails -> surfaces error to user through the chat interface

#### Performance Considerations (Synchronous Blocking)

ExtendScript execution is **synchronous and blocks the Premiere Pro UI thread**. While a script runs, the user cannot interact with Premiere — no scrubbing, no clicking, no panel switching. This has direct UX implications:

- **Keep individual calls under 2 seconds.** Any operation taking longer must be split into chunks with intermediate yields (use `$.sleep(1)` in ExtendScript to allow UI redraws between chunks, though this is unreliable).
- **Batch operations should be chunked.** Adding 30 clips via ExtendScript should be done in batches of 5, with a brief pause between batches. The plugin shows a progress indicator during multi-batch operations.
- **Prefer .prproj for bulk work.** If an operation involves more than 10 clips, transitions, or property changes, the .prproj fallback is almost always faster (total elapsed time) and more reliable, despite the overhead of file generation and re-import.
- **Minimize round-trips.** Each `executeScript()` call has ~50-100ms overhead for context setup. Combine related operations into a single .jsx script rather than making multiple bridge calls.

#### Deprecation Timeline and Mitigation

Adobe has announced that CEP and ExtendScript will reach end-of-life in September 2026. The mitigation strategy:

1. **Track UXP API releases.** Adobe publishes UXP API changelogs with each Premiere update. The plugin's `CapabilityRouter` is version-aware — when a new UXP API becomes available (e.g., if `insertClip()` is added in Premiere 27.x), the router automatically prefers it over the ExtendScript bridge.
2. **Maintain .prproj as the durable fallback.** The .prproj code path is independent of both UXP and ExtendScript. Even after ExtendScript removal, the plugin retains full capability through .prproj generation + UXP import.
3. **Advocate for API coverage.** Submit feature requests to Adobe's UXP API team for the missing timeline manipulation APIs, particularly `insertClip()`, clip property writes, and transition creation.
4. **Version-gate ExtendScript calls.** The bridge checks the running Premiere version before invoking ExtendScript. If Adobe removes ExtendScript in a future version, calls are automatically rerouted to .prproj without user intervention.

---

### .prproj Generation Fallback

#### When to Trigger .prproj Generation Instead of Live API

The `CapabilityRouter` automatically selects .prproj generation when:

1. **The operation is not available in UXP or ExtendScript.** Captions, multicam setup, and complex transition layouts have no live API path.
2. **Batch size exceeds threshold.** Any operation involving more than 10 clips, 5 transitions, or 3 property types simultaneously. The .prproj path handles these atomically — either everything succeeds or nothing changes.
3. **Atomicity is required.** Operations where partial application would leave the project in an inconsistent state (e.g., a multicam layout with linked V/A pairs — if linking fails after clip placement, the clips drift independently).
4. **Speed comparison favors .prproj.** For a 30-clip stringout: ExtendScript takes ~60 seconds (30 insertions x 2s each, blocking UI). .prproj generation takes ~3 seconds for file creation + ~5 seconds for import. The .prproj path is 7x faster.
5. **User explicitly requests batch operation.** Commands like "build a rough cut from these 20 clips" or "create a multicam sequence from A-cam and B-cam" always route through .prproj.

#### How to Import Generated .prproj Back into the Active Project

Premiere Pro can import sequences from external `.prproj` files into the current project. This is the mechanism that makes the .prproj fallback seamless:

```javascript
// UXP import path
const importResult = await app.project.importSequences(generatedPrprojPath);
```

Or via ExtendScript:

```javascript
// ExtendScript import path
app.project.importFiles([generatedPrprojPath]);
```

When a `.prproj` is imported:
- Premiere reads the project and presents a dialog listing available sequences
- The plugin uses `suppressUI: true` where available to auto-import all sequences
- Imported sequences appear in the project's root bin (or a specified target bin)
- Media references in the imported sequences are preserved as-is (absolute paths)

#### How to Merge Generated Content with Existing Project

The plugin uses Premiere's Media Browser import to merge generated content:

1. **Generate the .prproj** with only the new sequences/content. The caltools commands (`sequence-export-premiere`, `prproj create` + `prproj edit`) produce a standalone project file.
2. **Import sequences only.** Use `app.project.importSequences()` which imports just the sequence data and media references, not bins or project settings.
3. **Target a specific bin.** Create a dated bin (e.g., `Agent Imports / 2026-06-12 14:30`) in the user's project to keep agent-generated content organized and distinguishable from manual work.
4. **Deduplicate media.** Premiere automatically deduplicates media references on import — if a clip is already in the project pointing to the same file path, a new reference is not created.
5. **Clean up.** After successful import, delete the generated `.prproj` temp file.

#### Handling Media Relinking (Absolute Paths from Workspace Source Symlinks)

Workspace source directories use symlinks (`ln -s`) to reference media without copying. Premiere Pro follows symlinks transparently on macOS, but the `.prproj` must contain the correct absolute path. The `MediaLinker` module handles this:

1. **Resolve symlinks before .prproj generation.** For each source path in a sequence, resolve the full symlink chain to the actual file: `fs.realpathSync(symlinkPath)`.
2. **Verify file existence.** After resolution, confirm the target file exists and is readable. Cloud-synced files (iCloud, Dropbox) may be evicted — check with `caltools cloud-status` and trigger download with `caltools cloud-download` if needed.
3. **Write absolute resolved paths into .prproj.** Premiere uses the paths stored in the project file for media lookup. Relative paths or broken symlinks cause "media offline" errors.
4. **Handle path changes between sessions.** If the user moves source files or disconnects an external drive, the plugin detects "media offline" status on import and provides a relinking dialog.

For workspace bin paths (e.g., `bins/hooks/clip.mp4`), the linker resolves through two levels: `bin symlink -> source symlink -> actual file`.

#### Validation: Always Run `prproj validate` After Generation

Every .prproj file produced by the fallback path undergoes validation before import:

```bash
caltools prproj validate --file /tmp/agent-generated-12345.prproj
```

The plugin checks:
- `valid: true` — no blocking warnings (dangling refs, ID collisions, type mismatches)
- Any `SourcePathUnresolved` warnings — media files that won't link in Premiere
- Any `MediaTooShortForSpeed` warnings — clips where speed adjustment exceeds source duration

If validation fails (`valid: false`), the plugin:
1. Does not attempt to import
2. Logs the full warning set for debugging
3. Reports the failure to the user with actionable detail
4. Retries generation with simplified parameters if possible (e.g., drop transitions, reduce batch size)

---

### Version Compatibility

#### Auto-Detect Installed Premiere Version

The plugin detects the installed Premiere Pro version at startup using the caltools `premiere-versions` command:

```bash
caltools premiere-versions
```

This returns a JSON list of installed Premiere versions with their paths, build numbers, and feature sets. The plugin caches this result and uses it for:

- Selecting the correct UXP API surface (newer versions may expose additional APIs)
- Passing the `--premiere-version` flag to .prproj generation commands
- Warning the user if their version is below the minimum supported threshold

#### Version-Specific .prproj Generation

The `--premiere-version` flag on `caltools prproj edit`, `caltools prproj create`, and `caltools sequence-export-premiere` stamps version metadata atomically:

- `MZ.BuildVersion.Created` and `MZ.BuildVersion.Modified` text fields
- `PremiereData Version="N"` format version attribute

Without this flag, generated .prproj files use a default version that may trigger a "project conversion" dialog in Premiere (e.g., a file generated for Premiere 26.x opened in Premiere 25.x). The conversion dialog is non-blocking but confusing to users.

#### Minimum Supported Version

- **Premiere Pro 25.0** (released October 2024) — minimum for UXP panel loading. Earlier versions only support CEP panels.
- **Premiere Pro 25.6** (released Q1 2025) — minimum for stable UXP APIs (project model, import, markers, metadata). This is the recommended minimum.
- **Premiere Pro 24.x and earlier** — not supported for the UXP plugin. Users on these versions are directed to the workspace-based workflow (caltools generates .prproj files that the user opens manually in Premiere).

#### Feature Availability by Version

| Feature | 25.0-25.5 | 25.6+ | 26.0+ |
|---|---|---|---|
| UXP panel loading | Yes (beta) | Yes (stable) | Yes |
| Project model read | Partial | Full | Full |
| Media import | Yes | Yes | Yes |
| Marker creation/edit | No | Yes | Yes |
| Metadata read/write | Partial | Full | Full |
| Bin management | No | Yes | Yes |
| Export to AME | Yes | Yes | Yes |
| ExtendScript bridge | Yes | Yes | Yes (expected final version) |
| Event subscriptions | No | Partial | Full |
| Sequence import from .prproj | Yes (via ES) | Yes (native) | Yes (native) |

---

### Premiere-Specific Edge Cases

#### Volume dB to Internal Scalar Conversion

Premiere Pro does not store audio volume as dB internally. It uses a proprietary scalar where:

```
internal_scalar = 10^((dB - 15) / 20)
```

Conversely:

```
dB = 20 * log10(internal_scalar) + 15
```

Key reference values:

| User-facing dB | Internal scalar | Notes |
|---|---|---|
| +15.0 dB | 1.0 | Maximum boost |
| +6.0 dB | 0.5623 | Double perceived loudness |
| 0.0 dB | 0.17783 | Unity (no change) |
| -6.0 dB | 0.08913 | Half perceived loudness |
| -15.0 dB | 0.03162 | Internal "zero point" |
| -48.0 dB | 0.000056 | Near silence |
| -96.0 dB | ~0.0 | Effective silence |

The most common mistake: setting the internal scalar to `1.0` when intending unity gain. This actually applies +15 dB of boost, which clips almost all audio. The correct unity value is `0.17783`.

When reading clip volume from `prproj inspect`, always use the `volume.db` field (human-readable dB), not `volume.value` (internal scalar). When setting volume via ExtendScript, convert dB to the internal scalar using the formula above.

#### Media Sample Rate Metadata

The `media_sample_rate` field in `.prproj` clips is the value Premiere wrote into the XML when it last imported the media. It is **metadata-only** and can legitimately differ from the actual sample rate of the source file (e.g., `.prproj` declares 44100 for a 48000 Hz file). Premiere re-probes the source file on every project open; the XML value is not load-bearing for render correctness.

A mismatch between `media_sample_rate` in the .prproj and the source file's actual rate (as reported by `ffprobe`) is **not a defect** and should not be "fixed." Modifying this field can cause Premiere to re-probe on next open, which may trigger unexpected behavior if the source file has been moved.

#### Backup Discipline

Before any `prproj edit` operation on a user-authored project (one not generated by the plugin in the current session):

1. Copy the `.prproj` to `<name>.backup-YYYYMMDD-HHMMSS.prproj` in the same directory
2. Report the backup path to the user
3. Only one backup per session per file — subsequent edits reuse the same backup
4. Never skip backups unless the user explicitly requests it

Projects generated by the plugin in the current session (via `sequence-export-premiere` or `prproj create`) do not require backups — they can be regenerated from the same inputs.

#### Ticks-Based Timing

Internally, Premiere Pro uses a tick-based timing system with **254,016,000,000 ticks per second**. This value (sometimes called the "tick rate" or "time base") is chosen to be evenly divisible by all common frame rates (23.976, 24, 25, 29.97, 30, 48, 50, 59.94, 60) and audio sample rates (44100, 48000, 96000).

Conversion:

```
ticks = seconds * 254016000000
seconds = ticks / 254016000000
```

Frame duration in ticks for common frame rates:

| Frame rate | Ticks per frame |
|---|---|
| 23.976 (24000/1001) | 10,594,584,584.58... (use rational arithmetic) |
| 24 | 10,584,000,000 |
| 25 | 10,160,640,000 |
| 29.97 (30000/1001) | 8,475,667,667.67... (use rational arithmetic) |
| 30 | 8,467,200,000 |
| 60 | 4,233,600,000 |

The caltools `.prproj` commands handle tick conversion internally — the plugin passes time values in seconds (float) and the tools convert to ticks with frame-accurate rounding. Never compute ticks manually in plugin code; pass seconds to caltools and let it handle precision.

For ExtendScript, time values are also in seconds (float), accessed via `clip.start.seconds`, `clip.end.seconds`, etc. Premiere handles internal tick conversion.

#### Cross-Reference Integrity

Every object in a `.prproj` file has a unique ObjectID (integer) or ObjectUID (UUID). These IDs form a dense cross-reference graph:

- Clips reference their parent track, source MasterClip, and SubClip
- Tracks reference their parent sequence
- Transitions reference the clips they span
- Links reference the clips they connect
- MasterClips reference the media source
- Sequences reference their constituent tracks, captions, and markers

Modifying any of these IDs, or creating new objects with IDs that collide with existing ones, silently corrupts the project. Premiere does not validate cross-references at save time — corruption manifests later as:
- "Project is damaged" dialog on next open
- Missing clips that were present at save time
- Orphaned media that cannot be deleted
- Crashes when navigating specific sequences

**Never hand-edit .prproj XML.** All mutations must go through `caltools prproj edit`, which maintains ID integrity, allocates new IDs from a monotonically increasing counter, and validates cross-references in the touched subgraph after each operation.

---

### Startup Flow

The plugin follows a deterministic startup sequence that ensures the backend is available, the connection is healthy, and the current project state is synced before the chat interface accepts user input.

#### Step 1: Plugin Load

When the user opens Premiere Pro, installed UXP plugins are loaded automatically (if enabled in the Extensions menu). The plugin's `index.js` bootstrap runs:

```javascript
// index.js — UXP panel entry point
const { entrypoints } = require("uxp");

entrypoints.setup({
  panels: {
    "wideframe-agent": {
      show: async () => {
        await initializePlugin();
      },
      hide: () => {
        // Pause background sync, keep WebSocket alive
        ProjectSync.pause();
      },
      menuItems: [
        { id: "settings", label: "Settings..." },
        { id: "reconnect", label: "Reconnect to Backend" }
      ]
    }
  }
});
```

The panel appears in Premiere's `Window > Extensions > Wideframe Agent` menu. On first launch, the user must manually open it. Subsequent sessions remember the panel's visibility and position.

#### Step 2: Render the Shell UI

Before the backend is available, the plugin renders a minimal shell:
- The Wideframe logo and panel header
- A connection status indicator (pulsing "Connecting...")
- A disabled input bar (grayed out, placeholder text: "Connecting to backend...")
- No chat history (loaded after backend handshake)

This ensures the user sees immediate visual feedback even if the backend takes several seconds to start.

#### Step 3: Check if Local Backend is Running

The plugin sends an HTTP GET to the backend's health endpoint:

```
GET http://localhost:9427/health
```

Expected response for a healthy backend:

```json
{
  "status": "ok",
  "version": "1.2.0",
  "uptime_seconds": 3421
}
```

The health check has a 2-second timeout. If the backend responds, skip to Step 5.

#### Step 4: Launch Backend Subprocess (If Not Running)

If the health check fails (connection refused, timeout), the plugin launches the backend as a subprocess:

```javascript
const { shell } = require("uxp");

// Launch backend via shell script
const backendPath = path.join(pluginRoot, "backend", "launch.sh");
await shell.launchProcess(backendPath, {
  detached: true,  // Survives plugin reload
  env: {
    WIDEFRAME_PORT: "9427",
    WIDEFRAME_LOG_LEVEL: "info",
    WIDEFRAME_WORKSPACE_ROOT: "~/Documents/Wideframe"
  }
});
```

After launch, the plugin retries the health check every 500ms for up to 15 seconds. If the backend does not become healthy within 15 seconds:
- Show an error state in the panel: "Could not start backend. Check logs at ~/Library/Logs/Wideframe/"
- Provide a "Retry" button
- Log diagnostic information (launch.sh exit code, stderr output if captured)

#### Step 5: Establish WebSocket Connection

Once the backend is healthy, the plugin opens a persistent WebSocket connection:

```
ws://localhost:9427/ws/premiere-plugin
```

The WebSocket connection carries:
- **Downstream (backend -> plugin)**: Agent messages, job progress updates, operation requests (instructions for the plugin to execute UXP/ExtendScript commands)
- **Upstream (plugin -> backend)**: User messages, project state snapshots, operation results, error reports

The connection includes automatic reconnection with exponential backoff:
- First retry: 1 second
- Second retry: 2 seconds
- Third retry: 4 seconds
- Maximum retry interval: 30 seconds
- Maximum retries: unlimited (backend may restart for updates)

During disconnection, the UI shows a "Reconnecting..." banner and disables the input bar. Queued user messages are held locally and sent on reconnection.

#### Step 6: Read Current Project State and Send to Backend

After the WebSocket is established, the plugin performs an initial project sync:

```javascript
// ProjectSync.js — initial sync
async function performInitialSync() {
  // 1. Read project metadata
  const projectName = app.project.name;
  const projectPath = app.project.path;  // .prproj file path

  // 2. Enumerate sequences
  const sequences = [];
  for (let i = 0; i < app.project.sequences.numSequences; i++) {
    const seq = app.project.sequences[i];
    sequences.push({
      name: seq.name,
      id: seq.sequenceID,
      videoTrackCount: seq.videoTracks.numTracks,
      audioTrackCount: seq.audioTracks.numTracks,
      frameSizeH: seq.frameSizeHorizontal,
      frameSizeV: seq.frameSizeVertical,
      timebase: seq.timebase
    });
  }

  // 3. Read active sequence state (deep read via ExtendScript)
  let activeTimeline = null;
  if (app.project.activeSequence) {
    activeTimeline = await ExtendScriptBridge.execute("readTimeline.jsx", {
      sequenceId: app.project.activeSequence.sequenceID
    });
  }

  // 4. Enumerate bins (top-level only for initial sync; deep read on demand)
  const bins = enumerateBins(app.project.rootItem, 2); // depth limit 2

  // 5. Send to backend
  ws.send(JSON.stringify({
    type: "project_sync",
    payload: {
      projectName,
      projectPath,
      premiereVersion: app.version,
      sequences,
      activeTimeline,
      bins
    }
  }));
}
```

The backend uses this snapshot to understand the user's current editing context — which project is open, what sequences exist, what the active timeline looks like, and what media is imported.

#### Step 7: Backend Hydrates Workspace Context

Upon receiving the `project_sync` message, the backend:

1. **Matches the project to a workspace.** If the `.prproj` path falls within a known workspace directory, the backend loads that workspace's context. Otherwise, it creates a lightweight "unlinked" context.
2. **Reads BRIEF.md.** If a workspace is matched and has a `BRIEF.md`, the backend reads it and applies any `## Editing Instructions` as active constraints for the session.
3. **Loads prior analysis.** Checks the workspace's `analysis/` directory for existing content analysis and transcripts. These are loaded into the agent's context so it doesn't re-analyze footage the user has already processed.
4. **Loads session history.** Queries `caltools sessions list` for recent sessions in this workspace to provide continuity across conversations.
5. **Builds capability profile.** Based on the reported Premiere version, constructs a capability matrix (which operations are available via UXP, which require ExtendScript, which require .prproj fallback). This is sent back to the plugin so the `CapabilityRouter` is configured correctly.

#### Step 8: Chat Interface Ready

Once the backend acknowledges the sync with a `session_ready` message:

1. The connection status indicator turns green ("Connected")
2. The input bar is enabled
3. Previous chat history (if any) is loaded from the backend and rendered
4. The plugin registers for Premiere event subscriptions to track live changes:
   - `app.project.addEventListener("SequenceActivated", ...)` — sync new active sequence to backend
   - `app.project.addEventListener("ProjectChanged", ...)` — detect saves, imports, media changes
5. A welcome message appears if this is the user's first session: "I can see your project '[name]' with [N] sequences. What would you like to work on?"

The entire startup flow typically completes in 3-5 seconds when the backend is already running, or 8-12 seconds when the backend needs to be launched. The shell UI ensures the user sees progress throughout.

---

### Ongoing Synchronization

After startup, the plugin maintains bidirectional sync between Premiere and the backend:

- **Premiere -> Backend**: On sequence activation, clip changes, or project saves, the plugin sends incremental state updates via WebSocket. These are debounced (300ms) to avoid flooding during rapid edits.
- **Backend -> Plugin**: When the agent performs operations (e.g., building a sequence, generating a .prproj), the backend sends operation commands via WebSocket. The `CapabilityRouter` executes them through the appropriate tier and reports results back.
- **Conflict resolution**: If the user manually edits the timeline while the agent is mid-operation, the plugin detects the conflict via Premiere's event system and pauses the agent's operation queue. The agent is notified and can re-read the timeline state before continuing.

This architecture ensures the agent always has an accurate view of the user's project, regardless of whether changes come from the agent, from the user, or from Premiere's own behavior (auto-save, media cache rebuild, etc.).
## DaVinci Resolve Plugin

### Extension Architecture

DaVinci Resolve does not offer a native panel extension API. Unlike Premiere Pro's CEP/UXP panel system, there is no sanctioned way to embed custom UI directly inside Resolve's window chrome. The integration architecture therefore uses a three-tier approach: a Python script module as the primary bridge, FCPXML import as a reliable fallback, and OpenTimelineIO (OTIO) as a universal last resort.

**Primary: Python Script Module**
A persistent Python process connects to the running DaVinci Resolve Studio instance via the `DaVinciResolveScript` bridge library. This module exposes the full Resolve object hierarchy (`Resolve` -> `ProjectManager` -> `Project` -> `MediaPool` -> `Timeline` -> `TimelineItem`) and provides programmatic control over project management, media pool operations, timeline editing, color grading (limited), and rendering. The Python process communicates with the local backend server over REST (for request/response operations) and WebSocket (for real-time state synchronization and push notifications).

**Fallback: FCPXML Import**
When the Python API cannot accomplish a specific operation (e.g., certain subtitle workflows on older Resolve versions, or complex timeline structures that hit API edge cases), the system generates an FCPXML file and imports it via `MediaPool.ImportTimelineFromFile()`. This path supports timeline creation, clip placement, transitions, markers, and basic effects. FCPXML is also the primary path for free (non-Studio) users who lack API access entirely.

**Last Resort: OTIO / Manual**
OpenTimelineIO serves as the universal interchange format when both the Python API and FCPXML fail or are unavailable. OTIO files can be imported via `MediaPool.ImportTimelineFromFile()` in Resolve 18.1+. For operations that cannot be automated at all, the system generates human-readable instructions with exact parameter values for the user to apply manually.

---

### Plugin Directory Structure

```
davinci-resolve-plugin/
├── README.md
├── setup.py                              # Package installer
├── requirements.txt                      # Python dependencies
├── pyproject.toml                        # Build configuration
│
├── config/
│   ├── default.yaml                      # Default configuration
│   ├── resolve_versions.yaml             # Per-version API quirks and feature flags
│   └── fcpxml_templates/                 # FCPXML generation templates
│       ├── timeline_v1.8.fcpxml          # FCPXML 1.8 template (Resolve 17+)
│       ├── timeline_v1.9.fcpxml          # FCPXML 1.9 template (Resolve 18+)
│       └── timeline_v1.10.fcpxml         # FCPXML 1.10 template (Resolve 18.5+)
│
├── src/
│   ├── __init__.py
│   │
│   ├── connection/
│   │   ├── __init__.py
│   │   ├── resolve_bridge.py             # DaVinciResolveScript connection manager
│   │   ├── python_validator.py           # Python version detection and validation
│   │   ├── studio_detector.py            # Studio vs Free version detection
│   │   └── heartbeat.py                  # Connection health monitoring
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── project.py                    # Project/ProjectManager operations
│   │   ├── media_pool.py                 # MediaPool, folder, clip management
│   │   ├── timeline.py                   # Timeline creation, inspection, manipulation
│   │   ├── timeline_item.py              # Per-clip operations (properties, markers, LUTs)
│   │   ├── render.py                     # Render queue management
│   │   ├── color.py                      # Color grading operations (LUTs, CDL, grades)
│   │   ├── gallery.py                    # Gallery/still management
│   │   └── fusion.py                     # Fusion page access (with page-visit workaround)
│   │
│   ├── adapter/
│   │   ├── __init__.py
│   │   ├── timing.py                     # Frame <-> seconds conversion engine
│   │   ├── timecode.py                   # Timecode string parsing and formatting
│   │   ├── fcpxml_generator.py           # FCPXML file generation
│   │   ├── fcpxml_importer.py            # FCPXML import via MediaPool
│   │   ├── otio_adapter.py              # OpenTimelineIO read/write
│   │   ├── drp_reader.py                # Offline .drp file reader
│   │   └── sequence_translator.py        # Internal sequence format <-> Resolve mapping
│   │
│   ├── server/
│   │   ├── __init__.py
│   │   ├── rest_api.py                   # REST endpoint handlers
│   │   ├── websocket_handler.py          # WebSocket state sync
│   │   ├── state_manager.py              # Resolve state cache and diff engine
│   │   └── routes.py                     # URL routing definitions
│   │
│   ├── ui/
│   │   ├── __init__.py
│   │   ├── companion_window.py           # Web-based companion panel launcher
│   │   ├── system_tray.py                # System tray icon and menu
│   │   └── static/                       # Web UI assets (HTML/CSS/JS)
│   │       ├── index.html
│   │       ├── app.js
│   │       └── styles.css
│   │
│   ├── workarounds/
│   │   ├── __init__.py
│   │   ├── fusion_page_init.py           # fu.GetCurrentComp() None workaround
│   │   ├── render_job_retry.py           # First AddRenderJob silent failure retry
│   │   ├── fcpxml_relink.py              # Post-import media relink fix
│   │   └── locale_date_fix.py            # Non-US locale modDate sanitization
│   │
│   └── utils/
│       ├── __init__.py
│       ├── drp_parser.py                 # .drp ZIP extraction and XML regex parsing
│       ├── frame_math.py                 # Fractional frame rate arithmetic
│       └── logging.py                    # Structured logging
│
├── tests/
│   ├── __init__.py
│   ├── test_timing.py                    # Frame/seconds conversion tests
│   ├── test_drp_reader.py               # Offline .drp parsing tests
│   ├── test_fcpxml_generator.py          # FCPXML generation tests
│   ├── test_studio_detector.py           # Version detection tests
│   ├── test_python_validator.py          # Python version validation tests
│   └── fixtures/
│       ├── sample_v17.drp                # Resolve 17 project fixture
│       ├── sample_v19.drp                # Resolve 19 project fixture
│       ├── sample_v20.drp                # Resolve 20 project fixture
│       └── sample_timeline.fcpxml        # FCPXML import fixture
│
└── scripts/
    ├── install.sh                        # macOS installation script
    ├── install.bat                       # Windows installation script
    └── check_python.py                   # Standalone Python version checker
```

---

### Capability Mapping with Three-Tier Fallbacks

Each operation is mapped across three tiers. The system attempts the primary tier first, falls through to the fallback on failure or unavailability, and uses the last resort only when both higher tiers fail.

| Operation | Primary (Python API) | Fallback (FCPXML Import) | Last Resort (OTIO / Manual) |
|---|---|---|---|
| **Read project structure** | `ProjectManager.GetProjectListInCurrentFolder()`, `Project.GetTimelineCount()`, `Project.GetTimelineByIndex()`, `MediaPool.GetRootFolder()` and recursive `GetSubFolderList()` / `GetClipList()` | N/A (FCPXML is import-only, not a read path) | Offline `.drp` reader: unzip the `.drp` archive, parse `project.xml` and `SeqContainer/*.xml` with regex extraction. Works without Resolve running. |
| **Add clips to timeline** | `MediaPool.AppendToTimeline([{clipInfo}])` with `mediaPoolItem`, `startFrame`, `endFrame`, `trackIndex`, `recordFrame`. Requires media already in pool. | Generate FCPXML with `<clip>` elements specifying `ref`, `offset`, `start`, `duration` in rational time. Import via `MediaPool.ImportTimelineFromFile()`. | Generate OTIO with clip placements. Import via `MediaPool.ImportTimelineFromFile()`. If import fails, output EDL with clip list for manual import. |
| **Move / reorder clips** | `GetItemListInTrack()` to read positions, then delete and re-add at new positions. No native "move clip" API exists. | Not supported via FCPXML (import creates new timeline, does not modify existing). | Manual: generate step-by-step instructions with exact frame positions for the user to drag clips in the Edit page. |
| **Create timelines** | `MediaPool.CreateEmptyTimeline(name)` or `MediaPool.CreateTimelineFromClips(name, [clipInfos])`. Set timeline properties via `Timeline.SetSetting()`. | Generate complete FCPXML with `<sequence>` containing all tracks, clips, and settings. Import via `MediaPool.ImportTimelineFromFile()`. Full timeline creation is well-supported. | Generate OTIO timeline file. Import via `MediaPool.ImportTimelineFromFile()`. |
| **Set clip volume** | `TimelineItem.SetProperty("Volume", value)` on Resolve v18.5+. Unreliable on older versions. Volume stored in binary `EffectFiltersBA` blob in `.drp` files. | FCPXML `<adjust-volume>` element with `amount` attribute in dB. Import as new timeline with volume baked in. | Manual: provide dB values per clip for user to set in Inspector. |
| **Add transitions** | No direct API method. Cannot programmatically add transitions between clips via the scripting API. | FCPXML `<transition>` elements between `<clip>` elements. Supports cross dissolve, dip to color, wipes. Import creates timeline with transitions in place. **This is the recommended path for transitions.** | OTIO transition objects. Alternatively, manual instructions with transition type and duration for user to apply. |
| **Add markers** | `Timeline.AddMarker(frameId, color, name, note, duration, customData)` for timeline markers. `TimelineItem.AddMarker()` for clip-level markers. Fully supported. | FCPXML `<marker>` elements nested within `<sequence>` or `<clip>`. Limited to name and position. | Manual: marker list with timecodes and descriptions for user to add. |
| **Add captions / subtitles** | `Timeline.CreateSubtitlesFromAudio({settings})` for auto-captioning (v18.5+). For manual subtitles, Resolve v18.5+ exposes subtitle track APIs. Older versions have no subtitle API. | FCPXML `<caption>` elements (FCPXML 1.8+). Import creates subtitle track. SRT file import via `MediaPool.ImportTimelineFromFile()` also works. | Generate `.srt` file and provide manual import instructions (Edit page -> Subtitles -> Import SRT). |
| **Import media** | `MediaPool.ImportMedia([filePaths])` or `MediaPool.ImportMedia([{clipInfo}])`. Supports video, audio, image sequences. Returns list of `MediaPoolItem` objects. | N/A (FCPXML references media by path; Resolve links on import). | Manual: provide file paths for user to import via Media page drag-and-drop. |
| **Export / Render** | `Project.SetRenderSettings({settings})`, `Project.AddRenderJob()`, `Project.StartRendering([jobIds])`. Full render queue control. Supports all formats/codecs Resolve offers. | N/A (FCPXML is import-only). | Manual: render preset instructions for user to configure in Deliver page. |
| **Manage bins / folders** | `MediaPool.AddSubFolder(parentFolder, name)`, `MediaPool.MoveClips([clips], targetFolder)`, `MediaPool.GetCurrentFolder()`, `Folder.GetSubFolderList()`. Full bin hierarchy management. | N/A (FCPXML does not map to Resolve's bin structure on import). | Manual: folder creation and clip organization instructions. |
| **Set clip speed** | `TimelineItem.SetClipProperty("Speed", value)` — limited support. Retime controls and speed ramps are not exposed via API. Change speed is unreliable and may not update the timeline duration correctly. | FCPXML `<timeMap>` element for speed changes and `<conform-rate>` for constant speed. More reliable than API for speed effects. | Manual: speed change values per clip for user to apply via Retime Controls in the Edit page. |
| **Multicam** | `MediaPool.CreateTimelineFromClips()` with multicam angle assignment. `Timeline.GetCurrentVideoItem()` for active angle. Limited multicam manipulation after creation. | FCPXML multicam clip structures (`<mc-clip>`, `<mc-angle>`). Can define angle assignments and active angle. | Manual: multicam clip creation instructions for user to build in the Edit page via Multicam Clip workflow. |
| **Color grading** | **Resolve's strongest API surface.** `TimelineItem.SetLUT(nodeIndex, lutPath)` to apply LUTs per node. `TimelineItem.GetLUT(nodeIndex)` to read. CDL values via `SetCDL({slope, offset, power, sat})`. `ApplyGradeFromDRX(path, gradeMode, item)` to apply saved grades. `GetNodeGraph()` for node inspection. **Cannot**: create/delete/reorder nodes, access primary wheels, curves, qualifiers, power windows, HDR palette, or OFX plugins. | FCPXML does not carry Resolve-specific color grading data. | Manual: LUT file paths and CDL values for user to apply in the Color page. Provide `.drx` files for grade application. |
| **Read .drp files offline** | N/A (API requires running Resolve). | N/A (FCPXML is a different format). | **Full offline reader**: `.drp` files are ZIP archives containing XML. Unzip, parse `project.xml` for settings, `SeqContainer/*.xml` for timeline structure. Extract clip names, media paths, timeline positions (frames), source in-points (frames), media start times (seconds). Handle double-colon XML tags with regex. See "Offline .drp Reading" section below. |

#### Transition Support Detail

Transitions deserve special attention because they are one of the most significant API gaps. The Python scripting API provides no method to add, modify, or remove transitions between clips. The only programmatic path is FCPXML import, which supports:

- Cross dissolve (with configurable duration)
- Dip to black / dip to white
- Wipe (linear, barn door, iris variants)
- Push / slide

When the system needs to add transitions to an existing timeline, the approach is:
1. Read the current timeline state via Python API
2. Generate a new FCPXML with the desired transitions
3. Import as a new timeline
4. Optionally guide the user to replace the original

#### Color Grading API Boundaries

DaVinci Resolve is color-first, and its scripting API reflects this priority more than any other NLE — but with hard boundaries:

**What the API CAN do:**
- Apply LUTs to specific nodes (`SetLUT(nodeIndex, lutPath)`)
- Read applied LUTs (`GetLUT(nodeIndex)`)
- Set/get ASC-CDL values (Slope, Offset, Power, Saturation) per node
- Apply grades from `.drx` gallery stills (`ApplyGradeFromDRX()`)
- Copy grades between clips
- Export grades as `.cube` LUT files (33-point, 65-point densities)
- Manage gallery still albums (create, rename, export, import stills)
- Read the node graph structure (node count, connections)

**What the API CANNOT do:**
- Create, delete, or reorder color nodes
- Access primary color wheels (Lift, Gamma, Gain, Offset)
- Modify curves (Hue vs Hue, Hue vs Sat, Lum vs Sat, etc.)
- Set qualifiers (HSL, 3D)
- Create or modify power windows (circle, polygon, gradient, curve)
- Access the HDR palette
- Apply or configure OFX plugins
- Modify Fusion-based color effects

---

### Python API Details

#### Connection and Object Hierarchy

The scripting API is accessed through the `DaVinciResolveScript` bridge module, which connects to a running Resolve instance via IPC. The object hierarchy is strictly linear:

```python
import DaVinciResolveScript as dvr_script

# Connect to running Resolve instance
resolve = dvr_script.scriptapp("Resolve")  # Returns None if Resolve not running or Free version

# Navigate the object hierarchy
project_manager = resolve.GetProjectManager()
project = project_manager.GetCurrentProject()
media_pool = project.GetMediaPool()
timeline = project.GetCurrentTimeline()

# Timeline items (clips on tracks)
video_items = timeline.GetItemListInTrack("video", 1)  # Track index is 1-based
audio_items = timeline.GetItemListInTrack("audio", 1)

# Individual clip operations
item = video_items[0]
item.SetProperty("Pan", 0.0)
item.SetClipColor("Orange")
```

#### Key Object Methods

**Resolve (root)**
- `GetProjectManager()` -> `ProjectManager`
- `OpenPage(pageName)` — switches UI page ("media", "cut", "edit", "fusion", "color", "fairlight", "deliver")
- `GetCurrentPage()` -> `str`
- `GetProductName()` -> `str` (e.g., "DaVinci Resolve Studio")
- `GetVersion()` -> `list` (e.g., `[19, 1, 0, 55]`)
- `GetVersionString()` -> `str` (e.g., `"19.1.0.055"`)

**ProjectManager**
- `GetProjectListInCurrentFolder()` -> `[str]`
- `LoadProject(projectName)` -> `Project`
- `CreateProject(projectName)` -> `Project`
- `GetCurrentProject()` -> `Project`
- `SaveProject()` -> `bool`

**Project**
- `GetMediaPool()` -> `MediaPool`
- `GetCurrentTimeline()` -> `Timeline`
- `GetTimelineCount()` -> `int`
- `GetTimelineByIndex(idx)` -> `Timeline` (1-based index)
- `SetCurrentTimeline(timeline)` -> `bool`
- `GetName()` -> `str`
- `SetRenderSettings(settings)` -> `bool`
- `AddRenderJob()` -> `str` (job ID)
- `StartRendering([jobIds], isInteractiveMode=False)` -> `bool`
- `GetRenderJobStatus(jobId)` -> `dict`
- `IsRenderingInProgress()` -> `bool`
- `GetCurrentRenderFormatAndCodec()` -> `dict` ({"format": ..., "codec": ...})
- `SetCurrentRenderFormatAndCodec(format, codec)` -> `bool`
- `GetRenderFormats()` -> `dict` (format name -> file extension)
- `GetRenderCodecs(renderFormat)` -> `dict` (codec description -> codec name)

**MediaPool**
- `GetRootFolder()` -> `Folder`
- `GetCurrentFolder()` -> `Folder`
- `SetCurrentFolder(folder)` -> `bool`
- `AddSubFolder(parentFolder, name)` -> `Folder`
- `ImportMedia([filePaths])` -> `[MediaPoolItem]`
- `CreateEmptyTimeline(name)` -> `Timeline`
- `CreateTimelineFromClips(name, [clips_or_clipInfos])` -> `Timeline`
- `AppendToTimeline([clipInfos])` -> `[TimelineItem]`
- `ImportTimelineFromFile(filePath, {importOptions})` -> `Timeline`
- `MoveClips([clips], targetFolder)` -> `bool`
- `DeleteClips([clips])` -> `bool`

**Timeline**
- `GetName()` -> `str`
- `SetName(name)` -> `bool`
- `GetTrackCount(trackType)` -> `int` (trackType: "audio", "video", "subtitle")
- `GetItemListInTrack(trackType, index)` -> `[TimelineItem]` (1-based index)
- `AddMarker(frameId, color, name, note, duration, customData)` -> `bool`
- `GetMarkers()` -> `dict` (frameId -> marker info)
- `DeleteMarkerAtFrame(frameNum)` -> `bool`
- `DeleteMarkersByColor(color)` -> `bool`
- `AddTrack(trackType, optionalSubTrackType)` -> `bool`
- `GetSetting(settingName)` -> `str`
- `SetSetting(settingName, settingValue)` -> `bool`
- `GetCurrentTimecode()` -> `str`
- `SetCurrentTimecode(timecode)` -> `bool`
- `GetStartFrame()` -> `int`
- `GetEndFrame()` -> `int`
- `Export(fileName, exportType, exportSubtype)` -> `bool`

**TimelineItem (individual clip)**
- `GetName()` -> `str`
- `GetDuration()` -> `int` (frames)
- `GetStart()` -> `int` (frames, timeline position)
- `GetEnd()` -> `int` (frames)
- `GetLeftOffset()` -> `int` (frames, source in-point)
- `GetRightOffset()` -> `int` (frames, available source after out-point)
- `SetProperty(key, value)` -> `bool` (Pan, Tilt, ZoomX, ZoomY, RotationAngle, etc.)
- `GetProperty(key)` -> `value` (or dict of all properties if key is empty string)
- `SetClipColor(colorName)` -> `bool`
- `GetClipColor()` -> `str`
- `AddMarker(frameId, color, name, note, duration, customData)` -> `bool`
- `GetMarkers()` -> `dict`
- `SetLUT(nodeIndex, lutPath)` -> `bool`
- `GetLUT(nodeIndex)` -> `str`
- `GetNodeGraph(layerIdx)` -> `Graph`
- `GetMediaPoolItem()` -> `MediaPoolItem`

#### clipInfo Dictionary (for AppendToTimeline)

```python
clip_info = {
    "mediaPoolItem": media_pool_item,   # MediaPoolItem object (required)
    "startFrame": 0,                     # Source in-point in frames (int)
    "endFrame": 150,                     # Source out-point in frames (int)
    "mediaType": 1,                      # 1 = Video only, 2 = Audio only (optional)
    "trackIndex": 1,                     # Target track, 1-based (optional, defaults to 1)
    "recordFrame": 0                     # Timeline position in frames (optional)
}
```

#### Frame-Based Timing Conversion

All Resolve API timing uses frame numbers. The adapter layer must convert between seconds (used by the agent's internal sequence format) and frames (used by Resolve).

```python
def seconds_to_frames(seconds: float, fps: float) -> int:
    """Convert seconds to frame number.

    For integer frame rates (24, 25, 30, 60):
        frame = int(seconds * fps)

    For fractional frame rates (23.976, 29.97, 59.94):
        frame = int(seconds * numerator / denominator)

    Examples:
        23.976 fps: frame = int(seconds * 24000 / 1001)
        29.97 fps:  frame = int(seconds * 30000 / 1001)
        59.94 fps:  frame = int(seconds * 60000 / 1001)
    """
    # Common fractional rates with their exact rational representations
    FRACTIONAL_RATES = {
        23.976: (24000, 1001),
        23.98:  (24000, 1001),   # Common rounding
        29.97:  (30000, 1001),
        59.94:  (60000, 1001),
        47.952: (48000, 1001),
    }

    for approx_fps, (num, den) in FRACTIONAL_RATES.items():
        if abs(fps - approx_fps) < 0.01:
            return int(seconds * num / den)

    return int(seconds * fps)


def frames_to_seconds(frame: int, fps: float) -> float:
    """Convert frame number back to seconds."""
    FRACTIONAL_RATES = {
        23.976: (24000, 1001),
        29.97:  (30000, 1001),
        59.94:  (60000, 1001),
    }

    for approx_fps, (num, den) in FRACTIONAL_RATES.items():
        if abs(fps - approx_fps) < 0.01:
            return frame * den / num

    return frame / fps
```

**Drop-frame vs non-drop-frame timecode**: Drop-frame timecode (used with 29.97 and 59.94 fps) skips frame numbers 0 and 1 at the start of each minute, except every 10th minute, to keep timecode synchronized with wall-clock time. The Resolve API returns timecodes as strings (e.g., `"01:00:03;15"` for drop-frame with semicolons, `"01:00:03:15"` for non-drop-frame with colons). The adapter must:
1. Detect drop-frame from the separator character (`;` vs `:`)
2. Account for skipped frame numbers when converting timecode strings to absolute frame counts
3. Use the timeline's frame rate setting to determine whether drop-frame applies

---

### Known Bugs and Workarounds

These are real, documented issues encountered in production use of the Resolve scripting API. Each workaround has been validated.

#### 1. `fu.GetCurrentComp()` Returns None

**Bug**: Calling `fu.GetCurrentComp()` (Fusion scripting) returns `None` if the Fusion page has never been visited in the current Resolve session. The Fusion composition objects are not initialized until the page is activated at least once.

**Workaround**: Before any Fusion-related operations, programmatically switch to the Fusion page and back:

```python
# fusion_page_init.py
import time

def ensure_fusion_initialized(resolve, return_to_page=None):
    """Visit Fusion page to initialize comp objects, then return to original page."""
    current_page = resolve.GetCurrentPage()
    if return_to_page is None:
        return_to_page = current_page

    resolve.OpenPage("fusion")
    time.sleep(0.5)  # Allow Fusion to initialize

    if return_to_page != "fusion":
        resolve.OpenPage(return_to_page)
        time.sleep(0.3)
```

#### 2. First `AddRenderJob()` Fails Silently

**Bug**: The first call to `Project.AddRenderJob()` in a newly created or freshly opened project can return an empty string or `None` instead of a valid job ID. No error is raised. Subsequent calls succeed normally.

**Workaround**: Implement retry with a short delay:

```python
# render_job_retry.py
import time

def add_render_job_safe(project, max_retries=3, delay_ms=500):
    """Add render job with retry logic for first-call failure."""
    for attempt in range(max_retries):
        job_id = project.AddRenderJob()
        if job_id:
            return job_id
        time.sleep(delay_ms / 1000.0)

    raise RuntimeError("AddRenderJob() failed after {} retries".format(max_retries))
```

#### 3. Mixed Units in .drp Files

**Bug**: Within `.drp` project files, timing units are inconsistent. `Start`, `Duration`, and `In` fields on clip elements (`Sm2TiVideoClip`, `Sm2TiAudioClip`) are in **frames**. `MediaStartTime` is in **seconds** (seconds from midnight for time-of-day timecode). Treating all values as the same unit produces wildly incorrect timecode calculations.

**Workaround**: The `.drp` reader must apply unit-aware parsing:

```python
# CORRECT
clip_start_frame = int(element.find("Start").text)          # Frames
clip_duration_frames = int(element.find("Duration").text)    # Frames
source_in_frame = int(element.find("In").text)               # Frames
media_start_seconds = float(element.find("MediaStartTime").text)  # SECONDS

# WRONG — do NOT divide MediaStartTime by frame rate
# media_start_frame = float(element.find("MediaStartTime").text) / fps  # BUG
```

#### 4. Double-Colon XML Tags Break Standard Parsers

**Bug**: `.drp` XML files contain tag names with double-colon separators (e.g., `<ListMgt::LmVersionTable>`, `<ListMgt::LmVersion>`). These are not valid XML namespace prefixes. Standard XML parsers (`xml.etree.ElementTree`, `lxml`, `quick-xml`) will reject the file with "not well-formed" or "invalid namespace" errors.

**Workaround**: Two options:
1. **Pre-process**: Replace `::` with `_` in all tag names before parsing:
   ```python
   import re
   content = raw_xml.replace("::", "__")
   tree = ET.fromstring(content)
   ```
2. **Regex extraction** (preferred for clip data): Use regex to extract the simple, single-line fields directly without DOM parsing:
   ```python
   import re
   for match in re.finditer(
       r'<(Sm2TiVideoClip|Sm2TiAudioClip) DbId="[^"]*">(.*?)</\1>',
       content, re.DOTALL
   ):
       clip_xml = match.group(2)
       name = re.search(r'<Name>(.*?)</Name>', clip_xml)
       start = re.search(r'<Start>(.*?)</Start>', clip_xml)
       duration = re.search(r'<Duration>(.*?)</Duration>', clip_xml)
   ```

#### 5. API-Imported FCPXML Clips Appear as Unlinked Red Media

**Bug**: After importing an FCPXML file via `MediaPool.ImportTimelineFromFile()`, some clips appear as red "media offline" items in the timeline, even though the source files exist at the paths specified in the FCPXML.

**Workaround**: Force a media relink after import:

```python
# fcpxml_relink.py
def relink_after_import(media_pool, timeline, source_paths):
    """Force relink of imported clips that appear as offline media."""
    for track_idx in range(1, timeline.GetTrackCount("video") + 1):
        for item in timeline.GetItemListInTrack("video", track_idx):
            mpi = item.GetMediaPoolItem()
            if mpi:
                clip_path = mpi.GetClipProperty("File Path")
                if not clip_path or clip_path == "":
                    # Attempt relink using known source paths
                    for src_path in source_paths:
                        if mpi.ReplaceClip(src_path):
                            break
```

#### 6. Volume Stored in Binary Blob

**Bug**: Clip volume in `.drp` files is stored within the `EffectFiltersBA` field as a hex-encoded binary blob. The volume parameter is identified by the byte pattern `0f085f` followed by a length-delimited wrapper containing a little-endian float64 value in dB. This format is undocumented and fragile to parse.

**Workaround**: For setting volume, avoid `.drp` manipulation entirely. Use either:
- The Python API: `TimelineItem.SetProperty("Volume", value)` (v18.5+, inconsistent on older versions)
- FCPXML import: generate FCPXML with `<adjust-volume amount="X dB"/>` elements

For reading volume from `.drp` files, use the byte-pattern extraction documented in the `.drp` reader module, but treat values as read-only diagnostics.

#### 7. v20+ Sub-Frame Pipe Syntax

**Bug**: In Resolve v20 and later, audio clip `Start`, `Duration`, and `In` fields may use a sub-frame pipe syntax: `86438|00aea3edfcb7e93f`. The value before the pipe is the frame count; the hex after the pipe encodes a sub-frame offset as a little-endian float64.

**Workaround**: Split on `|` and use only the integer part for frame-level operations:

```python
def parse_frame_value(raw: str) -> int:
    """Parse frame value, handling v20+ sub-frame pipe syntax."""
    if "|" in raw:
        return int(raw.split("|")[0])
    return int(raw)
```

---

### Studio vs Free Version Handling

DaVinci Resolve Free does not expose the scripting API for external script execution. This is a fundamental licensing restriction, not a bug. The plugin must handle both versions gracefully.

#### Detection Strategy

```python
# studio_detector.py
import sys
import os

class ResolveEdition:
    STUDIO = "studio"
    FREE = "free"
    NOT_RUNNING = "not_running"
    UNKNOWN = "unknown"

def detect_resolve_edition():
    """Detect whether Resolve Studio or Free is running.

    Returns (edition, resolve_object_or_None, version_string_or_None)
    """
    try:
        import DaVinciResolveScript as dvr_script
    except ImportError:
        return (ResolveEdition.NOT_RUNNING, None, None)

    resolve = dvr_script.scriptapp("Resolve")

    if resolve is None:
        # Either Resolve is not running, or it's the Free version
        # (Free version blocks external scripting entirely)
        # Check if the Resolve process is actually running
        if _is_resolve_process_running():
            return (ResolveEdition.FREE, None, None)
        return (ResolveEdition.NOT_RUNNING, None, None)

    # We have a connection — this is Studio
    version_str = resolve.GetVersionString()
    product_name = resolve.GetProductName()  # "DaVinci Resolve Studio"

    return (ResolveEdition.STUDIO, resolve, version_str)


def _is_resolve_process_running():
    """Check if DaVinci Resolve process is running (platform-specific)."""
    import subprocess
    if sys.platform == "darwin":
        result = subprocess.run(
            ["pgrep", "-f", "DaVinci Resolve"],
            capture_output=True, text=True
        )
        return result.returncode == 0
    elif sys.platform == "win32":
        result = subprocess.run(
            ["tasklist", "/FI", "IMAGENAME eq Resolve.exe"],
            capture_output=True, text=True
        )
        return "Resolve.exe" in result.stdout
    return False
```

#### Feature Matrix

| Feature | Studio | Free |
|---|---|---|
| Python/Lua external scripting | Yes | No |
| Internal console scripting | Yes | Yes (but limited) |
| FCPXML import (manual, via File menu) | Yes | Yes |
| FCPXML import (API, via `ImportTimelineFromFile`) | Yes | No |
| OTIO import | Yes | Yes (manual only) |
| Offline `.drp` reading (no Resolve needed) | Yes | Yes |
| Render queue control via API | Yes | No |
| Color grading via API (LUTs, CDL) | Yes | No |
| Media pool management via API | Yes | No |
| UIManager script GUIs | Yes (v19.1+: Studio only) | No |

#### Graceful Degradation for Free Users

When the Free version is detected, the plugin switches to FCPXML-only mode:

1. **Sequence operations**: Convert internal sequence format to FCPXML, save to a user-accessible location, and prompt the user to import via File -> Import -> Timeline (FCPXML/AAF/EDL).
2. **Project reading**: Guide the user to export their project as `.drp` (File -> Export Project), then use the offline `.drp` reader to parse it.
3. **Render**: Generate render preset instructions for the user to configure manually in the Deliver page.
4. **Clear messaging**: On first detection, display a one-time message explaining that full automation requires DaVinci Resolve Studio, with a link to the Studio upgrade page. List specific features that are limited.

---

### Python Version Management

#### The Problem

DaVinci Resolve's Python bridge (`fusionscript.so` / `fusionscript.dll`) is compiled against the CPython stable ABI for Python 3.10-3.12. Python 3.13 introduced breaking ABI changes (PEP 703 preparations, `PyObject` struct layout changes) that cause `fusionscript` to crash on import — typically with a segfault or `ImportError: undefined symbol` before any Resolve API call is made.

#### Detection and Validation

```python
# python_validator.py
import sys
import platform

REQUIRED_PYTHON_MIN = (3, 10)
REQUIRED_PYTHON_MAX = (3, 12)

def validate_python_version():
    """Check if the current Python version is compatible with Resolve's fusionscript.

    Returns (is_compatible, current_version, message)
    """
    current = sys.version_info[:2]

    if current < REQUIRED_PYTHON_MIN:
        return (
            False, current,
            f"Python {current[0]}.{current[1]} is too old. "
            f"DaVinci Resolve requires Python {REQUIRED_PYTHON_MIN[0]}.{REQUIRED_PYTHON_MIN[1]}-"
            f"{REQUIRED_PYTHON_MAX[0]}.{REQUIRED_PYTHON_MAX[1]}."
        )

    if current > REQUIRED_PYTHON_MAX:
        return (
            False, current,
            f"Python {current[0]}.{current[1]} is too new. "
            f"DaVinci Resolve's fusionscript library crashes with Python 3.13+. "
            f"Install Python {REQUIRED_PYTHON_MAX[0]}.{REQUIRED_PYTHON_MAX[1]} from python.org."
        )

    return (True, current, f"Python {current[0]}.{current[1]} is compatible.")
```

#### Platform-Specific Python Discovery

**macOS**:
```python
import os
import glob

def find_compatible_python_macos():
    """Find a compatible Python installation on macOS."""
    # Check framework installations (python.org installers)
    framework_base = "/Library/Frameworks/Python.framework/Versions"
    candidates = []

    for minor in range(REQUIRED_PYTHON_MAX[1], REQUIRED_PYTHON_MIN[1] - 1, -1):
        version_dir = os.path.join(framework_base, f"3.{minor}")
        python_bin = os.path.join(version_dir, "bin", f"python3.{minor}")
        if os.path.exists(python_bin):
            candidates.append((f"3.{minor}", python_bin))

    # Check Homebrew (Intel and Apple Silicon)
    for prefix in ["/opt/homebrew/bin", "/usr/local/bin"]:
        for minor in range(REQUIRED_PYTHON_MAX[1], REQUIRED_PYTHON_MIN[1] - 1, -1):
            python_bin = os.path.join(prefix, f"python3.{minor}")
            if os.path.exists(python_bin):
                candidates.append((f"3.{minor}", python_bin))

    # Check pyenv
    pyenv_root = os.path.expanduser("~/.pyenv/versions")
    if os.path.exists(pyenv_root):
        for d in sorted(os.listdir(pyenv_root), reverse=True):
            if d.startswith("3.") and int(d.split(".")[1]) <= REQUIRED_PYTHON_MAX[1]:
                python_bin = os.path.join(pyenv_root, d, "bin", "python3")
                if os.path.exists(python_bin):
                    candidates.append((d, python_bin))

    return candidates
```

**Windows**:
```python
import winreg  # Only available on Windows

def find_compatible_python_windows():
    """Find a compatible Python installation on Windows."""
    candidates = []

    # Check Windows registry
    for minor in range(REQUIRED_PYTHON_MAX[1], REQUIRED_PYTHON_MIN[1] - 1, -1):
        try:
            key = winreg.OpenKey(
                winreg.HKEY_LOCAL_MACHINE,
                f"SOFTWARE\\Python\\PythonCore\\3.{minor}\\InstallPath"
            )
            install_path = winreg.QueryValue(key, None)
            python_bin = os.path.join(install_path, "python.exe")
            if os.path.exists(python_bin):
                candidates.append((f"3.{minor}", python_bin))
        except FileNotFoundError:
            pass

    # Check PATH
    path_dirs = os.environ.get("PATH", "").split(os.pathsep)
    for d in path_dirs:
        for minor in range(REQUIRED_PYTHON_MAX[1], REQUIRED_PYTHON_MIN[1] - 1, -1):
            python_bin = os.path.join(d, f"python3.{minor}.exe")
            if os.path.exists(python_bin):
                candidates.append((f"3.{minor}", python_bin))

    return candidates
```

#### Strategy: Bundled vs System Python

| Approach | Pros | Cons |
|---|---|---|
| **Bundle a compatible Python runtime** | Guaranteed compatibility; no user setup required; isolated from system Python changes | Larger installation (~50-80 MB); must update when Resolve changes ABI requirements; potential conflicts with system Python |
| **Validate and use system Python** | Smaller package; leverages existing installation; user can manage their own Python | Requires user to have correct version; version mismatch errors are confusing; multiple Python versions on one system cause path confusion |
| **Hybrid: validate first, offer bundle as fallback** | Best of both worlds; minimizes download size for users who already have correct Python | More complex installer logic; must handle path precedence carefully |

**Recommended: Hybrid approach.** At startup, validate the system Python. If compatible, use it. If incompatible, offer to download and install the correct Python version, or launch from a bundled runtime. Display a clear error with actionable instructions:

```
Python 3.13.1 detected — incompatible with DaVinci Resolve.
DaVinci Resolve requires Python 3.10-3.12.

Download Python 3.12 from: https://www.python.org/downloads/release/python-3129/

After installation, restart this application.
```

---

### FCPXML Import Path

#### Import Method

```python
def import_fcpxml(media_pool, fcpxml_path, options=None):
    """Import an FCPXML file as a new timeline in Resolve.

    Args:
        media_pool: MediaPool object from project
        fcpxml_path: Absolute path to the .fcpxml file
        options: Optional dict with import settings:
            - "timelineName": Override the timeline name from the FCPXML
            - "importSourceClips": bool, whether to import source clips (default True)
            - "sourceClipsPath": str, fallback directory for media search
            - "sourceClipsFolders": [str], additional media search directories

    Returns:
        Timeline object, or None on failure
    """
    if options is None:
        options = {}

    timeline = media_pool.ImportTimelineFromFile(fcpxml_path, options)
    return timeline
```

#### Accepted File Formats

`MediaPool.ImportTimelineFromFile()` accepts:
- FCPXML (`.fcpxml`) — versions 1.6 through 1.11
- AAF (`.aaf`)
- EDL (`.edl`)
- OTIO (`.otio`) — Resolve 18.1+
- DRT (`.drt`) — Resolve's own timeline export format
- ADL (`.adl`) — Audio Decision List

#### FCPXML Version Compatibility

| FCPXML Version | Minimum Resolve Version | Key Features |
|---|---|---|
| 1.6 | Resolve 15 | Basic clips, transitions, markers |
| 1.7 | Resolve 16 | Audio roles, caption support |
| 1.8 | Resolve 17 | Enhanced effects, compound clips |
| 1.9 | Resolve 18 | HDR metadata, spatial audio |
| 1.10 | Resolve 18.5 | Multicam refinements, advanced captions |
| 1.11 | Resolve 19+ | Object tracker data, enhanced metadata |

**Recommendation**: Target FCPXML 1.8 as the default generation version for maximum compatibility (Resolve 17+). Use higher versions only when features require it.

#### Known Issues

**1. Non-US Locale Date Format Failure**

The `modDate` attribute on the `<fcpxml>` root element and `<event>` elements can cause import failures when the system locale uses non-US date formats (e.g., `DD/MM/YYYY` instead of `MM/DD/YYYY`). Resolve's FCPXML parser is sensitive to the date format.

**Workaround**: Always use ISO 8601 dates in generated FCPXML, or omit the `modDate` attribute entirely (it is optional and has no effect on timeline import):

```python
def sanitize_fcpxml_dates(fcpxml_content: str) -> str:
    """Remove or normalize modDate attributes to prevent locale-related import failures."""
    import re
    # Option A: Remove modDate entirely (safest)
    return re.sub(r'\s+modDate="[^"]*"', '', fcpxml_content)

    # Option B: Normalize to ISO 8601
    # return re.sub(
    #     r'modDate="[^"]*"',
    #     f'modDate="{datetime.utcnow().strftime("%Y-%m-%dT%H:%M:%SZ")}"',
    #     fcpxml_content
    # )
```

**2. Imported Clips Appear as Unlinked (Red Media)**

After FCPXML import, some clips may show as "media offline" even when source files exist at the specified paths. This typically occurs when:
- Paths in the FCPXML use relative references that Resolve cannot resolve
- The source media is on a network mount that was not connected at import time
- File paths contain special characters that Resolve's path resolver mishandles

**Workaround**: Use absolute POSIX paths in FCPXML `<asset>` elements, and force a relink pass after import via `MediaPoolItem.ReplaceClip()`.

**3. Frame Rate Mismatch Rejection**

Resolve may silently skip clips whose frame rate doesn't match the timeline's frame rate. Unlike Premiere Pro, which conforms mismatched clips automatically, Resolve is strict about frame rate consistency on import.

**Workaround**: Ensure the FCPXML `<format>` element frame rate matches the intended timeline frame rate, and that all `<asset>` elements declare consistent timing bases.

---

### Frame-Based Timing Conversion

All Resolve API methods that deal with time use frame numbers, not seconds or timecodes. The adapter layer is the single point of conversion between the agent's seconds-based sequence format and Resolve's frame-based API.

#### Core Conversion Rules

```
frame = int(seconds * fps)           # seconds to frames (integer rates)
frame = int(seconds * num / den)     # seconds to frames (fractional rates)
seconds = frame / fps                # frames to seconds (integer rates)
seconds = frame * den / num          # frames to seconds (fractional rates)
```

#### Fractional Frame Rate Table

| Display Rate | Exact Rate | Numerator | Denominator | Type |
|---|---|---|---|---|
| 23.976 fps | 23.976023... | 24000 | 1001 | NTSC Film |
| 24 fps | 24.0 | 24 | 1 | Cinema |
| 25 fps | 25.0 | 25 | 1 | PAL |
| 29.97 fps | 29.97002... | 30000 | 1001 | NTSC (drop-frame) |
| 30 fps | 30.0 | 30 | 1 | HD |
| 47.952 fps | 47.952047... | 48000 | 1001 | HFR NTSC |
| 48 fps | 48.0 | 48 | 1 | HFR Cinema |
| 50 fps | 50.0 | 50 | 1 | PAL HFR |
| 59.94 fps | 59.94005... | 60000 | 1001 | NTSC HFR |
| 60 fps | 60.0 | 60 | 1 | HD HFR |

#### Drop-Frame Timecode

29.97 fps and 59.94 fps timelines typically use drop-frame timecode to maintain synchronization with wall-clock time. Drop-frame skips frame numbers `00` and `01` at the start of each minute, except minutes divisible by 10.

```python
def timecode_to_frames(tc: str, fps: float) -> int:
    """Convert timecode string to absolute frame count.

    Handles both drop-frame (HH:MM:SS;FF) and non-drop-frame (HH:MM:SS:FF).
    """
    is_drop_frame = ";" in tc
    parts = tc.replace(";", ":").split(":")
    hh, mm, ss, ff = int(parts[0]), int(parts[1]), int(parts[2]), int(parts[3])

    if is_drop_frame:
        # 29.97 fps: drop 2 frames per minute, except every 10th minute
        # 59.94 fps: drop 4 frames per minute, except every 10th minute
        drop_count = 2 if fps < 40 else 4
        nominal_fps = 30 if fps < 40 else 60

        total_minutes = hh * 60 + mm
        frames = (hh * 3600 + mm * 60 + ss) * nominal_fps + ff
        frames -= drop_count * (total_minutes - total_minutes // 10)
        return frames
    else:
        nominal_fps = round(fps)
        return (hh * 3600 + mm * 60 + ss) * nominal_fps + ff


def frames_to_timecode(frames: int, fps: float, drop_frame: bool = False) -> str:
    """Convert absolute frame count to timecode string."""
    if drop_frame:
        drop_count = 2 if fps < 40 else 4
        nominal_fps = 30 if fps < 40 else 60

        # Reverse the drop-frame calculation
        d = frames // (nominal_fps * 60 * 10 - drop_count * 9)
        m = frames % (nominal_fps * 60 * 10 - drop_count * 9)

        if m < nominal_fps * 60 - drop_count:
            # First minute of the 10-minute block (no drops)
            adjusted = frames + drop_count * 9 * d
        else:
            adjusted = frames + drop_count * 9 * d + drop_count
            adjusted += drop_count * ((m - (nominal_fps * 60 - drop_count)) // (nominal_fps * 60 - drop_count))

        ff = adjusted % nominal_fps
        ss = (adjusted // nominal_fps) % 60
        mm = (adjusted // (nominal_fps * 60)) % 60
        hh = adjusted // (nominal_fps * 3600)

        return f"{hh:02d}:{mm:02d}:{ss:02d};{ff:02d}"
    else:
        nominal_fps = round(fps)
        ff = frames % nominal_fps
        ss = (frames // nominal_fps) % 60
        mm = (frames // (nominal_fps * 60)) % 60
        hh = frames // (nominal_fps * 3600)

        return f"{hh:02d}:{mm:02d}:{ss:02d}:{ff:02d}"
```

#### Conversion Precision Considerations

1. **Rounding direction**: Always use `int()` (floor) when converting seconds to frames. Using `round()` can place a clip one frame later than intended, causing off-by-one errors visible as flash frames.

2. **Accumulation errors**: When converting multiple sequential clips, convert each clip's start and end independently from seconds to frames. Do not accumulate frame durations, as floating-point drift in seconds values can compound into visible frame errors over long timelines.

3. **Source in-point vs timeline position**: Both use frame numbers, but reference different time bases. Source in-point frames are relative to the source media's start. Timeline position frames are relative to the timeline's start (typically frame 0 or a record-start offset like 01:00:00:00).

---

### Startup Flow

The startup sequence ensures all prerequisites are met before the user can interact with Resolve through the agent.

```
┌─────────────────────────────────────────────────────────┐
│  1. User opens DaVinci Resolve                          │
│     (Studio or Free — detected later)                   │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  2. User launches companion app                         │
│     (standalone app, or auto-launched by agent backend) │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  3. Python version check                                │
│     ├─ 3.10-3.12 → proceed                             │
│     ├─ 3.13+ → show error, link to python.org download │
│     └─ < 3.10 → show error, link to python.org download│
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  4. Attempt DaVinciResolveScript connection             │
│     ├─ Returns Resolve object → Studio detected         │
│     ├─ Returns None + process running → Free detected   │
│     │   └─ Switch to FCPXML-only mode                   │
│     └─ Returns None + no process → Resolve not running  │
│         └─ Wait and retry (up to 30s with polling)      │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  5. Launch local backend server (if not already running)│
│     ├─ REST API on localhost:PORT                        │
│     └─ WebSocket on localhost:PORT/ws                    │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  6. Open web-based companion UI                         │
│     ├─ macOS: open in default browser or embedded WebView│
│     └─ Windows: open in default browser or embedded      │
│        WebView2                                          │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  7. Read current project/timeline state                 │
│     ├─ Project name, timeline count                     │
│     ├─ Current timeline: name, track count, duration    │
│     ├─ Media pool: folder hierarchy, clip count         │
│     └─ Cache state for diff-based sync                  │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  8. Ready for interaction                               │
│     ├─ WebSocket pushes state changes to UI             │
│     ├─ REST API accepts commands from agent             │
│     └─ Heartbeat monitor checks Resolve connection      │
│        every 2s (reconnect on loss)                     │
└─────────────────────────────────────────────────────────┘
```

#### Connection Loss Handling

The heartbeat monitor polls `resolve.GetVersionString()` every 2 seconds. If the call fails or times out:

1. Mark connection as lost
2. Notify the UI via WebSocket that Resolve is disconnected
3. Begin reconnection attempts every 5 seconds for up to 5 minutes
4. On reconnection, re-read full project state and diff against cached state
5. Push state delta to UI

If Resolve is closed and reopened, the script must re-establish the `DaVinciResolveScript` connection from scratch (the IPC handle is invalidated).

#### Auto-Launch Configuration

On macOS, the companion app can be registered as a Login Item or launched via `launchd` plist. On Windows, a Startup folder shortcut or Task Scheduler entry achieves the same. The auto-launch should:
- Wait for a Resolve process to appear (poll `pgrep` / `tasklist` every 3 seconds)
- Connect only after Resolve's IPC server is ready (typically 5-10 seconds after the process starts)
- Not block the user's login or desktop with error dialogs if Resolve is not installed

---

### Offline .drp Reading

`.drp` files can be read without a running DaVinci Resolve instance. This enables project analysis, edit planning, and report generation on any machine — including machines without Resolve installed and including the Free version.

#### File Format

All Resolve project files (`.drp`, `.drt`, `.drb`) are **standard ZIP archives**:

| Extension | Contents |
|---|---|
| `.drp` | Full project: timelines, media pool, gallery, project settings |
| `.drt` | Single timeline export |
| `.drb` | Bin export: media pool folder hierarchy only |
| `.dra` | Archive: `.drp` + media files + `media.dat` index |

#### Internal ZIP Layout

```
project.drp (ZIP archive)
├── project.xml                  # Project-level settings, timeline references
├── SeqContainer/
│   ├── {uuid-1}.xml             # Timeline 1
│   ├── {uuid-2}.xml             # Timeline 2
│   └── ...
├── MediaPool/
│   └── Master/
│       ├── MpFolder.xml         # Root bin
│       ├── 000_SubBin/
│       │   └── MpFolder.xml     # First sub-bin
│       └── 001_SubBin/
│           └── MpFolder.xml     # Second sub-bin
└── Gallery.xml                  # Color grading stills (optional)
```

#### Extraction

```python
import zipfile
import tempfile
import os

def extract_drp(drp_path: str) -> str:
    """Extract .drp ZIP archive to a temp directory. Returns extraction path."""
    extract_dir = tempfile.mkdtemp(prefix="drp_")
    with zipfile.ZipFile(drp_path, 'r') as zf:
        zf.extractall(extract_dir)
    return extract_dir
```

**Important**: Do not attempt to `Read` a `.drp` file directly as if it were text or XML. It is a binary ZIP archive. Always unzip first.

#### Timeline XML Structure

Each `SeqContainer/{uuid}.xml` file represents one timeline. Root element: `<Sm2SequenceContainer DbId="{uuid}">`.

```
Sm2SequenceContainer
├── Name                         # Timeline name (string)
├── FrameRate                    # Hex-encoded LE float64 (see below)
├── Resolution                   # Width and Height elements
├── VideoTrackVec
│   └── Sm2TiTrack (Type=0)     # Video track
│       ├── Name                 # Track name
│       └── Items
│           ├── Sm2TiVideoClip   # Video clip
│           └── Sm2TiGenerator   # Title / solid / generator
└── AudioTrackVec
    └── Sm2TiTrack (Type=1)      # Audio track
        ├── Name
        └── Items
            └── Sm2TiAudioClip   # Audio clip
```

#### Clip Data Extraction

Each clip element contains these fields:

| Field | Type | Unit | Description |
|---|---|---|---|
| `Name` | string | — | Display name (usually source filename) |
| `Start` | int | **frames** | Timeline position (record start) |
| `Duration` | int | **frames** | Clip duration on timeline |
| `In` | int | **frames** | Source in-point (trim start in source frames) |
| `MediaRef` | UUID | — | Links to media pool entry for metadata |
| `MediaFilePath` | string | — | Absolute path to source media file |
| `MediaFrameRate` | hex string | — | Frame rate as little-endian float64 hex (e.g., `0000000000003940` = 25 fps) |
| `MediaStartTime` | decimal string | **seconds** | Source media start timecode as seconds from midnight |
| `LinkedItemSync` | UUID | — | A/V sync partner reference |
| `MediaTrackIdx` | int | — | Audio channel index from source (audio clips only) |

**Critical unit mismatch**: `Start`, `Duration`, and `In` are in **frames**. `MediaStartTime` is in **seconds**. Do NOT convert `MediaStartTime` to frames — it is already in seconds (seconds from midnight for time-of-day timecode).

#### Regex-Based Parsing

Because of the double-colon XML tags (`<ListMgt::LmVersionTable>`, etc.), standard XML parsers will reject these files. Use regex extraction for clip data:

```python
import re
import struct

def parse_timeline_clips(xml_content: str) -> list:
    """Extract clip data from a SeqContainer XML using regex."""
    clips = []

    # Match both video and audio clips
    pattern = r'<(Sm2TiVideoClip|Sm2TiAudioClip) DbId="([^"]*)">(.*?)</\1>'

    for match in re.finditer(pattern, xml_content, re.DOTALL):
        clip_type = "video" if "Video" in match.group(1) else "audio"
        clip_id = match.group(2)
        body = match.group(3)

        clip = {"type": clip_type, "id": clip_id}

        # Extract simple fields
        for field in ["Name", "Start", "Duration", "In", "MediaFilePath",
                       "MediaStartTime", "MediaFrameRate", "LinkedItemSync"]:
            field_match = re.search(f'<{field}>(.*?)</{field}>', body)
            if field_match:
                clip[field] = field_match.group(1)

        # Parse numeric fields
        if "Start" in clip:
            clip["start_frame"] = parse_frame_value(clip["Start"])
        if "Duration" in clip:
            clip["duration_frames"] = parse_frame_value(clip["Duration"])
        if "In" in clip:
            clip["in_frame"] = parse_frame_value(clip["In"])
        if "MediaStartTime" in clip:
            clip["media_start_seconds"] = float(clip["MediaStartTime"])
        if "MediaFrameRate" in clip:
            clip["media_fps"] = decode_hex_float64(clip["MediaFrameRate"])

        clips.append(clip)

    return clips


def parse_frame_value(raw: str) -> int:
    """Parse frame value, handling v20+ sub-frame pipe syntax (e.g., '86438|00aea3edfcb7e93f')."""
    if "|" in raw:
        return int(raw.split("|")[0])
    return int(raw)


def decode_hex_float64(hex_str: str) -> float:
    """Decode a hex-encoded little-endian float64 (e.g., frame rate)."""
    byte_data = bytes.fromhex(hex_str)
    return struct.unpack('<d', byte_data)[0]
```

#### Version Detection

Project version information appears in an XML comment on line 2 of each XML file:

```xml
<!--DbAppVer="20.1.0.0020" DbPrjVer="15"-->
```

| Resolve Version | DbPrjVer | Notable Format Changes |
|---|---|---|
| 12.5 | 5 | Baseline format |
| 15.x | 7 | Fairlight audio model |
| 17.3 | 10 | Enhanced subtitle support |
| 18.x | 12 | OTIO export, spatial audio |
| 19.1 | 14 | HDR metadata, enhanced scripting |
| 20.0+ | 15 | Sub-frame pipe syntax in audio clips |

The format is additive-only — newer versions add fields but do not remove or change the semantics of existing fields. A reader built against DbPrjVer 15 will handle all older formats correctly by treating missing fields as absent.

#### Use Cases for Offline Reading

1. **Project analysis**: Extract timeline structure, clip count, total duration, track layout, and media paths without opening Resolve. Useful for project audits and capacity planning.

2. **Edit planning**: Read an existing project's structure to plan agent operations before connecting to the live API. Know what timelines exist, what media is referenced, and where clips are placed.

3. **Sync offset extraction**: Compare `Start`, `In`, and `MediaStartTime` values across clips on the same timeline to derive source-to-source timecode offsets (useful for multicam alignment).

4. **Report generation**: Generate human-readable reports of project contents — timeline lists, clip inventories, media manifests, missing media detection (by checking if `MediaFilePath` references exist on disk).

5. **Migration planning**: Analyze a Resolve project to plan conversion to another NLE format (e.g., generate a Premiere Pro `.prproj` or FCPXML that recreates the same timeline structure).

6. **Archival**: Extract metadata from `.drp` files for long-term archival records without requiring a Resolve license or installation.
## Final Cut Pro Plugin

Final Cut Pro's extension model is fundamentally different from Premiere Pro's. Where Premiere offers a rich CEP/UXP scripting layer with read-write access to project data, FCP provides a read-only timeline API (ProVideo framework) and routes all write operations through FCPXML import. This architectural constraint makes FCPXML the single most critical technology in the FCP integration — every clip placement, every transition, every marker addition must be expressed as a valid FCPXML document that FCP can ingest. The plugin itself is a Workflow Extension: a SwiftUI panel embedded inside FCP's window chrome, distributed as a macOS app through the Mac App Store.

---

### Extension Architecture

The FCP integration operates on a three-tier capability model, where each tier serves as a fallback when the higher tier cannot fulfill an operation:

**Tier 1 — Workflow Extension (ProVideo Framework)**
The primary interface. A Swift/SwiftUI Workflow Extension that appears as a dockable panel inside Final Cut Pro. It uses the ProVideo framework (`ProExtensionHost`) to read the current timeline state — clip references, in/out points, source media paths, selected clips, and sequence metadata. This tier handles all read operations and coordinates with the backend server over localhost. It cannot modify the timeline directly.

**Tier 2 — FCPXML Generation + Import**
The write path. All timeline modifications — adding clips, applying transitions, inserting markers, setting audio roles — are expressed as FCPXML documents generated by the backend. The extension triggers FCP's XML import (File > Import > XML) either programmatically via pasteboard/drag-and-drop or by writing an `.fcpxml` file that the user opens. This is the workhorse tier; nearly every creative operation flows through it.

**Tier 3 — Pasteboard / Manual Exchange**
The fallback for simple data operations. Text, metadata, and lightweight payloads can be exchanged via the system pasteboard (`NSPasteboard`). This covers scenarios like copying marker notes, sharing clip names, or exchanging small metadata fragments when FCPXML would be overkill. Also serves as the escape hatch when FCPXML import is unavailable (e.g., the user has an unsaved library state that blocks import).

---

### Plugin Directory Structure (Xcode Project)

```
FCPAgent/
├── FCPAgent.xcodeproj
│   ├── project.pbxproj
│   └── xcshareddata/
│       └── xcschemes/
│           ├── FCPAgent.xcscheme              # Host app scheme
│           └── FCPAgentExtension.xcscheme     # Extension scheme
│
├── FCPAgent/                                   # === Host App Target (macOS) ===
│   ├── FCPAgentApp.swift                       # @main entry point, starts backend server
│   ├── AppDelegate.swift                       # Lifecycle management, login item registration
│   ├── ContentView.swift                       # Minimal host app UI (status, preferences)
│   ├── BackendLauncher.swift                   # Spawns / monitors the localhost backend process
│   ├── Assets.xcassets/                        # App icon, accent color
│   │   ├── AppIcon.appiconset/
│   │   └── AccentColor.colorset/
│   ├── FCPAgent.entitlements                   # Host app sandbox entitlements
│   ├── Info.plist                              # Host app metadata
│   └── Settings/
│       ├── GeneralSettingsView.swift           # Preferences: backend port, auto-launch
│       └── ConnectionSettingsView.swift        # Backend URL configuration
│
├── FCPAgentExtension/                          # === Workflow Extension Target ===
│   ├── FCPAgentExtension.swift                 # Extension entry point (ProExtensionHost)
│   ├── ExtensionViewController.swift           # NSViewController hosting SwiftUI
│   ├── Info.plist                              # Extension metadata, ProVideo declarations
│   ├── FCPAgentExtension.entitlements          # Extension sandbox entitlements
│   └── Views/
│       ├── ExtensionRootView.swift             # Top-level SwiftUI view
│       ├── ChatView.swift                      # Conversation interface with AI agent
│       ├── ChatMessageView.swift               # Individual message bubble rendering
│       ├── TimelineInspectorView.swift         # Displays current FCP timeline state
│       ├── SuggestionCardsView.swift           # Quick-action suggestion cards
│       ├── ConnectionStatusView.swift          # Backend connection indicator
│       ├── MediaBrowserView.swift              # Browse workspace media for drag-to-timeline
│       └── ProgressOverlayView.swift           # Job progress (analysis, transcription)
│
├── Shared/                                     # === Shared Framework ===
│   ├── Models/
│   │   ├── TimelineState.swift                 # FCP timeline representation
│   │   ├── ClipInfo.swift                      # Clip metadata (source, in/out, role)
│   │   ├── SequenceInfo.swift                  # Sequence/project metadata
│   │   ├── ChatMessage.swift                   # Message model (user, agent, system)
│   │   ├── BackendCommand.swift                # Commands sent to backend
│   │   ├── BackendResponse.swift               # Responses from backend
│   │   ├── JobStatus.swift                     # Async job tracking
│   │   └── WorkspaceInfo.swift                 # Workspace metadata
│   │
│   ├── Networking/
│   │   ├── BackendClient.swift                 # REST client (URLSession) for backend API
│   │   ├── WebSocketClient.swift               # WebSocket client for real-time updates
│   │   ├── HealthCheckService.swift            # Backend liveness polling
│   │   └── APIEndpoints.swift                  # Endpoint URL construction
│   │
│   ├── Timeline/
│   │   ├── TimelineReader.swift                # Reads FCP timeline via ProVideo framework
│   │   ├── TimelineSerializer.swift            # Converts FCP timeline → JSON for backend
│   │   └── ClipResolver.swift                  # Resolves source media paths from FCP refs
│   │
│   ├── FCPXML/
│   │   ├── FCPXMLGenerator.swift               # Core FCPXML document builder
│   │   ├── FCPXMLResource.swift                # <resources> section builder (format, asset)
│   │   ├── FCPXMLSpine.swift                   # <spine> and primary storyline builder
│   │   ├── FCPXMLClip.swift                    # <asset-clip>, <clip>, <gap> elements
│   │   ├── FCPXMLConnectedClip.swift           # Connected clip (V2+ overlay) translation
│   │   ├── FCPXMLTransition.swift              # <transition> element with filter refs
│   │   ├── FCPXMLMarker.swift                  # <marker>, <chapter-marker> elements
│   │   ├── FCPXMLCaption.swift                 # Caption elements (iTT, SRT, CEA-608)
│   │   ├── FCPXMLRole.swift                    # Audio/video role assignment
│   │   ├── FCPXMLTransform.swift               # <adjust-transform> positioning/scaling
│   │   ├── FCPXMLVolume.swift                  # <adjust-volume> audio level adjustment
│   │   ├── FCPXMLEffect.swift                  # <filter-video>, <filter-audio> elements
│   │   ├── FCPXMLMulticam.swift                # <mc-clip>, <mc-angle>, <mc-source> elements
│   │   ├── FCPXMLCompound.swift                # Compound clip structure
│   │   ├── FCPXMLKeyword.swift                 # <keyword> and <rating> elements
│   │   ├── FCPXMLTime.swift                    # Rational time arithmetic
│   │   ├── FCPXMLValidator.swift               # DTD validation before import
│   │   └── FCPXMLVersionStrategy.swift         # Version targeting (1.10 vs 1.11+)
│   │
│   └── Utilities/
│       ├── RationalTime.swift                  # Rational number type with arithmetic
│       ├── FrameRate.swift                      # Frame rate constants and conversions
│       ├── SecurityScopedAccess.swift           # Bookmark-based file access
│       └── Logger.swift                        # Unified logging (os_log)
│
├── Tests/
│   ├── FCPXMLGeneratorTests/
│   │   ├── SpineBuilderTests.swift             # Spine construction correctness
│   │   ├── ConnectedClipTests.swift            # V2+ → connected clip translation
│   │   ├── RationalTimeTests.swift             # Time arithmetic edge cases
│   │   ├── TransitionTests.swift               # Transition placement validation
│   │   ├── RoleAssignmentTests.swift           # Audio role mapping
│   │   ├── MulticamTests.swift                 # Multicam structure generation
│   │   ├── DTDValidationTests.swift            # Output validates against Apple DTD
│   │   └── RoundTripTests.swift                # Generate → import → export → compare
│   ├── TimelineReaderTests/
│   │   └── TimelineSerializerTests.swift
│   └── NetworkingTests/
│       ├── BackendClientTests.swift
│       └── WebSocketClientTests.swift
│
└── Resources/
    ├── FCPXMLv1_10.dtd                         # Apple FCPXML DTD for validation
    ├── FCPXMLv1_11.dtd                         # Apple FCPXML DTD (FCP 11+)
    └── DefaultEffectIDs.plist                  # Built-in FCP effect identifiers
```

**Target summary:**
- **FCPAgent** (macOS Application): The host app. Required by Apple's extension model — every Workflow Extension must be embedded inside a host app. The host app starts the backend server, manages preferences, and handles security-scoped bookmark storage. Minimal UI; the real interface is the extension panel inside FCP.
- **FCPAgentExtension** (Workflow Extension): The panel that appears inside FCP. Embeds SwiftUI views for chat, timeline inspection, and media browsing. Uses `ProExtensionHost` to read FCP's timeline. Communicates with backend over localhost.
- **Shared** (Framework): Models, networking, timeline reading, and FCPXML generation code shared between both targets. The FCPXML generator is the most substantial component — it translates abstract sequence operations into valid FCPXML documents.

---

### Capability Mapping with Three-Tier Fallbacks

| Operation | Primary (ProVideo API) | Fallback (FCPXML Import) | Last Resort (Pasteboard / Manual) |
|---|---|---|---|
| **Read timeline structure** | `ProExtensionHost.timeline` — full clip list, durations, in/out points, source paths | Export FCPXML from FCP (File > Export XML), parse result | User describes timeline verbally in chat |
| **Add clips to timeline** | Not supported (read-only) | Generate FCPXML with `<asset-clip>` elements in `<spine>`, import into FCP | Drag-and-drop from extension's media browser to FCP timeline via `NSPasteboard` with FCPXML clip payload |
| **Move/trim clips** | Not supported | Generate FCPXML representing the desired final state; user imports as new project or event | Provide timecode instructions for manual adjustment |
| **Set clip volume** | Not supported | `<adjust-volume amount="-6dB"/>` inside `<asset-clip>` in FCPXML | Display dB value for user to set manually in Inspector |
| **Add transitions** | Not supported | `<transition>` element between adjacent clips in spine, referencing built-in effect IDs | Name the transition and duration; user applies manually |
| **Add markers** | Not supported | `<marker start="..." duration="..." value="Note text"/>` nested inside clips | Copy marker list to pasteboard; user adds manually |
| **Add captions** | Not supported | Caption roles with `<caption>` elements in FCPXML (iTT/SRT/CEA-608 format) | Export `.itt` or `.srt` file for manual import |
| **Import media** | Not supported | `<asset>` elements in `<resources>` with `src` file paths; FCP imports referenced media on XML import | Provide file paths; user imports via File > Import |
| **Export/render** | Not supported | Not applicable (FCP handles rendering) | Instruct user: Share > Export File |
| **Manage events/libraries** | Not supported | `<library>` > `<event>` structure in FCPXML creates events on import | Instruct user to create events manually |
| **Roles (audio lanes)** | Read role assignments from timeline | `audioRole="dialogue.dialogue-1"` attributes on clips in FCPXML | List role assignments; user applies in Inspector |
| **Compound clips** | Read compound clip structure | `<compound-clip>` with nested `<spine>` in FCPXML | Instruct user to select clips and choose File > New Compound Clip |
| **Multicam clips** | Read multicam angle info | `<multicam>` resource with `<mc-angle>` elements; `<mc-clip>` in spine with `videoAngleID`/`audioAngleID` | Provide angle names and sync points; user creates multicam manually |
| **Set clip transform** | Not supported | `<adjust-transform position="x y" scale="1.0" rotation="0"/>` in clip | Provide transform values; user enters in Inspector |
| **Apply effects** | Not supported | `<filter-video ref="effectID"/>` nested in clip (only built-in FCP effects with known IDs) | Name the effect and parameters; user applies manually |
| **Keywords and favorites** | Not supported | `<keyword start="..." duration="..." value="tag"/>` and `<rating value="favorite"/>` on clips | Copy keyword list to pasteboard |

---

### FCPXML Deep-Dive (Critical Section)

FCPXML is the single write channel into Final Cut Pro. Every timeline modification — from adding a single clip to building a complete multicam sequence — must be expressed as a valid FCPXML document. Understanding FCPXML's data model is not optional; it is the engineering core of the FCP integration.

#### FCPXML Document Structure

A complete FCPXML document has this overall shape:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fcpxml>

<fcpxml version="1.11">

    <!-- ============================================ -->
    <!-- RESOURCES: Shared definitions (formats,      -->
    <!-- assets, effects) referenced by ID throughout -->
    <!-- ============================================ -->
    <resources>
        <!-- Format: defines frame size, frame rate, color space -->
        <format id="r1"
                name="FFVideoFormat1080p2997"
                frameDuration="1001/30000s"
                width="1920"
                height="1080"
                colorSpace="1-1-1 (Rec. 709)"/>

        <!-- Asset: a source media file -->
        <asset id="r2"
               name="Interview A-Cam"
               uid="A1B2C3D4E5F6"
               src="file:///Users/editor/Media/interview_acam.mov"
               start="0s"
               duration="3603600/30000s"
               hasVideo="1"
               hasAudio="1"
               format="r1"
               audioSources="1"
               audioChannels="2"
               audioRate="48000"/>

        <!-- Second asset -->
        <asset id="r3"
               name="B-Roll City"
               uid="F6E5D4C3B2A1"
               src="file:///Users/editor/Media/broll_city.mov"
               start="0s"
               duration="901800/30000s"
               hasVideo="1"
               hasAudio="1"
               format="r1"
               audioSources="1"
               audioChannels="2"
               audioRate="48000"/>

        <!-- Audio-only asset (voiceover) -->
        <asset id="r4"
               name="Voiceover Final"
               uid="112233445566"
               src="file:///Users/editor/Media/vo_final.wav"
               start="0s"
               duration="1801800/30000s"
               hasVideo="0"
               hasAudio="1"
               audioSources="1"
               audioChannels="1"
               audioRate="48000"/>

        <!-- Effect: cross dissolve (built-in FCP effect) -->
        <effect id="r5"
                name="Cross Dissolve"
                uid=".../Transitions.localized/Dissolve.localized/Cross Dissolve.effectBundle"/>

        <!-- Effect: audio crossfade -->
        <effect id="r6"
                name="Audio Crossfade"
                uid=".../Transitions.localized/Dissolve.localized/Audio Crossfade.effectBundle"/>
    </resources>

    <!-- ============================================ -->
    <!-- LIBRARY > EVENT > PROJECT > SEQUENCE > SPINE -->
    <!-- ============================================ -->
    <library location="file:///Users/editor/Movies/MyLibrary.fcpbundle/">
        <event name="Agent Output">

            <project name="Interview Cut v1" uid="PROJ-UUID-001"
                     modDate="2026-06-12 09:30:00 -0700">

                <sequence format="r1"
                          duration="5405400/30000s"
                          tcStart="0s"
                          tcFormat="NDF"
                          audioLayout="stereo"
                          audioRate="48k">

                    <!-- =============================== -->
                    <!-- SPINE: The primary storyline     -->
                    <!-- =============================== -->
                    <spine>

                        <!-- Clip 1: Interview segment -->
                        <asset-clip ref="r2"
                                    name="Interview - Opening"
                                    offset="0s"
                                    start="300300/30000s"
                                    duration="1801800/30000s"
                                    format="r1"
                                    tcFormat="NDF"
                                    audioRole="dialogue.dialogue-1">

                            <!-- Marker on this clip -->
                            <marker start="150150/30000s"
                                    duration="1001/30000s"
                                    value="Great soundbite"/>

                            <!-- Keyword range -->
                            <keyword start="0s"
                                     duration="600600/30000s"
                                     value="intro"/>

                            <!-- Volume adjustment: -3dB -->
                            <adjust-volume amount="-3dB"/>

                            <!-- === CONNECTED CLIP (B-roll overlay) === -->
                            <!-- This is how V2+ content is represented -->
                            <!-- lane="1" = one layer above the spine   -->
                            <asset-clip ref="r3"
                                        name="B-Roll City Overlay"
                                        lane="1"
                                        offset="600600/30000s"
                                        start="0s"
                                        duration="300300/30000s"
                                        format="r1">

                                <!-- Transform: scale down to PiP -->
                                <adjust-transform
                                    position="-480 270"
                                    anchor="0 0"
                                    scale="0.35 0.35"
                                    rotation="0"/>
                            </asset-clip>

                            <!-- === CONNECTED AUDIO (voiceover) === -->
                            <!-- lane="-1" = audio below the spine   -->
                            <asset-clip ref="r4"
                                        name="Voiceover"
                                        lane="-1"
                                        offset="900900/30000s"
                                        start="0s"
                                        duration="901800/30000s"
                                        audioRole="dialogue.voiceover-1"/>

                        </asset-clip>

                        <!-- Transition between clip 1 and clip 2 -->
                        <transition name="Cross Dissolve"
                                    offset="1801800/30000s"
                                    duration="30030/30000s">
                            <filter-video ref="r5" name="Cross Dissolve"/>
                            <filter-audio ref="r6" name="Audio Crossfade"/>
                        </transition>

                        <!-- Clip 2: Interview continuation -->
                        <asset-clip ref="r2"
                                    name="Interview - Main Body"
                                    offset="1801800/30000s"
                                    start="3603600/30000s"
                                    duration="2702700/30000s"
                                    format="r1"
                                    tcFormat="NDF"
                                    audioRole="dialogue.dialogue-1">

                            <rating value="favorite"/>
                        </asset-clip>

                        <!-- Gap: empty space in the primary storyline -->
                        <gap name="Gap"
                             offset="4504500/30000s"
                             duration="300300/30000s"/>

                        <!-- Clip 3: B-roll as primary storyline clip -->
                        <asset-clip ref="r3"
                                    name="B-Roll City Closing"
                                    offset="4804800/30000s"
                                    start="300300/30000s"
                                    duration="600600/30000s"
                                    format="r1"
                                    audioRole="effects.effects-1"/>

                    </spine>
                </sequence>
            </project>
        </event>
    </library>
</fcpxml>
```

Key structural rules:
- Every `<asset-clip>` must reference an `<asset>` in `<resources>` via the `ref` attribute.
- Every `<asset>` must reference a `<format>` via the `format` attribute.
- The `src` attribute on `<asset>` uses `file://` URLs with absolute paths.
- `offset` is the clip's position on the timeline. `start` is the in-point within the source media. `duration` is the clip's length on the timeline.
- Transitions sit between adjacent clips in the spine and consume time from both neighbors (the transition's duration overlaps the tail of the outgoing clip and the head of the incoming clip).
- Connected clips (overlays, B-roll, titles) are nested as children of a spine clip, with a `lane` attribute indicating their vertical layer.

---

#### Spine-Based Model vs. Track-Based Model

This is the most significant conceptual difference between FCP and every other major NLE. It affects every aspect of FCPXML generation.

**Track-based model (Premiere, Resolve, abstract sequence model):**
Clips live on numbered tracks (V1, V2, V3, A1, A2). Each track is an independent lane. A clip's position is defined by its track and its timeline offset. Tracks are peers — no track is structurally "primary."

```
V3: |           [Title Card]           |
V2: |     [B-Roll]     |              |
V1: | [Interview A] | [Interview B] | [Interview C] |
A1: | [Interview A] | [Interview B] | [Interview C] |
A2: |          [Music Bed]            |
```

**Spine-based model (FCP):**
There is one primary storyline (the spine). Clips in the spine are sequential — they flow one after another like beads on a string. Everything else is a *connected clip* that attaches to a specific point on a spine clip. There are no independent tracks; the vertical stacking order is determined by the `lane` attribute on connected clips.

```
SPINE:  [Interview A] → [Interview B] → [Interview C]
                ↑               ↑
          [B-Roll]        [Title Card]     ← connected clips (lane="1")
     [Music Bed ──────────────────────]    ← connected clip (lane="-1")
```

**Translation from track model to spine model:**

The abstract sequence model (and Premiere) uses tracks. FCP uses spines. The FCPXML generator must perform this translation:

1. **V1 clips → spine clips.** V1 is the primary storyline. V1 clips become `<asset-clip>` elements directly inside `<spine>`, ordered sequentially by their timeline offset.

2. **V1 gaps → `<gap>` elements.** If there is empty space between V1 clips, insert a `<gap>` element with the appropriate duration. Gaps are structural — the spine must be contiguous.

3. **V2+ clips → connected clips.** Any clip on V2 or higher becomes a connected clip nested inside the spine clip it overlaps with. The `lane` attribute indicates the layer: `lane="1"` for V2, `lane="2"` for V3, etc. The connected clip's `offset` is relative to the start of the parent spine clip.

4. **Audio-only clips on A2+ → connected clips with negative lanes.** Audio tracks below the primary become connected clips with `lane="-1"`, `lane="-2"`, etc.

5. **Multi-span connected clips.** When a V2 clip spans multiple V1 clips, it must be attached to one of them. Choose the V1 clip with the greatest temporal overlap. The connected clip's offset is calculated relative to that parent.

**Complex translation example — 3-track timeline to spine + connected clips:**

Source (track model):
```
V3: |                    [Lower Third "John Smith"] (8s-14s)     |
V2: |  [B-Roll Park] (3s-9s)  |                                 |
V1: | [Interview Pt1] (0s-6s) | [Interview Pt2] (6s-12s) | [Interview Pt3] (12s-18s) |
A1: | [Int. Audio 1]  (0s-6s) | [Int. Audio 2]  (6s-12s) | [Int. Audio 3]  (12s-18s) |
A2: |              [Music Bed] (0s-18s)                          |
```

Generated FCPXML spine:
```xml
<spine>
    <!-- V1 Clip 1: Interview Pt1 (0s-6s) -->
    <asset-clip ref="r2" name="Interview Pt1"
                offset="0s" start="0s" duration="6006000/30000s"
                audioRole="dialogue.dialogue-1">

        <!-- V2 connected: B-Roll Park attaches here (overlap 3s-6s = 3s) -->
        <asset-clip ref="r5" name="B-Roll Park"
                    lane="1"
                    offset="3003000/30000s"
                    start="0s"
                    duration="6006000/30000s"/>

        <!-- A2 connected: Music Bed starts here -->
        <asset-clip ref="r6" name="Music Bed"
                    lane="-1"
                    offset="0s"
                    start="0s"
                    duration="18018000/30000s"
                    audioRole="music.music-1"/>
    </asset-clip>

    <!-- V1 Clip 2: Interview Pt2 (6s-12s) -->
    <asset-clip ref="r2" name="Interview Pt2"
                offset="6006000/30000s" start="6006000/30000s" duration="6006000/30000s"
                audioRole="dialogue.dialogue-1">

        <!-- V3 connected: Lower Third attaches here (overlap 8s-12s = 4s) -->
        <!-- Note: offset is relative to THIS clip's start (6s), so 8s-6s = 2s -->
        <asset-clip ref="r7" name="Lower Third - John Smith"
                    lane="2"
                    offset="2002000/30000s"
                    start="0s"
                    duration="6006000/30000s"/>
    </asset-clip>

    <!-- V1 Clip 3: Interview Pt3 (12s-18s) -->
    <asset-clip ref="r2" name="Interview Pt3"
                offset="12012000/30000s" start="12012000/30000s" duration="6006000/30000s"
                audioRole="dialogue.dialogue-1"/>
</spine>
```

Critical subtlety: The B-Roll clip on V2 spans from 3s to 9s, crossing the V1 cut point at 6s. It attaches to Interview Pt1 (the first V1 clip it touches) with `offset="3003000/30000s"` relative to Pt1's start, and its full `duration="6006000/30000s"` extends past Pt1's end into the region covered by Pt2. FCP handles this visually — the connected clip "hangs" past its parent's boundary. Similarly, the Music Bed spans the entire timeline but attaches to the first V1 clip; its duration extends across all three V1 clips.

---

#### Rational Time

All time values in FCPXML are expressed as rational fractions of seconds. This is non-negotiable — FCP rejects floating-point time values. The format is `numerator/denominators` (e.g., `1001/30000s`). Integer seconds can be written as `0s`, `5s`, `10s` without a denominator.

**Why rational time?**
Video frame rates like 29.97 fps and 23.976 fps cannot be represented exactly in floating point. 29.97 fps is actually 30000/1001 frames per second — a rational number. Using rational arithmetic throughout prevents the accumulated rounding errors that plague float-based timeline systems.

**Common frame rate representations:**

| Frame Rate | Frame Duration (rational) | Denominator | Notes |
|---|---|---|---|
| 23.976 fps | `1001/24000s` | 24000 | Film-originated, NTSC-pulldown |
| 24 fps | `1/24s` or `1000/24000s` | 24000 or 24 | True cinema |
| 25 fps | `1/25s` or `1000/25000s` | 25000 or 25 | PAL |
| 29.97 fps | `1001/30000s` | 30000 | NTSC standard |
| 30 fps | `1/30s` or `1000/30000s` | 30000 or 30 | Progressive web |
| 50 fps | `1/50s` or `1000/50000s` | 50000 or 50 | PAL high-frame-rate |
| 59.94 fps | `1001/60000s` | 60000 | NTSC high-frame-rate |
| 60 fps | `1/60s` or `1000/60000s` | 60000 or 60 | Progressive high-frame-rate |

**Converting float seconds to rational time:**

The conversion must be exact for the target frame rate. A naive float-to-fraction conversion will produce incorrect results.

```swift
struct RationalTime {
    let numerator: Int64
    let denominator: Int32

    /// Convert float seconds to rational time, snapped to the nearest frame
    /// boundary for the given frame rate.
    static func from(seconds: Double, frameRate: FrameRate) -> RationalTime {
        let fps = frameRate.rationalFPS  // e.g., (30000, 1001) for 29.97
        let frameDenom = fps.numerator   // 30000
        let frameNum = fps.denominator   // 1001

        // Calculate total frames (round to nearest frame)
        let totalFrames = Int64((seconds * Double(frameDenom) / Double(frameNum)).rounded())

        // Express as rational seconds: totalFrames * frameNum / frameDenom
        return RationalTime(
            numerator: totalFrames * Int64(frameNum),
            denominator: Int32(frameDenom)
        )
    }

    var fcpxmlString: String {
        if denominator == 1 {
            return "\(numerator)s"
        }
        return "\(numerator)/\(denominator)s"
    }
}
```

**Gotcha — rounding errors:**
Converting `10.0` seconds at 29.97 fps naively: `10.0 * 30000 / 1001 = 299.7002997...` frames. Round to 300 frames. Result: `300 * 1001 / 30000 = 300300/30000s`. This is correct.

But converting `10.033333...` seconds (which might be 10s + 1 frame at 30fps but is NOT an exact frame boundary at 29.97fps) will round to the nearest 29.97fps frame. The generator must always snap to the target frame rate's grid.

**Arithmetic operations on rational time:**
Addition, subtraction, and comparison of rational times must use proper fraction arithmetic (common denominators) to avoid precision loss. Never convert to float for intermediate calculations.

```swift
extension RationalTime {
    static func + (lhs: RationalTime, rhs: RationalTime) -> RationalTime {
        let commonDenom = lcm(Int64(lhs.denominator), Int64(rhs.denominator))
        let newNum = lhs.numerator * (commonDenom / Int64(lhs.denominator))
                   + rhs.numerator * (commonDenom / Int64(rhs.denominator))
        return RationalTime(numerator: newNum, denominator: Int32(commonDenom))
            .reduced()
    }

    func reduced() -> RationalTime {
        let g = gcd(abs(numerator), Int64(denominator))
        return RationalTime(
            numerator: numerator / g,
            denominator: Int32(Int64(denominator) / g)
        )
    }
}
```

---

#### Roles Instead of Tracks

FCP does not have numbered audio tracks. Instead, it uses a **role** system that categorizes clips by editorial function. This is one of FCP's most distinctive features and requires careful mapping from track-based abstract models.

**Built-in roles:**
- `Video` — default video role
- `Titles` — text and title overlays
- `Dialogue` — spoken word audio (interviews, voiceover)
- `Music` — music beds, scores, stingers
- `Effects` — sound effects, foley, ambient audio

**Subroles:**
Each role can have subroles for finer granularity: `dialogue.dialogue-1`, `dialogue.voiceover-1`, `music.music-1`, `music.score-1`. Subroles appear as sub-lanes within the role in FCP's timeline index.

**Custom roles:**
FCPXML can define custom roles that FCP will create on import. For example, `audioRole="interview.guest-1"` creates an "Interview" parent role with a "Guest-1" subrole.

**Mapping from abstract model tracks to FCP roles:**

| Abstract Track | Default FCP Role | Rationale |
|---|---|---|
| A1 (primary audio, linked to V1) | `dialogue.dialogue-1` | Primary audio is usually dialogue |
| A2 (secondary audio) | `dialogue.dialogue-2` or `music.music-1` | Context-dependent; music beds → Music role |
| A3 (tertiary audio) | `effects.effects-1` | Often SFX or ambient |
| Additional audio tracks | Custom roles based on content | Agent should infer from analysis |

**FCPXML role assignment syntax:**

```xml
<!-- Audio role on an asset-clip -->
<asset-clip ref="r2" audioRole="dialogue.interview-1" ... />

<!-- Video role (less common to override) -->
<asset-clip ref="r2" videoRole="video.video-1" ... />

<!-- Clip with both custom audio and video roles -->
<asset-clip ref="r2"
            audioRole="music.score-1"
            videoRole="video.broll-1"
            ... />
```

**Role implications for export:**
When users export from FCP using roles, each role becomes a separate audio stem. This means correct role assignment during FCPXML import directly affects downstream deliverables. Assigning all audio to `dialogue` when some is music will produce unusable stems.

---

#### Connected Clips (V2+ Translation)

Connected clips are the mechanism for all non-primary-storyline content. Understanding their positioning model is essential.

**Attachment model:**
A connected clip attaches to a *point* on a spine clip. That point is specified by the connected clip's `offset` attribute, which is calculated relative to the spine's timeline (not relative to the parent clip's start). However, the connected clip is *structurally* a child element of the spine clip it attaches to.

**Which spine clip does it attach to?**
When a V2 clip overlaps a V1 clip, the V2 clip becomes a child of that V1 clip. When a V2 clip overlaps multiple V1 clips, attach it to the V1 clip where the V2 clip's *start point* falls. FCP will visually extend the connected clip past the parent clip's boundaries as needed.

**Lane assignment:**
- `lane="1"` — first layer above the primary storyline (V2 equivalent)
- `lane="2"` — second layer above (V3 equivalent)
- `lane="-1"` — first layer below (audio underlays, typically)
- `lane="-2"` — second layer below
- Omitted `lane` or `lane="0"` — part of the primary storyline itself (not valid for connected clips)

**Offset calculation for connected clips:**
The `offset` attribute on a connected clip specifies where on the *timeline* the connected clip begins. This is an absolute timeline position, expressed relative to the sequence's `tcStart`. It is NOT relative to the parent spine clip's start.

```
Example:
- Spine clip "Interview" starts at timeline 10s, duration 20s (ends at 30s)
- V2 clip "B-Roll" should start at timeline 15s, duration 5s

Connected clip XML:
<asset-clip ref="r2" name="Interview"
            offset="10010000/30000s" start="0s" duration="20020000/30000s">

    <asset-clip ref="r3" name="B-Roll"
                lane="1"
                offset="15015000/30000s"
                start="0s"
                duration="5005000/30000s"/>
</asset-clip>
```

**Edge case — connected clip spanning a gap:**
If V2 content exists over a region where V1 has a gap, the connected clip attaches to the `<gap>` element:

```xml
<gap offset="10010000/30000s" duration="5005000/30000s">
    <asset-clip ref="r3" name="B-Roll Over Gap"
                lane="1"
                offset="10010000/30000s"
                start="0s"
                duration="5005000/30000s"/>
</gap>
```

**Edge case — connected clip extending before parent clip start (negative relative position):**
If a connected clip needs to start before the parent spine clip's timeline position, the offset value will naturally be less than the parent's offset. FCP handles this, but validation logic must account for it — the connected clip's offset can be less than the parent's offset when the connected clip is meant to begin before the parent.

---

#### Captions in FCPXML

FCP supports three caption standards, each with different FCPXML representation:

**iTT (iTunes Timed Text):**
```xml
<caption name="Hello, welcome to the show."
         lane="1"
         offset="0s"
         duration="3003000/30000s"
         role="iTT.en"/>
```

**SRT (SubRip):**
```xml
<caption name="Hello, welcome to the show."
         lane="1"
         offset="0s"
         duration="3003000/30000s"
         role="srt.en"/>
```

**CEA-608:**
```xml
<caption name="Hello, welcome to the show."
         lane="1"
         offset="0s"
         duration="3003000/30000s"
         role="closedCaption.CEA-608.en"
         placement="bottom"/>
```

Captions appear as connected elements on their own lane, similar to connected clips but with the `<caption>` element type. The `role` attribute specifies both the caption standard and the language. Multiple languages can coexist using different roles (e.g., `iTT.en`, `iTT.es`).

---

#### Multicam Clips in FCPXML

Multicam clips in FCPXML use a two-part structure: a `<multicam>` resource definition and `<mc-clip>` elements in the spine.

**Resource definition:**
```xml
<resources>
    <multicam id="r10" name="Interview Multicam" tcStart="0s" tcFormat="NDF" format="r1">
        <mc-angle name="A-Cam Wide" angleID="angle-1">
            <asset-clip ref="r2" offset="0s" start="0s" duration="3603600/30000s"
                        audioRole="dialogue.dialogue-1"/>
        </mc-angle>
        <mc-angle name="B-Cam Close" angleID="angle-2">
            <asset-clip ref="r3" offset="0s" start="0s" duration="3603600/30000s"
                        audioRole="dialogue.dialogue-2"/>
        </mc-angle>
        <mc-angle name="Screen Capture" angleID="angle-3">
            <asset-clip ref="r4" offset="0s" start="0s" duration="3603600/30000s"/>
        </mc-angle>
    </multicam>
</resources>
```

**Timeline usage:**
```xml
<spine>
    <mc-clip ref="r10"
             name="Interview Multicam"
             offset="0s"
             start="0s"
             duration="1801800/30000s"
             audioAngleID="angle-1"
             videoAngleID="angle-1"/>

    <!-- Cut to B-Cam angle -->
    <mc-clip ref="r10"
             name="Interview Multicam"
             offset="1801800/30000s"
             start="1801800/30000s"
             duration="901800/30000s"
             audioAngleID="angle-1"
             videoAngleID="angle-2"/>
</spine>
```

The `videoAngleID` and `audioAngleID` attributes control which camera angle is active for video and audio independently. This is how FCP represents multicam edits — each cut point is a separate `<mc-clip>` with different angle selections.

---

#### Compound Clips in FCPXML

Compound clips encapsulate a self-contained spine that can be used as a single clip in the parent timeline:

```xml
<resources>
    <media id="r15" name="Opening Sequence">
        <sequence format="r1" duration="5005000/30000s"
                  tcStart="0s" tcFormat="NDF"
                  audioLayout="stereo" audioRate="48k">
            <spine>
                <asset-clip ref="r2" offset="0s" start="0s"
                            duration="3003000/30000s"/>
                <transition name="Cross Dissolve" offset="3003000/30000s"
                            duration="30030/30000s">
                    <filter-video ref="r5"/>
                </transition>
                <asset-clip ref="r3" offset="3003000/30000s" start="0s"
                            duration="2002000/30000s"/>
            </spine>
        </sequence>
    </media>
</resources>

<!-- In the main spine, used as a single clip -->
<spine>
    <ref-clip ref="r15" name="Opening Sequence"
              offset="0s" duration="5005000/30000s"/>
</spine>
```

Compound clips are useful for packaging complex sub-sequences (intros, outros, multi-layered composites) as reusable units that the editor can break apart later if needed.

---

### FCPXML Version Targeting

| FCPXML Version | Minimum FCP Version | Key Additions |
|---|---|---|
| 1.8 | FCP 10.4.0 | Workflow Extensions support, library-level XML, stabilization metadata |
| 1.9 | FCP 10.4.4 | Enhanced roles, improved audio channel configuration |
| 1.10 | FCP 10.6.0 | Object tracking, Cinematic mode data, enhanced color metadata |
| 1.11 | FCP 11.0 (2024) | Spatial video, enhanced caption support, new effect parameters |
| 1.12 | FCP 11.0.1 | Magnetic Mask, scene detection metadata |
| 1.13 | FCP 11.1 | Transcribe to Captions data, enhanced AI-related metadata |

**Recommended strategy:**

- **Default target: v1.10.** This covers FCP 10.6+ which represents the vast majority of active users. It supports all core editing operations: clips, transitions, roles, markers, captions, effects, multicam, compound clips, and connected clips.
- **Opt-in v1.11+ for latest features.** When the user's FCP version is known (detectable by checking the installed app version via `mdls` or checking the library format), upgrade to v1.11 or later to access spatial video, enhanced captions, and newer effect parameters.
- **Never go below v1.8.** Users on FCP versions older than 10.4 represent a negligible share of the installed base and lack Workflow Extension support entirely.

**DTD validation:**
Apple publishes FCPXML DTDs for each version. The FCPXML generator must validate output against the target DTD before presenting it for import. Invalid FCPXML either fails silently (clips are dropped without warning) or triggers a vague "The XML document could not be imported" error.

```swift
func validateFCPXML(_ document: XMLDocument, version: FCPXMLVersion) throws {
    let dtdURL = Bundle.main.url(forResource: "FCPXMLv\(version.filenameSuffix)",
                                  withExtension: "dtd")!
    let dtd = try XMLDTD(contentsOf: dtdURL)
    document.dtd = dtd
    try document.validate()
}
```

Validation catches:
- Missing required attributes (e.g., `ref` on `<asset-clip>`)
- Invalid element nesting (e.g., `<transition>` outside `<spine>`)
- Unknown element names from newer versions used with older DTDs
- Malformed rational time values

---

### FCPXML Known Issues and Workarounds

These are production-tested failure modes that the FCPXML generator must handle. Each has caused real import failures in shipping integrations.

**1. Non-US locale date formats in `modDate`**
FCP's XML parser is locale-sensitive for the `modDate` attribute on `<project>` and `<event>` elements. Dates formatted with locale-specific separators (e.g., `12.06.2026` in German locale) cause import failures on systems with different locale settings.

*Workaround:* Always write `modDate` in the format `YYYY-MM-DD HH:MM:SS ±HHMM` (e.g., `2026-06-12 09:30:00 -0700`). Alternatively, omit `modDate` entirely — FCP will use the current timestamp. The safest approach is omission.

**2. Missing `<format>` resource causes silent clip loss**
If an `<asset-clip>` references a format ID that is not declared in `<resources>`, FCP will import the FCPXML without error but silently drop the clip. No warning, no error message — the clip simply does not appear.

*Workaround:* Always declare `<format>` resources and verify every `format` attribute reference resolves. The validator must check referential integrity — every `ref` and `format` attribute must point to an existing resource ID.

**3. Rational time precision mismatch**
Expressing `10.0` seconds as `10000/1000s` works, but expressing it as `300000/30000s` is more correct for a 29.97fps timeline because the denominator matches the frame rate's time scale. FCP is generally tolerant, but mismatched denominators can cause sub-frame positioning errors that manifest as single-frame flash frames or audio pops.

*Workaround:* Always use the frame rate's native denominator. For 29.97fps content, all times should use `/30000s`. For 23.976fps, use `/24000s`. For 25fps, use `/25000s` or integer seconds.

**4. Large FCPXML files (1000+ clips) can cause FCP import stalls**
FCPXML import is single-threaded in FCP. Documents with more than approximately 1000 clips cause the import progress bar to stall, and FCP may become unresponsive for several minutes. Documents with 5000+ clips have been observed to cause FCP to hang indefinitely.

*Workaround:* Split large imports across multiple events. Generate separate FCPXML documents, each containing a subset of clips under a different `<event>` name. Import sequentially. Alternatively, use FCPXML bundles (`.fcpxmld` directories) which FCP handles more efficiently for large media sets.

**5. Connected clips with complex overlap calculations**
When a connected clip extends past the end of its parent spine clip into the territory of the next spine clip, FCP handles the visual display correctly. However, if the parent spine clip is trimmed or deleted, the connected clip becomes orphaned and may jump to an unexpected position.

*Workaround:* When a connected clip's duration exceeds its parent spine clip's remaining duration from the attachment point, consider splitting the connected clip at the parent clip's boundary and attaching the second half to the next spine clip. This is more robust but complicates the generation logic.

**6. Audio-only assets need explicit `hasVideo="0"`**
If an audio-only file (WAV, MP3, AAC) is declared as an `<asset>` without `hasVideo="0"`, FCP may attempt to decode a video track, resulting in a missing media warning badge on the clip.

*Workaround:* Always set `hasVideo="0"` on audio-only assets. Conversely, set `hasAudio="0"` on assets that are video-only (rare, but occurs with silent screen recordings or image sequences).

**7. File URL encoding**
The `src` attribute on `<asset>` must be a properly encoded `file://` URL. Spaces must be `%20`, not `+`. Non-ASCII characters must be percent-encoded. Tilde (`~`) is not expanded — use the full absolute path.

*Workaround:* Use Foundation's `URL(fileURLWithPath:)` initializer to construct file URLs, then extract `.absoluteString` for the `src` attribute. Never construct file URLs by string concatenation.

**8. Effect IDs are not stable across FCP versions**
Built-in FCP effects (transitions, generators, titles) have internal UIDs that can change between FCP major versions. Hardcoding effect UIDs from one version may produce "missing effect" warnings in another.

*Workaround:* Maintain a mapping of effect names to UIDs per FCP version. For transitions, the Cross Dissolve is the most stable — its UID has not changed across recent versions. For less common effects, prefer generating FCPXML without the effect and instructing the user to apply it manually, rather than risking a missing-effect error.

---

### ProVideo Framework (Read Path)

The ProVideo framework (`ProExtensionHost`) provides the Workflow Extension's read access to FCP's current state. This is the only way to programmatically observe what the user has on their timeline.

**Framework import:**
```swift
import ProExtensionHost
```

**Accessing the FCP host:**
```swift
class ExtensionViewController: ProExtensionHostProcessorViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // The extension's connection to FCP is managed by the superclass
    }

    // Called when FCP's active sequence changes
    override func activeSequenceChanged(to sequence: ProExtensionSequence?) {
        guard let sequence = sequence else { return }
        readTimeline(from: sequence)
    }

    private func readTimeline(from sequence: ProExtensionSequence) {
        // Access sequence properties
        let name = sequence.name
        let duration = sequence.duration  // CMTime

        // Read clips from the sequence
        sequence.getClips { clips in
            for clip in clips {
                let clipName = clip.name
                let clipDuration = clip.duration      // CMTime
                let clipStart = clip.timeRange.start   // CMTime (timeline position)
                let sourceURL = clip.mediaURL          // URL to source file
                // ... serialize and send to backend
            }
        }
    }
}
```

**What the ProVideo framework provides:**
- Current active sequence name, duration, and format (resolution, frame rate)
- List of clips in the timeline with names, durations, and timeline positions
- Source media file URLs for each clip
- In/out points (source start and end within the media file)
- Selected clips (which clips the user has currently selected)
- Playhead position (current playback time)
- Audio/video role assignments on clips

**What it does NOT provide:**
- No timeline modification — cannot add, remove, move, or trim clips
- No effect inspection — cannot read which effects are applied to clips
- No keyframe data — cannot read animation curves
- No library/event management — cannot create or modify organizational structures
- No render/export control — cannot trigger exports programmatically
- No undo integration — cannot participate in FCP's undo stack

**Version requirements:**
- ProVideo framework: macOS 13.0+ (Ventura)
- Workflow Extension support: FCP 10.4.4+ (FCPXML 1.9+)
- Enhanced timeline access: FCP 10.6+ (recommended minimum)

**Data flow:**
1. Extension reads timeline state via ProVideo framework
2. Serializes clip data to JSON
3. Sends JSON to backend server via WebSocket
4. Backend hydrates its internal workspace model with FCP timeline state
5. Agent operates on the workspace model
6. Backend generates FCPXML for any modifications
7. FCPXML is sent back to extension
8. Extension presents FCPXML for import into FCP (drag-drop, file write, or pasteboard)

---

### Workflow Extension UX

**Appearance in FCP:**
The extension appears in FCP's Window > Extensions menu. Users click the extension name to open the panel. The panel docks on the right side of the FCP interface, similar to FCP's built-in Inspector panel. It can also float as a separate window.

**SwiftUI rendering:**
The extension's UI is built entirely in SwiftUI, hosted inside an `NSViewController` subclass (`ProExtensionHostProcessorViewController`). This provides native macOS look and feel — dark mode support, system fonts, proper contrast ratios, and standard macOS controls.

```swift
class ExtensionViewController: ProExtensionHostProcessorViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        let rootView = ExtensionRootView(
            backendClient: BackendClient.shared,
            timelineReader: TimelineReader(host: self)
        )

        let hostingView = NSHostingView(rootView: rootView)
        hostingView.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(hostingView)
        NSLayoutConstraint.activate([
            hostingView.topAnchor.constraint(equalTo: view.topAnchor),
            hostingView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
            hostingView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            hostingView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
        ])
    }
}
```

**Backend communication:**

REST (for request-response operations):
```swift
class BackendClient {
    private let session = URLSession.shared
    private let baseURL = URL(string: "http://127.0.0.1:9274")!

    func sendMessage(_ message: String, context: TimelineState) async throws -> AgentResponse {
        var request = URLRequest(url: baseURL.appendingPathComponent("/api/chat"))
        request.httpMethod = "POST"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")

        let payload = ChatRequest(message: message, timelineContext: context)
        request.httpBody = try JSONEncoder().encode(payload)

        let (data, _) = try await session.data(for: request)
        return try JSONDecoder().decode(AgentResponse.self, from: data)
    }
}
```

WebSocket (for real-time streaming and job progress):
```swift
class WebSocketClient: ObservableObject {
    private var webSocketTask: URLSessionWebSocketTask?
    @Published var connectionState: ConnectionState = .disconnected

    func connect() {
        let url = URL(string: "ws://127.0.0.1:9274/ws")!
        webSocketTask = URLSession.shared.webSocketTask(with: url)
        webSocketTask?.resume()
        connectionState = .connected
        receiveMessages()
    }

    private func receiveMessages() {
        webSocketTask?.receive { [weak self] result in
            switch result {
            case .success(let message):
                switch message {
                case .string(let text):
                    self?.handleMessage(text)
                case .data(let data):
                    self?.handleBinaryMessage(data)
                @unknown default:
                    break
                }
                self?.receiveMessages()  // Continue listening
            case .failure(let error):
                self?.connectionState = .disconnected
                self?.scheduleReconnect()
            }
        }
    }
}
```

**Sandbox constraints:**
Workflow Extensions run in the macOS App Sandbox. This imposes significant constraints:

- **File access:** The extension cannot read arbitrary files on disk. It can only access files the user has explicitly granted access to (via an Open panel or drag-and-drop). For persistent access to user-granted locations, use security-scoped bookmarks.
- **Network:** Outbound network access requires the `com.apple.security.network.client` entitlement. Since the extension communicates with a localhost backend, this entitlement is required.
- **Process execution:** The extension cannot spawn child processes. The backend server must be started by the host app, not the extension.
- **Inter-process communication:** The extension communicates with the host app via `NSXPCConnection` if needed, and with FCP via the ProVideo framework. All other IPC is via the localhost network stack.

**Security-scoped bookmarks for media access:**
When the user grants access to a media directory (e.g., their footage folder), the extension must create a security-scoped bookmark to retain access across app launches:

```swift
func saveBookmark(for url: URL) throws {
    let bookmark = try url.bookmarkData(
        options: [.withSecurityScope, .securityScopeAllowOnlyReadAccess],
        includingResourceValuesForKeys: nil,
        relativeTo: nil
    )
    UserDefaults.standard.set(bookmark, forKey: "mediaFolderBookmark")
}

func resolveBookmark() -> URL? {
    guard let data = UserDefaults.standard.data(forKey: "mediaFolderBookmark") else {
        return nil
    }
    var isStale = false
    guard let url = try? URL(
        resolvingBookmarkData: data,
        options: .withSecurityScope,
        bookmarkDataIsStale: &isStale
    ) else { return nil }

    if isStale {
        // Re-save the bookmark
        try? saveBookmark(for: url)
    }

    _ = url.startAccessingSecurityScopedResource()
    return url
}
```

---

### App Store Distribution

Workflow Extensions are distributed as standard macOS applications through the Mac App Store. The extension is embedded inside the host app's bundle — users install one app and get both.

**App Review considerations:**

- **Backend server disclosure:** The App Review guidelines require transparency about local server usage. The app's description and review notes must explain that the host app runs a local backend process on `127.0.0.1` for AI processing. Emphasize that no data leaves the device except for explicit cloud AI API calls (with user consent).
- **Network entitlement justification:** The `com.apple.security.network.client` entitlement requires justification during review. Explain: "The Workflow Extension communicates with a localhost backend service started by the host application for AI-assisted video editing operations."
- **Content and functionality:** The extension must be functional at review time. Include a demo mode or sample project that reviewers can use without requiring a paid subscription or backend setup.

**Required entitlements (host app):**

```xml
<!-- FCPAgent.entitlements -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.network.client</key>
    <true/>
    <key>com.apple.security.network.server</key>
    <true/>
    <key>com.apple.security.files.user-selected.read-write</key>
    <true/>
    <key>com.apple.security.files.bookmarks.app-scope</key>
    <true/>
</dict>
</plist>
```

**Required entitlements (extension):**

```xml
<!-- FCPAgentExtension.entitlements -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.security.app-sandbox</key>
    <true/>
    <key>com.apple.security.network.client</key>
    <true/>
    <key>com.apple.security.files.user-selected.read-only</key>
    <true/>
    <key>com.apple.security.files.bookmarks.app-scope</key>
    <true/>
</dict>
</plist>
```

**Extension Info.plist declarations:**

```xml
<key>NSExtension</key>
<dict>
    <key>NSExtensionPointIdentifier</key>
    <string>com.apple.FinalCut.WorkflowExtension</string>
    <key>NSExtensionPrincipalClass</key>
    <string>$(PRODUCT_MODULE_NAME).ExtensionViewController</string>
    <key>NSExtensionAttributes</key>
    <dict>
        <key>ProExtensionUUID</key>
        <string>$(PRODUCT_BUNDLE_IDENTIFIER)</string>
        <key>ProExtensionName</key>
        <string>Agent</string>
    </dict>
</dict>
```

**Pricing and subscription model options:**
- **Free with subscription:** The Mac App Store app is free to download. AI features require a subscription managed through the backend service. StoreKit 2 can handle subscription verification.
- **One-time purchase:** Simpler model where the app purchase includes all features. AI API costs are absorbed or limited by usage caps.
- **Freemium:** Basic timeline reading and FCPXML export are free. AI-assisted editing (chat, automatic edits, analysis) requires subscription.

Apple takes a 30% commission on first-year subscriptions (15% after the first year for subscribers who have been active for more than 12 months under the Small Business Program if eligible).

**TestFlight beta testing:**
Workflow Extensions can be distributed via TestFlight for beta testing. The beta build includes both the host app and the extension. Testers install via TestFlight and access the extension through FCP's Extensions menu. TestFlight builds expire after 90 days and support up to 10,000 external testers.

---

### Startup Flow

The complete initialization sequence from FCP launch to chat-ready state:

```
┌──────────────────────────────────────────────────────────────────┐
│  1. USER OPENS FCP                                               │
│     FCP launches normally. No extension activity yet.            │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  2. USER OPENS EXTENSION                                         │
│     Window > Extensions > Agent                                  │
│     FCP instantiates ExtensionViewController                     │
│     SwiftUI view hierarchy loads (chat view, status indicator)   │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  3. EXTENSION CHECKS BACKEND HEALTH                              │
│     GET http://127.0.0.1:9274/health                             │
│     ┌─────────────┐     ┌──────────────┐                        │
│     │ 200 OK      │────▶│ Go to step 7 │                        │
│     └─────────────┘     └──────────────┘                        │
│     ┌─────────────┐     ┌──────────────┐                        │
│     │ No response │────▶│ Go to step 4 │                        │
│     └─────────────┘     └──────────────┘                        │
└──────────────────────────┬───────────────────────────────────────┘
                           │ (no response)
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  4. EXTENSION LAUNCHES HOST APP                                  │
│     NSWorkspace.shared.open(hostAppURL)                          │
│     Host app starts in background (no visible window)            │
│     Host app's AppDelegate initializes BackendLauncher           │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  5. HOST APP STARTS BACKEND SERVER                               │
│     BackendLauncher spawns backend process on 127.0.0.1:9274    │
│     Backend initializes: loads models, opens DB, binds port      │
│     Typical startup time: 2-5 seconds                            │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  6. EXTENSION POLLS UNTIL BACKEND READY                          │
│     Retry GET /health every 500ms, up to 30 seconds             │
│     UI shows "Starting Agent..." with spinner                    │
│     On timeout: show error with "Retry" button                   │
└──────────────────────────┬───────────────────────────────────────┘
                           │ (200 OK)
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  7. WEBSOCKET CONNECTION ESTABLISHED                             │
│     Extension opens ws://127.0.0.1:9274/ws                      │
│     Backend acknowledges connection, assigns session ID          │
│     Heartbeat ping/pong begins (every 15 seconds)               │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  8. EXTENSION READS FCP TIMELINE                                 │
│     ProExtensionHost reads active sequence                       │
│     Clips, durations, sources, roles serialized to JSON          │
│     If no sequence is open: extension shows "Open a project"     │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  9. TIMELINE STATE SENT TO BACKEND                               │
│     WebSocket message: { type: "timeline_sync", data: {...} }   │
│     Backend receives FCP timeline state                          │
│     Backend creates or updates internal workspace representation │
│     Backend resolves source media paths from FCP asset URLs      │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  10. WORKSPACE CONTEXT HYDRATED                                  │
│      Backend loads any existing analysis results for the media   │
│      Backend loads conversation history for this project         │
│      Backend sends initial context summary to extension          │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  11. CHAT INTERFACE READY                                        │
│      Extension displays chat input field                         │
│      Connection status indicator shows green                     │
│      Timeline inspector shows current sequence info              │
│      Quick-action suggestion cards appear:                       │
│        "Analyze this timeline"                                   │
│        "Add markers for scene changes"                           │
│        "Generate captions"                                       │
│      User can begin interacting with the agent                   │
└──────────────────────────────────────────────────────────────────┘
```

**Reconnection behavior:**
If the WebSocket connection drops (backend crash, sleep/wake cycle, network hiccup), the extension automatically attempts reconnection with exponential backoff: 500ms, 1s, 2s, 4s, 8s, capped at 30s. During disconnection, the UI shows "Reconnecting..." and the chat input is disabled. On reconnection, the extension re-reads the FCP timeline and sends a fresh sync to the backend to ensure state consistency.

**Sequence change notifications:**
When the user switches to a different sequence or project in FCP, the `activeSequenceChanged(to:)` callback fires. The extension re-reads the timeline and sends a new sync to the backend. The backend updates its workspace context accordingly. The chat history persists (it is associated with the FCP library, not the individual sequence) but the agent is informed of the context switch.

**Cold start optimization:**
To minimize the delay between opening the extension and having a usable chat interface, the host app can be configured as a Login Item (via `SMAppService`) so it starts at system boot and keeps the backend warm. This eliminates steps 4-6, reducing startup to sub-second. The user can opt into this in the host app's preferences.
## UI/UX Design

### Design Philosophy

The interface follows Apple's Human Interface Guidelines as its north star: simplicity, clarity, and deference to content. Every pixel serves a purpose. The plugin should feel like it was designed by the same team that built the NLE itself — not bolted on, but woven in.

**Core principles:**

1. **Simplicity over feature density.** The default state is calm and uncluttered. A new user sees a clean chat input and a welcoming dashboard — not a wall of controls. Power features reveal themselves through use, not upfront configuration.

2. **Progressive disclosure.** The interface has layers. Layer one is the chat input. Layer two is the sidebar workspace browser. Layer three is the contextual inspector. Layer four is advanced settings, keyboard shortcuts, and workflow templates. Users naturally discover each layer as their needs grow. Nothing is hidden — it is simply not in the way until needed.

3. **Dark mode first.** Every NLE uses a dark interface. Premiere Pro is charcoal. DaVinci Resolve is near-black. Final Cut Pro is dark gray. The plugin's default palette is dark, designed to sit comfortably beside timeline tracks and color scopes. Light mode exists for the rare user who wants it, but dark mode is the design target.

4. **Platform-native feel.** On Final Cut Pro, the plugin renders with SwiftUI and uses native macOS controls — real SF Symbols, real vibrancy materials, real system animations. On Premiere and Resolve, the plugin renders with web technologies but meticulously matches the host application's visual language: its spacing, its border treatments, its hover states, its scrollbar styles. The user should never feel a seam between the NLE and the plugin.

5. **Deference to content.** The chrome is minimal. Backgrounds are muted. Text is the primary visual element. Media thumbnails, waveforms, and timeline strips are given generous space. The interface recedes; the user's footage and the agent's analysis take center stage.

6. **Agentic, not robotic.** The agent communicates through a conversational interface, but it is not a dumb chatbot. It has awareness of the workspace, the timeline, and the user's history. The UI surfaces this awareness through contextual hints, proactive suggestions, and smart defaults — the agent feels like a capable collaborator, not a command-line prompt wearing a chat skin.

---

### Three-Zone Layout

The plugin panel is divided into three zones arranged horizontally. This layout is inspired by Xcode's navigator-editor-inspector pattern and Apple Mail's sidebar-content-detail pattern. It provides orientation (left), interaction (center), and detail (right) without requiring the user to navigate between screens.

```
┌─────────────┬──────────────────────────────┬──────────────┐
│             │                              │              │
│   LEFT      │                              │   RIGHT      │
│   SIDEBAR   │      MAIN CHAT AREA          │   INSPECTOR  │
│             │                              │              │
│  ┌────────┐ │  ┌──────────────────────┐    │  ┌────────┐  │
│  │Workspace│ │  │ Agent message with   │    │  │Clip    │  │
│  │Browser │ │  │ rich content, inline │    │  │Props   │  │
│  │        │ │  │ previews, links      │    │  │        │  │
│  │ source/│ │  └──────────────────────┘    │  │Duration│  │
│  │ bins/  │ │                              │  │Res     │  │
│  │ seq/   │ │  ┌──────────────────────┐    │  │Codec   │  │
│  │ ...    │ │  │ User message         │    │  │        │  │
│  └────────┘ │  └──────────────────────┘    │  │Analysis│  │
│             │                              │  │Summary │  │
│  ┌────────┐ │  ┌──────────────────────┐    │  │        │  │
│  │Jobs    │ │  │ Agent response with  │    │  └────────┘  │
│  │Queue   │ │  │ sequence preview,    │    │              │
│  │        │ │  │ suggested actions    │    │  ┌────────┐  │
│  └────────┘ │  └──────────────────────┘    │  │Quick   │  │
│             │                              │  │Actions │  │
│  ┌────────┐ │  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┐    │  └────────┘  │
│  │Session │ │  │ Smart Context Bar    │    │              │
│  │History │ │  └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘    │              │
│  └────────┘ │  ┌──────────────────────┐    │              │
│             │  │ ＋ 📎 🎤  Type here… │    │              │
│             │  └──────────────────────┘    │              │
└─────────────┴──────────────────────────────┴──────────────┘
```

**Zone proportions (at 600px panel width):**
- Left sidebar: 180px (30%)
- Main chat area: 280px (47%)
- Right inspector: 140px (23%)

**Zone independence:**
- Each zone scrolls independently — scrolling through chat messages does not affect the sidebar or inspector.
- Each zone can be resized by dragging the dividers between them. Divider handles are 4px wide with a subtle grab cursor on hover.
- Sidebars can be collapsed to zero width, giving the full panel to the chat area. Collapse is animated (250ms slide) and toggled by clicking the divider's center dot or using keyboard shortcuts.
- The collapsed state is persisted per-workspace so the user's preferred layout is remembered.

**Zone dividers:**
- 1px solid line, `rgba(255, 255, 255, 0.06)` in dark mode, `rgba(0, 0, 0, 0.08)` in light mode.
- On hover: divider line brightens to `rgba(255, 255, 255, 0.15)` and a subtle 4px drag affordance appears (three short horizontal lines centered vertically).
- Drag cursor: `col-resize`.
- Minimum zone widths enforced during resize: left sidebar 140px, main area 200px, right inspector 120px. Below minimum, the zone snaps to collapsed.

---

### Left Sidebar

The left sidebar is the user's spatial map of the workspace. It answers: "What do I have? What's been analyzed? Where is everything?"

**Header:**
- Workspace name displayed in 13px SF Pro Medium, single line, truncated with ellipsis if too long.
- Workspace icon: a small colored circle (user-assignable color, defaults to the accent blue `#007AFF`).
- Dropdown chevron next to the name — clicking opens the workspace switcher (see "Recent Workspaces" below).
- Subtle horizontal rule (0.5px, `rgba(255,255,255,0.06)`) separating header from content.

#### Workspace Browser

The primary content of the left sidebar is a tree view of the workspace directory structure. It mirrors the filesystem but presents it with editorial semantics.

**Tree structure:**
```
▾ My Project Workspace
  ▾ source/
    ▾ video/
      ○ interview_cam_a.mp4        [2:34:12]
      ● interview_cam_b.mp4        [2:33:58]
      ◐ broll_downtown.mp4         [0:12:45]
    ▸ audio/
    ▸ images/
  ▾ bins/
    ▾ hooks/
      ● best_opening.mp4           [0:00:47]
    ▸ body/
    ▸ b-roll/
  ▾ sequences/
    ◆ rough_cut_v2.wfseq.json      [0:08:23]
    ◇ stringout.wfseq.json         [0:22:10]
  ▸ renders/
  ▸ analysis/
```

**File icons by type:**
- Video files: filmstrip icon (SF Symbol: `film`), displayed in a muted blue-gray.
- Audio files: waveform icon (SF Symbol: `waveform`), displayed in a muted green.
- Image files: photo icon (SF Symbol: `photo`), displayed in a muted yellow.
- Sequence files: timeline icon (SF Symbol: `rectangle.split.3x1`), displayed in the accent blue.
- Folders: standard folder icon (SF Symbol: `folder.fill`), displayed in the default text color.
- Symlinked files: a small arrow badge in the bottom-right corner of the icon, indicating the file is a reference to source media elsewhere.

**Analysis status indicators:**
Each media file displays a small status dot (6px diameter) to the left of its icon:
- `●` Green (`#34C759`): Fully analyzed (content analysis + transcription complete).
- `◐` Half-green/half-gray: Partially analyzed (content analysis done, transcription pending, or vice versa).
- `◌` Yellow with pulse animation (`#FF9500`): Currently being analyzed (job in progress). The dot subtly pulses (opacity 0.6 to 1.0, 1.5s cycle) to indicate active processing.
- `○` Gray (`#8E8E93`): Not yet analyzed.
- `●` Red (`#FF3B30`): Analysis failed (error occurred).

**Duration display:**
Media files show their duration in a muted secondary color (`#8E8E93`) right-aligned in the row, formatted as `[H:MM:SS]` for files over an hour, `[M:SS]` for shorter files. Sequences show total sequence duration.

**Tree interactions:**
- **Single click**: Selects the item. If a media file, the right inspector updates to show its properties. If a sequence, the inspector shows the sequence overview.
- **Double click**: Opens the item. Media files open in the NLE's source viewer. Sequences open in the NLE's timeline. Folders expand/collapse.
- **Right-click context menu** (appears as a native-styled popover):
  - For media files: `Analyze`, `Transcribe`, `Analyze + Transcribe`, separator, `Open in NLE`, `Reveal in Finder`, separator, `Add to Bin...` (submenu with existing bins + "New Bin..."), `Copy Path`.
  - For sequences: `Open in Timeline`, `Inspect`, `Export to Premiere`, `Render`, separator, `Duplicate`, `Delete`.
  - For folders: `Expand All`, `Collapse All`, separator, `New Subfolder`, `Open in Finder`.
- **Drag and drop**: Files can be dragged from the tree into the chat input area to attach them to a message. A drop target highlight (subtle blue border with 8px rounded corners) appears on the chat input when a draggable item hovers over it. Files can also be dragged between bins to reorganize.

**Search/filter:**
- A search field at the top of the workspace browser (below the header). Compact, 28px height, rounded corners (8px), magnifying glass icon, placeholder text "Filter workspace...".
- Typing filters the tree in real time — only matching files and their parent directories are shown. Matches are highlighted with a subtle yellow background on the matching text portion.
- Filter supports type prefixes: `video:` to show only video files, `audio:` for audio, `seq:` for sequences, `analyzed:` for analyzed files, `unanalyzed:` for unanalyzed files.

#### Recent Workspaces

Below the workspace browser (or accessible via the workspace name dropdown), a "Recent Workspaces" section shows the user's last 5-8 workspaces.

**Layout:**
- Each workspace shown as a compact row: colored dot + name + last-modified date.
- Active workspace has a subtle highlight background (`rgba(255,255,255,0.06)` in dark mode).
- Clicking a workspace switches to it. The sidebar tree updates, the chat area loads the most recent conversation for that workspace, and the inspector resets to the workspace overview.
- "All Workspaces..." link at the bottom opens a full workspace list in the main chat area.

**Workspace switcher dropdown:**
When opened via the header chevron, a floating panel (280px wide, up to 400px tall) appears below the header:
- Search field at top.
- List of all workspaces, sorted by last modified.
- Each row shows: workspace color dot, name, description (truncated to one line), file count, last modified date.
- "New Workspace" button at the bottom with a `+` icon.
- Panel has frosted glass background (`backdrop-filter: blur(20px)`, `background: rgba(30,30,30,0.85)`) and a 0.5px border, 12px border radius, subtle shadow.

#### Job Queue

A dedicated section showing active background jobs. This section auto-expands when jobs are running and collapses when all jobs are complete.

**Layout:**
- Section header: "Jobs" with a count badge (e.g., "Jobs 3") when active jobs exist.
- Each job shown as a compact card (full sidebar width, 48px height):
  - Job type icon (magnifying glass for analysis, waveform for transcription, film for generation).
  - Job description (truncated): "Analyzing 12 clips..." or "Transcribing interview_cam_a.mp4".
  - Progress bar: thin (3px height), rounded, filled with accent blue. For indeterminate jobs, a shimmer animation (gradient sweep left to right, 2s cycle).
  - Percentage or ETA text in 10px secondary color.
  - Cancel button (X icon) on hover only — to keep the default state clean.
- Completed jobs briefly flash green and then fade out (300ms) after 3 seconds.
- Failed jobs remain visible with a red status dot and an error icon. Clicking reveals the error message in the inspector.

#### Session History

The bottom section of the left sidebar shows previous chat sessions.

**Layout:**
- Section header: "History" with a search icon.
- Each session shown as a compact row:
  - First line: session summary or first user message (truncated, 13px, primary text color).
  - Second line: date + time, file/workspace context (11px, secondary text color).
- Sessions are grouped by date: "Today", "Yesterday", "This Week", "Earlier".
- Clicking a session loads it into the main chat area. The current conversation is auto-saved and can be returned to.
- Search: clicking the search icon in the section header activates a search field that filters sessions by content. Results highlight matching text.
- Maximum visible sessions: 20 most recent, with "Show All" link to expand.

---

### Main Chat Area

The main chat area is the primary interaction surface. It is a conversational interface, but elevated beyond a simple chat window to support the rich, structured output of an AI video editing agent.

#### Message Layout

**User messages:**
- Right-aligned within the chat area (but not flush-right — 16px padding from the right edge).
- Background: subtle surface color (`#2D2D2D` dark, `#E8E8ED` light), rounded rectangle (16px radius, with the bottom-right corner at 4px radius to create the "speech bubble tail" effect).
- Text: 13px SF Pro Regular, primary text color.
- Maximum width: 80% of the chat area width. Longer messages wrap naturally.
- Attachments: displayed as compact chips below the text. Media attachments show a small thumbnail (40x40px, 6px radius), filename, and file type icon. Multiple attachments stack horizontally, wrapping to a new line if needed.
- Timestamp: shown on hover, 10px secondary text color, positioned above the message bubble.
- Message actions (on hover): a small floating toolbar appears above the message with icons for Edit (pencil), Copy (clipboard), Delete (trash). Actions appear with a 100ms fade-in.

**Agent messages:**
- Left-aligned (16px padding from the left edge).
- Background: transparent (no bubble background) — agent messages are distinguished by their position and avatar, not by a container. This gives them a clean, editorial feel and allows rich content to breathe.
- Avatar: a small (24px) agent icon in the top-left corner of the message. The icon is a simple, recognizable glyph — a rounded square with a subtle gradient, evoking a creative tool. It is static (no animation) and consistent across all platforms.
- Text: 13px SF Pro Regular, primary text color. Rich formatting supported (see below).
- Maximum width: 90% of the chat area width.
- Timestamp: shown on hover, same style as user messages.
- Message actions (on hover): Copy (full message or selection), Retry (re-run the agent's response to the preceding user message), and a "..." overflow menu with additional actions.

**Rich content in agent messages:**

Agent responses can contain structured content beyond plain text:

- **Markdown rendering**: Headers (15px bold for H3, 14px semibold for H4), bold, italic, inline code (monospace, subtle background), bulleted and numbered lists, blockquotes (left border accent), horizontal rules.
- **Tables**: Rendered as clean, alternating-row tables. Header row has a subtle bottom border. No outer border. Text left-aligned by default, numbers right-aligned. Horizontally scrollable if wider than the message area.
- **Code blocks**: Monospace font (SF Mono, 12px), dark background (`#1A1A1A`), rounded corners (8px), subtle left border in accent color. Language label in top-right corner (10px, secondary color). Copy button appears on hover in top-right.
- **File links**: Displayed as interactive chips. Clicking a file link highlights it in the workspace browser (if present) and loads its properties in the inspector. Hovering shows a tooltip with file path and basic metadata. Video/image links show a small thumbnail preview on hover (160x90px popup, 300ms delay, frosted glass background).
- **Sequence links**: Displayed as a distinctive chip with a timeline icon. Clicking opens the sequence in the NLE's timeline. The chip shows the sequence name and duration.
- **Inline previews**: When the agent references a specific frame or moment, a small preview image (200px wide, maintaining aspect ratio) can be embedded inline. These are rounded (8px) with a subtle border.
- **Progress indicators**: For long-running operations, the agent's message includes an inline progress element — a thin bar or a status line that updates in real time (e.g., "Analyzing... 7 of 12 clips complete"). These are rendered as a compact card within the message flow.
- **Suggested actions**: After the agent's response text, a row of action chips appears. These are compact rounded pills (`background: rgba(0,122,255,0.1)`, `color: #007AFF`, `border-radius: 16px`, `padding: 6px 14px`, `font-size: 12px`). Examples: "Analyze remaining clips", "Build a rough cut", "Show me the best moments", "Export to Premiere". Clicking a chip sends it as a user message. Chips wrap to multiple lines if needed, with 6px gap between them.

**Typing indicator:**
When the agent is processing, a typing indicator appears at the bottom of the chat (left-aligned, same position as an agent message would be):
- Agent avatar + a status line in secondary text color.
- The status line describes what the agent is doing: "Thinking...", "Analyzing 12 clips...", "Building sequence...", "Reading analysis results...".
- A subtle animated element — three dots with a staggered opacity pulse (not bouncing — this is Apple-style, understated).
- The indicator sticks to the bottom of the visible chat area, so the user always sees it regardless of scroll position.

#### Chat Input Area

The input area sits at the bottom of the main zone, anchored and always visible.

**Input field:**
- Full width of the main zone minus 16px horizontal padding.
- Minimum height: 40px (single line). Expands vertically as the user types, up to a maximum of 160px (approximately 6-7 lines), after which it becomes scrollable internally.
- Background: `#2D2D2D` (dark) / `#FFFFFF` (light), with a 1px border in `rgba(255,255,255,0.1)` (dark) / `rgba(0,0,0,0.1)` (light).
- Border radius: 20px (pill-shaped when single line, softened rectangle when multi-line).
- Placeholder text: "Ask anything about your footage..." in 13px, secondary text color.
- On focus: border color transitions to accent blue (`#007AFF`), 200ms.
- Text: 13px SF Pro Regular, primary text color.

**Input field controls:**
- **Attachment button** (`+` icon or paperclip icon): positioned at the left edge of the input field, inside the border. Clicking opens a file picker or reveals a dropdown with options: "From Workspace", "From Finder", "From NLE Media Browser". The icon is 18px, secondary text color, transitioning to accent blue on hover.
- **Voice input button** (microphone icon, SF Symbol: `mic.fill`): positioned to the right of the attachment button. Tapping activates voice-to-text (using the system speech recognition API). While recording, the microphone icon turns red and pulses, and a waveform visualization replaces the placeholder text. Tapping again or pausing speech ends recording and inserts the transcribed text into the input field.
- **Send button** (arrow-up icon in a filled circle, SF Symbol: `arrow.up.circle.fill`): positioned at the right edge of the input field, inside the border. Appears only when the input field has content (fade-in, 100ms). Accent blue (`#007AFF`). Clicking or pressing Enter (without Shift) sends the message. Shift+Enter inserts a newline.
- **Stop button**: When the agent is processing, the send button transforms (crossfade, 150ms) into a stop button (square icon in a filled circle). Clicking interrupts the agent's current operation.

**Attachment preview area:**
When files are attached (via button, drag-and-drop, or paste), they appear in a horizontal strip between the input field and the chat area:
- Each attachment shown as a compact chip: thumbnail (32x32px for media, file icon for others) + filename + remove button (X, appears on hover).
- Chips are scrollable horizontally if they overflow.
- Background: slightly elevated from the input field (`#252525` dark).
- Maximum attachments: no hard limit, but the strip grows to a maximum of 2 rows before becoming scrollable.

**Keyboard shortcuts from the input field:**
- `Enter`: Send message.
- `Shift+Enter`: New line.
- `Cmd+Shift+A`: Analyze selected clips (if any are selected in the workspace browser or NLE).
- `Up Arrow` (when input is empty): Load the previous user message for editing.
- `Escape`: Clear the input field / dismiss suggestions.
- `Tab`: Accept the first suggested action chip (if visible).

---

### Right Inspector

The right inspector is a contextual detail panel. Its content changes based on what the user has selected in the workspace browser, what was last referenced in the chat, or what the user clicks on within an agent message.

**Header:**
- Title reflecting the current context: "Clip Properties", "Sequence Overview", "Job Progress", "Workspace Overview".
- Small close button (X icon) in the top-right corner to collapse the inspector.
- Subtle horizontal rule below the header.

#### States

**No selection — Workspace Overview:**
When nothing specific is selected, the inspector shows a summary of the active workspace.
- **Workspace name** in 15px SF Pro Semibold.
- **Description** in 13px, secondary text color. Editable — clicking reveals a text field with a save/cancel control. Changes are written to the workspace metadata.
- **Stats grid** (2 columns, compact):
  - Source files: count + total size (e.g., "24 files, 48.2 GB")
  - Analyzed: count + percentage (e.g., "18 of 24 (75%)")
  - Sequences: count (e.g., "3 sequences")
  - Renders: count (e.g., "1 render")
- **Recent activity** list: last 5 actions (e.g., "Analyzed broll_downtown.mp4 — 2 min ago", "Created rough_cut_v2 — 1 hour ago"). Each entry is a single line, 11px, secondary text color, with a relative timestamp.
- **BRIEF.md content**: If a BRIEF.md exists, its rendered markdown content is displayed in a scrollable section with a subtle card background. An "Edit" button in the section header allows inline editing.

**Clip selected — Clip Properties:**
When a media file is selected (via workspace browser click, file link click in chat, or NLE selection sync):
- **Thumbnail**: 16:9 preview image of the clip, full inspector width, rounded corners (8px). For video, shows the first frame. For audio, shows a waveform visualization. For images, shows the image scaled to fit.
- **Filename** in 14px SF Pro Medium.
- **Source path** in 11px, secondary text color, truncated with "..." and full path on hover.
- **Properties table** (label-value pairs, 12px):
  - Duration: `HH:MM:SS.mmm`
  - Resolution: `1920x1080` (with aspect ratio note, e.g., "16:9")
  - Frame rate: `23.976 fps`
  - Codec: `H.264 Main @ L4.1`
  - Audio: `AAC 48kHz stereo` or `No audio`
  - File size: `2.4 GB`
  - Created: `2024-01-15 14:32`
- **Analysis summary** (if analyzed): A condensed version of the content analysis — 3-4 sentence summary, key topics/moments listed as tags. Section header "Analysis" with a "View Full" button that scrolls the chat to the relevant analysis message or opens the analysis file.
- **Transcript excerpt** (if transcribed): First ~200 characters of the transcript with a "View Full" button. Speaker labels shown if multi-speaker.
- **Quick actions** (horizontal button row at the bottom):
  - "Analyze" / "Re-analyze" (magnifying glass icon)
  - "Transcribe" / "Re-transcribe" (waveform icon)
  - "Open in NLE" (play icon)
  - "Reveal in Finder" (folder icon)

**Sequence selected — Sequence Overview:**
When a sequence is selected:
- **Thumbnail strip**: A filmstrip-style preview showing 5-8 evenly-spaced frames from the sequence, displayed as a horizontal strip (full inspector width, 60px height). Hovering over a frame shows its timecode.
- **Sequence name** in 14px SF Pro Medium.
- **Properties table**:
  - Duration: `HH:MM:SS:FF`
  - Clip count: `14 clips`
  - Track layout: `V1, V2, A1, A2` (with visual mini track diagram — colored horizontal lines)
  - Resolution: `1080x1920` (with orientation note, e.g., "Portrait 9:16")
  - Frame rate: `29.97 fps`
  - Last modified: relative timestamp
- **Clip list**: Scrollable list of clips in timeline order. Each row shows: clip name, source file, in/out points, track assignment. Color-coded by track (V1 = blue, V2 = cyan, A1 = green, A2 = yellow).
- **Quick actions**:
  - "Open in Timeline" (timeline icon)
  - "Render" (export icon)
  - "Export to Premiere" (Premiere icon)
  - "Inspect" (info icon)

**Job selected — Job Progress:**
When a running or recently completed job is selected:
- **Job type icon** (large, 32px) + **job description** in 14px SF Pro Medium.
- **Status badge**: "Running" (blue), "Completed" (green), "Failed" (red), "Cancelled" (gray). Badge is a small rounded pill with colored background and white text.
- **Progress bar** (full width, 4px height, rounded):
  - Determinate: filled portion in accent blue, unfilled in `rgba(255,255,255,0.1)`.
  - Indeterminate: gradient shimmer animation.
- **ETA**: "About 2 minutes remaining" in 12px secondary text.
- **Per-file status** (for batch jobs): Scrollable list showing each file in the batch with its individual status icon (checkmark = done, spinner = in progress, dash = pending, X = failed). Failed files show a red error description that expands on click.
- **Timing**: "Started: 2:34 PM" / "Elapsed: 1m 23s".
- **Actions**: "Cancel" button (for running jobs), "Retry Failed" button (for completed-with-failures jobs).

**Analysis result selected — Analysis Detail:**
When an analysis result is opened (via file click, chat link, or inspector "View Full"):
- **Full analysis text** rendered as markdown, scrollable.
- **Key moments** listed with timestamps — each timestamp is clickable and seeks the clip to that point in the NLE source viewer.
- **Quality assessment** shown as a compact summary: resolution quality, lighting, audio quality, each with a colored indicator (green/yellow/red).
- **Tags/topics** displayed as pills below the summary.

---

### Smart Context Bar

A thin horizontal bar (32px height) positioned between the main chat area and the input field. It provides ambient awareness of the agent's current context without interrupting the conversation flow.

**Layout:**
```
┌──────────────────────────────────────────────────┐
│ 📁 My Project  ·  ◆ rough_cut_v2  ·  12 clips   │
│ analyzed, 3 transcribed  ·  ⓘ                    │
└──────────────────────────────────────────────────┘
```

**Content (left to right):**
- **Workspace indicator**: Small folder icon + workspace name. Clicking opens the workspace switcher.
- **Active sequence indicator** (if any): Timeline icon + sequence name. Clicking opens the sequence in the inspector.
- **Context summary**: Brief text describing what the agent currently knows — e.g., "12 clips analyzed, 3 transcribed" or "24 clips, none analyzed yet" or "Ready to work".
- **Info button** (circled "i" icon, right-aligned): Clicking expands the context bar into a "What I Know" panel — a larger overlay (200px height, frosted glass background) showing a detailed breakdown of the agent's context: which files are analyzed, which sequences exist, what the last conversation covered, any relevant BRIEF.md content.

**Visual treatment:**
- Background: slightly lighter than the main chat background (`#252525` dark, `#EBEBEB` light).
- Text: 11px SF Pro Regular, secondary text color.
- Items separated by a centered dot (`·`) in a muted color.
- No border on top or bottom — it blends into the chat area and input field through a subtle background color difference.
- The bar is always visible (does not scroll with chat content).

**Contextual color changes:**
- Default: neutral (matches surrounding UI).
- Agent working: a subtle blue tint or a thin blue line at the top of the bar, indicating the agent is active.
- Attention needed: a subtle amber tint when the agent has detected something noteworthy (e.g., a job failed, a new file appeared in the workspace). The info button gains a small amber badge dot.

---

### Proactive Agent Features

The agent is not passive — it observes, understands, and acts. The UI surfaces these agentic behaviors through specific interaction patterns.

#### Proactive Suggestions

The agent can generate suggestions based on its observation of the workspace and user behavior. Suggestions appear as a distinct message type in the chat:

**Suggestion card design:**
- A rounded rectangle (12px radius) with a subtle left border (3px, accent blue).
- Background: slightly elevated (`#2A2A2A` dark, `#F0F0F2` light).
- Content: A lightbulb icon (SF Symbol: `lightbulb.fill`, amber color) + suggestion text in 13px.
- Action buttons: "Do it" (accent blue, filled) and "Dismiss" (text-only, secondary color).
- Dismissed suggestions fade out (200ms) and are not shown again.

**Example suggestions:**
- "I noticed 3 clips in your source folder haven't been analyzed yet. Want me to take a look?"
- "Your sequence rough_cut_v2 has 2 clips with mismatched frame rates. I can flag the specific clips if you'd like."
- "I see you've been working with interview footage. Want me to pull the best soundbites?"
- "The B-roll folder has 18 clips but none are in any bin. Want me to categorize them?"

**Suggestion timing:** Suggestions appear during natural pauses — after a workspace is opened, after analysis completes, after a sequence is built. They never interrupt the user mid-conversation.

#### Timeline Awareness

When the plugin is hosted inside the NLE, it can observe timeline state changes through the host API.

**UI indicators of timeline awareness:**
- When the user adds a clip to the NLE timeline, the smart context bar briefly flashes a notification: "Clip added to timeline: interview_cam_a.mp4".
- The agent can reference timeline state in its responses: "I see you've placed 3 clips on V1. Want me to analyze the gaps between them?"
- A small "sync" icon in the smart context bar shows whether the plugin is actively observing the NLE timeline (connected = green dot, disconnected = gray dot).

#### Auto-Analysis Offers

When new media is imported into the NLE's media browser or added to the workspace source folder:
- A subtle notification bar slides down from the top of the chat area (200ms, ease-in-out): "New media detected: 5 video files added to source/video/. Analyze now?"
- Two action buttons: "Analyze All" (accent blue) and "Later" (secondary).
- The notification auto-dismisses after 30 seconds if not acted upon (fade out, 300ms).
- If dismissed, the same files appear with gray dots in the workspace browser, serving as a passive reminder.

#### Smart Context Memory

The agent remembers previous conversations and references past work.

**UI manifestation:**
- In the smart context bar, the info button's expanded panel includes a "Previous Context" section showing what the agent recalls from earlier sessions: key decisions, editing preferences, file naming patterns.
- When the agent references past work, it links to the relevant session in the history sidebar: "Last time we worked on this, you preferred jump cuts over dissolves — should I keep that style?"
- The BRIEF.md content in the inspector is treated as persistent context. When updated, the agent acknowledges the update in the chat.

---

### Workspace Dashboard

When no conversation is active (fresh launch, workspace just opened, or conversation cleared), the main chat area displays a dashboard instead of an empty chat.

**Layout:**

```
┌──────────────────────────────────────────────────┐
│                                                  │
│         Welcome to My Project Workspace          │
│         24 source files · 3 sequences            │
│                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ Analyze  │ │  Pull    │ │  Build   │         │
│  │   All    │ │ Selects  │ │Stringout │         │
│  └──────────┘ └──────────┘ └──────────┘         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ Create   │ │  Export  │ │  Custom  │         │
│  │   Ad     │ │Premiere  │ │   ...    │         │
│  └──────────┘ └──────────┘ └──────────┘         │
│                                                  │
│  Recent Sequences                                │
│  ┌────────────────────────────────────┐          │
│  │ ◆ rough_cut_v2     8:23   2h ago  │          │
│  │ ◇ stringout       22:10   1d ago  │          │
│  └────────────────────────────────────┘          │
│                                                  │
│  Recent Analysis                                 │
│  ┌────────────────────────────────────┐          │
│  │ interview_cam_a: 2h34m interview  │          │
│  │ with CEO, covers Q4 earnings...   │          │
│  └────────────────────────────────────┘          │
│                                                  │
│         Ask anything about your footage...       │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Workspace summary card:**
- Centered at the top of the dashboard.
- Workspace name in 20px SF Pro Semibold.
- Subtitle: file count + sequence count + last modified, in 13px secondary text.
- If a BRIEF.md exists, its first paragraph is shown below the subtitle (13px, muted).
- Card has no visible border — it integrates with the dashboard background.

**Quick actions grid:**
- A 3-column grid of action cards below the summary.
- Each card: 100px wide, 72px tall, rounded rectangle (12px radius), subtle surface background.
- Icon (SF Symbol, 24px, accent blue) centered above a label (12px, primary text).
- On hover: background brightens (`rgba(255,255,255,0.06)`) and a subtle scale transform (1.02x, 150ms).
- Clicking an action either starts the operation directly (for simple actions like "Analyze All") or inserts a pre-filled message in the chat input (for complex actions like "Create Ad" which need parameters).
- Actions adapt to workspace state: "Analyze All" shows a checkmark and changes to "Re-analyze" if all files are already analyzed. "Pull Selects" is dimmed if no files are analyzed yet.

**Recent sequences:**
- A list of the most recent 3-5 sequences.
- Each row: sequence icon + name + duration + relative timestamp.
- Clicking opens the sequence in the inspector and focuses it in the workspace browser.
- If no sequences exist, this section shows: "No sequences yet. Ask me to build one from your footage."

**Recent analysis:**
- A list of the most recent 3-5 analysis results.
- Each row: file thumbnail (small, 32px) + filename + first line of analysis summary.
- Clicking loads the full analysis in the inspector.
- If no analysis exists, this section shows: "No analysis yet. Drop your footage here or click Analyze All."

**Empty workspace state:**
If the workspace has no source files:
- The dashboard shows a large drop zone (dashed border, 2px, `rgba(255,255,255,0.15)`, rounded 16px).
- Text: "Drop media files here to get started" in 15px, centered, secondary text color.
- Subtext: "or attach files in the chat below" in 12px.
- The drop zone accepts files from Finder — dropped files are symlinked into `source/video/`, `source/audio/`, or `source/images/` based on file type, and auto-analysis is offered.

---

### Typography and Color

#### Typography System

**Font stack:**
- Primary: SF Pro (macOS native, available on all Macs). On web-rendered platforms (Premiere UXP, Resolve), use `system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` which resolves to SF Pro on macOS.
- Monospace: SF Mono for code blocks, file paths, and technical values. Fallback: `'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace`.

**Type scale:**
| Role | Size | Weight | Line height | Usage |
|------|------|--------|-------------|-------|
| Display | 20px | Semibold (600) | 28px | Dashboard workspace name, empty state headings |
| Title | 15px | Semibold (600) | 20px | Section headers, inspector panel titles, H3 in markdown |
| Headline | 14px | Medium (500) | 20px | File names in inspector, card titles, H4 in markdown |
| Body | 13px | Regular (400) | 18px | Chat messages, descriptions, body text, default |
| Subhead | 12px | Regular (400) | 16px | Properties tables, metadata values, action chips |
| Caption | 11px | Regular (400) | 14px | Timestamps, file paths, secondary labels, context bar |
| Micro | 10px | Medium (500) | 12px | Badge counts, progress percentages, status labels |

**Tracking (letter-spacing):**
- Display and Title: -0.02em (slightly tighter, matching Apple's style for larger text).
- Body and below: 0 (default tracking).

**Text rendering:**
- `-webkit-font-smoothing: antialiased` on macOS for consistent rendering with NLE chrome.
- `text-rendering: optimizeLegibility` for body text.

#### Color System

**Dark mode palette (primary):**

| Token | Hex | RGB | Usage |
|-------|-----|-----|-------|
| `--bg-primary` | `#1E1E1E` | `rgb(30,30,30)` | Main background, chat area |
| `--bg-secondary` | `#252525` | `rgb(37,37,37)` | Elevated surfaces, context bar, input field |
| `--bg-tertiary` | `#2D2D2D` | `rgb(45,45,45)` | Cards, user message bubbles, inspector sections |
| `--bg-hover` | `#3A3A3A` | `rgb(58,58,58)` | Hover state for interactive elements |
| `--bg-active` | `#404040` | `rgb(64,64,64)` | Active/pressed state |
| `--text-primary` | `#FFFFFF` | `rgb(255,255,255)` | Primary text, headings |
| `--text-secondary` | `#8E8E93` | `rgb(142,142,147)` | Secondary text, labels, timestamps |
| `--text-tertiary` | `#636366` | `rgb(99,99,102)` | Disabled text, placeholder text |
| `--accent` | `#007AFF` | `rgb(0,122,255)` | Primary accent, links, active states, send button |
| `--accent-hover` | `#0A84FF` | `rgb(10,132,255)` | Accent hover state |
| `--accent-subtle` | `rgba(0,122,255,0.1)` | — | Accent backgrounds (chips, badges) |
| `--border` | `rgba(255,255,255,0.1)` | — | Borders, dividers |
| `--border-strong` | `rgba(255,255,255,0.2)` | — | Focused input borders, active dividers |

**Light mode palette:**

| Token | Hex | RGB | Usage |
|-------|-----|-----|-------|
| `--bg-primary` | `#F5F5F7` | `rgb(245,245,247)` | Main background |
| `--bg-secondary` | `#EBEBEB` | `rgb(235,235,235)` | Elevated surfaces |
| `--bg-tertiary` | `#FFFFFF` | `rgb(255,255,255)` | Cards, message bubbles |
| `--bg-hover` | `#E0E0E2` | `rgb(224,224,226)` | Hover state |
| `--bg-active` | `#D5D5D7` | `rgb(213,213,215)` | Active/pressed state |
| `--text-primary` | `#1D1D1F` | `rgb(29,29,31)` | Primary text |
| `--text-secondary` | `#8E8E93` | `rgb(142,142,147)` | Secondary text |
| `--text-tertiary` | `#AEAEB2` | `rgb(174,174,178)` | Disabled text |
| `--accent` | `#007AFF` | `rgb(0,122,255)` | Same accent in both modes |
| `--border` | `rgba(0,0,0,0.1)` | — | Borders |
| `--border-strong` | `rgba(0,0,0,0.2)` | — | Strong borders |

**Semantic colors (consistent across modes):**

| Token | Hex | Usage |
|-------|-----|-------|
| `--success` | `#34C759` | Success states, analysis complete, connected |
| `--warning` | `#FF9500` | Warnings, attention needed, partial completion |
| `--error` | `#FF3B30` | Errors, failures, destructive actions |
| `--info` | `#5856D6` | Informational, suggestions, hints |
| `--success-subtle` | `rgba(52,199,89,0.15)` | Success backgrounds |
| `--warning-subtle` | `rgba(255,149,0,0.15)` | Warning backgrounds |
| `--error-subtle` | `rgba(255,59,48,0.15)` | Error backgrounds |
| `--info-subtle` | `rgba(88,86,214,0.15)` | Info backgrounds |

**Track colors (for sequence visualization):**

| Track | Color | Hex |
|-------|-------|-----|
| V1 | Blue | `#007AFF` |
| V2 | Cyan | `#5AC8FA` |
| V3 | Teal | `#64D2FF` |
| A1 | Green | `#34C759` |
| A2 | Yellow | `#FFD60A` |
| A3 | Orange | `#FF9F0A` |

#### Surface Treatments

**Borders:**
- Default border width: 0.5px (retina-optimized, renders as a true hairline on 2x displays).
- Standard border color: `var(--border)` (see above).
- Focus/active border: `var(--accent)` or `var(--border-strong)`.
- Border radius scale:
  - 4px: Small elements (tags, status badges, mini controls).
  - 8px: Medium elements (cards, code blocks, thumbnails, input fields for compact layouts).
  - 12px: Large containers (panels, inspector sections, expanded overlays).
  - 16px: Chat message bubbles.
  - 20px: Input field (pill-shaped when single-line).
  - 9999px: Fully circular elements (avatar, status dot, round buttons).

**Shadows:**
- Shadows are used sparingly, only to establish z-order for floating elements (dropdowns, popovers, tooltips).
- Level 1 (dropdowns, tooltips): `0 2px 8px rgba(0,0,0,0.3)`.
- Level 2 (modals, overlays): `0 8px 32px rgba(0,0,0,0.4)`.
- Level 3 (critical overlays, workspace switcher): `0 16px 48px rgba(0,0,0,0.5)`.
- No shadows on inline elements (cards, messages, sidebar items). Elevation is communicated through background color differences only.

**Frosted glass (vibrancy) effect:**
Used for floating overlays, the workspace switcher dropdown, expanded context bar, and tooltips:
- `backdrop-filter: blur(20px) saturate(180%)`.
- Background: `rgba(30,30,30,0.72)` (dark mode) / `rgba(255,255,255,0.72)` (light mode).
- Border: 0.5px `rgba(255,255,255,0.15)` (dark) / `rgba(0,0,0,0.1)` (light).
- On SwiftUI (FCP): `.ultraThinMaterial` or `.regularMaterial` system material.
- On web (Premiere/Resolve): CSS `backdrop-filter` with fallback to solid background for browsers that do not support it.

---

### Animations and Transitions

All animations follow Apple's motion design principles: purposeful, natural, responsive. Every animation serves one of three purposes: orient the user (where did this come from?), show state change (what happened?), or maintain continuity (what persists?).

**Timing and easing:**

| Animation type | Duration | Easing | Notes |
|----------------|----------|--------|-------|
| Micro-interaction (hover, press) | 100-150ms | ease-out | Hover highlights, button press feedback |
| State change (toggle, show/hide) | 200ms | ease-in-out | Sidebar collapse, tab switch, checkbox |
| Layout shift (resize, expand) | 250ms | ease-in-out | Panel resize, accordion expand, message appear |
| Overlay (modal, dropdown) | 300ms | ease-out (enter), ease-in (exit) | Workspace switcher, context panel, tooltips |
| Complex transition (page, view) | 350ms | spring(response: 0.3, dampingFraction: 0.8) | Dashboard to chat transition, inspector context change |

**Specific animations:**

- **Sidebar collapse/expand**: The sidebar width animates from its current size to 0 (collapse) or from 0 to its default size (expand). Content within the sidebar fades out at 60% of the collapse animation (so content disappears before the container is fully collapsed, avoiding text compression artifacts). On expand, content fades in starting at 40% of the animation. Duration: 250ms, ease-in-out.

- **Message appear**: New messages (both user and agent) enter with a combined fade-in and slide-up. Initial state: `opacity: 0, transform: translateY(8px)`. Final state: `opacity: 1, transform: translateY(0)`. Duration: 200ms, ease-out. Agent messages animate in paragraph by paragraph for long responses, creating a natural "composing" feel.

- **Typing indicator**: Three dots with staggered opacity animation. Each dot cycles from `opacity: 0.3` to `opacity: 1.0` and back, with each successive dot starting 150ms after the previous. Total cycle: 1.2s. This is subtle and calm, not bouncy or attention-demanding.

- **Progress bars**: Progress bar fill uses a continuous smooth animation (`transition: width 500ms ease-in-out`). For indeterminate progress, a gradient shimmer sweeps left-to-right across the bar surface (linear gradient at 30-degree angle, 2s cycle, smooth looping).

- **Hover states**: Interactive elements transition to their hover state in 100ms with `ease-out`. This is fast enough to feel responsive but smooth enough to avoid flickering when the cursor passes over multiple items quickly.

- **Notification slide**: Top-of-chat notifications (auto-analysis offers, status updates) slide down from above the chat area: `transform: translateY(-100%)` to `translateY(0)`, 250ms, ease-out. Dismissal reverses the animation.

- **Context bar expand**: The smart context bar expands from 32px to ~200px height, pushing chat content up. The additional content (the "What I Know" panel) fades in starting at 50% of the height animation. Duration: 300ms, ease-in-out.

- **Dashboard to chat transition**: When the user sends their first message from the dashboard, the dashboard content fades out (150ms) and slides up (150ms), then the chat interface fades in (200ms). The input field remains in place throughout, serving as the visual anchor for the transition.

- **Job completion flash**: When a job completes successfully, the job card in the sidebar briefly flashes with a green tint (`background-color` transition to `rgba(52,199,89,0.2)` and back, 400ms total). Failed jobs flash red similarly.

**Reduced motion:**
When the user's system preference `prefers-reduced-motion` is enabled (or SwiftUI's `accessibilityReduceMotion` environment value is true):
- All slide/scale animations are replaced with simple opacity fades (200ms).
- Progress bar shimmers are replaced with a static striped pattern.
- Typing indicator dots do not animate — they show as static dots with a "Thinking..." text label.
- The pulsing analysis-in-progress status dot becomes a static yellow dot.
- No animations are removed entirely — state changes still have a brief (200ms) opacity transition so the user can perceive changes, but without spatial movement.

---

### Accessibility

The plugin must be usable by everyone, including users who rely on assistive technologies. Accessibility is not an afterthought — it is designed into the component architecture from the start.

#### Screen Reader Support (VoiceOver)

**Semantic structure:**
- The three-zone layout uses proper ARIA landmarks: `role="navigation"` for the left sidebar, `role="main"` for the chat area, `role="complementary"` for the right inspector.
- In SwiftUI (FCP): `.accessibilityElement(children: .contain)` on each zone with appropriate `.accessibilityLabel`.
- Chat messages are rendered as a list (`role="list"` / `List` in SwiftUI) with each message as a list item. Agent and user messages have distinct `aria-label` prefixes: "You said:" and "Agent said:".
- The workspace browser tree uses `role="tree"` and `role="treeitem"` with `aria-expanded` state for folders.
- Progress bars use `role="progressbar"` with `aria-valuenow`, `aria-valuemin`, `aria-valuemax`, and `aria-valuetext` (human-readable: "47 percent complete, about 2 minutes remaining").

**Live regions:**
- The typing indicator area is an `aria-live="polite"` region so screen readers announce when the agent starts and stops processing.
- The smart context bar is an `aria-live="polite"` region for status updates.
- Job completion notifications are `aria-live="assertive"` for important state changes.
- New chat messages are announced through the list's live region — `aria-live="polite"` so they don't interrupt the user's current focus.

**Custom controls:**
- All icon-only buttons have `aria-label` descriptions: the send button is labeled "Send message", the attachment button is "Attach file", the microphone button is "Start voice input" / "Stop voice input" (dynamic based on state).
- Action chips below agent messages are labeled with their full text and described as buttons: `role="button"`, `aria-label="Suggested action: Analyze remaining clips"`.
- The sidebar collapse toggle is labeled "Collapse sidebar" / "Expand sidebar" based on state.

#### Keyboard Navigation

**Tab order:**
1. Left sidebar search/filter field.
2. Workspace browser tree (arrow keys to navigate, Enter to select/expand, Space to toggle).
3. Main chat area message list (arrow keys to navigate between messages, Enter to expand actions).
4. Smart context bar info button.
5. Chat input field.
6. Input field controls (attachment, voice, send).
7. Right inspector content (tab through property fields, action buttons).

**Focus rings:**
- Focus indicators use a 2px solid outline in accent blue (`#007AFF`), offset 2px from the element.
- In high-contrast mode, focus rings are 3px and use the system highlight color.
- Focus rings are only shown during keyboard navigation (`:focus-visible` in CSS, `.focusable()` in SwiftUI). Mouse clicks do not show focus rings.

**Keyboard shortcuts (global within plugin panel):**

| Shortcut | Action |
|----------|--------|
| `Cmd+Shift+A` | Analyze selected clips |
| `Cmd+Shift+T` | Transcribe selected clips |
| `Cmd+Shift+N` | New workspace |
| `Cmd+[` | Toggle left sidebar |
| `Cmd+]` | Toggle right inspector |
| `Cmd+/` | Focus chat input |
| `Cmd+K` | Open command palette (quick-access to any action) |
| `Escape` | Close overlays / clear input / deselect |
| `Cmd+Shift+H` | Toggle session history |

**Command palette:**
Triggered by `Cmd+K`, the command palette is a floating search field (centered, 480px wide) with a frosted glass background. Typing filters a list of all available actions, workspaces, sequences, and recent files. Results are navigable with arrow keys and selected with Enter. This provides keyboard-power-users with instant access to any operation without using the mouse.

#### High Contrast Mode

When the system's "Increase Contrast" accessibility setting is enabled:
- All borders increase from 0.5px to 1px and use solid colors instead of alpha values.
- Background color differences between surfaces are amplified (e.g., `--bg-tertiary` becomes `#3A3A3A` instead of `#2D2D2D` in dark mode).
- Text contrast ratios meet WCAG AAA standards (7:1 for normal text, 4.5:1 for large text).
- Focus rings widen to 3px.
- Status indicator dots increase from 6px to 8px diameter.

#### Color-Blind Safety

- Analysis status is never communicated by color alone. Each status dot has a unique shape: `●` filled circle (complete), `◐` half-filled circle (partial), `◌` ring (in progress), `○` empty circle (not started), `●` filled circle with `×` overlay (failed). These shapes are distinguishable regardless of color perception.
- Success/warning/error states use color + icon: checkmark for success, triangle-exclamation for warning, circle-X for error.
- Track colors in sequence visualization are supplemented with track labels (V1, V2, A1, A2) so color is reinforcing, not sole.
- Charts or visualizations (if any) use patterns in addition to color differentiation.

#### Minimum Touch Targets

Although the plugin is primarily a desktop application, all interactive elements meet a 44x44pt minimum touch target for potential iPad extension (via Sidecar or a future iPadOS version of the NLE):
- Buttons: minimum 44px height, with internal padding to ensure the target area even if the visual element is smaller.
- Tree view rows: 32px visible height but 44px tap target (achieved via overlapping tap zones with priority to the most specific target).
- Sidebar collapse handle: 44px wide tap zone even though the visual handle is 4px.

---

### Platform-Specific Rendering

The same design is implemented across three different rendering technologies. The goal is pixel-level consistency in spirit (identical layout, spacing, color, typography) while using platform-appropriate primitives for optimal performance and native feel.

#### Premiere Pro (UXP / Spectrum CSS)

**Rendering engine:** Adobe UXP (Unified Extensibility Platform), which provides a subset of web technologies with Adobe's Spectrum design system CSS framework.

**Implementation notes:**
- Layout uses CSS Flexbox (Grid is partially supported in UXP but with caveats).
- Colors map to Spectrum CSS tokens where possible, with custom overrides for the plugin's color system. Premiere's theme API provides the host application's current theme (dark/light) — the plugin listens for theme changes and switches palettes accordingly.
- Font: `system-ui` resolves to SF Pro on macOS. UXP supports standard CSS font properties.
- Frosted glass: `backdrop-filter: blur(20px)` is supported in UXP's Chromium renderer. Fallback: solid semi-transparent background.
- Icons: SF Symbols are rendered as inline SVGs (since UXP does not have native access to the SF Symbols font). SVG files are bundled with the plugin, sized at 16px, 20px, and 24px variants.
- Scrolling: `overflow-y: auto` with custom scrollbar styling (`::-webkit-scrollbar` with 6px width, rounded thumb matching the surface color, thumb visible only on hover or active scroll).
- Animations: CSS transitions and `@keyframes` animations. `prefers-reduced-motion` media query is respected.
- Text input: UXP `<sp-textfield>` component, styled to match the plugin's input field design. Multi-line input uses `<sp-textarea>`.

**Premiere-specific considerations:**
- Panel minimum size is enforced by Premiere's panel system. The plugin registers its minimum size as 320x400px.
- The plugin uses Premiere's panel persistence API to save and restore panel layout state (sidebar widths, collapsed state, active workspace).
- Drag-and-drop from Premiere's Project panel is supported through UXP's drag-and-drop API. Dropped media items provide their filesystem path for the plugin to process.
- Keyboard shortcuts within the plugin panel do not conflict with Premiere's shortcuts because the plugin panel has focus only when actively used. Premiere's shortcut system takes priority when the panel is not focused.

#### DaVinci Resolve (Chromium Web View)

**Rendering engine:** Standard Chromium-based web view provided by Resolve's scripting/plugin API.

**Implementation notes:**
- Full modern CSS support (Flexbox, Grid, custom properties, `backdrop-filter`, `prefers-color-scheme`, `prefers-reduced-motion`).
- The same core CSS stylesheet is shared with the Premiere build, with platform-specific overrides loaded conditionally.
- Font: `system-ui` resolves to SF Pro on macOS, Segoe UI on Windows.
- Frosted glass: Full `backdrop-filter` support in Chromium.
- Icons: Same SVG-based SF Symbols approach as Premiere.
- Scrolling: Same custom scrollbar styling as Premiere.
- Animations: Full CSS animation support.

**Resolve-specific considerations:**
- Resolve's interface is darker than Premiere's (`#1A1A1A` versus `#232323`). The plugin's dark mode palette is adjusted slightly for Resolve to match: `--bg-primary` shifts to `#1A1A1A` to avoid the plugin panel appearing lighter than the surrounding Resolve UI.
- Resolve uses a different panel docking system. The plugin registers as a custom workspace panel and can be docked in any panel zone.
- Communication between the web view and Resolve's scripting API uses a bridge (likely JSON-RPC over a local socket). Timeline awareness events are polled from Resolve's timeline API at a reasonable interval (500ms) to detect changes without impacting performance.
- Resolve on Linux: `system-ui` may not resolve to SF Pro. The font stack includes fallbacks (`'Inter', 'Helvetica Neue', Arial, sans-serif`) and Inter is bundled as a web font for Linux builds to maintain typographic consistency.

#### Final Cut Pro (SwiftUI Native)

**Rendering engine:** SwiftUI, rendered natively by macOS.

**Implementation notes:**
- This is the most "native" implementation. SwiftUI components are used throughout: `NavigationSplitView` for the three-zone layout, `List` for the workspace browser, `ScrollView` for the chat area, `Form` for the inspector.
- Font: `.font(.system(size: 13))` and other system font modifiers. No web font fallbacks needed.
- Frosted glass: `.ultraThinMaterial` and `.regularMaterial` modifiers for vibrancy effects on overlays. These use macOS's native vibrancy system, which is more performant and visually precise than CSS `backdrop-filter`.
- Icons: `Image(systemName: "film")` for SF Symbols — rendered natively from the system SF Symbols font with full weight and scale support.
- Scrolling: Native `ScrollView` with system scrollbar behavior (auto-hide scrollbars matching macOS preferences).
- Animations: `.animation(.easeInOut(duration: 0.25), value: isSidebarCollapsed)` and SwiftUI's declarative animation system. `.matchedGeometryEffect` for complex view transitions.
- Text input: `TextField` with `axis: .vertical` for auto-expanding multi-line input.
- Color scheme: `.preferredColorScheme(.dark)` as default, with `.environment(\.colorScheme)` to react to system changes.

**FCP-specific considerations:**
- Final Cut Pro extensions use the FxPlug 4 framework or the Workflow Extensions API. The plugin panel is rendered as a Workflow Extension, which provides a SwiftUI view hosted in a panel within FCP's interface.
- The extension has access to FCP's timeline through the Workflow Extension API: it can read the current project, timeline clips, and selection state. This enables richer timeline awareness than the polled approach used in Resolve.
- SwiftUI's `@EnvironmentObject` and `@StateObject` property wrappers manage shared state across the three zones, ensuring that selecting an item in the sidebar instantly updates the inspector without manual state coordination.
- The native rendering means the plugin automatically inherits system accessibility features: VoiceOver support, Dynamic Type (if the user has increased text size system-wide), high contrast mode, and reduced motion — all without additional implementation effort for the baseline cases.

**Cross-platform design token mapping:**

| Design Token | CSS (Premiere/Resolve) | SwiftUI (FCP) |
|--------------|----------------------|---------------|
| Background primary | `var(--bg-primary)` | `Color("bgPrimary")` from asset catalog |
| Text primary | `var(--text-primary)` | `.primary` |
| Text secondary | `var(--text-secondary)` | `.secondary` |
| Accent | `var(--accent)` | `.accentColor` (system blue) |
| Border | `var(--border)` | `.separator` |
| Corner radius (card) | `border-radius: 8px` | `.cornerRadius(8)` |
| Corner radius (panel) | `border-radius: 12px` | `.cornerRadius(12)` |
| Corner radius (input) | `border-radius: 20px` | `.cornerRadius(20)` |
| Shadow L1 | `box-shadow: 0 2px 8px rgba(0,0,0,0.3)` | `.shadow(color: .black.opacity(0.3), radius: 4, y: 2)` |
| Frosted glass | `backdrop-filter: blur(20px)` | `.ultraThinMaterial` |
| Animation ease | `transition: all 0.2s ease-in-out` | `.animation(.easeInOut(duration: 0.2))` |

---

### Responsive Behavior

The plugin panel must adapt gracefully to a wide range of sizes, from a narrow docked strip to a spacious floating window. NLE users frequently resize panels to reclaim timeline or viewer space, so the plugin cannot assume a fixed width.

**Breakpoint system:**

| Width | Layout | Zones visible | Notes |
|-------|--------|---------------|-------|
| < 320px | Refused | — | Plugin enforces 320px minimum. Below this, the panel is too narrow for usable content. |
| 320-399px | Compact | Chat only | Both sidebars auto-collapsed. Full-width chat. Smart context bar condensed to workspace icon + status dot only. Input field at full width. |
| 400-549px | Standard | Left sidebar + Chat | Left sidebar visible (140px default). Right inspector auto-collapsed. Inspector content accessible via a sheet/overlay triggered by selecting items. |
| 550-799px | Full | All three zones | Default layout. All three zones visible at their default proportions. |
| 800px+ | Expanded | All three zones (wider) | Additional space is distributed proportionally. Chat area and inspector gain the most width. Sidebar caps at 240px. |

**Compact mode details (320-399px):**
- Both sidebars slide off-screen (left sidebar slides left, inspector slides right).
- The chat area occupies 100% width.
- The smart context bar shows only the workspace icon and a single status indicator. Tapping it opens a bottom sheet with workspace browser, job queue, and session history — the sidebar content reformatted as a vertically stacked overlay.
- The inspector's content is accessed through a slide-up sheet triggered by tapping items in the chat (file links, sequence links) or a dedicated "Details" button that appears on message hover.
- The input field has no voice input button to save space (voice input is accessible via the attachment menu).

**Standard mode details (400-549px):**
- Left sidebar is visible at a narrower default width (140px instead of 180px).
- File details that would normally appear in the inspector are shown in a tooltip or popover when hovering/clicking items in the sidebar.
- The inspector can be summoned as a slide-over panel from the right edge (triggered by selecting an item, dismissed by swiping or clicking outside). It overlays the chat area with a frosted glass background, rather than taking permanent layout space.

**Full mode details (550-799px):**
- All three zones at their default proportions (180px / flex / 140px).
- This is the target design size. All features are visible and accessible.

**Expanded mode details (800px+):**
- Left sidebar caps at 240px. The additional width beyond 800px is split between the chat area (60%) and the inspector (40%).
- The inspector gains enough width to show property tables in a two-column layout and display larger thumbnails.
- The chat area shows messages at a wider maximum width, improving readability for long agent responses with tables or code blocks.

**Height considerations:**
- Minimum height: 400px. Below this, the plugin content scrolls vertically within the panel.
- The input field and smart context bar are always pinned to the bottom, regardless of vertical scroll position.
- The sidebar header (workspace name) and section headers ("Jobs", "History") are sticky within the sidebar's scroll context.

**Resize transitions:**
- When the panel width crosses a breakpoint, the layout transition is animated (250ms, ease-in-out). Sidebars slide in/out rather than appearing/disappearing abruptly.
- User-initiated resize (dragging the panel edge) is immediate — no transition animation, to avoid lag. The breakpoint-triggered layout change occurs on mouse-up, with the animation happening then.
- The panel remembers its last size per-NLE and restores it on relaunch.

**Panel persistence:**
- Panel position, size, and layout state (which sidebars are visible, their widths) are persisted in the plugin's local preferences.
- Each NLE maintains its own layout preferences (since Premiere, Resolve, and FCP have different panel docking systems and typical workspace sizes).
- Workspace-specific overrides: if the user prefers a wider sidebar for a workspace with many files and a narrower one for a simple workspace, the sidebar width is stored per-workspace and restored on workspace switch.
## Security Model

### Principle of Least Privilege

The backend server operates under strict confinement. It binds exclusively to `localhost` (127.0.0.1) on a dynamically assigned port, meaning no machine on the local network or the internet can reach it. There are no inbound connections from external sources, no open firewall rules, and no UPnP port forwarding. The only consumers of the backend HTTP/WebSocket API are the NLE plugins running on the same machine.

All sensitive credentials are stored in macOS Keychain Services, never in plaintext configuration files, environment variables, or application preferences plists. The Keychain entry uses a per-service identifier (e.g., `com.wideframe.agent.claude-api-key`) and is protected by the user's login keychain, which inherits the macOS login password and biometric unlock policies.

Each NLE plugin respects its host application's sandbox constraints:

- **Premiere Pro (UXP)**: The UXP runtime restricts filesystem access to user-selected directories and the plugin's own data folder. The plugin cannot read arbitrary filesystem paths without user consent via the UXP file picker. Network access is permitted but confined to HTTPS endpoints.
- **DaVinci Resolve (Python/Lua)**: The scripting environment runs outside any formal sandbox. The plugin self-constrains by never writing outside workspace directories and never executing shell commands beyond the caltools CLI and bundled binaries.
- **Final Cut Pro (App Extension)**: Distributed through the Mac App Store, the FCP plugin runs inside the macOS App Sandbox. File access requires security-scoped bookmarks obtained through user-initiated file selection. The entitlements request includes `com.apple.security.network.client` for outbound HTTPS calls and `com.apple.security.files.bookmarks.app-scope` for persistent file access across launches.

### API Key Management

The system requires and manages the following API keys:

| Key | Purpose | Required | Features Disabled Without It |
|-----|---------|----------|------------------------------|
| Claude API key | Core LLM reasoning, conversation, editing decisions | Yes | All agent functionality |
| Gemini API key | Content analysis, visual understanding | Recommended | Content analysis, visual QA |
| AssemblyAI key | Speech transcription | Optional | Transcription (falls back to Gemini if Gemini key present) |
| ElevenLabs key | Voiceover generation, music generation | Optional | TTS, AI music |
| OpenAI key | Sora video generation, DALL-E image generation | Optional | Sora, DALL-E features |
| Cloud OAuth tokens | Dropbox, Google Drive, Frame.io, Backblaze B2 | Optional | Respective cloud integrations |

Key lifecycle:

1. **Entry**: The first-run setup wizard (see Authentication section) walks the user through entering each key. Keys can also be added later from the Settings panel.
2. **Validation**: On entry, the backend makes a lightweight test API call to verify the key is valid and has sufficient permissions. A green checkmark confirms success; a red error message explains failures (invalid key, expired, insufficient quota).
3. **Storage**: Valid keys are written to macOS Keychain Services using the `Security.framework` API (`SecItemAdd` / `SecItemUpdate`). The keychain item's access control is set to the application only — other apps cannot read Agent's keys without explicit user approval.
4. **Retrieval**: On backend startup, keys are read from Keychain into memory. They are held in memory only for the lifetime of the backend process and are never written to disk in any other form.
5. **Rotation**: Users can update any key at any time from Settings. The old key is overwritten in Keychain immediately. Active sessions using the old key will fail on next API call and automatically retry with the new key.
6. **Deletion**: Removing a key deletes it from Keychain and disables dependent features immediately. The UI updates to show which features are unavailable.

No keys are ever transmitted to any third party. All API calls are made directly from the user's machine to the respective service endpoints. The backend acts as a direct client, not a proxy through Wideframe servers.

Graceful degradation when keys are missing:

- **No Claude key**: The agent cannot function. The plugin shows a setup prompt directing the user to enter their Claude API key.
- **No Gemini key**: Content analysis is disabled. Transcription falls back to AssemblyAI if that key is present. Timeline editing, sequence operations, and all NLE integrations continue to work.
- **No AssemblyAI key**: Transcription falls back to Gemini (if Gemini key is present). If neither is available, transcription is disabled but manual editing workflows remain available.
- **No optional keys**: Features requiring those keys show a "Configure API Key" prompt in place of their UI, with a one-click link to the Settings panel.

### Source Media Safety

Source media protection is a non-negotiable architectural constraint, enforced at multiple layers:

1. **No modification**: The backend never opens source media files with write permissions. All media reads use read-only file handles. There is no code path that writes to a user's source media file.
2. **No deletion**: The backend never calls `unlink`, `remove`, or any deletion API on paths outside the workspace `renders/` and `analysis/` directories. This is enforced by a path-validation layer that rejects any destructive operation targeting a path outside the allowed set.
3. **Symlinks over copies**: Workspace `source/` and `bins/` directories contain symbolic links to original media, never duplicated files. This preserves disk space and ensures the original files remain untouched in their original locations.
4. **Destructive operation confirmation**: Operations that delete data within workspaces (clearing renders, purging analysis cache, deleting a workspace) require explicit user confirmation through a modal dialog in the plugin UI. The backend rejects these operations unless accompanied by a confirmation token generated by the UI.
5. **Path confinement**: All file write operations are validated against an allowlist of directory prefixes (`~/Documents/Wideframe/`, the system temp directory, and the backend's own data directory). Writes to any other path are rejected with an error.

### Network Security

All outbound network traffic follows these rules:

- **HTTPS only**: Every external API call uses TLS 1.2 or higher. The backend does not make any plaintext HTTP requests to external services. Certificate validation is enforced; self-signed certificates are not accepted.
- **No telemetry**: The backend does not collect, transmit, or store usage analytics, feature flags, or behavioral data. There is no telemetry endpoint, no analytics SDK, no tracking pixels.
- **No phone-home**: The backend does not contact any Wideframe server on startup or at any point during operation. It does not check for updates, report health, or sync state with a remote service. Update checks happen only when the user explicitly clicks "Check for Updates" in the Settings panel.
- **Crash reports opt-in**: If the backend crashes, a crash report is generated locally. The user is shown a dialog asking whether they want to submit it. The report contains only the stack trace and system information (OS version, plugin version, NLE version) — no media filenames, API keys, conversation content, or file paths.
- **OAuth scope minimization**: Cloud storage OAuth tokens request the minimum scopes required:
  - Dropbox: `files.content.read`, `files.content.write` (for upload only), `files.metadata.read`
  - Google Drive: `drive.file` (access only to files created by the app or explicitly selected by the user)
  - Frame.io: project-scoped access, not account-wide
  - Backblaze B2: per-bucket application keys, not master keys

### Plugin Sandbox Compliance

Each NLE plugin operates within the security model of its host application:

**Premiere Pro (UXP)**:
- Filesystem access limited to paths the user explicitly selects via the UXP file picker or to the plugin's persistent data directory (`~/Library/Application Support/Adobe/CEP/extensions/com.wideframe.agent/`).
- The plugin communicates with the backend exclusively over localhost HTTP/WebSocket. No direct filesystem operations for media access — all media paths are sent to the backend, which performs the actual file operations.
- UXP's Content Security Policy is respected: no `eval()`, no inline scripts, no loading remote scripts.

**DaVinci Resolve (Python)**:
- Resolve's scripting API runs in an unrestricted Python environment. The plugin self-imposes the same path confinement rules as the backend: no writes outside workspace directories, no deletion of files outside `renders/` and `analysis/`.
- The Python plugin communicates with the backend over localhost. It does not make any external network calls directly — all API calls go through the backend.

**Final Cut Pro (App Extension)**:
- The strictest sandbox. The plugin runs as a macOS App Extension with the following entitlements:
  - `com.apple.security.app-sandbox`: Required for App Store distribution.
  - `com.apple.security.network.client`: Allows outbound connections to localhost (backend) and HTTPS endpoints.
  - `com.apple.security.files.bookmarks.app-scope`: Allows persistent access to user-selected directories via security-scoped bookmarks.
  - `com.apple.security.files.user-selected.read-write`: Allows read/write access to files the user explicitly selects.
- The plugin obtains security-scoped bookmarks when the user first selects their workspace directory. These bookmarks are stored in the plugin's container and reused across launches, so the user only needs to grant access once.
- All file operations go through the bookmark system. If a bookmark becomes invalid (e.g., the user moved the directory), the plugin prompts the user to re-select the directory.

---

## Authentication and Onboarding

### First-Run Experience

The onboarding flow is designed to get the user productive within two minutes while being transparent about what each key enables.

**Step 1: Plugin Installation**
- Premiere Pro: Install via Adobe Exchange or manual `.ccx` package. The plugin appears in Window > Extensions > Agent.
- DaVinci Resolve: Copy the plugin folder to `/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts/Utility/` or use the provided installer. Access via Workspace > Scripts.
- Final Cut Pro: Install from the Mac App Store. The extension appears in the Final Cut Pro sidebar.

**Step 2: First Launch**
- User opens the plugin panel in their NLE.
- The backend server launches automatically (bundled as a companion process). On macOS, this uses `launchd` for Premiere/Resolve and the App Extension lifecycle for FCP.
- The plugin connects to the backend over WebSocket on localhost.
- If the backend is not running, the plugin shows a "Starting Agent..." spinner with a 10-second timeout, then an error with a "Retry" button and troubleshooting link.

**Step 3: Welcome Screen**
- A clean welcome screen displays: "Welcome to Agent — your AI editing assistant."
- Brief description of what Agent does (3 bullet points, no jargon).
- "Let's get set up" button to begin key configuration.

**Step 4: Claude API Key (Required)**
```
┌─────────────────────────────────────────────────┐
│  Step 1 of 3: Claude API Key                    │
│                                                 │
│  This is the core AI that powers Agent.         │
│  Get your key at console.anthropic.com          │
│                                                 │
│  [_______________________________________]      │
│                                                 │
│  [Validate Key]                                 │
│                                                 │
│  ✓ Key validated — Claude Opus 4 available      │
│                                                 │
│                              [Next →]           │
└─────────────────────────────────────────────────┘
```
- Input field for the API key with a "Validate" button.
- Validation makes a minimal API call (`/v1/messages` with a 1-token prompt) to confirm the key works.
- On success: green checkmark, model tier displayed (e.g., "Claude Opus 4 available").
- On failure: red error with specific guidance ("Invalid key format", "Key expired", "Insufficient credits").
- This step is mandatory — the user cannot proceed without a valid Claude key.

**Step 5: Gemini API Key (Recommended)**
```
┌─────────────────────────────────────────────────┐
│  Step 2 of 3: Gemini API Key (Recommended)      │
│                                                 │
│  Enables content analysis — Agent can watch     │
│  your footage and understand what's in it.      │
│  Get your key at aistudio.google.com            │
│                                                 │
│  [_______________________________________]      │
│                                                 │
│  [Validate Key]          [Skip for now →]       │
└─────────────────────────────────────────────────┘
```
- Same validation flow as Claude key.
- "Skip for now" button allows proceeding without it.
- If skipped, a subtle indicator in the sidebar shows that content analysis is unavailable, with a link to Settings to add the key later.

**Step 6: Optional Keys**
```
┌─────────────────────────────────────────────────┐
│  Step 3 of 3: Optional Services                 │
│                                                 │
│  These unlock additional features. You can      │
│  add them anytime from Settings.                │
│                                                 │
│  AssemblyAI (transcription)    [Add Key]        │
│  ElevenLabs (voiceover/music)  [Add Key]        │
│  OpenAI (Sora video gen)       [Add Key]        │
│                                                 │
│                     [Get Started →]             │
└─────────────────────────────────────────────────┘
```
- Each service shows a brief description of what it enables.
- "Add Key" opens an inline input field with validation.
- "Get Started" completes onboarding and opens the main interface.

**Step 7: First Workspace**
- After onboarding, the main interface loads with a prompt: "Create your first workspace to get started."
- The user names their workspace and selects a directory containing their media.
- Agent analyzes the media automatically and presents findings.

### Cloud Service Authentication

Cloud storage integrations use OAuth 2.0 flows where available:

**Dropbox**:
1. User clicks "Connect Dropbox" in Settings.
2. Backend starts a temporary localhost HTTP server on a random port (e.g., `http://localhost:49152/callback`).
3. Browser opens to Dropbox OAuth consent page with the localhost redirect URI.
4. User approves access. Dropbox redirects to the localhost callback with an authorization code.
5. Backend exchanges the code for access and refresh tokens.
6. Tokens are encrypted and stored in macOS Keychain under `com.wideframe.agent.dropbox-oauth`.
7. The temporary localhost server shuts down.
8. Settings panel shows "Dropbox: Connected (user@email.com)" with a "Disconnect" button.

**Google Drive**:
1. Same OAuth flow as Dropbox, using PKCE (Proof Key for Code Exchange) for additional security since the client is a native app.
2. Scoped to `drive.file` — Agent can only access files it created or that the user explicitly selects through the Google Drive picker.
3. Refresh tokens are long-lived; access tokens are refreshed automatically before expiration.

**Frame.io**:
1. OAuth 2.0 flow with project-scoped access.
2. User selects which Frame.io team and project to connect.
3. Token stored in Keychain with project metadata.

**Backblaze B2**:
1. No OAuth — uses application key + key ID pair.
2. User enters both values in Settings. The backend validates by calling `b2_authorize_account`.
3. Application keys should be scoped to specific buckets, not master keys.
4. Credentials stored in Keychain.

**Token management**:
- Refresh tokens are renewed automatically before expiration. The backend checks token expiry on each API call and refreshes proactively (with a 5-minute buffer before expiry).
- If a refresh fails (token revoked, service down), the UI shows "Reconnect [Service]" with a one-click re-authorization flow.
- **Disconnect flow**: Revoking a cloud service connection (1) revokes the token with the service's API, (2) deletes the token from Keychain, and (3) clears any cached metadata for that service. The user's files on the cloud service are never deleted.

### Settings Panel

The Settings panel is accessible from the sidebar menu in all three NLE plugins. It is organized into sections:

**API Keys**:
- Each configured key shows: service name, masked key (`sk-...****1234`), status indicator (green = valid, yellow = expiring, red = invalid).
- Actions per key: Show/Hide (toggles full key visibility), Edit (opens inline editor with validation), Test (re-validates with a live API call), Remove (deletes from Keychain after confirmation).
- "Add Key" button for services not yet configured.

**Cloud Services**:
- Each connected service shows: service name, account email, connection date, last sync time.
- "Disconnect" button with confirmation dialog.
- "Reconnect" button for services with expired tokens.

**Appearance**:
- Theme: Auto (follows NLE theme), Dark, Light. Default is Auto.
- Font size: Small, Medium, Large. Affects chat text, sidebar labels, and inspector content.
- Sidebar default view: Workspaces, Bins, or Timeline (which panel is open by default).

**Notifications**:
- Toggle notifications for: job completion, job failure, render complete, cloud sync events.
- Notification delivery: macOS system notifications (banner + sound), in-plugin toast, or both.

**Performance**:
- Concurrent analysis jobs: 1-4 (default 2). Higher values use more RAM and network bandwidth.
- Concurrent transcription jobs: 1-4 (default 2).
- Analysis quality: Standard (faster, lower token cost) or Detailed (slower, more thorough).
- Cache size limit: 1 GB, 5 GB, 10 GB, Unlimited (default 5 GB). When the limit is reached, oldest cached results are evicted.

**About**:
- Agent version, backend version, plugin version for the current NLE.
- Changelog link (opens browser to release notes).
- Support link (opens email to founders@wideframe.com).
- "Check for Updates" button.

---

## Offline Capabilities

### What Works Offline

The following operations require no internet connection and function fully offline:

**Agent conversation (partially)**:
- The agent requires the Claude API for reasoning, which needs internet. However, if the user has local LLM inference configured (future roadmap), conversation works offline.
- Reading and displaying previous conversation history works offline (stored locally).

**Cached analysis and transcription**:
- All analysis results from `media-analyze-content-batch` are cached as local files in the workspace `analysis/` directory. Once a file has been analyzed, its results are available permanently without re-analysis.
- All transcription results are similarly cached. Transcripts can be read, searched, and used for editing decisions without internet.
- The cache is keyed by file content hash, not path — moving or renaming a file does not invalidate its cache entry.

**Workspace operations**:
- Browsing workspaces, reading `BRIEF.md` files, navigating bins and source directories.
- Creating new workspaces, organizing bins, creating symlinks.
- All filesystem operations that do not require API calls.

**Sequence and export operations**:
- Reading and displaying existing sequences.
- Generating `.prproj` files from existing sequences via `sequence-export-premiere`.
- Generating FCPXML from existing sequences (for Final Cut Pro handoff).
- Generating OTIO (OpenTimelineIO) interchange files.
- All sequence metadata inspection.

**NLE-local operations**:
- Reading the current timeline state from the NLE via the adapter API.
- Adding clips to timelines, setting in/out points, adjusting transforms — all operations that go through the NLE's scripting API.
- Reading project structure (bins, sequences, media pool).

**Bundled binary operations**:
- `ffmpeg` and `ffprobe` for media transcoding, format conversion, metadata extraction, thumbnail generation, proxy creation.
- `jq` for processing cached JSON analysis results.
- Any operation that uses only the bundled binaries and local files.

### What Requires Internet

The following operations require an active internet connection:

| Operation | Service | Reason |
|-----------|---------|--------|
| Agent conversation | Claude API | LLM inference runs on Anthropic's servers |
| Content analysis | Gemini API | Visual understanding model runs on Google's servers |
| Transcription | AssemblyAI / Gemini | Speech-to-text models are cloud-hosted |
| Video generation | Sora (OpenAI), Veo (Google) | Generative models are cloud-hosted |
| Voiceover generation | ElevenLabs API | TTS models are cloud-hosted |
| Image generation | OpenAI (DALL-E) | Generative models are cloud-hosted |
| Music generation | ElevenLabs API | Music models are cloud-hosted |
| Cloud storage | Dropbox, GDrive, Frame.io, B2 | Files reside on remote servers |
| Video downloads | yt-dlp | Fetching from YouTube, Instagram, etc. |
| Web scraping | caltools web-scrape-page | Fetching external web content |
| Video dubbing/localization | HeyGen API | Processing runs on HeyGen's servers |

### Graceful Degradation

When internet connectivity is lost, the system degrades gracefully rather than failing abruptly:

**Connection status indicator**:
- The plugin context bar shows a connection status icon:
  - Green circle: All services reachable.
  - Yellow circle: Some services unreachable (tooltip lists which ones).
  - Red circle: No internet connection.
  - Gray circle: Backend not connected (localhost WebSocket down).
- The status is checked every 30 seconds via a lightweight ping to the Claude API health endpoint and a DNS resolution check.

**Feature availability**:
- Buttons and menu items for unavailable features are visually dimmed (reduced opacity) with a tooltip explaining why: "Content analysis requires internet connection" or "Gemini API key not configured."
- The chat input remains active but shows a notice: "You're offline. Agent features requiring internet are temporarily unavailable."
- Attempting an unavailable operation shows an inline error with guidance, not a generic failure.

**Operation queuing**:
- Non-interactive operations that fail due to connectivity loss are queued for retry. When the connection returns, queued operations execute automatically in submission order.
- Queued operations show in a "Pending" section of the sidebar with their status and a "Cancel" option.
- Interactive operations (chat messages) are not queued — the user is notified immediately that the message could not be sent.

**Cache-first architecture**:
- Analysis and transcription results are cached aggressively. Once a media file has been analyzed, the results persist across sessions, machine restarts, and connectivity changes.
- The cache is stored in the workspace `analysis/` directory as human-readable files (Markdown for analysis, JSON for transcripts). Users can inspect these files directly if needed.
- Cache invalidation only occurs when the source file's content hash changes (the file was modified) or the user explicitly clears the cache from Settings.

**Offline mode (future roadmap)**:
- Template-based workflows that do not require LLM reasoning: "Create a sequence from these clips in bin order," "Generate a stringout from selects," "Export timeline to Premiere."
- These workflows use predefined logic rather than agent intelligence but allow basic productivity during outages.

---

## Performance

### Analysis Pipeline Performance

Content analysis and transcription are the most resource-intensive operations. Their performance characteristics:

**Scaling behavior**:
- Analysis time scales with total video duration, not file size. Files are downscaled before upload to the analysis API, so a 50 GB ProRes file and a 2 GB H.264 file of the same duration take approximately the same time to analyze.
- Transcription time scales similarly with audio duration.
- Typical rates: ~1 minute of processing per 5 minutes of source video for content analysis, ~1 minute per 10 minutes for transcription.

**Concurrency limits**:
- Maximum 2 analysis jobs and 2 transcription jobs running simultaneously (4 total active jobs).
- Exceeding this limit causes excessive RAM usage (each job buffers video frames in memory) and risks stalling the user's machine, especially on 16 GB systems running an NLE simultaneously.
- For large batches (e.g., 50 clips), the backend automatically sequences submissions: it starts 2 analysis + 2 transcription jobs and queues the rest. As each job completes, the next queued job starts.

**Batch sizing**:
- Individual analysis jobs should cover no more than ~1 hour of total source duration. For batches exceeding this, the backend splits into multiple sub-batches.
- Transcription with AssemblyAI supports up to 10 hours per file. Transcription with Gemini supports up to 30 minutes per segment.
- For non-English content with Gemini transcription, segments of 3-5 minutes are recommended due to higher token density.

**Caching**:
- Analysis results are cached per-file using a content hash (SHA-256 of the first 64 KB + file size + duration). Re-submitting an already-analyzed file is a no-op that returns instantly.
- Transcription results are cached with the same hash scheme.
- Cache hits are logged so the user can see "Skipped 12 already-analyzed files, processing 3 new files."

**Progress reporting**:
- Each active job reports progress as a percentage and estimated time remaining.
- Progress is displayed in the sidebar jobs panel and via macOS notifications (if enabled).
- Users can cancel running jobs without losing results for already-completed files in the batch.

### Backend Server Performance

The backend is designed for low-latency responsiveness on a single machine:

**Architecture**:
- FastAPI application running on uvicorn, single-process, single-threaded event loop with async I/O.
- All blocking operations (file I/O, subprocess calls to ffmpeg/caltools) are dispatched to a thread pool executor to avoid blocking the event loop.
- WebSocket connection for real-time bidirectional communication with the plugin. No HTTP polling for state updates.

**Response streaming**:
- LLM responses are streamed token-by-token from the Claude API to the plugin UI via WebSocket. The user sees text appear incrementally, with first-token latency matching the API's own latency (typically 200-500ms).
- Streaming is implemented as an async generator: each token received from the Claude API is immediately forwarded to the WebSocket, with no buffering beyond the WebSocket frame.

**Caching strategy**:
- Analysis results loaded from disk on demand, held in an in-memory LRU cache.
- Cache entries evicted after 5 minutes of no access to keep memory footprint low.
- Cache size limited to 100 MB of parsed analysis data (configurable in Settings).
- Transcript data uses the same caching pattern.

**Startup performance**:
- Target: Backend ready to accept connections within 2 seconds of launch.
- Achieved by deferring all non-essential initialization (cache warming, health checks, key validation) to background tasks that run after the WebSocket connection is established.
- Plugin shows "Connecting..." during backend startup. If the backend is not ready within 5 seconds, the plugin shows a "Starting Agent..." spinner. If not ready within 15 seconds, an error with retry option.

**Process lifecycle**:
- Premiere/Resolve: Backend launched as a subprocess when the plugin panel opens. Kept alive as long as any plugin panel is open. Terminated gracefully (SIGTERM with 5-second timeout, then SIGKILL) when all panels close.
- FCP: Backend lifecycle managed by the App Extension framework. Launched on extension activation, suspended on deactivation.
- Crash recovery: If the backend process crashes, the plugin detects the WebSocket disconnect and attempts to relaunch. Conversation state is persisted to disk, so no chat history is lost.

### Plugin UI Performance

The plugin UI must feel instantaneous despite running inside an NLE's extension framework:

**Rendering targets**:
- Initial plugin render (cold open): < 500ms from panel activation to interactive UI.
- Hot re-render (switching back to the panel): < 100ms.
- New chat message display: < 100ms from receipt to visible in the scroll view.
- Sidebar workspace tree update: < 200ms.

**Optimization techniques**:
- **DOM virtualization**: Chat messages use a virtualized scroll container. Only messages visible in the viewport (plus a 5-message buffer above and below) are rendered in the DOM. This keeps performance constant regardless of conversation length.
- **Debounced updates**: When the NLE sends rapid state changes (e.g., scrubbing the timeline sends position updates 30+ times per second), sidebar updates are debounced to a 500ms window. Only the final state is rendered.
- **Lazy loading**: File trees in the workspace browser are loaded on demand. Expanding a directory triggers a single filesystem read; collapsed directories consume no resources.
- **Async thumbnails**: Media thumbnails in bins and source views are generated asynchronously by the backend (via ffmpeg). The UI shows a placeholder (file type icon + filename) immediately and swaps in the thumbnail when ready. Thumbnails are cached to disk for instant display on subsequent views.
- **Incremental rendering**: LLM response text is appended to the existing message DOM node, not re-rendered from scratch on each token. Markdown parsing is incremental — only the new content is parsed and converted to HTML.

**WebSocket resilience**:
- If the WebSocket connection drops (backend crash, system sleep, resource pressure), the plugin reconnects automatically using exponential backoff: 1s, 2s, 4s, 8s, 16s, capped at 30s.
- During reconnection, the UI shows a subtle "Reconnecting..." indicator in the header bar.
- On reconnect, the plugin re-synchronizes state by requesting the current session data from the backend. No user action is required.
- Queued user actions (messages typed during disconnect) are sent in order once the connection is restored.

### Large Project Handling

Professional NLE projects can be enormous. The system handles scale through pagination, indexing, and lazy loading:

**Projects with 1000+ clips**:
- The NLE adapter reads clip metadata in batches of 100. The inspector displays clips in a paginated view with search and filter.
- Batch operations (add clips, update properties) process in chunks to avoid locking the NLE's UI thread. Each chunk is dispatched, the NLE processes it, and the next chunk is sent after confirmation.
- Timeline reads for very long sequences (1000+ clips) use progressive loading: the first 100 clips are returned immediately for display, with the remainder loaded in the background.

**Projects with 100+ sequences**:
- The sequence list shows names and basic metadata (duration, clip count) for all sequences. Detailed inspection (full clip list, track layout, transitions) is loaded on demand when the user selects a sequence.
- Sequence search is indexed by name and metadata, not requiring a full scan.

**Media pools with 10,000+ items**:
- The backend maintains an in-memory index of the media pool, rebuilt on project open and updated incrementally on changes.
- Search uses the index for sub-100ms results, even on very large pools.
- The UI uses virtualized lists for media pool display, rendering only visible items.

**Long conversations (100+ messages)**:
- Chat history uses virtualized scrolling. Only visible messages (plus buffer) are in the DOM.
- Older messages are paged from disk storage as the user scrolls up.
- The LLM context window is managed by the backend: recent messages are included in full, older messages are summarized to fit within the context limit.
- Conversation search is performed against the full persisted history, not just the rendered messages.

**Memory budget**:
- The backend targets a steady-state memory footprint of < 200 MB, with spikes up to 500 MB during active analysis jobs.
- The plugin UI targets < 100 MB within the NLE's extension runtime.
- Memory monitoring: the backend logs memory usage every 60 seconds. If usage exceeds 1 GB, it aggressively evicts caches and logs a warning.

### Disk Space Management

The system is transparent about disk usage and proactive about preventing problems:

**Analysis cache**:
- Location: workspace `analysis/` directories and a global cache in `~/Library/Application Support/CAL/cache/`.
- Growth rate: approximately 50-200 KB per analyzed media file (text-based analysis results), 100-500 KB per transcript (JSON).
- Cache size is displayed in Settings with a breakdown by workspace.
- "Clear Cache" button per workspace or global. Clearing cache does not affect sequences or renders — it only means files will need re-analysis if needed again.
- Automatic eviction: when the configured cache size limit is reached, the oldest entries (by last access time) are evicted. A notification informs the user.

**Render outputs**:
- Renders can be large (multi-GB for long sequences at high resolution).
- Before starting a render, the backend checks available disk space (`statvfs`). If free space is less than 10 GB, a warning is shown: "Low disk space (X GB free). The render may require up to Y GB. Continue?"
- If free space is less than the estimated render size, the render is blocked with an error: "Insufficient disk space. Free up at least X GB or choose a different output location."
- Partial renders from failed/cancelled operations are cleaned up automatically.

**Workspace symlinks**:
- Symlinks consume negligible disk space (a few bytes each). The workspace `source/` and `bins/` directories add virtually zero storage overhead regardless of how many media files they reference.
- The Settings panel shows actual disk usage per workspace (excluding symlink targets) so users can see how much space workspaces actually consume.

**Temporary files**:
- The backend uses the system temp directory (`/tmp/` or `$TMPDIR`) for intermediate processing (ffmpeg transcodes, analysis upload preparation).
- Temporary files are cleaned up immediately after use. As a safety net, the backend cleans all its temp files on startup and shutdown.
- Temp file naming uses a unique prefix (`wideframe-agent-*`) so cleanup never affects other applications.

**Disk space monitoring**:
- The backend checks available disk space on startup and every 10 minutes during operation.
- If free space drops below 5 GB, a persistent warning appears in the plugin sidebar.
- If free space drops below 1 GB, all disk-intensive operations (renders, downloads, proxies) are blocked with a clear error message.
---

## FCPXML Generator (New Component)

The FCPXML generator is the most significant new engineering work in this plan. The existing `.prproj` generator inside caltools is battle-tested across hundreds of sequence exports — it handles clip placement, multicam hosts, transitions, captions, markers, track layout, and cross-reference integrity. No equivalent exists for FCPXML. Building one is the critical path for both the Final Cut Pro plugin (Milestone 2) and DaVinci Resolve's batch import path (Milestone 3, which reuses FCPXML for operations the Resolve scripting API cannot perform).

FCPXML is Apple's XML interchange format for Final Cut Pro timelines. It uses a fundamentally different data model from track-based NLEs: instead of parallel tracks with clips at absolute positions, FCPXML uses a **spine** (primary storyline) with **connected clips** attached at anchor points. This translation from the abstract model's track-based representation to FCPXML's spine-based representation is the core algorithmic challenge.

### Translation from Abstract Model to FCPXML

The abstract model uses a track-based representation (V1, V2, V3 for video; A1, A2, A3 for audio) with clips positioned at absolute timeline offsets. FCPXML uses a spine-based model where V1 becomes the primary storyline and upper tracks become connected clips. The following table maps every abstract model concept to its FCPXML element.

| Abstract Model Concept | FCPXML Element | Translation Notes | Complexity |
|------------------------|----------------|-------------------|------------|
| Sequence | `<project>` containing `<sequence>` | 1:1 mapping. Sequence settings (resolution, frame rate) map to `<format>` resource. | Low |
| Sequence frame rate | `<format>` resource `frameDuration` | Must convert float FPS to rational time (e.g., 29.97 → `1001/30000s`). See Rational Time Library. | Medium |
| Sequence resolution | `<format>` resource `width`/`height` | Direct mapping. | Low |
| Source media file | `<asset>` resource with `src` URL | File paths become `file://` URLs. Each unique source file gets one `<asset>` in `<resources>`. Must deduplicate — same file referenced by multiple clips shares one asset. | Medium |
| V1 clip | `<asset-clip>` or `<clip>` inside primary `<spine>` | Direct children of spine. Position is implicit (sequential in spine order). Duration and source range use rational time. | Medium |
| V2+ clip (overlay) | `<asset-clip>` with `lane` attribute, connected to spine | Connected clips use `offset` relative to the spine clip they attach to. Lane number indicates vertical stacking (lane="1" for V2, lane="2" for V3). Requires calculating which spine clip to attach to and the offset within that clip. | High |
| A1 clip (primary audio) | Audio component of spine clip, or separate `<asset-clip>` with audio role | If audio is linked to video, it's part of the same spine clip. If standalone, it's a separate clip with `role="dialogue"`. | Medium |
| A2/A3 clips | Connected clips with audio roles | Map A2 → `role="music"`, A3 → `role="effects"` (configurable). Connected to spine with lane="-1", "-2" (negative lanes = below primary storyline). | High |
| Clip trim (in/out) | `start` and `duration` on clip element | `start` = source in-point (rational time). `duration` = out minus in. Must not exceed asset duration. | Medium |
| Clip speed change | `<timeMap>` element inside clip | Constant speed changes use a two-point timeMap. Variable speed requires multiple control points. Reverse playback inverts the mapping. | High |
| Clip transform (position) | `<adjust-transform>` inside clip | Maps position_x, position_y, scale_x, scale_y, rotation to `position`, `scale`, `rotation` attributes. Coordinate system differs from Premiere (FCP origin is center, Y-up). | Medium |
| Clip opacity | `<adjust-blend>` `amount` | Maps 0.0–1.0 to FCPXML's 0–100 percentage. | Low |
| Clip volume | `<adjust-volume>` `amount` | Maps linear amplitude to dB string (e.g., "0dB", "-6dB", "-inf"). Must handle mute (0.0 → "-inf"). | Medium |
| Volume keyframes | `<param>` with `<keyframe>` children inside `<adjust-volume>` | Each keyframe has a rational time position and dB value. Interpolation type maps to `curve` attribute. | High |
| Gap (empty space) | `<gap>` element in spine | Explicit gap elements fill silence in the spine. Duration in rational time. V2+ gaps are implicit (no connected clip at that point). | Low |
| Transition | `<transition>` element between spine clips | Transitions sit between adjacent spine clips in the primary storyline. Duration splits across both clips (overlap model). Cross dissolve = `<transition>` with no additional parameters. Other types require effect references. | High |
| Cross dissolve | `<transition>` element | Default transition type in FCPXML. Duration defines the overlap. | Low |
| Dip to black | `<transition>` with `fadeIn`/`fadeOut` | More complex — may require a generator reference for the black frame. | Medium |
| Marker | `<marker>` element inside clip or `<chapter-marker>` | Standard markers attach to clips at a specific offset. Chapter markers are a distinct element. To-do markers use `<marker>` with `completed` attribute. | Low |
| Caption (subtitle) | `<caption>` element with `<text>` | Captions are connected to the spine with role="iTT" or "SRT". Each caption has start offset, duration, and text content. Multi-line captions use `<text-style>`. | Medium |
| Text overlay | `<title>` element (connected clip) | Requires a title effect reference from FCP's built-in titles. Text content, font, size, position map to title parameters. Generator reference must match an installed title template. | High |
| Audio fade in/out | `<adjust-volume>` with keyframes at clip boundaries | Two keyframes: one at clip start (silence) and one at fade duration (full volume), or inverse for fade-out. | Medium |
| Linked audio/video | Compound clip or multicam clip | FCP handles A/V linking differently — a single `<asset-clip>` with both audio and video components is inherently linked. Separate clips on different lanes require `<mc-clip>` for multicam linking. | High |
| Multicam clip | `<mc-clip>` referencing `<multicam>` resource | Multicam in FCPXML is a `<multicam>` resource containing multiple `<mc-angle>` elements, each with its own spine. The `<mc-clip>` references which angle is active. Most complex translation. | Very High |
| Color correction (basic) | `<adjust-colorConform>` or custom LUT | Basic exposure/contrast/saturation map to built-in adjustments. LUT application requires referencing the LUT file as a resource. | Medium |
| Sequence-level audio mix | Role-based mixing in `<sequence>` | FCPXML doesn't have explicit track-level mixing — audio roles define the mix hierarchy. Role assignments on clips determine grouping. | Medium |

### Rational Time Library

FCPXML represents all time values as rational numbers in the format `numerator/denominators` (e.g., `1001/30000s` for one frame at 29.97fps, `100/2500s` for one frame at 25fps). A dedicated rational time library is needed to convert between float seconds and FCPXML rational time strings without accumulating floating-point error.

**Core operations:**

- **Float-to-rational conversion**: Given a time in float seconds and a target frame rate, produce the canonical FCPXML rational time string. Must snap to the nearest frame boundary to avoid sub-frame drift.
- **Rational-to-float conversion**: Parse an FCPXML rational time string back to float seconds for comparison with abstract model values.
- **Frame-rate-aware arithmetic**: Add, subtract, and compare rational times while maintaining the correct denominator for the sequence's frame rate.
- **Drop-frame timecode handling**: 29.97fps and 59.94fps use drop-frame timecode (frames 0 and 1 are skipped every minute except every 10th minute). The library must correctly convert between drop-frame timecode strings (e.g., `01:00:03;18`) and rational time values.

**Supported frame rates and their canonical denominators:**

| Frame Rate (fps) | Frame Duration (rational) | Denominator | Drop-Frame |
|-------------------|---------------------------|-------------|------------|
| 23.976 | 1001/24000s | 24000 | No |
| 24 | 100/2400s | 2400 | No |
| 25 | 100/2500s | 2500 | No |
| 29.97 | 1001/30000s | 30000 | Yes |
| 30 | 100/3000s | 3000 | No |
| 48 | 100/4800s | 4800 | No |
| 50 | 100/5000s | 5000 | No |
| 59.94 | 1001/60000s | 60000 | Yes |
| 60 | 100/6000s | 6000 | No |

**Test suite requirements:**

1. **Round-trip accuracy**: For every supported frame rate, convert every frame in a 1-hour timeline from frame number → float seconds → rational string → float seconds → frame number. Verify frame number matches original. Zero tolerance for drift.
2. **Edge cases**: Frame 0, last frame before a minute boundary (drop-frame), exactly on a minute boundary, exactly on a 10-minute boundary, maximum timeline length (24 hours).
3. **Arithmetic correctness**: Adding two rational times with different denominators produces the correct result. Subtracting a larger time from a smaller returns a negative value (or error, depending on design choice). Comparing times across frame rates works correctly.
4. **String formatting**: Output matches Apple's conventions — no leading zeros in numerator, denominator always matches the sequence frame rate's canonical denominator, trailing `s` suffix.
5. **Drop-frame timecode**: Convert known drop-frame timecode values to rational time and back. Verify frame skip pattern at minute boundaries.

### Spine Construction Algorithm

The spine construction algorithm is the heart of the FCPXML generator. It translates the abstract model's track-based clip layout into FCPXML's spine-based structure.

**Input**: Abstract model sequence with tracks V1..Vn and A1..An, where each clip has an absolute timeline position (`timeline_start_seconds`, `timeline_end_seconds`) and source range (`trim_start_seconds`, `trim_end_seconds`).

**Output**: FCPXML `<sequence>` containing a primary `<spine>` with connected clips.

**Algorithm:**

```
FUNCTION build_spine(abstract_sequence):

    spine = new Spine()
    frame_rate = abstract_sequence.frame_rate

    // Step 1: Sort V1 clips by timeline position
    v1_clips = abstract_sequence.tracks["V1"].clips.sort_by(timeline_start)

    // Step 2: Build primary storyline from V1
    current_position = 0  // rational time, start of sequence

    FOR each clip in v1_clips:
        clip_start = to_rational(clip.timeline_start_seconds, frame_rate)
        clip_end = to_rational(clip.timeline_end_seconds, frame_rate)

        // Insert gap if there's space before this clip
        IF clip_start > current_position:
            gap_duration = clip_start - current_position
            spine.append(Gap(duration=gap_duration))

        // Insert the clip
        asset_ref = get_or_create_asset(clip.source_path)
        spine_clip = AssetClip(
            ref=asset_ref,
            offset=clip_start,         // position in timeline
            start=to_rational(clip.trim_start_seconds, frame_rate),  // source in-point
            duration=clip_end - clip_start,
            // ... transform, opacity, volume from clip properties
        )
        spine.append(spine_clip)
        current_position = clip_end

    // Step 3: Handle transitions between adjacent V1 clips
    FOR each transition in abstract_sequence.transitions:
        IF transition affects V1:
            // Find the two spine clips involved
            // Insert <transition> element between them
            // Adjust clip durations to account for overlap
            insert_transition(spine, transition, frame_rate)

    // Step 4: Attach V2+ clips as connected clips
    FOR track_index from 2 to max_video_track:
        track = abstract_sequence.tracks["V" + track_index]
        lane = track_index - 1  // V2 → lane 1, V3 → lane 2

        FOR each clip in track.clips:
            clip_start = to_rational(clip.timeline_start_seconds, frame_rate)

            // Find which spine element this clip connects to
            anchor_clip, anchor_offset = find_spine_anchor(spine, clip_start)

            connected = AssetClip(
                ref=get_or_create_asset(clip.source_path),
                lane=lane,
                offset=anchor_offset,  // relative to anchor clip's start
                start=to_rational(clip.trim_start_seconds, frame_rate),
                duration=to_rational(clip.duration_seconds, frame_rate),
            )
            anchor_clip.add_connected(connected)

    // Step 5: Map audio tracks to roles and attach
    audio_role_map = {
        "A1": "dialogue",
        "A2": "music",
        "A3": "effects"
    }

    FOR each audio_track in abstract_sequence.audio_tracks:
        role = audio_role_map.get(audio_track.name, "dialogue")
        lane = -(audio_track.index)  // negative lanes for audio below spine

        FOR each clip in audio_track.clips:
            // If this audio is linked to a V1 clip, it's already
            // part of that spine clip — set the role on the existing clip
            IF clip.linked_to_video_on_v1:
                spine_clip = find_linked_spine_clip(spine, clip)
                spine_clip.set_audio_role(role)
                CONTINUE

            // Otherwise, attach as connected clip with audio role
            clip_start = to_rational(clip.timeline_start_seconds, frame_rate)
            anchor_clip, anchor_offset = find_spine_anchor(spine, clip_start)

            connected = AssetClip(
                ref=get_or_create_asset(clip.source_path),
                lane=lane,
                offset=anchor_offset,
                start=to_rational(clip.trim_start_seconds, frame_rate),
                duration=to_rational(clip.duration_seconds, frame_rate),
                role=role,
            )
            anchor_clip.add_connected(connected)

    // Step 6: Attach captions
    FOR each caption in abstract_sequence.captions:
        caption_start = to_rational(caption.start_seconds, frame_rate)
        anchor_clip, anchor_offset = find_spine_anchor(spine, caption_start)

        caption_element = Caption(
            lane=max_lane + 1,  // captions above all video
            offset=anchor_offset,
            duration=to_rational(caption.duration_seconds, frame_rate),
            text=caption.text,
            role="iTT?captionFormat=ITT.en",  // or SRT
        )
        anchor_clip.add_connected(caption_element)

    // Step 7: Attach markers to their host clips
    FOR each marker in abstract_sequence.markers:
        marker_time = to_rational(marker.position_seconds, frame_rate)
        host_clip = find_clip_at_time(spine, marker_time)
        marker_offset = marker_time - host_clip.offset

        host_clip.add_marker(Marker(
            start=marker_offset,
            duration=to_rational(0, frame_rate),  // point marker
            value=marker.name,
            note=marker.note,
        ))

    RETURN spine


FUNCTION find_spine_anchor(spine, target_time):
    // Walk spine elements to find which one contains target_time
    current_time = 0
    FOR each element in spine.elements:
        element_end = current_time + element.duration
        IF target_time >= current_time AND target_time < element_end:
            relative_offset = target_time - current_time
            RETURN (element, relative_offset)
        current_time = element_end

    // If target_time is beyond spine, extend with gap
    gap = Gap(duration = target_time - current_time)
    spine.append(gap)
    RETURN (gap, 0)
```

**Key challenges in spine construction:**

1. **Connected clip offset calculation**: Connected clips in FCPXML use offsets relative to their anchor (parent) spine clip, not absolute timeline positions. When a V2 clip spans across multiple V1 clips, it must be split or attached to the first V1 clip it overlaps with, using the offset relative to that clip's start.

2. **Transition overlap**: FCPXML transitions consume duration from both adjacent clips. When inserting a 1-second cross dissolve, the outgoing clip extends 0.5s past its original end and the incoming clip starts 0.5s before its original start. The source media must have sufficient handles (extra frames beyond the marked in/out points).

3. **Gap handling**: Gaps in V1 are explicit `<gap>` elements. Gaps in V2+ are implicit — the connected clip simply doesn't exist during that time. The algorithm must only create explicit gaps for the primary storyline.

4. **Audio role assignment**: FCPXML uses roles (Dialogue, Music, Effects, plus custom sub-roles) instead of track numbers. The mapping from abstract model track numbers to roles must be configurable per-sequence, with sensible defaults.

5. **Compound clips**: When audio and video from the same source are split across different abstract model tracks (e.g., video on V1, audio on A2), the FCPXML representation may need a compound clip to maintain the link. This is the most complex edge case.

### FCPXML Validation

Before any generated FCPXML is presented to the user, it must pass validation:

1. **DTD validation**: Validate the generated XML against Apple's published DTD for the target FCPXML version (1.11 for FCP 10.8+, 1.10 for FCP 10.7). Use `xmllint --dtdvalid` with the DTD file.

2. **Reference integrity**: Every `ref` attribute on a clip must point to a declared `<asset>` or `<effect>` in the `<resources>` section. Every `<format>` reference must resolve. No dangling references.

3. **Rational time consistency**: All time values within a sequence must use denominators compatible with the sequence's frame rate. A 29.97fps sequence must not contain time values with denominator 2400 (which implies 24fps).

4. **Resource deduplication**: The same source media file must not appear as multiple `<asset>` resources. Verify by normalizing file paths and comparing.

5. **Duration consistency**: A clip's `duration` must not exceed its source asset's duration minus its `start` offset. A transition's duration must not exceed the shorter of the two clips it connects.

6. **Automated import testing**: On CI (macOS runner), generate FCPXML from test fixtures, import into Final Cut Pro using `fcpxmld` or AppleScript automation, and verify the imported project matches expectations (clip count, duration, structure).

7. **Cross-version testing**: Test import into at least two FCP versions (current and previous major) to catch compatibility regressions.

8. **Resolve import testing**: Import the same FCPXML into DaVinci Resolve and verify basic structure (clip count, timeline duration). Resolve's FCPXML import is more permissive than FCP's but supports fewer features — document which features survive the import and which are dropped.

---

## Testing Strategy

### Unit Tests

Unit tests cover individual functions and calculations in isolation. They run fast (< 30 seconds total), require no NLE installations, and catch regressions in core logic.

**Transform calculations:**
- Fit mode: landscape source (1920x1080) into portrait canvas (1080x1920) — verify scale, position, letterbox dimensions
- Fill mode: portrait source (1080x1920) into landscape canvas (1920x1080) — verify scale, crop
- Subject reframing with bounding box: given a subject bbox from analysis, calculate transform to center subject in frame
- Position math: translate between coordinate systems (Premiere origin top-left, FCP origin center, abstract model normalized 0-1)
- Rotation: verify position adjustments when rotation is applied (rotation affects effective position)
- Edge cases: square source into non-square canvas, 4:3 into 16:9, vertical phone video into square Instagram canvas

**Rational time conversion:**
- Every common frame rate (23.976, 24, 25, 29.97, 30, 48, 50, 59.94, 60): convert frame N to float seconds, then to rational string, then back to float, then back to frame number — verify N matches
- Frame 0 at every frame rate
- Last frame before minute boundary at 29.97 drop-frame (frame 1798 = 00:00:59;28)
- First frame after minute skip at 29.97 drop-frame (frame 1800 = 00:01:00;02, skipping ;00 and ;01)
- 10-minute boundary (no skip): frame 17982 = 00:10:00;00
- 24-hour boundary: maximum timecode value
- Negative time values (should error or return zero depending on API design)
- Non-integer frame rates: verify 23.976 and 29.97 don't drift over long timelines (test at 1 hour, 4 hours, 12 hours)

**Abstract model validation:**
- Required fields: sequence without frame rate → error, clip without source path → error, clip without timeline position → error
- Type constraints: frame rate must be positive number, positions must be numeric, duration must be non-negative
- Logical constraints: clip timeline_end must be > timeline_start, trim_end must be > trim_start, trim range must not exceed source duration
- Track naming: only valid track names (V1-V99, A1-A99), reject "video1" or arbitrary strings
- Transition validation: transition must reference two adjacent clips, duration must be positive

**Decision tree logic:**
- Ambiguous instruction classification: "make it shorter" → ask for clarification vs "trim 2 seconds from the end" → act immediately
- Destructive operation detection: "delete the intro" → confirm before acting vs "add a title card" → act immediately
- Multi-step plan validation: verify the agent breaks "build a highlight reel" into the correct sub-steps (analyze → select → arrange → add transitions → add music)

**BRIEF.md parsing:**
- Extract editing instructions from `## Editing Instructions` section
- Handle missing section (no instructions, no error)
- Handle malformed markdown (graceful degradation)
- Parse bullet lists, numbered lists, and paragraph-form instructions
- Handle BRIEF.md with frontmatter (YAML header)

**Frame-to-seconds and seconds-to-frame conversion:**
- Every frame rate: frame 0 → 0.0s, frame 1 → 1/fps seconds
- Large frame numbers: frame 86400 at 24fps → 3600.0s (1 hour)
- Sub-frame seconds: 1.5 seconds at 24fps → frame 36 (rounds to nearest)
- Boundary conditions: exactly on a frame boundary vs between frames

### Integration Tests

Integration tests verify that components work together correctly. They may require NLE installations (available on CI runners) and take longer to run (minutes per test).

**Abstract model to .prproj:**
- Generate a .prproj from a test abstract model with 10 clips, 3 transitions, 5 markers, captions
- Run `prproj validate` to check internal integrity (cross-references, object IDs, version metadata)
- Open in Premiere Pro via ExtendScript automation
- Read back clip count, clip positions, transition types, marker locations
- Compare read-back values to original abstract model (within frame-accuracy tolerance)

**Abstract model to FCPXML (FCP):**
- Generate FCPXML from the same test abstract model
- Validate against Apple DTD
- Import into FCP via automation (AppleScript or `fcpxmld`)
- Export the imported project back to FCPXML
- Parse the re-exported FCPXML and compare clip count, positions, durations to original
- Verify transitions survived import (type and duration)
- Verify captions survived import (text, timing)

**Abstract model to FCPXML (Resolve):**
- Generate FCPXML from test abstract model
- Import into DaVinci Resolve via Python scripting API
- Read back timeline using `GetCurrentTimeline()` → `GetItemListInTrack()`
- Compare clip count and approximate positions (Resolve may quantize differently)
- Document any features that Resolve drops during FCPXML import (known: some caption formats, custom title effects)

**Abstract model to OTIO:**
- Generate OTIO from test abstract model
- Validate OTIO file using `opentimelineio` Python library
- Import OTIO into each NLE and verify basic structure survives

**Round-trip tests:**
- Start with a Premiere project → read via `prproj inspect` → build abstract model → write back to .prproj → `prproj validate` → open in Premiere → compare to original
- Start with an FCPXML file → parse into abstract model → write back to FCPXML → DTD validate → import into FCP → compare to original
- Verify that round-trip preserves: clip count, clip order, source references, timeline positions (within 1 frame), transitions, markers

**Analysis pipeline:**
- Submit a set of known test media files (short clips with identifiable content: a person talking, a landscape, a title card)
- Verify analysis results contain expected content descriptors
- Verify timestamps in analysis are within expected tolerance (within 2 seconds of known content boundaries)
- Verify analysis results are cached (re-submitting same files returns cached results without re-processing)

**Transcription pipeline:**
- Submit a test audio file with known speech content
- Verify transcript text matches expected content (word error rate < 10%)
- Verify speaker diarization correctly separates speakers (for multi-speaker test file)
- Verify timestamps align with known speech boundaries (within 0.5 seconds)
- Test fallback: submit a file that fails with default provider, verify automatic retry with fallback provider

### End-to-End Workflow Tests

These tests simulate complete user workflows as described in the agent's skill documentation. Each test runs the full pipeline from raw media to final deliverable.

**Selects/stringout workflow:**
1. Ingest: create workspace, symlink 10 test video clips into `source/video/`
2. Analyze: submit all clips to `media-analyze-content-batch`, wait for completion
3. Transcribe: submit all clips to `media-transcript-get-batch`, wait for completion
4. Read analysis results: verify all 10 files have analysis and transcript output
5. Identify selects: agent selects top 5 moments based on analysis (verify selection criteria)
6. Build stringout: create sequence with selected clips in order, add transitions between clips
7. Export: export sequence to .prproj, verify structure
8. **Pass criteria**: sequence contains 5 clips, all clips have valid source references, transitions exist between adjacent clips, total duration is within expected range

**Ad creation workflow:**
1. Analyze reference ads (pre-provided test assets)
2. Agent produces a creative brief based on analysis
3. Select clips from provided B-roll and talking head footage
4. Build timeline: hook → body → CTA structure
5. Add captions from transcript
6. Add text overlays (title card, CTA text)
7. Render final output
8. **Pass criteria**: sequence follows hook-body-CTA structure, captions are synchronized with speech, text overlays are readable (correct size and position), render completes without error

**Multicam sync workflow:**
1. Import multi-camera footage (A-cam and B-cam test files with shared audio)
2. Run audio correlation sync (`media-sync-corr`)
3. Verify sync offset matches known ground truth (test files have a clap at a known position)
4. Build multicam sequence with correct sync
5. **Pass criteria**: A-cam and B-cam audio waveforms align within 1 frame after sync

**Iterative editing workflow:**
1. Build initial sequence from provided clips
2. Simulate user request: "move the third clip to the beginning"
3. Agent modifies sequence
4. Verify clip order changed correctly
5. Simulate user request: "add a cross dissolve between clips 1 and 2"
6. Agent adds transition
7. Verify transition exists and has correct duration
8. Simulate user request: "make the sequence 9:16 portrait"
9. Agent updates sequence settings and clip transforms
10. Verify all clips have correct transforms for portrait framing
11. **Pass criteria**: each modification produces the expected sequence state, no unintended side effects

**Image organization workflow:**
1. Ingest: create workspace, symlink 50 test images with varied content
2. Analyze: submit all images to content analysis
3. Categorize: agent organizes images into bins by content type
4. Verify: bins contain correctly categorized images (spot-check 10 images)
5. **Pass criteria**: bins exist with meaningful names, each bin contains relevant images, no images are missing from all bins

### Cross-NLE Compatibility Tests

These tests verify that the same creative intent produces equivalent results across all three NLEs. "Equivalent" means: same clip order, same approximate timing (within 1 frame), same transitions, same text content — not pixel-identical output.

**Canonical test sequences (10 representative timelines):**

1. **Simple cut**: 5 clips on V1, hard cuts only, no effects
2. **With transitions**: 5 clips with cross dissolves between each pair
3. **Multi-track**: V1 primary, V2 overlay (picture-in-picture), A1 dialogue, A2 music
4. **Captions**: 10 clips with synchronized captions throughout
5. **Text overlays**: Title card, lower thirds, end card
6. **Speed changes**: Clips with 0.5x slow motion and 2x fast forward
7. **Transform gallery**: Landscape clips in portrait canvas with fit, fill, and custom transforms
8. **Markers**: Timeline with 20 markers at various positions
9. **Long timeline**: 100 clips representing a 30-minute sequence
10. **Multicam**: 2-angle multicam with cuts between angles

**For each canonical sequence:**
- Generate abstract model
- Export to .prproj, FCPXML, and OTIO
- Import each format into each compatible NLE
- Read back timeline structure
- Compare to expected values
- Document any format-specific limitations (e.g., OTIO doesn't support captions, Resolve drops marker colors)

**OTIO round-trip verification:**
- Write abstract model → OTIO → read back → compare
- Verify metadata preservation (custom properties, clip names)
- Document metadata that OTIO cannot represent (list in compatibility matrix)

### Per-NLE Automated Testing

**Premiere Pro automated testing:**
```
For each test .prproj:
  1. Run `prproj validate` (no NLE needed, validates XML structure)
  2. Launch Premiere Pro in headless/scripting mode
  3. Execute ExtendScript:
     - Open project
     - Count sequences, verify names
     - For each sequence: count clips per track, verify clip names
     - Verify transitions: count, type, duration
     - Verify markers: count, position, name
     - Verify captions: count, text, timing
     - Export sequence back to .prproj
  4. Close Premiere
  5. Compare exported .prproj to original (structural diff, not byte-identical)
```

**DaVinci Resolve automated testing:**
```
For each test FCPXML:
  1. Launch Resolve
  2. Execute Python script via DaVinciResolveScript:
     - Import FCPXML (ImportFCPXML or timeline import)
     - Get project, get current timeline
     - Count clips per track: GetItemListInTrack("video", 1), etc.
     - For each clip: get name, start, end, duration
     - Verify transitions (if API exposes them)
     - Export timeline back to FCPXML
  3. Close Resolve
  4. Parse exported FCPXML and compare to original
```

**Final Cut Pro automated testing:**
```
For each test FCPXML:
  1. Validate against DTD with xmllint
  2. Import into FCP via AppleScript:
     - tell application "Final Cut Pro" to open (FCPXML file)
     - Wait for import to complete
  3. Export project back to FCPXML via File > Export XML
  4. Parse exported FCPXML:
     - Count events, projects, clips
     - Verify spine structure matches expected
     - Verify connected clips (V2+) are present
     - Verify captions, markers, titles
  5. Compare exported values to original abstract model
```

### CI/CD Pipeline

**Runners:**

| Runner | OS | NLEs Available | Purpose |
|--------|-----|----------------|---------|
| macOS primary | macOS 14+ (Sonoma) | FCP, Premiere Pro, Resolve | Full test suite, App Store builds |
| macOS secondary | macOS 13 (Ventura) | FCP (previous version) | Backward compatibility |
| Windows | Windows 11 | Premiere Pro, Resolve | Cross-platform testing |

**NLE installation for CI:**
- Premiere Pro: Adobe Creative Cloud CLI install, using a CI-dedicated Adobe account with team license
- DaVinci Resolve: Free version installed from DMG/MSI (sufficient for scripting API testing; Studio features tested manually)
- Final Cut Pro: Installed via Mac App Store using CI Apple ID (requires volume license or MDM deployment for headless install)

**Test matrix:**

| Test Suite | Trigger | Duration | Runners |
|------------|---------|----------|---------|
| Unit tests | Every commit | < 1 min | All |
| Integration (no NLE) | Every commit | < 5 min | All |
| Integration (Premiere) | PR merge to main | ~15 min | macOS primary, Windows |
| Integration (FCP) | PR merge to main | ~15 min | macOS primary |
| Integration (Resolve) | PR merge to main | ~15 min | macOS primary, Windows |
| Cross-NLE compatibility | Weekly + release | ~45 min | macOS primary |
| End-to-end workflows | Release candidate | ~60 min | macOS primary |

**Pipeline stages:**
1. **Lint & Format**: Code style, type checking (mypy/pyright for Python, tsc for TypeScript, swiftlint for Swift)
2. **Unit Tests**: All unit tests across all components
3. **Build**: Build all plugin packages (UXP, Workflow Extension, Resolve installer), build backend
4. **Integration Tests (no NLE)**: Abstract model validation, file generation, API contract tests
5. **Integration Tests (NLE)**: Import/export tests with actual NLE applications (parallel across runners)
6. **Package**: Create distributable packages (.ccx, .app, .pkg/.msi)
7. **Sign & Notarize**: Code sign with Apple/Adobe certificates, notarize macOS builds
8. **Upload**: Push to staging distribution channel

---

## Distribution

### Per-Platform Distribution

| Platform | Distribution Channel | Package Format | Update Mechanism | Signing Requirement |
|----------|---------------------|----------------|-----------------|---------------------|
| Premiere Pro | Adobe Exchange Marketplace + direct download from website | `.ccx` (Creative Cloud Extension package containing UXP plugin bundle) | Adobe Exchange auto-update for marketplace installs; Sparkle for direct downloads | Adobe code signing certificate; plugin must pass Exchange review |
| DaVinci Resolve | Direct download from website | `.pkg` installer (macOS) containing Python module + companion UI; `.msi` installer (Windows) | Sparkle framework (macOS); WinSparkle (Windows); in-app update check | Apple Developer ID for macOS notarization; standard code signing for Windows |
| Final Cut Pro | Mac App Store (primary); direct download (secondary for enterprise) | `.app` bundle containing Workflow Extension + embedded backend | App Store automatic updates | Apple Developer ID + App Store distribution certificate; sandbox compliance required |

**Adobe Exchange submission requirements:**
- Plugin must pass automated validation (no disallowed APIs, correct manifest format)
- Review process: 2-4 weeks for initial submission, 1-2 weeks for updates
- Plugin listing requires screenshots, description, system requirements, privacy policy
- Must declare all external network connections (LLM API, cloud storage)

**Mac App Store submission requirements:**
- Full App Sandbox compliance (the most restrictive distribution channel)
- No arbitrary code execution (the backend server must be bundled, not downloaded)
- Network entitlement for LLM API calls
- User-selected file access (no arbitrary filesystem access — must use NSOpenPanel for media outside sandbox)
- Review process: 1-3 weeks, with particular scrutiny on AI features and external API usage

### Backend Server Distribution

The backend server (Python-based local server handling LLM orchestration, media analysis, and workspace management) ships with each plugin:

- **Bundled**: The backend is included in every plugin installer, not downloaded separately
- **Shared installation**: If a user installs both the Premiere and FCP plugins, the second installer detects the existing backend and skips reinstallation. A shared `backend/` directory (e.g., `~/Library/Application Support/Wideframe/backend/` on macOS) is used by all plugins
- **Version locking**: The backend version must exactly match the plugin version. On plugin update, the backend is updated simultaneously. Version mismatch between plugin and backend triggers an automatic backend update before the plugin connects
- **Startup lifecycle**: Plugin launch → check backend process → start if not running → connect via localhost WebSocket → handshake with version check
- **Graceful shutdown**: Backend process exits when the last connected plugin disconnects (with a 30-second grace period to handle NLE restarts)
- **Migration on update**:
  - Workspaces preserved in place (directory structure is stable across versions)
  - Analysis cache preserved (keyed by file content hash, not version)
  - API keys preserved (stored in OS keychain, independent of backend version)
  - Sequence files preserved (backward-compatible JSON format; new fields have defaults)
  - Database migrations run automatically on first launch after update

### Versioning

- **Semantic versioning**: `MAJOR.MINOR.PATCH` (e.g., 2.3.1)
- **Unified version**: Backend and all plugins share the same version number at all times. There is no "Premiere plugin v2.3.1 with backend v2.2.0" — if the Premiere plugin is v2.3.1, the backend and all other plugins are also v2.3.1
- **Major version bump**: Breaking changes in backend API, abstract model schema changes that are not backward-compatible, removal of deprecated features
- **Minor version bump**: New features (new NLE adapter, new AI generation capability, new cloud integration), non-breaking API additions
- **Patch version bump**: Bug fixes, performance improvements, NLE-specific fixes. A patch that fixes a Premiere-only bug still increments the version for all plugins (they just get a no-op update)
- **Pre-release versions**: `2.4.0-beta.1`, `2.4.0-rc.1` for testing channels
- **Build metadata**: `2.3.1+build.4527` for internal tracking (not user-visible)

### Licensing and Pricing

| Tier | Price | Included | Limits |
|------|-------|----------|--------|
| Free | $0/month | Basic editing operations, workspace management, sequence building, NLE export | 10 media analyses/month, 30 min transcription/month, no AI generation, no cloud integrations, 1 NLE plugin |
| Pro | $29/month or $249/year | All editing operations, all NLE plugins, AI generation (image, video, voiceover, music), cloud integrations (Dropbox, Google Drive, Frame.io, Backblaze), priority analysis queue | Unlimited analysis, unlimited transcription, 50 AI generations/month, all cloud integrations |
| Team | $49/user/month | Everything in Pro + shared workspaces, team workspace collaboration, admin dashboard, SSO, priority support | Unlimited everything, shared analysis cache across team |

**Authentication and license enforcement:**
- Account-based authentication (email + password, or SSO for Team tier)
- License check on backend startup and every 24 hours thereafter
- **Offline grace period**: 7 days without successful license check before features degrade to Free tier
- After grace period expiration: agent continues to function at Free tier (basic editing, no AI features), with a persistent banner indicating the license needs renewal
- API keys for third-party services (Gemini, ElevenLabs, OpenAI) are managed per-account on the server side — the user's machine never stores raw third-party API keys
- Trial: 14-day free trial of Pro tier, no credit card required, converts to Free tier at expiration

---

## Phased Delivery Roadmap

### Milestone 1: Core Extraction + Premiere Pro Plugin

**Goal**: Premiere Pro users get the full agent intelligence as a native UXP panel, with the same capabilities currently available in the standalone Wideframe app.

**Duration**: 12-16 weeks

**Work items:**

1. **Core extraction** (4 weeks)
   - Extract shared logic from caltools into standalone Python package (`wideframe-core`)
   - Modules: abstract model, workspace management, analysis orchestration, transcript processing, sequence builder, BRIEF.md management, media utilities
   - Ensure all existing caltools commands can be reimplemented as thin wrappers around `wideframe-core`
   - Write comprehensive unit tests for extracted modules (target: 90% coverage)

2. **Backend server** (3 weeks)
   - FastAPI-based local HTTP + WebSocket server
   - REST endpoints for all agent operations (workspace CRUD, sequence CRUD, media info, analysis results)
   - WebSocket endpoint for streaming chat (agent responses, progress updates, job notifications)
   - Process management: auto-start, health check, graceful shutdown
   - API key management: read/write OS keychain (macOS Keychain, Windows Credential Manager)
   - Logging: structured JSON logs to `~/Library/Logs/Wideframe/` with rotation

3. **UXP panel** (4 weeks)
   - Three-zone layout: workspace browser (left), chat (center), preview/inspector (right)
   - Chat UI: message bubbles, streaming text, file attachments, inline media previews
   - Workspace browser: tree view of workspace directories, drag-and-drop to attach files to chat
   - Sequence preview: thumbnail strip, playhead position synced with Premiere timeline
   - Settings panel: API key entry, notification preferences, license management
   - WebSocket client: connect to backend, handle reconnection, display connection status

4. **ExtendScript bridge** (3 weeks)
   - UXP ↔ ExtendScript communication via `evalScript()` for timeline operations
   - Timeline read: get clip list, positions, source paths, in/out points, track assignment
   - Timeline write: insert clips, move clips, delete clips, add transitions (where UXP API allows)
   - Sequence creation: create new sequence with settings, add tracks
   - Marker operations: add, read, delete markers
   - Fallback path: operations that ExtendScript cannot perform → generate .prproj → user imports
   - Error handling: ExtendScript errors surfaced to agent with actionable messages

5. **.prproj integration** (1 week)
   - Wire existing `prproj` commands (inspect, edit, create) into backend
   - Batch fallback: when ExtendScript can't do it, generate .prproj and prompt user to import
   - Validate generated .prproj before presenting to user

6. **Workspace system** (1 week)
   - Create workspace directories with standard structure (source/, bins/, sequences/, analysis/, renders/)
   - BRIEF.md creation and management
   - Source symlinks (not copies)
   - Workspace discovery and listing

7. **Testing and polish** (2 weeks)
   - Integration tests: UXP ↔ backend ↔ Premiere round-trips
   - User acceptance testing with beta testers
   - Performance profiling: ensure panel doesn't slow Premiere startup
   - Adobe Exchange submission preparation (screenshots, listing copy, privacy policy)

**Deliverable**: Premiere Pro UXP plugin + backend installer, submitted to Adobe Exchange beta program.

### Milestone 2: FCPXML Generator + Final Cut Pro Plugin

**Goal**: FCP users get full agent intelligence via a native Workflow Extension, with FCPXML as the interchange format for timeline operations.

**Duration**: 14-18 weeks

**Work items:**

1. **FCPXML generator** (6 weeks) — the largest single engineering effort
   - Rational time library (1 week): see specification above
   - Spine construction algorithm (2 weeks): see specification above
   - FCPXML serializer (2 weeks): abstract model → XML with correct DTD compliance
   - Validation suite (1 week): DTD validation, reference integrity, rational time consistency
   - Test fixtures: 10 canonical sequences (see Cross-NLE Compatibility Tests) with expected FCPXML output

2. **Workflow Extension** (4 weeks)
   - SwiftUI three-zone layout matching Premiere panel design language
   - Chat UI with streaming text (using Swift async/await + URLSession WebSocket)
   - Workspace browser with Finder integration
   - Sequence preview with AVPlayer-based playback
   - Backend connection management (launch backend if not running, reconnect on disconnect)

3. **FCP integration layer** (3 weeks)
   - FCPXML import flow: agent generates FCPXML → writes to workspace → user imports via File > Import > XML (FCP does not support programmatic timeline manipulation)
   - FCPXML export reading: when user exports XML from FCP, agent reads it to understand current timeline state
   - ProVideo Formats framework: read timeline metadata when available (clip list, selection)
   - Sandbox compliance: request user-selected file access for media outside sandbox container

4. **App Store preparation** (2 weeks)
   - Sandbox hardening: verify all file access uses NSOpenPanel or Security-Scoped Bookmarks
   - Entitlements: network (for backend communication and LLM API), file access (user-selected)
   - Privacy manifest: declare all data collection (analytics, API usage)
   - App Store listing: screenshots, description, keywords, privacy policy URL
   - TestFlight beta distribution for pre-submission testing

5. **Cross-validation** (1 week)
   - Run all 10 canonical test sequences through FCPXML generator
   - Import into FCP, export back, compare
   - Import into Resolve (preview of M3), note any differences
   - Fix issues found during cross-validation

**Deliverable**: FCP Workflow Extension app submitted to Mac App Store.

### Milestone 3: DaVinci Resolve Plugin

**Goal**: Resolve Studio users get full agent intelligence via a companion app with deep scripting integration.

**Duration**: 10-14 weeks

**Work items:**

1. **Python scripting bridge** (4 weeks)
   - DaVinciResolveScript connection management (find Resolve's Python module, validate Python version compatibility)
   - Timeline read: `GetCurrentTimeline()`, `GetItemListInTrack()`, clip properties (name, duration, source, in/out)
   - Timeline write: `AddClip()`, `DeleteClip()`, `SetCurrentTimecodePosition()`
   - Project management: `CreateProject()`, `OpenProject()`, `GetProjectManager()`
   - Media pool operations: `ImportMedia()`, `CreateFolder()`, `GetClipList()`
   - FCPXML fallback: for operations the scripting API can't do (transitions, color, complex edits), generate FCPXML → user imports via File > Import > Timeline > FCPXML
   - Studio vs Free detection: check `IsStudioVersion()` or attempt API call and handle failure

2. **Companion UI** (3 weeks)
   - Web-based UI (Electron or Tauri) with same three-zone design language
   - Communicates with same backend server as Premiere/FCP plugins
   - Resolve-specific features: color page integration awareness, Fusion comp detection
   - System tray/menu bar presence when running

3. **Installation and Python management** (2 weeks)
   - Installer validates Python version (3.10, 3.11, or 3.12 — Resolve's requirements)
   - If no compatible Python found: bundle Python in installer or prompt user to install
   - Set RESOLVE_SCRIPT_API and RESOLVE_SCRIPT_LIB environment variables
   - Handle macOS vs Windows path differences for Resolve's scripting module
   - Installer sets up companion app auto-launch

4. **Testing** (2 weeks)
   - Scripting API integration tests with Resolve Studio
   - FCPXML import tests (reusing M2 generator + Resolve-specific validation)
   - Python version matrix testing (3.10, 3.11, 3.12 on macOS and Windows)

**Deliverable**: Resolve companion app installer (`.pkg` for macOS, `.msi` for Windows).

### Milestone 4: Cross-NLE Features

**Goal**: Users working across multiple NLEs can share projects and workspaces seamlessly.

**Duration**: 8-12 weeks

**Work items:**
- OpenTimelineIO (OTIO) integration as universal interchange format
- Cross-NLE project migration: convert between .prproj, FCPXML, and Resolve projects via abstract model as intermediary
- Shared workspace system: same workspace directory works with any NLE plugin (sequences export to the NLE the user is currently using)
- Unified cloud storage: all cloud integrations (Dropbox, Google Drive, Frame.io, Backblaze) work identically across all plugins
- Collaborative workspaces: multiple team members share a workspace via cloud storage, with conflict resolution for simultaneous edits

### Milestone 5: Advanced Features

**Goal**: Differentiated features that extend beyond core editing assistance.

**Duration**: Ongoing (parallel with maintenance of M1-M4)

**Work items:**
- Custom LLM fine-tuning for video editing domain (training on editing decisions, improving instruction understanding)
- Template marketplace: users publish and share workflow templates (e.g., "YouTube short from long-form interview", "Product ad from B-roll folder")
- Plugin/extension API: third-party developers build specialized workflows on top of the agent platform
- Mobile companion app (iOS/iPadOS): review analysis results, approve agent-proposed edits, monitor render progress
- Multi-language agent UI: localized interface and agent responses in major languages (Spanish, French, German, Japanese, Portuguese, Korean, Chinese)
- Real-time collaboration: multiple users in the same workspace see each other's agent conversations and can co-direct the agent

---

## Risk Register

| # | Risk | Likelihood | Impact | Mitigation | Fallback |
|---|------|-----------|--------|------------|----------|
| 1 | **Premiere UXP API still lacks `insertClip` and other timeline write operations** | High | High | Build ExtendScript bridge for all write operations from day one; do not depend on UXP API for timeline manipulation. Monitor Adobe's UXP API roadmap and attend MAX developer sessions. | If ExtendScript bridge works reliably, UXP write API is nice-to-have, not required. Worst case: generate .prproj and user imports. The standalone app already works this way. |
| 2 | **Adobe deprecates ExtendScript before UXP parity is achieved** | Medium | Critical | Track Adobe's deprecation timeline (currently no firm date). Build abstraction layer so ExtendScript calls can be swapped for UXP equivalents when available. Maintain relationships with Adobe developer relations for advance notice. | If ExtendScript is removed, fall back to .prproj generation for all timeline writes. This is the same model FCP uses (FCPXML interchange) and is proven viable. Lobby Adobe for timeline write APIs — this affects their entire plugin ecosystem, not just us. |
| 3 | **Resolve scripting API requires paid Studio edition; free Resolve users are locked out** | High | Medium | Clearly communicate Studio requirement in marketing and installation flow. Detect free vs Studio at install time and show appropriate messaging. Design the companion UI to still provide value without direct scripting (analysis, transcription, FCPXML generation). | For free Resolve users: offer FCPXML-only workflow (generate FCPXML → user imports). Agent can still analyze footage, build sequences, and generate FCPXML — user just imports manually. This is a reasonable workflow, similar to the FCP model. |
| 4 | **FCP Workflow Extension API remains read-only (no programmatic timeline write)** | High | Medium | FCPXML interchange is the primary design from the start — the plugin never assumes it can write directly to the FCP timeline. Workflow Extension provides read access and UI hosting; all writes go through FCPXML import. | This is already the planned architecture, so the "risk" is more of a known constraint. If Apple adds write APIs in a future FCP release, the plugin can adopt them incrementally. The FCPXML path will always remain as a reliable fallback. |
| 5 | **FCPXML spine model translation produces incorrect timelines** | Medium | High | Extensive test suite with 10 canonical sequences covering every edge case (gaps, transitions, multi-track, connected clips, multicam). Automated round-trip testing: generate FCPXML → import into FCP → export FCPXML → compare. Invest heavily in the spine construction algorithm during M2. | If specific edge cases fail: detect them at generation time and warn the user ("This timeline uses [feature] which may not translate perfectly — please verify after import"). Offer manual correction guidance. Incrementally fix translation bugs as they're reported. |
| 6 | **Python version sensitivity causes crashes or import failures in Resolve** | Medium | Medium | Test against all Resolve-supported Python versions (3.10, 3.11, 3.12) in CI. Bundle a compatible Python runtime in the installer. Validate Python version at startup before attempting DaVinciResolveScript import. | If the bundled Python conflicts with user's system Python or Resolve's expectations: fall back to instructing the user to install a specific Python version. Provide a diagnostic tool that checks compatibility and reports issues. |
| 7 | **Apple changes FCPXML DTD between FCP versions (breaking backward compatibility)** | Low | High | Support multiple FCPXML versions (1.10, 1.11, and future). Detect installed FCP version and generate the appropriate FCPXML version. Monitor Apple developer documentation and FCP release notes for DTD changes. Include DTD files in the plugin bundle rather than downloading them. | If a new DTD introduces breaking changes: ship an urgent patch targeting the new DTD version. The abstract model is version-independent, so only the FCPXML serializer needs updating. Maintain backward compatibility with at least 2 previous FCPXML versions. |
| 8 | **LLM latency degrades interactive editing experience (agent feels slow)** | Medium | Medium | Streaming responses (show agent thinking in real-time, not just final answer). Optimistic UI updates (show proposed changes immediately, confirm when LLM finishes). Cache common patterns (e.g., "add a cross dissolve" doesn't need LLM reasoning). Use smaller/faster models for simple operations (classification, parameter extraction) and reserve large models for complex reasoning. | If latency is consistently problematic: offer an "instant mode" for common operations that bypasses LLM entirely (direct command mapping). Pre-compute likely next actions based on context. Allow users to queue multiple requests. |
| 9 | **Claude API costs make free tier financially unsustainable** | Medium | High | Set conservative free tier limits (10 analyses/month). Use smaller models (Haiku) for classification and routing; reserve Opus/Sonnet for complex editing decisions. Cache aggressively — identical prompts with identical context return cached responses. Monitor per-user costs and adjust limits dynamically. | If API costs exceed revenue at scale: reduce free tier further or eliminate it (trial-only). Explore self-hosted model options for simple operations. Negotiate volume pricing with Anthropic. Pass through cost increases as price adjustments with advance notice. |
| 10 | **Adobe Exchange review rejects Premiere plugin** | Medium | Medium | Study Exchange review guidelines thoroughly before first submission. Common rejection reasons: external network calls without disclosure, missing privacy policy, UI that doesn't follow Adobe design guidelines. Pre-validate with Adobe's automated review tool. Engage Adobe developer relations for pre-submission review. | If rejected: distribute via direct download from website while addressing review feedback. Direct download is a viable long-term channel (many professional Premiere plugins distribute this way). Resubmit to Exchange after addressing every rejection point. |
| 11 | **App Store review rejects FCP extension (concerns about backend server or AI features)** | Medium | High | App Store concerns will likely center on: (a) the bundled backend server — frame it as a local processing engine, not a "server"; (b) external API calls — declare all network usage in privacy manifest; (c) AI-generated content — comply with Apple's guidelines on AI disclosure. Bundle the backend inside the .app container. Use App Sandbox entitlements correctly. Submit a detailed explanation with the review. | If rejected: distribute via direct download with notarization (Developer ID). This bypasses App Store review but loses auto-update and discovery. Many pro video tools distribute this way (FxFactory, MotionVFX). Resubmit to App Store after addressing specific feedback. |
| 12 | **Large projects (1000+ clips, multi-hour timelines) overwhelm the adapter or cause unacceptable latency** | Medium | Medium | Design all data structures for O(n) or O(n log n) clip operations. Paginate timeline reads (don't load all 1000 clips into memory at once). Lazy-load clip analysis (only analyze clips the agent needs for the current operation). Profile with synthetic large projects during development. Set a soft limit with user warning ("This project has 1,500 clips — operations may be slower than usual"). | If performance is unacceptable for very large projects: implement a "focus mode" where the agent only works with a user-selected portion of the timeline (e.g., "just work on the first 10 minutes"). Optimize hot paths identified by profiling. Consider a background indexing process that pre-caches project structure. |
| 13 | **NLE crashes caused by plugin interaction (scripting API calls, resource contention, memory pressure)** | Low | Critical | Run all NLE write operations on the NLE's main thread (required by all three NLEs). Never hold locks while waiting for NLE API responses. Implement operation timeouts — if an NLE call doesn't return within 30 seconds, abort and report error (don't hang). Extensive automated testing under memory pressure. Ship crash reporting (opt-in) that captures the last 10 agent operations before crash. | If a specific operation consistently causes crashes: disable it and use the batch fallback (generate file → user imports). Report the crash to the NLE vendor with reproduction steps. Maintain a "known unstable operations" list per NLE version and route around them automatically. |
| 14 | **Source media on external drives or network volumes not accessible via sandbox (FCP App Store version)** | High | Medium | Use Security-Scoped Bookmarks to persist access to user-selected directories across app launches. Present clear onboarding flow: "Grant access to your media drives" with NSOpenPanel for each drive. Support iCloud Drive, Dropbox, and Google Drive paths natively (these are within the user's home directory). | If sandbox restrictions prevent access to certain volume types (e.g., SMB network shares): document the limitation. For enterprise users on network storage, offer the direct-download version (Developer ID distribution) which has no sandbox restrictions. |
| 15 | **User's internet connection is unreliable (LLM API calls fail, cloud integrations drop)** | Medium | Medium | Implement retry with exponential backoff for all API calls. Queue operations when offline and replay when connection returns. Cache LLM responses aggressively — repeated similar requests don't need new API calls. All local operations (workspace management, sequence building, .prproj generation, FCPXML generation) work fully offline. Show clear connection status indicator in UI. | If extended offline: agent operates in "offline mode" — can still build sequences, organize bins, manage workspaces, generate NLE projects. Only AI-dependent features (analysis, transcription, generation, chat reasoning) require connectivity. Users on Pro/Team tier get 7-day offline grace period for license checks. |
| 16 | **Competing products (Descript, Runway, CapCut) add similar AI-assisted editing features** | Medium | Medium | Differentiate on: (a) deep NLE integration (competitors are standalone apps, not NLE plugins); (b) professional workflow support (multicam, color, audio mixing — not just cut-and-caption); (c) user-owned data (local processing, no cloud lock-in); (d) editorial intelligence (understanding of narrative structure, pacing, platform requirements, not just transcription). Maintain fast iteration speed to ship features competitors announce but haven't built. | If a competitor achieves feature parity with better distribution: focus on the professional segment where workflow integration matters most. NLE plugin architecture is a structural moat — competitors would need to build three separate NLE integrations. Consider partnerships or white-label licensing to NLE vendors. |
| 17 | **NLE vendor (Adobe, Apple, or BMD) releases their own built-in AI editing assistant** | Low | Critical | Vendor AI assistants will likely be general-purpose and shallow (basic transcription, simple edits). Differentiate on depth: complex workflows (multicam, stringouts, ad creation), cross-NLE support, customizable agent behavior (BRIEF.md, editing instructions), and professional features (cloud integrations, collaboration). Be the "power tool" vs vendor's "basic tool." | If a vendor's AI assistant is genuinely competitive: pivot to complementary positioning ("works alongside [Vendor] AI to handle complex workflows"). Focus on cross-NLE as the primary differentiator — no vendor will support competing NLEs. Consider deeper integration with the vendor's AI (extend it rather than replace it). Worst case: the vendor's AI validates the market, and professional users still want more capable tools. |
| 18 | **OTIO format doesn't preserve enough metadata for lossless round-trips** | High | Low | OTIO is positioned as a "best effort" interchange, not a lossless format. Document exactly which metadata survives OTIO round-trips and which is lost. Use OTIO only for cross-NLE migration (where some loss is expected), never as the primary storage format. The abstract model remains the source of truth; OTIO is a lossy export target. | If OTIO metadata loss is unacceptable for specific workflows: skip OTIO and use direct abstract-model-to-NLE translation (which is lossless by design). Contribute upstream to OTIO to add missing metadata schemas. For the most common loss (custom effects, NLE-specific properties), provide a sidecar JSON that travels with the OTIO file to preserve what OTIO can't. |

---

## What Stays the Same vs What Changes

### Stays the Same (from Existing Agent Architecture)

The following elements transfer directly from the standalone Wideframe agent to the NLE plugin architecture with no architectural changes:

**Core intelligence and behavior:**
- Agent personality, communication style, and interaction patterns — the agent is still "Agent," an expert assistant video editor
- Decision tree: act immediately on non-destructive operations, confirm before destructive ones
- BRIEF.md system: create at workspace init, update as goals evolve, consult before substantive work
- Editing instruction extraction and application from BRIEF.md `## Editing Instructions` section
- "Try before refusing" philosophy — attempt tasks if tools can plausibly help

**Workspace system:**
- Directory structure: `source/`, `bins/`, `sequences/`, `analysis/`, `renders/`
- Symlink-over-copy policy for source media
- Source organization by provenance, bins by editorial purpose
- Workspace naming, description, and identity conventions

**Media analysis pipeline:**
- Content analysis via `media-analyze-content-batch` (Gemini-powered visual understanding)
- Transcription via `media-transcript-get-batch` (AssemblyAI default, Gemini fallback)
- Audio analysis: peaks, envelope, LUFS, sync correlation
- Visual analysis: luma, RGB, frame tracking
- Analysis result caching (keyed by file content hash)
- Parallel batch submission with concurrency limits (2 analysis + 2 transcription)
- Custom prompt re-analysis for focused investigation
- Timestamp precision awareness (analysis timestamps are approximate, verify with frame tracking before cutting)

**Sequence data model:**
- Abstract sequence representation (tracks, clips, transitions, markers, captions, text overlays)
- All sequence builder operations (add/remove/update clips, transitions, markers, captions)
- Sequence-level settings (resolution, frame rate, name)
- Clip properties (source path, trim range, transform, opacity, volume, speed)

**AI generation capabilities:**
- Image generation (Nano Banana 2, OpenAI gpt-image-2)
- Video generation (Google Veo 3.1, Sora 2)
- Voiceover generation (ElevenLabs TTS)
- Music generation (ElevenLabs Music)
- Video dubbing and localization (HeyGen)

**Cloud integrations:**
- Google Drive (auth, list, download, upload)
- Dropbox (auth, list, search, download, upload)
- Frame.io (auth, projects, download, upload)
- Backblaze B2 (buckets, upload, download)
- iCloud/Dropbox/Google Drive cloud eviction and download
- Audit trail for all cloud operations

**Editing workflows:**
- Selects workflow (analyze → identify best moments → create subclips)
- Ad creation guidelines (hook-body-CTA structure)
- Multi-camera sync (audio correlation, A-cam/B-cam pairing)
- Video editing guidelines (transforms, framing, positioning, timeline management)
- Proxy creation and proxy-aware workflows

**File format generators:**
- `.prproj` generator (Premiere Pro projects — battle-tested)
- Sequence render engine (multi-track compositing, audio mixing)
- Frame rendering for visual inspection

**Session management:**
- Session history (list, search, read past sessions)
- Context recovery from broken sessions
- Progress preservation across app restarts (analysis/transcription cache survives)

**Safety rules:**
- Never delete/modify files outside workspace directory
- Never expose tool/API names to users
- Edit existing sequences rather than creating new ones (unless explicitly asked)
- Verify file paths before destructive operations

### Changes

The following elements change when moving from standalone app to NLE plugin architecture:

**Architecture:**
- **Standalone process → client-server**: The monolithic caltools binary becomes a backend server + multiple NLE-specific frontend clients. Communication shifts from in-process function calls to REST + WebSocket API.
- **Single UI → multiple UIs**: One SwiftUI desktop app becomes three distinct UIs (UXP/JavaScript for Premiere, SwiftUI for FCP, web-based for Resolve), all implementing the same three-zone layout design language.
- **Direct file operations → NLE-mediated operations**: Instead of always generating files and telling the user where to find them, the plugin can often manipulate the NLE timeline directly (Premiere via ExtendScript, Resolve via Python scripting). File-based interchange (`.prproj`, FCPXML) becomes the fallback rather than the primary path.

**Timeline interaction model:**
- **Generate-and-import → live manipulation**: In standalone mode, the agent builds a sequence and exports a `.prproj` for the user to import. In plugin mode, the agent can read the current NLE timeline state and modify it directly (where APIs allow). This enables iterative editing without repeated import cycles.
- **Agent-only sequences → bidirectional sync**: The agent must understand changes the user makes manually in the NLE (by re-reading the timeline state), not just changes the agent made. The NLE is the source of truth for timeline state; the abstract model is a working copy.
- **Sequence files → NLE project integration**: Sequences no longer need to be standalone `.wfseq.json` files. The agent reads from and writes to the NLE's native project. The abstract model exists in-memory as a translation layer, not necessarily as a persisted file.

**User interaction:**
- **Chat-only → chat + NLE context**: The agent sees what the user is doing in the NLE (current timeline, selected clips, playhead position) and can use this context to understand requests better. "Trim this clip" in standalone mode is ambiguous; in plugin mode, the agent knows which clip is selected.
- **File attachment → NLE media pool**: Users no longer need to drag-and-drop files to share them with the agent. The agent can access the NLE's media pool directly (Premiere, Resolve) or via export (FCP).
- **Workspace as primary artifact → NLE project as primary artifact**: The user's mental model shifts from "my workspace has sequences" to "my Premiere project has sequences, and the agent helps me edit them." Workspaces still exist for agent-side organization (analysis cache, bins, briefs) but are secondary to the NLE project.

**Distribution and updates:**
- **Single download → per-NLE distribution**: Instead of one app, there are three (or four, including the companion for Resolve) distribution channels with different review processes, signing requirements, and update mechanisms.
- **Instant updates → gated updates**: Adobe Exchange and App Store have review periods (1-4 weeks). Urgent bug fixes may be delayed. Direct download remains as a fast-track channel.
- **No sandbox → sandboxed (FCP)**: The FCP App Store version must comply with macOS App Sandbox, restricting file system access, requiring user permission for external drives, and prohibiting arbitrary subprocess execution.

**NLE-specific adaptations:**
- **One export format → three export paths**: The agent must maintain three parallel export paths: `.prproj` (Premiere), FCPXML (FCP and Resolve), and OTIO (universal). Each has different capabilities and limitations.
- **Uniform capabilities → NLE-dependent capabilities**: Some operations work differently or have limitations in specific NLEs. The agent must know which NLE it's running inside and adjust its behavior accordingly (e.g., "I can add markers directly in Premiere, but in FCP I'll need to generate an FCPXML for you to import").
- **No NLE dependency → NLE version sensitivity**: Plugin functionality depends on NLE version. Premiere 2024 UXP APIs differ from 2025. Resolve 18 scripting differs from 19. FCP 10.7 FCPXML support differs from 10.8. The agent must detect and adapt.

---

---

## Error Recovery, Crash Handling, and Disaster Recovery

The system is designed so that no single crash — whether in the plugin, the NLE, or the backend — causes data loss. Every component assumes the others can fail at any time and structures its persistence model accordingly. Conversation history is auto-saved after every message. Workspace state is filesystem-persistent. Analysis and transcription results are cached on disk. The user's source media is never modified. Recovery is automatic wherever possible and guided wherever it is not.

### Plugin Crash Recovery

Each NLE plugin (UXP panel in Premiere, Python bridge in Resolve, Workflow Extension in FCP) runs inside the NLE's process space. If the plugin crashes, the NLE itself typically survives — the panel simply disappears or shows an error state.

**State preservation during plugin crash:**
- Conversation history is stored on the backend, not in the plugin. The plugin is a thin rendering layer — it holds no authoritative state. When the plugin restarts, it reconnects to the backend and retrieves the full conversation history for the active session via `GET /chat/history`. The user sees their entire conversation intact.
- Workspace state is filesystem-persistent. Workspaces are directories on disk with a well-defined structure (`source/`, `bins/`, `sequences/`, `analysis/`, `renders/`). A plugin crash cannot corrupt this state because the plugin never writes to workspace directories directly — all writes go through the backend.
- Sequence JSON files are written atomically (write to temp file, then rename). A crash during a write leaves the previous version intact. There is no intermediate state where the file is half-written.

**Auto-restart behavior:**
- **Premiere Pro (UXP)**: If the UXP panel crashes, the user reopens it from Window > Extensions > Agent. The panel initializes, detects the backend is already running on the expected port, reconnects via WebSocket, and loads the current session. No data is lost. If the panel repeatedly crashes (3 times in 60 seconds), it shows a diagnostic message suggesting the user restart Premiere.
- **DaVinci Resolve (Python bridge)**: If the Python bridge process crashes, the companion app detects the lost connection (WebSocket close event) and automatically relaunches the bridge within 2 seconds. The bridge re-registers with Resolve's scripting console and reconnects to the backend. The connection indicator in the companion app flashes yellow during reconnection and returns to green when the bridge is re-established.
- **Final Cut Pro (Workflow Extension)**: If the Workflow Extension crashes, macOS may automatically relaunch it (App Extensions have system-level lifecycle management). If not, the user reopens it from Window > Extensions. The extension reconnects to the backend on relaunch. Security-scoped bookmarks persist across crashes — the user does not need to re-select directories.

**In-flight operation handling:**

If the agent was mid-operation when the plugin crashed (e.g., adding clips to a timeline via ExtendScript, importing media into Resolve, or generating an FCPXML for FCP), the backend detects the lost WebSocket connection and marks the operation as "interrupted." On plugin reconnect:

1. The backend reports the interrupted operation to the plugin: "I was adding 15 clips to your timeline when the connection dropped. 9 of 15 clips were added."
2. The agent inspects the current NLE state (reads the timeline via the NLE adapter) and compares it to the intended final state.
3. If the operation was partially completed, the agent offers two options:
   - **Complete**: Add the remaining 6 clips to reach the intended state.
   - **Rollback**: Remove the 9 clips that were added, restoring the timeline to its pre-operation state.
4. If the operation had not started yet (the backend was still preparing the request), the agent simply offers to retry.
5. For file-generation operations (`.prproj` export, FCPXML generation, render), the backend checks whether the output file was fully written. If the file exists and passes validation (`prproj validate` or FCPXML DTD check), the operation is marked as completed. If the file is truncated or missing, the agent regenerates it.

### NLE Crash Recovery

If the NLE itself crashes (Premiere, Resolve, or FCP terminates unexpectedly), the plugin goes down with it. The backend, however, runs as a separate process and survives the NLE crash entirely.

**Backend survival:**
- The backend is launched as an independent process (or LaunchAgent). It does not run inside the NLE's process space. When the NLE crashes, the backend continues running, processing any active jobs, and maintaining all state.
- The backend detects the lost plugin connection via WebSocket close event and logs it: `"Plugin disconnected unexpectedly (NLE crash suspected). Session preserved."` The backend does not shut down — the idle timeout only triggers when all plugins have been disconnected for the configured duration (default: 5 minutes).

**On NLE restart:**
1. User relaunches Premiere/Resolve/FCP.
2. User opens the plugin panel (Premiere/FCP) or the companion app reconnects (Resolve).
3. Plugin detects the backend is already running and connects via WebSocket.
4. Full conversation history is loaded from the backend — the user sees everything from their previous session.
5. Any jobs that were in progress (analysis, transcription, generation) during the NLE crash are either completed or still running. The backend reports their current status: "Your analysis of 12 clips completed while Premiere was restarting. Results are ready."
6. The plugin reads the NLE's current timeline state and compares it to the last known state stored in the backend. If there is a discrepancy (e.g., Premiere's crash recovery restored an auto-save from 2 minutes before the crash), the agent reports it: "I notice your timeline has 18 clips, but the last state I recorded had 22. Premiere may have reverted to an earlier auto-save. Want me to re-apply the changes?"

**NLE-specific crash recovery details:**

- **Premiere Pro**: Premiere has its own crash recovery mechanism that restores the last auto-saved project. The plugin does not interfere with this. After Premiere recovers, the plugin reads the recovered project state and reconciles it with the backend's records.
- **DaVinci Resolve**: Resolve uses a database-backed project system. Projects are generally not lost in a crash because database writes are committed continuously. The companion app shows a "Reconnecting..." state and automatically re-establishes the Python bridge when Resolve is available.
- **Final Cut Pro**: FCP uses Core Data with automatic saving and crash recovery. The library is rarely corrupted by a crash. The Workflow Extension reconnects and reads the current library state.

### Backend Crash Recovery

The backend server is the most critical component — it holds session state, manages jobs, and coordinates all plugin communication. Its crash recovery is the most thorough.

**Stale PID detection:**
- On startup, the backend writes its PID to `~/.wideframe/backend.pid`.
- When a plugin starts and needs to connect to the backend, it first reads `backend.pid`. If the PID exists but the process is not running (checked via `kill(pid, 0)` or `ps`), the PID file is stale. The plugin deletes the stale PID file and launches a new backend instance.
- If the PID exists and the process is running, the plugin connects to it normally.
- If no PID file exists, the plugin launches a new backend instance.

**Automatic relaunch:**
- Each NLE plugin includes backend-launch logic. If the plugin detects the backend is not running (connection refused on the expected port), it automatically launches the backend binary.
- The LaunchAgent configuration (macOS `.plist` in `~/Library/LaunchAgents/`) can optionally be installed during setup to keep the backend alive with `KeepAlive: true`. This means macOS will automatically relaunch the backend if it crashes, without requiring a plugin to trigger the relaunch.

**State recovery after backend crash:**

| State Component | Storage | Recovery |
|----------------|---------|----------|
| Workspace structure | Filesystem (`~/Documents/Wideframe/`) | Survives crash entirely — it is just directories and files |
| Sequence JSON files | Filesystem (`sequences/*.wfseq.json`) | Survives crash — atomic writes mean no partial files |
| Analysis results | Filesystem (`analysis/`) | Survives crash — each result is a complete file |
| Transcription results | Filesystem (cached per-file) | Survives crash — each result is a complete file |
| Conversation history | JSON files in `~/.wideframe/sessions/` | Recovered on backend restart — each message is appended individually |
| Active jobs | Job queue in memory + checkpoint files on disk | Jobs that were running are marked as "interrupted" — checkpoint files record which files were processed |
| API keys | macOS Keychain | Unaffected by backend crash — Keychain is a system service |
| Cloud OAuth tokens | macOS Keychain | Unaffected by backend crash |

**Analysis cache integrity:**
- Analysis results are written using write-through semantics: the result is written to a temporary file first (`analysis/.tmp.{uuid}.json`), then renamed to the final filename (`analysis/media_analyze_content/clip-{hash}.md`). If the backend crashes mid-write, the temp file is orphaned. On next startup, the backend scans for `analysis/.tmp.*` files, deletes them, and re-queues the corresponding media files for analysis.
- Transcription cache follows the same pattern. Partially written transcript JSON files are detected by attempting to parse them. If parsing fails (truncated JSON), the cached result is deleted and the file is re-queued for transcription.

**Session history recovery:**
- Session data is stored in `~/.wideframe/sessions/{session-id}.jsonl` — one JSON object per line (message).
- Each message is appended to the file individually using `O_APPEND` mode, which is atomic on macOS for writes under the filesystem block size (typically 4KB — well above the size of a single message metadata record).
- On backend restart, the session manager reads all `.jsonl` files in the sessions directory and reconstructs the session index. The most recent session is loaded by default when the plugin connects.

**Job recovery:**
- Jobs that were actively running when the backend crashed cannot be resumed (the subprocess or API call is lost). These jobs are marked as "interrupted" in the job log (`~/.wideframe/jobs/{job-id}.json`).
- When the plugin reconnects after a backend crash, the agent reviews the interrupted jobs and prompts the user: "A transcription job for 8 files was interrupted by a restart. 5 of 8 files were already processed and cached. Want me to retry the remaining 3?"
- The retry automatically skips already-cached results (analysis and transcription tools check for cached results before processing).

### Corrupted Workspace Recovery

Workspace corruption can occur from disk errors, interrupted file copies, manual filesystem manipulation by the user, or (theoretically) bugs in the backend. The workspace validation system detects and, where possible, repairs corruption automatically.

**Workspace structure validation:**
- When a workspace is opened (via `ui-open-workspace` or navigated to in the sidebar), the backend validates the directory structure against the expected schema.
- Missing directories are recreated silently: if `source/`, `bins/`, `sequences/`, `analysis/`, or `renders/` are missing, they are created. This is logged as a WARN event: `"Recreated missing directory: analysis/"`.
- Extra directories are ignored — users may add their own directories to workspaces, and the system does not interfere with them.

**Corrupted sequence JSON repair:**
- Sequence files (`*.wfseq.json`) are validated on load by attempting a full JSON parse followed by schema validation.
- **Recoverable corruption**: Trailing commas, UTF-8 BOM, trailing whitespace, and truncated files (where the truncation point is after a complete clip entry) are repaired automatically. The repair is performed on a copy; the original corrupted file is renamed to `{filename}.corrupt.bak` for forensic analysis.
- **Unrecoverable corruption**: If the JSON is fundamentally unparseable (binary data injected, encoding mismatch, file replaced with something else entirely), the system checks for backup copies. Sequence files are backed up before every modification (previous version saved as `{filename}.bak`). If a `.bak` file exists and is valid, the agent reports: "Your sequence file appears corrupted, but I found a backup from [timestamp]. Want me to restore it?" If no backup exists, the agent reports the error with the file path and suggests checking for Time Machine or cloud backup copies.

**Missing BRIEF.md recovery:**
- If `BRIEF.md` is missing from a workspace that previously had one, the agent detects this on workspace open.
- If conversation history for the workspace exists in the session records, the agent can regenerate a BRIEF.md by extracting the workspace purpose, editing instructions, and user-stated goals from the conversation. The regenerated BRIEF.md includes a header: "Note: This BRIEF.md was regenerated from conversation history. Some details may be incomplete."
- If no conversation history is available, the agent creates a minimal BRIEF.md with the workspace name and a placeholder description, and asks the user to fill in the details.

**Missing analysis files:**
- If analysis files referenced by sequences or workspace state are missing, the agent detects this when the workspace is opened or when an operation requires the analysis data.
- The agent reports: "Analysis results for 3 clips are missing from this workspace. Want me to re-analyze them?" Re-analysis is automatic if the source media files are still accessible (symlinks resolve). If source media has been moved or deleted, the agent reports which files are affected.

**Symlink validation:**
- On workspace open, the backend validates all symlinks in `source/` and `bins/` directories.
- For each broken symlink (target no longer exists), the backend records the original target path and reports: "Found 2 broken links in your workspace — the original files appear to have been moved or deleted."
- The report includes: symlink path, original target path, and suggestions (re-link to new location if the file was moved, or remove the broken link if the file was deleted).
- Symlink validation is non-blocking — the workspace opens normally even with broken links. Operations that reference broken-link media will fail individually with a clear error message.

### Graceful Shutdown

The backend performs an orderly shutdown sequence when it receives a termination signal or when all plugins have been disconnected for the idle timeout duration.

**Shutdown sequence (SIGTERM or idle timeout):**

1. **Stop accepting new requests**: The HTTP server stops accepting new connections. Existing connections are allowed to complete their current request/response cycle.
2. **Notify connected plugins**: Send a WebSocket message `{"type": "shutdown", "reason": "idle_timeout" | "signal"}` to all connected plugins. Plugins display a brief notification: "Agent backend is shutting down."
3. **Close WebSocket connections**: After notification, close all WebSocket connections with close code 1001 (Going Away).
4. **Wait for in-flight operations**: Wait up to 10 seconds for any in-flight HTTP requests to complete. Requests that do not complete within 10 seconds are cancelled and logged.
5. **Persist session state**: Write any unsaved session data to disk. This is typically a no-op because session data is saved after every message, but this step catches any edge cases.
6. **Stop job queue**: Cancel any running jobs gracefully (send SIGTERM to subprocesses, cancel pending API requests). Jobs are marked as "interrupted" in their checkpoint files so they can be resumed on next startup.
7. **Clean up temp files**: Delete any orphaned temporary files in workspace `analysis/.tmp.*` directories and the system temp directory.
8. **Remove PID file**: Delete `~/.wideframe/backend.pid`.
9. **Exit**: Process exits with code 0.

**Signal handling:**
- `SIGTERM`: Triggers the full graceful shutdown sequence described above. This is the signal sent by macOS `launchctl stop` and by the plugin's shutdown request.
- `SIGINT`: Same as SIGTERM (allows Ctrl+C during development to trigger a clean shutdown).
- `SIGKILL`: No cleanup is possible (the OS terminates the process immediately). However, all persistent state is filesystem-based, so nothing is lost. The next startup will detect the stale PID file and clean up any orphaned temp files.
- `SIGHUP`: Reload configuration (re-read API keys from Keychain, re-scan workspace directories). Does not restart the server.

### Watchdog Process

The backend includes a watchdog thread that runs alongside the main server and monitors system health. The watchdog is not a separate process — it is a lightweight daemon thread within the backend process that wakes up every 30 seconds to check system metrics.

**Memory monitoring:**
- The watchdog reads the backend's resident memory size (RSS) from `mach_task_self()` on macOS.
- At 2GB RSS: log a WARN event and trigger a garbage collection cycle. Analysis results and transcription caches held in memory are flushed to disk. Only references to disk files are kept in memory.
- At 3GB RSS: log an ERROR event. The agent informs the user: "I'm using more memory than expected. Consider restarting the agent if you notice slowdowns." New analysis and transcription jobs are throttled (max 1 concurrent instead of 2).
- At 4GB RSS: log a FATAL event. The backend initiates a graceful shutdown and restart cycle — save state, exit, and relaunch. The user sees: "Agent restarted due to high memory usage. Your work is preserved."

**CPU monitoring:**
- The watchdog tracks CPU usage as a rolling 60-second average.
- Sustained >80% CPU for 5 minutes: log a WARN event. Check if any subprocesses (ffmpeg, analysis API waits) are stuck in a loop. If a subprocess has been running longer than its expected maximum duration (e.g., ffmpeg render exceeding 10x the sequence duration), send SIGTERM to the subprocess and mark the job as failed.
- This typically indicates a stuck ffmpeg process (e.g., encoding a corrupted source file that causes an infinite loop in a decoder).

**Disk space monitoring:**
- The watchdog checks available disk space on the volume containing `~/Documents/Wideframe/`.
- At 5GB free: log a WARN event. The agent informs the user: "Your disk is getting full (5GB remaining). Consider cleaning up old renders or moving files to external storage."
- At 2GB free: log a WARN event. New render operations are blocked with a clear message: "Not enough disk space to render (2GB remaining). Free up space and try again." Analysis and transcription jobs (which produce small output files) are still allowed.
- At 1GB free: log an ERROR event. All disk-intensive operations are blocked (renders, exports, downloads, AI generation). The agent suggests: "Critically low disk space. I can help identify large files in your workspaces that could be cleaned up."

**Stale job detection:**
- Jobs are expected to make progress within a reasonable timeframe. Each job type has a progress timeout:
  - Media analysis: 10 minutes per file (analysis of a single file should not exceed this)
  - Transcription: 15 minutes per file
  - AI generation (video/image/audio): 30 minutes per job
  - Render: 10x the sequence duration (a 5-minute sequence should render in under 50 minutes)
- If a job exceeds its progress timeout with no status updates, the watchdog marks it as stale, sends SIGTERM to any associated subprocesses, and marks the job as failed with reason "timeout."
- The agent reports stale job cleanup to the user: "A transcription job for clip_045.mp4 appears to have stalled. I've cancelled it. Want me to retry?"

**Watchdog logging:**
- All watchdog interventions are logged to `~/.wideframe/logs/watchdog.log` in the same structured JSON format as other logs.
- Each entry includes: timestamp, metric that triggered the intervention, measured value, threshold, action taken.
- The watchdog log is included in the "Export Debug Bundle" (see Logging section) and is useful for diagnosing chronic resource issues.

---

## Logging, Debugging, and Observability

The logging system is designed for a product that runs entirely on the user's machine with no telemetry. All diagnostics are local. The logging architecture prioritizes structured data (machine-parseable JSON), reasonable disk usage (capped rotation), and privacy (no media content or API keys in logs).

### Log Architecture

All components log to `~/.wideframe/logs/`. This directory is created on first backend startup and is never written to by the NLE plugins directly — all log writes go through the backend.

**Log format:** Structured JSON logging, one JSON object per line (JSONL format). Every log entry is a self-contained JSON object that can be parsed independently. This enables `jq`-based filtering and analysis without loading entire log files into memory.

**Log levels:** Five standard levels, ordered by severity:

| Level | Usage | Example |
|-------|-------|---------|
| `DEBUG` | Detailed diagnostic information for development | `"Calculated transform: scale=0.5625, position_x=0, position_y=0"` |
| `INFO` | Normal operational events | `"Added 5 clips to V1 via ExtendScript"` |
| `WARN` | Unexpected but recoverable situations | `"Symlink target not found: /Volumes/External/clip_01.mp4"` |
| `ERROR` | Failures that prevent an operation from completing | `"Failed to parse sequence JSON: unexpected token at position 4521"` |
| `FATAL` | Failures that require the backend to restart | `"Out of memory: RSS exceeded 4GB threshold"` |

**Default log level:** `INFO` in production builds. `DEBUG` in development builds (controlled by `--debug` flag or `WIDEFRAME_LOG_LEVEL` environment variable).

**Log rotation:** Each log file is rotated at 10MB. The system keeps 5 rotated copies per log file (e.g., `backend.jsonl`, `backend.1.jsonl`, `backend.2.jsonl`, ... `backend.4.jsonl`). When a new rotation occurs, the oldest file is deleted. Total maximum disk usage for logs: approximately 300MB (6 log files x 5 rotations x 10MB).

**Separate log files:**

| File | Contents |
|------|----------|
| `backend.jsonl` | Core backend server operations: startup, shutdown, HTTP request handling, configuration changes, workspace operations |
| `fallback_chain.jsonl` | Tier selection decisions — which integration path was chosen for each operation, why, and how long it took. Critical for diagnosing "why did the agent use .prproj instead of ExtendScript?" questions |
| `nle_bridge.jsonl` | All NLE API calls and their responses. For Premiere: ExtendScript executions and results. For Resolve: Python scripting API calls. For FCP: FCPXML operations. Includes timing data for each call |
| `jobs.jsonl` | Async job lifecycle: creation, progress updates, completion, failure, cancellation, retry. Includes job type, input files, output files, duration |
| `websocket.jsonl` | WebSocket connection events: connect, disconnect, reconnect, message counts. Does NOT log message content (that would include conversation text) — only metadata |
| `errors.jsonl` | Aggregated log of all ERROR and FATAL level messages from all other log files. A single file to check when something went wrong |
| `watchdog.jsonl` | Watchdog thread observations and interventions (see Watchdog section above) |

### Structured Log Format

Every log entry follows this schema:

```json
{
  "ts": "2026-01-15T14:30:00.123Z",
  "level": "INFO",
  "component": "premiere_adapter",
  "operation": "add_clips",
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "session_id": "s_abc123",
  "message": "Added 5 clips to V1 via ExtendScript",
  "duration_ms": 342,
  "metadata": {
    "clip_count": 5,
    "track": "V1",
    "tier": "fallback",
    "sequence_name": "Rough Cut v2"
  }
}
```

**Field semantics:**
- `ts`: ISO 8601 timestamp with millisecond precision, always UTC.
- `level`: Log level (DEBUG, INFO, WARN, ERROR, FATAL).
- `component`: The module that produced the log entry (e.g., `premiere_adapter`, `job_manager`, `analysis_pipeline`, `fcpxml_generator`, `workspace_manager`).
- `operation`: The specific operation being performed (e.g., `add_clips`, `parse_sequence`, `analyze_content`, `export_prproj`).
- `request_id`: UUID correlating all log entries for a single user-initiated request across components. A single "add 10 clips to timeline" request generates entries in `backend.jsonl`, `fallback_chain.jsonl`, and `nle_bridge.jsonl` — all sharing the same `request_id`.
- `session_id`: The chat session ID, allowing log entries to be correlated with specific conversations.
- `message`: Human-readable description of what happened.
- `duration_ms`: How long the operation took (present on completion entries, absent on start entries).
- `metadata`: Arbitrary key-value pairs with operation-specific context. Never contains API keys, media file contents, or user conversation text.

**Privacy constraints for logging:**
- API keys are NEVER logged, even at DEBUG level. If a key needs to be referenced in a log, only the last 4 characters are shown: `"api_key": "...7x9z"`.
- User conversation text is NEVER logged. Chat messages are stored in session files, not logs.
- Media file paths ARE logged (they are necessary for debugging). File contents are never logged.
- Source file names may appear in logs — this is acceptable because logs are local-only and never transmitted.

### Debugging User Issues

Since the system runs entirely on the user's machine with no telemetry, debugging relies on the user sharing local diagnostic information when they encounter issues.

**"Export Debug Bundle" button:**

Located in Settings > Support > Export Debug Bundle. Creates a ZIP file containing:

1. **Logs (last 24 hours)**: All log files, filtered to entries from the past 24 hours. API keys are redacted (replaced with `[REDACTED]`). File paths are preserved (necessary for debugging).
2. **System information**: A `system_info.json` file containing:
   - macOS version (e.g., "15.2")
   - NLE name and version (e.g., "Adobe Premiere Pro 26.1")
   - Plugin version (e.g., "1.2.0")
   - Backend version
   - Python version (if Resolve bridge is installed)
   - Available disk space
   - Total and available RAM
   - CPU model and core count
   - Display resolution(s)
3. **Workspace structure**: A directory tree listing (`find` output) for each workspace, showing directory names and file names but NOT file contents. Media files are listed by name, size, and type — not by content.
4. **Recent session metadata**: Conversation metadata (timestamps, message counts, session duration) WITHOUT conversation text. Conversation text is opt-in — the user must check "Include conversation history" before exporting, and even then only the last session is included.
5. **Crash reports**: Any crash reports from the backend (stack traces) generated in the last 7 days.

The ZIP file is saved to the user's Desktop with a timestamped name: `wideframe-debug-2026-01-15-1430.zip`. The user sends this to `support@wideframe.com`.

**In-app error reporting:**

When the agent encounters an error it cannot recover from, it displays an error message in the chat with a "Report This Issue" button. Clicking this button:
1. Captures the current error context (stack trace, recent log entries, operation that failed).
2. Opens the user's default email client with a pre-filled email to `founders@wideframe.com` containing the error context and system info.
3. The user can review the email contents before sending.

### Developer Debugging

For development and testing, the backend supports enhanced debugging modes.

**Debug mode (`--debug` flag):**
- Enables DEBUG level logging across all components.
- Enables auto-reload: the backend watches its source files for changes and restarts automatically when code is modified (using `watchdog` or `inotify`).
- Starts a web-based log viewer at `http://localhost:9428/debug` that provides:
  - Live-streaming log viewer with per-component and per-level filtering
  - Request trace viewer: enter a `request_id` and see all log entries across all components for that request, in chronological order
  - Job inspector: view all active, completed, and failed jobs with their full lifecycle
  - WebSocket inspector: see active connections, message counts, and latency
  - Memory and CPU graphs (rolling 1-hour window)

**Plugin developer mode:**
- Enabled via a hidden setting in the plugin preferences (or by holding Option while opening the panel).
- Adds an overlay to the plugin UI showing:
  - API response timing for every backend request (e.g., "POST /chat: 1,234ms")
  - WebSocket message inspector (shows sent/received messages with timestamps)
  - NLE API call timing (ExtendScript execution time, Python bridge call time)
  - Fallback chain decisions: which tier was selected and why, displayed as a badge on each operation result
- Extended error messages: instead of user-friendly error text, shows the full error object including stack trace, request/response payloads, and metadata.

### Observability Metrics (Local Only)

The backend exposes a Prometheus-compatible metrics endpoint at `GET /metrics` on the backend's localhost port. These metrics are for local consumption only — they are not sent to any external service.

**Available metrics:**

| Metric | Type | Description |
|--------|------|-------------|
| `wideframe_http_request_duration_seconds` | Histogram | Request latency by endpoint and method (p50, p95, p99) |
| `wideframe_http_requests_total` | Counter | Total request count by endpoint, method, and status code |
| `wideframe_websocket_connections_active` | Gauge | Current number of active WebSocket connections |
| `wideframe_websocket_messages_total` | Counter | Total WebSocket messages sent/received |
| `wideframe_job_queue_depth` | Gauge | Number of jobs in queue by type (analysis, transcription, generation, render) |
| `wideframe_job_duration_seconds` | Histogram | Job duration by type |
| `wideframe_jobs_total` | Counter | Total jobs by type and outcome (success, failure, cancelled, timeout) |
| `wideframe_analysis_cache_hits_total` | Counter | Cache hit count for analysis results |
| `wideframe_analysis_cache_misses_total` | Counter | Cache miss count |
| `wideframe_transcription_cache_hits_total` | Counter | Cache hit count for transcription results |
| `wideframe_transcription_cache_misses_total` | Counter | Cache miss count |
| `wideframe_process_memory_bytes` | Gauge | Backend process RSS in bytes |
| `wideframe_process_cpu_percent` | Gauge | Backend process CPU usage (0-100) |
| `wideframe_disk_free_bytes` | Gauge | Available disk space on the workspace volume |
| `wideframe_nle_api_call_duration_seconds` | Histogram | NLE API call latency by NLE and operation |
| `wideframe_fallback_tier_used_total` | Counter | Count of operations by tier (primary, fallback, last_resort) and NLE |

These metrics can be scraped by a local Prometheus instance or any Prometheus-compatible tool (e.g., Grafana Agent running locally for personal dashboards). No documentation or UI encourages this — it is a developer affordance for performance profiling and debugging.

---

## Internationalization and Localization

### Language Support Strategy

The product launches in English and expands language support in phases based on user demand and market data.

- **Phase 1 (Launch)**: English only. All UI strings, error messages, agent responses, onboarding flows, and documentation are in English. This is the baseline that must be fully polished before introducing additional languages.
- **Phase 2 (Post-launch, ~3-6 months)**: Add the highest-demand languages based on NLE market data and early user geography. Target list: Japanese (large Premiere Pro user base, strong content creator market), Spanish (Latin America and Spain), German (strong European market), French, Portuguese (Brazil), Korean (large YouTube creator community), and Chinese Simplified (mainland China).
- **Phase 3 (~12 months)**: Community-contributed translations via a managed platform (Crowdin, Lokalise, or Transifex). Community contributors translate strings, a native-speaking team member reviews before merge. This scales to dozens of languages without requiring in-house translators for each.

### What Gets Localized

| Component | Localized | Notes |
|-----------|-----------|-------|
| Plugin UI strings (buttons, labels, menus, tooltips) | Yes | All three plugins (UXP, Python companion app, Swift extension) |
| Error messages and user-facing notifications | Yes | Both in-plugin and system notifications |
| Onboarding flow text | Yes | First-run wizard, API key setup, feature tour |
| Help documentation (knowledge base, guides) | Yes (Phase 2+) | Prioritize Getting Started and troubleshooting guides |
| Settings panel labels | Yes | All settings, preferences, and configuration UI |
| Agent response language | Yes | Claude natively supports all Phase 2 languages — responses match user's language |
| Video tutorial subtitles | Yes (Phase 2+) | Can use the product's own transcription + captioning pipeline |
| Email templates (welcome, error reports) | Yes (Phase 2+) | Transactional emails match user's language preference |
| App Store / Adobe Exchange listing | Yes | Required for international distribution |

### What Does Not Get Localized

| Component | Reason |
|-----------|--------|
| Log messages | Always English for consistent debugging. Support team should not need to translate logs. |
| API request/response payloads | Internal protocol, never user-facing |
| BRIEF.md content | User writes in their own language naturally; the system does not translate or constrain it |
| FCPXML / .prproj content | Generated file content uses the NLE's own language handling. Clip names, sequence names, marker text are in whatever language the user's media uses |
| Workspace directory names | Always English (`source/`, `bins/`, `sequences/`, `analysis/`, `renders/`) for filesystem consistency and to avoid encoding issues in paths. Display names in the UI can be localized |
| caltools CLI output | Internal tool, never shown to users in the plugin context |
| Code comments and variable names | English, standard software practice |

### Technical Implementation

**String extraction and management:**

All user-facing strings are wrapped in translation functions, never hardcoded:

- **JavaScript (UXP plugin, companion app)**: `t("settings.language.label")` using a lightweight i18n library (e.g., `i18next` or a custom 200-line implementation). The translation function returns the localized string for the current locale, falling back to English if the key is missing.
- **Python (Resolve bridge, companion app backend)**: `t("settings.language.label")` or `gettext("Settings")` using Python's `gettext` module or a similar thin wrapper.
- **Swift (FCP Workflow Extension)**: `NSLocalizedString("settings.language.label", comment: "Label for language setting in preferences")` using Apple's standard localization system with `.strings` / `.stringsdict` files.

**String storage:**

Translation files are stored in a `locales/` directory within each plugin's bundle:

```
locales/
├── en.json          # English (source of truth)
├── ja.json          # Japanese
├── es.json          # Spanish
├── de.json          # German
├── fr.json          # French
├── pt-BR.json       # Portuguese (Brazil)
├── ko.json          # Korean
└── zh-CN.json       # Chinese (Simplified)
```

Each file is a flat or nested JSON object:

```json
{
  "settings": {
    "language": {
      "label": "Language",
      "description": "Choose the language for the Agent interface"
    },
    "api_keys": {
      "title": "API Keys",
      "add": "Add Key",
      "remove": "Remove",
      "validate": "Validate"
    }
  },
  "chat": {
    "placeholder": "Type a message...",
    "send": "Send",
    "attach": "Attach files"
  },
  "errors": {
    "connection_lost": "Connection to Agent backend lost. Reconnecting...",
    "disk_full": "Not enough disk space. Free up {amount} to continue."
  }
}
```

**Pluralization:**

Pluralization rules vary significantly across languages (English has 2 forms, Russian has 3, Arabic has 6). The system uses ICU MessageFormat for all pluralized strings:

```
"clips_added": "{count, plural, one {Added {count} clip to the timeline} other {Added {count} clips to the timeline}}"
```

For the Swift plugin, `.stringsdict` files handle pluralization natively using Apple's CLDR-based plural rules.

**Number and date formatting:**

- **JavaScript**: `Intl.NumberFormat` and `Intl.DateTimeFormat` with the user's locale. Numbers use locale-appropriate decimal separators (`,` vs `.`) and thousands separators. Dates use locale-appropriate ordering (MM/DD/YYYY vs DD/MM/YYYY vs YYYY-MM-DD).
- **Python**: `locale` module for number formatting, `babel` library for date formatting.
- **Swift**: `NumberFormatter` and `DateFormatter` from Foundation, configured with the user's locale.

**Right-to-left (RTL) support:**

Arabic and Hebrew require right-to-left layout. If Phase 3 includes these languages:

- **CSS (UXP plugin)**: Use logical properties (`margin-inline-start` instead of `margin-left`, `padding-inline-end` instead of `padding-right`). Set `direction: rtl` on the root element when the locale is RTL. Test all layout components — chat bubbles, sidebars, progress bars, timeline previews — in RTL mode.
- **SwiftUI (FCP extension)**: Use `.environment(\.layoutDirection, .rightToLeft)` modifier. SwiftUI handles most RTL layout automatically, but custom drawing code and manual positioning must be audited.
- **Python GUI (Resolve companion)**: If using a web-based UI (Electron or similar), same CSS approach as UXP. If using native widgets (tkinter, Qt), use the framework's RTL support.
- **Testing**: Every UI component must be visually tested in both LTR and RTL modes. Screenshots for both directions are included in the test suite.

**Character encoding:**

UTF-8 everywhere, no exceptions:
- All source files are UTF-8.
- All JSON files (locales, sequences, analysis, sessions) are UTF-8.
- All API requests and responses use UTF-8.
- FCPXML uses UTF-8 natively (XML declaration: `<?xml version="1.0" encoding="UTF-8"?>`).
- `.prproj` files use UTF-8 (gzipped XML, UTF-8 encoded).
- File paths on macOS are UTF-8 (HFS+ and APFS both use Unicode).
- The backend server sets `Content-Type: application/json; charset=utf-8` on all responses.

### Agent Language

The agent (Claude) responds in the user's language by default. Claude natively supports all Phase 2 languages at high quality — no translation layer is needed for agent responses.

**Language detection and selection:**
1. On first launch, the system reads the user's macOS system language (`NSLocale.current.languageCode`).
2. If the system language is in the supported list, the agent is configured to respond in that language via a system prompt prefix: "Respond in Japanese." (or equivalent).
3. The user can override this in Settings > Language > Agent Language, choosing from: "System Default", "English", or any supported language.
4. The override is stored in user preferences and takes effect immediately (no restart required).

**Technical terminology handling:**
- NLE-specific terms (clip, timeline, sequence, bin, track, marker, transition, keyframe, render, export) stay in English regardless of the agent's response language. These terms are universal across all three NLEs and are used in their English form by video editors worldwide, even in non-English-speaking countries.
- The agent naturally mixes these terms into localized responses: "タイムラインに5つのclipを追加しました。" (Added 5 clips to the timeline.)
- If a user explicitly asks for localized terminology, the agent accommodates but defaults to English terms for precision.

---

## User Onboarding Flows Per NLE

### First-Time Experience (After Authentication)

The onboarding flow begins after the user has installed the plugin and entered at least a Claude API key (see Authentication and Onboarding section). The goal is to get the user to a meaningful result — analyzed footage, a built sequence, or an organized workspace — within their first 5 minutes.

#### Step 1: "What brings you here?"

A simple, visually clean selection screen with three cards. Each card has an icon, a heading, and a one-line description:

| Card | Heading | Description | Flow |
|------|---------|-------------|------|
| Footage icon | "I have footage to organize" | "Import clips and let Agent analyze, sort, and prep them" | Workspace creation + media import |
| Project icon | "I have a project to work on" | "Open an existing timeline and get help editing" | Read NLE project + suggest operations |
| Explore icon | "I'm just exploring" | "Try Agent with sample footage — no setup needed" | Interactive demo |

The selection screen is shown only on first launch. After the first completed workflow, subsequent launches go directly to the chat interface with a "Welcome back" greeting.

#### Step 2: Guided First Task

Based on the user's selection, the agent walks them through a complete workflow with minimal friction. The agent uses the same chat interface that will be their ongoing workspace — no special "tutorial mode" with different UI.

**"I have footage to organize" path:**

1. **Media import**: The agent prompts: "Drag your footage onto this panel, or click Attach to browse." The plugin accepts dropped files/folders and creates a workspace.
   - The agent creates a workspace with a descriptive name inferred from the folder name or file metadata (e.g., "Beach Shoot July 2026").
   - Source media is symlinked into the workspace `source/video/` directory.
   - The agent reports: "Created workspace 'Beach Shoot July 2026' with 12 video clips."

2. **Auto-analysis**: The agent immediately submits all clips for content analysis and transcription. "Let me analyze your footage. This takes about a minute per clip — I'll let you know when it's done."
   - Progress indicators show which clips are being processed.
   - Analysis and transcription run in parallel (both are async jobs).

3. **Results overview**: When analysis completes, the agent presents a structured summary:
   - "Found 8 usable interview takes (3 with strong sound bites), 3 B-roll shots (beach, sunset, crowd), and 1 clip that's out of focus."
   - Each category links to the relevant analysis files and source clips.
   - The agent organizes clips into bins: `bins/interviews/`, `bins/b-roll/`, `bins/unusable/`.

4. **First sequence suggestion**: "Want me to build a stringout with the best interview takes, ordered by topic?" or "I can put together a 60-second highlight with the best moments." The agent proposes a concrete next step based on the analyzed content.

5. **Result**: If the user accepts, the agent builds the sequence and presents it. The user sees their first AI-built sequence in the NLE's timeline. The agent ends with: "That's your first stringout. You can scrub through it in your editor, and tell me if you want to rearrange, trim, or add anything."

**"I have a project to work on" path:**

1. **Project read**: The agent reads the NLE's currently active project or timeline.
   - Premiere: Reads via `app.project` (UXP) — enumerates sequences, bins, media.
   - Resolve: Reads via `GetCurrentProject()` → `GetCurrentTimeline()` — enumerates tracks, clips.
   - FCP: Reads the active library/event via ProVideo Framework (read-only).

2. **Project summary**: The agent presents what it found: "I see your project 'Client Edit v3' has 3 sequences. The active timeline 'Main Edit' has 24 clips across 3 video tracks and 2 audio tracks. Total duration: 4:32."

3. **Suggested actions**: Based on the project state, the agent suggests 3-4 relevant actions:
   - "Add captions to the active timeline" (if no captions detected)
   - "Find B-roll for gaps in the timeline" (if gaps detected between clips)
   - "Export this sequence for another editor" (always relevant)
   - "Analyze the footage quality" (if media hasn't been analyzed)
   - "Reorganize your bins" (if bins appear disorganized or flat)

4. The user picks an action or types their own request, and the agent executes it.

**"I'm just exploring" path:**

1. **Sample footage**: The agent loads bundled sample footage (included in the installer, approximately 50MB — 6 short clips: 2 interview takes, 2 B-roll shots, 1 title card, 1 music track).
   - A sample workspace "Agent Demo" is created automatically.
   - Source media is already analyzed (pre-computed analysis results are bundled to avoid API costs during the demo).

2. **Interactive tour** (agent-guided, conversational):
   - Agent: "I've loaded some sample footage to show you around. Here's what we're working with: [summary of sample clips]. Try asking me to 'build a 30-second highlight' or 'organize these clips by type.'"
   - The user types a command. The agent executes it and explains what it did.
   - If the user is hesitant, the agent offers suggestions after 30 seconds of inactivity: "You can try: 'add captions to the highlight', 'make a portrait version for Instagram', or 'export to Premiere.'"

3. **Tour milestones** (the agent tracks progress and suggests the next demo if the user hasn't tried it):
   - Analysis demo: "Try 'analyze this footage'" → shows content analysis results
   - Sequence demo: "Try 'build a 30-second highlight'" → creates a sequence
   - Editing demo: "Try 'add captions'" or "'swap the first two clips'" → modifies the sequence
   - Export demo: "Try 'export to Premiere'" or "'render this'" → generates output

4. **Transition to real footage**: After 2-3 demo interactions, the agent suggests: "Ready to try with your own footage? Just drag it in or click Attach." This naturally transitions the user from demo mode to productive use.

### Per-NLE Onboarding Differences

While the agent's conversational flow is identical across NLEs, the plugin setup and spatial orientation differ.

**Premiere Pro:**
- **Plugin location**: Window > Extensions > Agent. The onboarding flow includes a screenshot or animation showing where to find this menu.
- **Panel docking**: After the panel opens, the agent suggests: "Tip: You can dock this panel in your workspace layout by dragging the panel tab to any edge or panel group." A brief animation shows docking in action.
- **Project integration demo**: "I can read your current Premiere project. I see [project name] is open with [N] sequences. Want me to take a look?" This demonstrates that the agent is aware of the NLE's state.
- **ExtendScript notice**: On first timeline operation, if the agent uses ExtendScript (fallback tier), it briefly explains: "I used Premiere's scripting bridge to add those clips. Some operations are faster through Premiere's file format — I'll always pick the best path automatically."

**DaVinci Resolve:**
- **Companion app**: The agent runs as a separate companion app, not a panel inside Resolve. Onboarding explains this: "Agent runs alongside Resolve in its own window. Position it wherever is convenient — many editors keep it on a second monitor or as a sidebar."
- **Connection indicator**: The companion app shows a persistent connection indicator. Onboarding explains: "The green dot means Agent is connected to Resolve and can read your timeline. If it turns red, check that Resolve's scripting is enabled in Preferences > System > General > External Scripting Using > Local."
- **Studio requirement**: If the free version of Resolve is detected (scripting API is not available), the onboarding explains: "Some features require DaVinci Resolve Studio for direct timeline control. I can still help with media analysis, organization, and generating FCPXML files that you can import into Resolve."
- **Resolve-specific features**: The agent highlights Resolve-specific capabilities: "I can work with your Fusion compositions, Color pages (via FCPXML markers), and Fairlight audio tracks."

**Final Cut Pro:**
- **Workflow Extension location**: Window > Extensions > Agent. Similar guidance as Premiere but with FCP-specific screenshots.
- **FCPXML workflow explanation**: Since FCP modifications happen via FCPXML import, the onboarding explains the pattern upfront: "When I make changes to your timeline, I'll generate an XML file and walk you through importing it. It takes two clicks: File > Import > XML, then select the file. I'll always have it ready on your Desktop."
- **Library awareness**: The agent demonstrates reading the current FCP library: "I can see your library '[Library Name]' with [N] events. I'll work within your existing library structure."
- **Roles system**: FCP uses audio/video roles instead of numbered tracks. The onboarding explains: "Final Cut uses roles to organize clips. I'll respect your existing role assignments and suggest new roles when organizing footage."

### Re-Engagement

When the user returns after a period of inactivity, the agent should feel like a colleague who remembers context.

**Session resumption (same day):**
- If the user closed and reopened the plugin within the same day, the agent loads the previous session and greets: "Welcome back. We were working on [workspace name] — [brief description of last activity]. Ready to continue?"

**Session resumption (1-7 days):**
- The agent checks for unfinished work across all workspaces.
- "Welcome back! Last time you were working on 'Client Edit v3' — you had a stringout with 12 clips. Want to pick up where you left off?"
- If analysis or transcription jobs completed while the user was away: "While you were away, the analysis of 8 clips in 'Beach Shoot' finished. Here's a summary of what I found."

**Session resumption (7+ days):**
- "Welcome back! It's been a while. Here's a quick recap of your workspaces:" followed by a list of recent workspaces with their last activity date and status.
- If there have been product updates since the last session: "A few things are new since your last visit: [1-2 sentence summary of notable updates]."

**Unfinished work detection:**
- The agent scans workspaces for sequences that were created but never rendered, analysis jobs that were started but not reviewed, and BRIEF.md files with TODO markers.
- This is surfaced as a gentle suggestion, not a nagging reminder: "By the way, the 'Product Demo' workspace has an unrendered sequence. Want to revisit it?"

---

## Documentation Strategy

### User Documentation

User documentation is the primary support channel. It must be comprehensive enough to answer most questions without requiring human support, while being concise enough that users actually read it.

**Platform and hosting:**
- Self-hosted documentation site using a modern docs framework (Mintlify, GitBook, or Nextra). The site is searchable, versioned, and mobile-responsive.
- Accessible from `docs.wideframe.com` and from in-app links.
- Documentation source lives in the main repository alongside code (`docs/` directory) to ensure docs are updated when features change.

**Information architecture:**

```
docs/
├── getting-started/
│   ├── installation.md               # Download, install, system requirements
│   ├── setup-premiere.md             # Premiere-specific setup
│   ├── setup-resolve.md              # Resolve-specific setup
│   ├── setup-fcp.md                  # FCP-specific setup
│   ├── api-keys.md                   # How to get and enter API keys
│   └── first-workflow.md             # Your first 5 minutes with Agent
├── guides/
│   ├── organizing-footage.md         # Workspace creation, media import, bins
│   ├── building-selects.md           # Selects workflow, stringouts
│   ├── creating-ads.md              # Ad creation (hook/body/CTA)
│   ├── multicam-editing.md          # Multi-camera sync and editing
│   ├── adding-captions.md           # Captioning workflow
│   ├── image-organization.md        # Photo culling and sorting
│   ├── cloud-storage.md             # Dropbox, Google Drive, Frame.io, Backblaze
│   ├── ai-generation.md             # Video, image, audio, music generation
│   ├── exporting-to-nle.md          # .prproj export, FCPXML export, OTIO
│   └── proxy-workflows.md          # Working with proxy media
├── nle-guides/
│   ├── premiere-tips.md             # Premiere-specific features and limitations
│   ├── resolve-tips.md              # Resolve-specific features, Studio vs Free
│   └── fcp-tips.md                  # FCP-specific features, FCPXML workflow
├── reference/
│   ├── settings.md                  # All settings and their effects
│   ├── keyboard-shortcuts.md        # Keyboard shortcuts (if any)
│   ├── supported-formats.md         # Supported video, audio, and image formats
│   ├── system-requirements.md       # OS versions, NLE versions, hardware
│   └── glossary.md                  # Terms used in the product
├── troubleshooting/
│   ├── common-issues.md             # FAQ / common problems and solutions
│   ├── connection-issues.md         # Backend not connecting, NLE not detected
│   ├── analysis-failures.md         # API errors, timeouts, quality issues
│   ├── export-issues.md             # .prproj / FCPXML import problems
│   └── debug-bundle.md             # How to export and send debug info
└── changelog/
    ├── 1.0.md                       # Version 1.0 release notes
    ├── 1.1.md                       # Version 1.1 release notes
    └── ...
```

**In-app contextual help:**
- Every plugin panel includes a "?" button in the header that opens the relevant documentation page based on the current context.
- If the user is on the settings panel, "?" opens `settings.md`.
- If the user is mid-workflow (e.g., the agent just created a sequence), "?" opens the relevant guide.
- If the user has just encountered an error, "?" opens the troubleshooting page for that error category.
- The contextual mapping is maintained in a JSON config file within the plugin: `help_context.json` maps UI states to doc URLs.

**Video tutorials:**
- 3-5 minute screencasts for each major workflow, recorded with actual product footage.
- Hosted on YouTube (unlisted playlist) and embedded in the corresponding doc pages.
- Each video follows a consistent format: problem statement (10s) → solution walkthrough (2-3 min) → result showcase (30s) → "What next?" prompt linking to the next tutorial.
- Videos are re-recorded when the UI changes significantly. Minor UI changes are addressed with text annotations rather than full re-records.
- Subtitles provided in all Phase 2 languages (generated using the product's own transcription pipeline — a nice dogfooding opportunity).

**Tooltips:**
- Every interactive element in the plugin UI (buttons, toggles, input fields, menu items) has a tooltip.
- Tooltips appear after 500ms hover delay and contain 1-2 sentences explaining the element's function.
- Tooltips are localized along with all other UI strings.
- Complex elements (e.g., the fallback tier indicator in developer mode) have extended tooltips that appear after a longer hover (1500ms) with more detailed explanation.

### API Documentation

The backend's REST and WebSocket APIs are documented for internal development and for potential future third-party integrations.

**REST API (OpenAPI 3.0):**
- Auto-generated from FastAPI route definitions using FastAPI's built-in OpenAPI schema generation.
- Available at `http://localhost:PORT/docs` (Swagger UI) and `http://localhost:PORT/redoc` (ReDoc) in development mode.
- Not exposed in production builds (the documentation endpoint is disabled, but the schema can be exported for reference).
- Includes request/response examples for every endpoint, validation rules, and error response schemas.

**WebSocket protocol specification:**
- Documented in a standalone `docs/dev/websocket-protocol.md` file.
- Covers: connection handshake, message framing, event types, reconnection behavior, error codes.
- Each event type is documented with its JSON schema, example payloads, and expected client behavior.

**Abstract timeline model:**
- Documented with JSON Schema (`docs/dev/abstract-timeline-schema.json`) and a narrative guide (`docs/dev/abstract-timeline-guide.md`).
- The narrative guide explains design decisions, translation rules to each NLE format, and migration patterns for schema changes.
- Updated whenever new fields are added to the abstract model.

### Developer Documentation

Internal documentation for the engineering team, covering architecture, setup, and contribution guidelines.

**Architecture overview:**
- High-level system diagram (same as the Architecture Overview section of this plan, kept up to date).
- Narrative walkthrough of the request lifecycle: user message → plugin → backend → LLM → NLE adapter → plugin.
- Data flow diagrams for complex workflows: analysis pipeline, transcription pipeline, export pipeline.
- Decision tree documentation: how the agent selects integration tiers, how it decides whether to act or ask.

**Development environment setup:**
- Step-by-step guide for setting up each plugin's development environment:
  - Premiere: UXP Developer Tool installation, manifest configuration, hot reload setup.
  - Resolve: Python environment setup, scripting API enablement, bridge startup.
  - FCP: Xcode project setup, entitlements configuration, Workflow Extension debugging.
- Backend setup: Python environment, virtual environment, dependency installation, environment variables, debug mode.
- End-to-end test setup: how to run the full integration test suite with actual NLE installations.

**Contributing guide:**
- Code style: Python (Black formatter, 88-char line width, type hints required), JavaScript (Prettier, ESLint with Airbnb config), Swift (Swift standard style, SwiftLint).
- PR process: branch naming (`feat/`, `fix/`, `refactor/`, `docs/`), PR template, review requirements (at least one reviewer, all tests pass, no new warnings).
- Testing requirements: unit tests required for all new core logic, integration tests required for new NLE operations, end-to-end tests for new workflows.
- Commit message format: conventional commits (`feat: add multicam angle selection`, `fix: handle missing symlink targets gracefully`).

**Plugin development guides:**
- Per-NLE guides explaining the plugin architecture, how to add new NLE operations, how to handle the fallback chain, and how to test against the NLE.
- Debugging tips specific to each NLE's extension environment (UXP DevTools, Python debugger attachment, Xcode debugger for Workflow Extensions).

**FCPXML generator guide:**
- Detailed documentation of the spine construction algorithm — how the abstract model's flat clip list is converted to FCPXML's hierarchical spine structure with connected clips and anchored items.
- How to add support for new FCPXML element types (e.g., new effect types, new metadata fields).
- Conformance testing against Apple's FCPXML DTD and the FCPXML validation tool.

**Abstract model extension guide:**
- How to add new fields to the abstract model without breaking existing sequences.
- Migration strategy: all new fields must have default values, older sequence files must load without errors.
- How to update all three NLE adapters (Premiere, Resolve, FCP) when the abstract model changes.
- How to update the `.prproj` generator when adding fields that map to Premiere-specific properties.

### Documentation Maintenance

**Co-location with code:**
- Documentation lives in the `docs/` directory in the main repository. It is versioned alongside code.
- PRs that change user-facing behavior must include corresponding documentation updates. The PR template includes a "Documentation" checkbox: "Does this PR require doc updates? If yes, are they included?"
- CI runs a doc linter that checks for broken internal links, orphaned pages (not linked from any navigation), and stale screenshots.

**Regular review cadence:**
- Monthly: A team member reads through the 10 most-visited documentation pages and verifies accuracy against the current codebase. Outdated content is flagged and updated.
- Quarterly: Full documentation audit. Every page is checked for accuracy, completeness, and relevance. Pages for removed features are archived.
- On major release: All "Getting Started" and NLE-specific guides are re-verified end-to-end by following them on a clean machine.

**User feedback:**
- Every documentation page includes a "Was this helpful?" widget (thumbs up / thumbs down) at the bottom.
- Thumbs down responses prompt a text field: "What was missing or unclear?" Responses are collected in a simple feedback database.
- Feedback is reviewed weekly and high-frequency pain points are prioritized for doc improvements.
- A "Suggest an edit" link on each page opens the source file in the repository for users who want to contribute directly.

---

## Legal, Compliance, and Data Privacy

### Data Privacy Principles

The system is designed around a core principle: **user data stays on the user's machine.** There is no Wideframe-operated cloud service that stores user media, conversations, or project files. All processing happens locally (on the user's machine) or via direct API calls to third-party services that the user has explicitly configured with their own API keys.

**What data exists and where:**

| Data Type | Location | Who Controls It | Transmitted Externally? |
|-----------|----------|-----------------|------------------------|
| Source media files | User's filesystem | User | Only when user explicitly requests analysis/transcription (sent to Gemini/AssemblyAI) |
| Workspace files (sequences, analysis, renders) | `~/Documents/Wideframe/` | User | Never |
| Conversation history | `~/.wideframe/sessions/` | User | Sent to Claude API for LLM inference (user's own API key) |
| API keys | macOS Keychain | User | Each key sent only to its respective service |
| Cloud OAuth tokens | macOS Keychain | User | Sent only to the respective cloud service |
| Log files | `~/.wideframe/logs/` | User | Never (unless user manually sends debug bundle) |
| Application preferences | `~/Library/Preferences/com.wideframe.agent.plist` | User | Never |
| Cached analysis results | `~/.wideframe/cache/` | User | Never |

### GDPR Compliance

The General Data Protection Regulation applies to users in the European Economic Area. The product's architecture is inherently GDPR-friendly because data does not leave the user's machine.

**Lawful basis for processing:**
- The agent processes user data (media files, conversations) based on the user's explicit request — legitimate interest and consent. The user types "analyze this footage" and the agent processes it. There is no background processing, no profiling, no automated decision-making beyond what the user explicitly requests.

**Data minimization:**
- The agent processes only the data the user provides in the current context. It does not scan the user's filesystem, index their media library, or access files the user has not explicitly shared.
- API calls to third-party services send only the minimum data required: media files for analysis (downscaled before upload to reduce data transfer), audio for transcription, text prompts for LLM inference.

**Right to access:**
- All user data is on the user's machine in accessible formats (JSON files, filesystem directories). The user can browse, read, and export their data at any time without needing to request it from Wideframe.

**Right to erasure ("Delete All My Data"):**
- A "Delete All My Data" button in Settings > Privacy performs a complete data purge:
  1. All workspaces and their contents (`~/Documents/Wideframe/`) — with a clear warning that this includes sequences, renders, analysis results, and bin organization. Source media (the symlink targets) are NOT deleted — only the symlinks and workspace artifacts.
  2. All analysis and transcription cache (`~/.wideframe/cache/`)
  3. All session history (`~/.wideframe/sessions/`)
  4. All API keys from macOS Keychain (Claude, Gemini, AssemblyAI, ElevenLabs, OpenAI)
  5. All cloud OAuth tokens from macOS Keychain (Dropbox, Google Drive, Frame.io, Backblaze)
  6. All log files (`~/.wideframe/logs/`)
  7. Application preferences (`~/Library/Preferences/com.wideframe.agent.plist`)
  8. Backend PID file and any temporary files
- The operation requires explicit confirmation through a two-step dialog:
  - Step 1: "This will permanently delete all Agent data, including workspaces, analysis results, and settings. Your source media files will NOT be affected. Type 'DELETE' to confirm."
  - Step 2: "Are you absolutely sure? This cannot be undone." [Delete Everything] [Cancel]
- After deletion, the plugin returns to the first-run onboarding state.

**Right to data portability:**
- Sequence files are JSON — portable and human-readable.
- Sequences can be exported to `.prproj` (Premiere) or FCPXML (FCP/Resolve) — industry-standard interchange formats.
- Analysis results are Markdown files — universally readable.
- Transcripts are JSON with standard schema — parseable by any tool.
- Conversation history is JSONL — standard structured format.

**Data Protection Officer:**
- Not required for the current company size and processing activities, but a privacy contact is designated: `privacy@wideframe.com`.

### CCPA Compliance

The California Consumer Privacy Act applies to California residents. The product's local-only architecture makes CCPA compliance straightforward.

- **Right to know**: All data is on the user's machine. No data is collected by Wideframe.
- **Right to delete**: "Delete All My Data" (same as GDPR erasure).
- **Right to opt-out of sale**: Wideframe does not sell user data. There is no data to sell — we don't have it.
- **Non-discrimination**: No features are withheld from users who exercise privacy rights.

### Third-Party API Data Handling

While the product itself stores no data externally, it makes API calls to third-party services. Users must understand what data flows where.

**Disclosure at API key setup:**
When the user enters each API key, a brief disclosure explains what data will be sent to that service:

| Service | Data Sent | When | Disclosure Text |
|---------|-----------|------|-----------------|
| Claude (Anthropic) | Conversation text, system prompts | Every chat message | "Your messages and the agent's responses are sent to Anthropic's Claude API for processing. Anthropic's data retention policy applies." |
| Gemini (Google) | Video frames (downscaled), images | When you request content analysis | "Video frames and images are sent to Google's Gemini API for visual analysis. Media is downscaled before upload. Google's API data usage policy applies." |
| AssemblyAI | Audio (extracted from video) | When you request transcription | "Audio is extracted and sent to AssemblyAI for speech-to-text transcription. AssemblyAI's privacy policy applies." |
| ElevenLabs | Text prompts | When you request voiceover/music | "Text prompts are sent to ElevenLabs for audio generation." |
| OpenAI | Text/image prompts | When you request Sora/DALL-E generation | "Prompts are sent to OpenAI for content generation." |

Each disclosure includes a link to the respective provider's privacy policy and terms of service. The user must acknowledge the disclosure (checkbox: "I understand") before the key is saved.

**No Wideframe intermediary:**
API calls go directly from the user's machine to the service endpoint. Wideframe does not operate a proxy, relay, or any intermediary server. The user's API key is used for authentication — Wideframe never sees the request or the response.

### NLE Vendor Agreement Compliance

Each NLE distribution channel has its own compliance requirements.

**Adobe Exchange (Premiere Pro plugin):**
- The plugin must comply with the Adobe Exchange Developer Agreement.
- Key requirements: no access to user's Adobe account credentials, no collection of Adobe-specific telemetry, no bypassing of Premiere's license checks or DRM, no modification of Premiere's installation files.
- The plugin's privacy practices must be disclosed in the Adobe Exchange listing.
- The plugin must work without an internet connection for offline-supported features (see Offline Capabilities section).
- Review process: Adobe reviews the plugin for compliance before listing. Updates are also reviewed.

**Apple App Store (Final Cut Pro Workflow Extension):**
- The FCP plugin is distributed through the Mac App Store as part of the companion app.
- Apple App Store Review Guidelines compliance:
  - **Sandbox**: The app must run inside the macOS App Sandbox. All file access through security-scoped bookmarks.
  - **Privacy**: App privacy labels on the App Store listing must accurately reflect data handling. For this product: "Data Not Collected" for most categories, "Data Linked to You" for any usage analytics (if any are added in the future — currently none).
  - **In-app purchases**: If the product uses a subscription model, Apple's in-app purchase system must be used for App Store distribution (30% cut). Alternative: distribute outside the App Store (notarized DMG) to avoid the App Store fee.
  - **No private APIs**: The plugin must not use any private Apple APIs. All Apple framework usage must be through documented public APIs.
  - **Backend disclosure**: The review notes must explain that the app communicates with a local backend server on localhost. This is allowed but must be disclosed.
- Review process: initial review typically takes 1-3 days. Updates are reviewed as well.

**Blackmagic (DaVinci Resolve companion app):**
- Resolve does not have a formal plugin marketplace or vendor agreement.
- The Python scripting API is documented and officially supported for Studio users.
- The companion app is distributed independently (notarized DMG or Homebrew cask).
- No vendor review process, but the app should follow Blackmagic's scripting API documentation and not use undocumented endpoints.

### Liability and Disclaimers

**Software warranty:**
- The product is provided "as is" without warranty of any kind, express or implied. This is standard for software products and is stated in the EULA.
- No guarantee of AI output quality: the agent's editing decisions, analysis results, and generated content are AI-produced and may contain errors. The user is responsible for reviewing all output before use.

**Source media safety guarantee:**
- The product is architecturally designed to never modify or delete the user's source media. This is enforced at multiple layers (see Security Model section).
- The EULA states this design intent while noting that no software can guarantee zero risk of data loss. Users should maintain backups of their media (standard practice in video production).

**AI-generated content:**
- Content generated by AI tools (Sora, Veo, DALL-E, ElevenLabs) is subject to each provider's terms of service regarding usage rights, attribution, and restrictions.
- The user is responsible for ensuring their use of AI-generated content complies with applicable laws and the content provider's terms.
- The product does not add watermarks or metadata to AI-generated content beyond what the provider adds natively.

**Indemnification:**
- The EULA includes a standard indemnification clause: the user agrees not to hold Wideframe liable for damages resulting from use of the product, except where prohibited by law.
- This is particularly relevant for AI-generated content used in commercial productions — the user bears responsibility for clearance and rights.

### Intellectual Property

**Proprietary components (closed source):**
- All agent operational logic (the "brain"): workflow engine, decision trees, selects engine, ad engine, multicam engine, transform calculator, analysis pipeline.
- All NLE plugin code: UXP panel, Python bridge, Swift Workflow Extension.
- FCPXML generator: the spine construction algorithm and all FCPXML element generation code.
- `.prproj` generator: the binary-level project file construction and mutation code.
- SKILL.md / CLAUDE.md content: the operational cookbook that encodes agent behavior.

**Open-source considerations:**
- **Abstract timeline model**: Consider publishing the JSON Schema and specification as an open standard. The video editing community lacks a good interchange format — OTIO exists but has limited adoption. An open, well-documented abstract timeline model could become a community standard and increase the product's ecosystem value.
- **Translation rules**: The mapping between abstract model and NLE-specific formats (see Translation Rules table) could be published alongside the abstract model to help interoperability.

**Open-source dependencies and compliance:**
- **FFmpeg**: Licensed under LGPL 2.1 or GPL 2.0 (depending on build configuration). If distributed as a bundled binary:
  - LGPL build: must provide a way for users to substitute their own FFmpeg build (dynamic linking or replaceable binary). The bundled binary is in `bin/ffmpeg` and can be replaced.
  - GPL build: the entire application that links to FFmpeg must be GPL-compatible — this is incompatible with closed-source distribution. Use LGPL build only.
  - Attribution: FFmpeg license and copyright notice must be included in the application's "About" or "Licenses" section.
- **jq**: Licensed under MIT. Include license notice in "About" section.
- **yt-dlp**: Licensed under Unlicense (public domain). No restrictions, but attribution is courteous.
- **Python dependencies** (backend): Each dependency's license must be compatible with closed-source distribution. A license audit tool (e.g., `pip-licenses`) should be run during CI and block any GPL-only dependencies from entering the dependency tree.
- **JavaScript dependencies** (UXP plugin): Similarly audited. No GPL-only packages in the dependency tree.
- **Swift dependencies** (FCP plugin): Typically MIT or Apache 2.0. Audit with Swift Package Manager's license inspection.

**A `LICENSES.txt` file or "Open Source Licenses" section in the application must list all bundled and linked open-source dependencies with their license texts.** This is a legal requirement for LGPL compliance and best practice for all other licenses.

### Terms of Service and Privacy Policy

Before public launch, the following legal documents must be drafted, reviewed by legal counsel, and published:

1. **Terms of Service (ToS)**: Covers acceptable use, limitation of liability, dispute resolution, termination. Hosted at `wideframe.com/terms`.
2. **Privacy Policy**: Covers what data is (not) collected, third-party API data flows, user rights (GDPR/CCPA), contact information for privacy inquiries. Hosted at `wideframe.com/privacy`.
3. **End User License Agreement (EULA)**: Covers software license grant, restrictions (no reverse engineering, no redistribution), warranty disclaimer, limitation of liability. Presented during installation and on first launch.
4. **Cookie Policy**: For the documentation website (if it uses analytics or cookies). The product itself uses no cookies.
5. **Acceptable Use Policy**: Covers prohibited uses of the AI agent (no generation of harmful content, no circumvention of NLE license restrictions).

All documents must be versioned and dated. Users must be notified of material changes and given the opportunity to review them before continued use.
## Competitive Analysis and Market Positioning

### Competitor Landscape

The AI-assisted video editing space is fragmenting into four distinct categories: standalone AI editors (replacing the NLE), AI feature layers (built into existing NLEs), workflow-specific automation tools (targeting one editing task), and AI media generation platforms (creating assets, not editing them). Each category competes for a different slice of the editor's attention, time, and budget.

| Competitor | Category | NLE Integration | AI Capabilities | Pricing | Key Differentiator |
|-----------|----------|-----------------|-----------------|---------|-------------------|
| Descript | Standalone editor + AI | None (replaces NLE) | Transcription, text-based editing, AI voice, filler word removal, studio sound, eye contact correction | $24-33/mo | Text-based editing paradigm — edit video by editing a transcript |
| Runway | AI media generation | None (standalone web) | Video generation (Gen-3 Alpha), image generation, training custom models, inpainting, motion brush | $12-76/mo | Generative AI focus, custom model training |
| CapCut Pro | Mobile/web editor | None (standalone) | Auto-captions, templates, effects, background removal, style transfer, AI copywriting | Free-$10/mo | Consumer-friendly, TikTok/ByteDance integration |
| Adobe Sensei/Firefly | Built into Premiere | Deep (native) | Auto-color match, scene edit detection, speech-to-text, AI-powered audio cleanup, Firefly image/video generation | Included with CC ($23-55/mo) | Native Adobe integration, zero-friction for existing CC subscribers |
| DaVinci Neural Engine | Built into Resolve | Deep (native) | Speed warp (optical flow), face detection, magic mask, AI-based object removal, IntelliTrack, voice isolation | Included with Studio ($295 one-time) | Color science leadership, one-time purchase, full post-production suite |
| Autopod | Premiere plugin | UXP Panel | Multi-camera editing automation, social clip creation, jump cut editor | $29/mo | Podcast/interview specific, proven in that niche |
| Simon Says | Standalone + plugins | Premiere, FCPX plugins | Transcription (100+ languages), rough cut assembly, subtitle generation | $15-50/mo | Transcription-first, strong multilingual support |
| Vizard | Web-based | None | AI clip extraction, content repurposing, auto-highlight detection, multi-platform reformatting | $16-67/mo | Content repurposing for social media teams |
| Gling | Standalone | None | Silence removal, bad take detection, filler word removal, auto-cut | $8-16/mo | YouTube creator focus, simple single-purpose tool |
| Opus Clip | Web-based | None | AI virality scoring, auto-clip extraction from long-form, multi-platform export | $19-75/mo | Virality prediction, social-first repurposing |
| Kapwing | Web-based editor | None | Auto-subtitles, AI video generation, smart cut, background removal, resize for platforms | Free-$24/mo | Browser-based, team collaboration, no install |
| Topaz Video AI | Standalone | None | AI upscaling, deinterlacing, stabilization, frame interpolation, noise reduction | $199-299 one-time | Quality enhancement focus, no editing capability |
| Timebolt | Standalone | None | Silence detection, auto-cut, multi-track support, Premiere/Resolve/FCP export | $247 one-time | Platform export via XML/EDL, offline processing |

### Our Differentiation

What sets this product apart from every competitor in the landscape:

1. **Lives inside the NLE** — not a separate app the user must switch to. The editor never leaves Premiere, Resolve, or FCP. No alt-tab, no export-import loop, no context switch. The AI is a panel in their existing workspace, not a second application demanding attention.

2. **NLE-agnostic intelligence** — the same agent quality, the same workflow coverage, the same behavioral patterns across all three major NLEs. An editor who switches from Premiere to Resolve does not lose their AI assistant or need to learn a new tool. No competitor offers cross-NLE AI with equivalent depth.

3. **Full workflow coverage** — not just transcription OR generation OR editing, but the entire pipeline from ingest to delivery. Competitors solve one slice: Descript does text-based editing, Runway does generation, Simon Says does transcription, Autopod does multicam. This product handles media analysis, transcription, selects, stringouts, multicam sync, bin organization, ad creation, caption generation, color analysis, audio analysis, AI generation (video, image, voiceover, music), cloud storage integration, and NLE project export — in one unified agent.

4. **Production-grade operations** — multicam sync via audio correlation, stringout assembly with correct trim points, bin organization by editorial purpose, selects pulled from multi-hour footage, frame-accurate clip transforms with subject-aware reframing. These are workflows that no AI competitor handles at production quality. Descript cannot sync two camera angles by audio peaks. Runway cannot build a 30-clip stringout with crossfades. CapCut cannot organize footage into editorial bins.

5. **Source media safety** — never modifies or deletes the user's original files. This is a non-negotiable architectural constraint, not a marketing claim. Every file operation is path-confined. Source directories contain symlinks, not copies. Destructive operations require explicit confirmation. Professional editors entrust this tool with their raw footage because it provably cannot damage it.

6. **Workspace persistence** — analysis results, transcripts, editing instructions, BRIEF.md context, and bin organization accumulate across sessions. The agent remembers what it learned about the footage, what the user asked for, and what editing rules apply. Competitors start from zero every session.

7. **Professional editor focus** — designed for working editors, not content creators. The workflows (selects, stringouts, multicam, color analysis, LUFS measurement, NLE project generation) are post-production workflows that require domain expertise to implement correctly. Consumer tools (CapCut, Kapwing) optimize for speed-to-publish. This product optimizes for editorial quality.

8. **Abstract timeline model** — a canonical data model that is NLE-independent. Sequences built by the agent translate losslessly to Premiere (.prproj), FCP (FCPXML), and Resolve (FCPXML + scripting). The user's editorial intent is captured once and rendered faithfully in their NLE of choice. No competitor has built this translation layer.

### Competitive Risks

**NLE vendors building their own AI.** Adobe's Sensei and Firefly are expanding rapidly. Blackmagic's Neural Engine adds new features every Resolve release. Apple is investing in ML across its ecosystem and could add AI editing features to FCP at any WWDC. If a vendor ships an AI assistant that covers the same workflows, the native integration advantage would be difficult to overcome.
- *Mitigation*: Move faster, cover more workflows, provide cross-NLE value they can never offer (no vendor will build an AI assistant for a competing NLE). Position as the power tool that extends the vendor's basic AI, not a replacement for it. Maintain deeper workflow coverage (multicam, stringouts, ad creation) that vendors are unlikely to prioritize.
- *Indicators to watch*: Adobe MAX announcements, Apple WWDC, Blackmagic NAB presentations. If any vendor announces a "conversational AI editing assistant," accelerate launch timeline.

**Descript adding NLE integration.** Descript has raised significant funding and could build Premiere/FCP plugins. Their text-based editing paradigm is compelling for certain workflows (interview editing, podcast production). If Descript ships an NLE plugin with transcript-based editing, they become a direct competitor for the interview/podcast segment.
- *Mitigation*: Deeper integration (read/write the NLE's native format, not just import/export). Broader workflow coverage (Descript focuses on dialogue-heavy content; this product handles B-roll, montage, multicam, color, audio mixing). Production-grade quality (Descript targets creator-grade output, not broadcast).
- *Indicators to watch*: Descript job postings for NLE integration engineers, Descript API announcements, Descript plugin marketplace.

**Open-source AI editing tools.** Community-built tools (auto-editor, Whisper-based subtitle generators, FFmpeg automation scripts) could replicate individual features at zero cost. If a well-maintained open-source project covers 80% of the workflows at 0% of the cost, price-sensitive users leave.
- *Mitigation*: The value is in the integrated experience and production-quality decision-making, not individual tools. Open-source tools require technical setup, command-line usage, and manual orchestration. This product bundles everything into a single panel with an agent that handles orchestration. The 10x in usability justifies the price for professional editors whose time is expensive.

**Price pressure from free AI tools.** CapCut, Kapwing, and other consumer tools are adding AI features at zero or near-zero cost. Editors who only need auto-captions or simple cuts may not see the value in a paid tool. Downward price pressure could compress willingness to pay.
- *Mitigation*: Target professional editors and post-production facilities where time savings translate directly to revenue. A freelance editor billing $75/hour who saves 5 hours/week on selects and stringouts saves $1,500/month — the $29/month Pro tier is trivially justified. Offer clear ROI calculators in marketing. Avoid competing on price with consumer tools; compete on workflow depth and time savings.

**AI model quality regression or provider instability.** If Claude, Gemini, or other model providers degrade quality, raise prices, or change terms of service, the product's core intelligence is affected. A model provider outage means the agent cannot reason.
- *Mitigation*: Abstract the LLM interface so models can be swapped. Maintain fallback models for critical operations (e.g., if Claude is down, route simple classification tasks to a local model). Cache common reasoning patterns. Ensure all non-AI operations (workspace management, sequence building, NLE export) work without any model access.

### Go-To-Market Strategy

**Launch market**: Professional video editors working in Premiere Pro. Premiere has the largest market share among professional editors (estimated 60-70% of the post-production market), has the most mature plugin ecosystem, and the existing `.prproj` generator is battle-tested. Launch with Premiere first, add FCP second, Resolve third.

**Wedge workflow**: Selects and stringout automation. This is the single most tedious and time-consuming editing task. Editors spend hours watching raw footage, marking selects, and assembling stringouts. The agent can analyze, transcribe, identify best moments, and assemble a rough stringout in minutes. The time savings are dramatic and immediately measurable. Every editor who has pulled selects from 6 hours of interview footage understands the value proposition without explanation.

**Expansion path**:
1. **Selects/stringouts** (launch) — the wedge that proves value
2. **Ad creation** (month 2-3) — hook-body-CTA structure, platform-specific formatting, A/B variant generation
3. **Multicam automation** (month 3-4) — sync by audio, auto-switch by speaker, stringout from multicam source
4. **Full editing assistance** (month 4-6) — caption generation, color analysis, audio normalization, AI generation, cloud integration
5. **Team workflows** (month 6-12) — shared workspaces, collaborative editing, enterprise features

**Distribution channels**:
- Adobe Exchange Marketplace — primary discovery for Premiere users (40,000+ monthly active plugin searches)
- Mac App Store — primary discovery for FCP users
- Direct download from website — for users who want to avoid marketplace review delays, enterprise deployments
- Blackmagic Design partner program — explore co-marketing for Resolve

**Content marketing**:
- YouTube tutorials demonstrating real workflows (selects from interview footage, ad creation from raw clips, multicam assembly)
- Comparison videos showing manual workflow vs. agent-assisted workflow (side-by-side, timed)
- Case studies with beta testers showing actual time savings
- Blog posts on post-production workflow optimization (SEO for "premiere pro workflow automation," "automate video editing," etc.)
- Guest appearances on post-production podcasts (Editors Lounge, Art of the Cut, The Rough Cut)

**Community**:
- Discord community for users: channels for #general, #help, #feature-requests, #bugs, #premiere, #resolve, #fcp, #showcase
- Beta testing channel with early access to new features
- Feature request voting (Canny or similar) to prioritize development
- Monthly office hours (live stream) demonstrating new features and taking questions

**Pricing psychology**:
- Free tier must be useful enough to demonstrate value but limited enough to motivate upgrade
- Pro tier at $29/month is positioned below Adobe CC cost ($55/month) and above single-purpose tools ($8-16/month)
- Annual pricing ($249/year = $20.75/month) rewards commitment with meaningful savings
- Team tier at $49/user/month targets post-production houses where per-editor cost is a line item on project budgets
- 14-day free trial of Pro tier, no credit card required — remove all friction from first experience

---

## Support, Customer Service, and Community

### Support Tiers

Professional editors working under deadline pressure need reliable, fast support. The support structure is tiered to match the severity of the user's situation and their subscription level.

| Tier | Response Time | Channels | Included With | Escalation Path |
|------|---------------|----------|---------------|-----------------|
| Community | Best effort (typically < 24h from community members, < 48h from staff) | Discord community, public forums, knowledge base | Free tier | Community moderators can flag issues for staff review |
| Standard | 48 hours (business hours, M-F) | Email (ticketing system), Discord priority channel | Pro tier | Support agent can escalate to engineering for P1/P2 issues |
| Priority | 4 hours (business hours, M-F 9am-6pm PT) | Email + private Slack Connect channel | Team tier | Direct access to senior support engineer, can escalate to on-call |
| Enterprise | 1 hour (24/7, including weekends and holidays) | Dedicated Slack workspace, phone hotline, screen-share sessions | Enterprise agreement | Named account engineer, direct engineering escalation, incident post-mortems |

### Support Channels

**Email support**: support@wideframe.com routed to a ticketing system (Linear for engineering integration, or Zendesk for dedicated support tooling). Every email generates a ticket with auto-assigned priority based on tier and keyword analysis. Users receive an auto-reply with ticket number and expected response time. All ticket history is searchable and linked to user accounts.

**Discord community server**: The primary gathering place for users. Channel structure:

| Channel | Purpose | Moderation |
|---------|---------|------------|
| #announcements | Product updates, new releases, maintenance windows | Staff-only posting |
| #general | General discussion, tips, workflow sharing | Light moderation |
| #help | User questions, troubleshooting | Staff monitors daily, community helps |
| #feature-requests | Feature suggestions with discussion | Staff reads all, responds weekly |
| #bugs | Bug reports with reproduction steps | Staff triages within 24h |
| #premiere | Premiere Pro-specific discussion | Staff + power users |
| #resolve | DaVinci Resolve-specific discussion | Staff + power users |
| #fcp | Final Cut Pro-specific discussion | Staff + power users |
| #showcase | User work made with Agent assistance | Light moderation, positive tone |
| #beta | Early access builds, beta feedback | Verified beta testers only |
| #off-topic | Non-product discussion | Standard moderation |

**In-app feedback**: A "Report Issue" button in the plugin's Settings panel. When clicked:
1. The plugin collects a debug bundle: plugin version, backend version, NLE name and version, OS version, last 50 log lines (sanitized — no API keys, no file paths, no conversation content), and current workspace state summary (number of files, sequence count, active jobs).
2. The user sees a form with fields for: issue description (free text), severity (dropdown: "Blocking my work," "Annoying but I can work around it," "Minor/cosmetic," "Feature request"), and an optional screenshot attachment.
3. On submit, the debug bundle and user description are packaged into an email and opened in the user's default mail client, pre-addressed to support@wideframe.com. The user reviews the email before sending — nothing is sent without their explicit action.
4. Alternatively, the user can copy the debug bundle to clipboard and paste it into a Discord #bugs message.

**Documentation / knowledge base**: A self-service documentation site (likely hosted on a static site generator like Mintlify or Docusaurus) covering:
- Getting started guides per NLE (Premiere, Resolve, FCP)
- Workflow tutorials (selects, stringouts, multicam, ad creation, captions)
- API key setup guides for each service (Claude, Gemini, AssemblyAI, ElevenLabs, OpenAI)
- Cloud storage connection guides (Dropbox, Google Drive, Frame.io, Backblaze)
- Troubleshooting guides for common issues (backend won't start, NLE plugin doesn't appear, analysis fails)
- FAQ covering pricing, licensing, data privacy, and supported NLE versions
- Changelog with per-version release notes

### Issue Triage Process

Every reported issue follows a structured triage process:

1. **Submission**: User reports issue via email, in-app feedback, or Discord #bugs channel.

2. **Auto-categorization**: The ticketing system applies initial labels based on content:
   - NLE: Premiere / Resolve / FCP / Not NLE-specific
   - Component: Plugin UI / Backend / Analysis / Transcription / Generation / Cloud / Workspace / Sequence / Export
   - Platform: macOS / Windows / Both

3. **Severity classification**: A support engineer assigns severity within the SLA response window:

   | Severity | Criteria | Response SLA | Resolution Target | Examples |
   |----------|----------|--------------|-------------------|----------|
   | **P0 (Critical)** | Plugin causes NLE crash, data loss, or security vulnerability. Multiple users affected. | 1 hour | 4 hours (hotfix) | Plugin crashes Premiere on launch; user's .prproj is corrupted after export; API keys exposed in log files |
   | **P1 (High)** | Core feature completely broken, no workaround available. User cannot complete their editing task. | 4 hours | 24 hours | Analysis always fails; sequences won't export; backend won't start on macOS Sonoma |
   | **P2 (Medium)** | Feature degraded or broken, but workaround exists. User can complete their task with extra steps. | 24 hours | 1 week | Multicam sync produces wrong offset for some clips; captions misaligned by 0.5s; workspace browser doesn't show nested folders |
   | **P3 (Low)** | Cosmetic issue, minor inconvenience, or enhancement request. Does not block work. | 72 hours | Next minor release | Chat message formatting is off; progress bar doesn't update smoothly; "would be nice if..." requests |

4. **P0/P1 escalation**: Critical and high-severity issues trigger immediate escalation:
   - Automated alert to on-call engineer via PagerDuty or Opsgenie
   - Slack notification to #incidents channel
   - Engineering lead is looped in for P0 issues
   - Status page updated if the issue affects multiple users
   - User receives a personal response acknowledging the issue and providing an ETA

5. **Resolution and closure**: After fix is deployed:
   - User is notified with the resolution and the version containing the fix
   - Ticket is marked resolved; auto-closed after 7 days if no further response
   - Root cause analysis documented for P0/P1 issues
   - Post-mortem published internally (and externally if the issue was public-facing)

6. **Tracking and reporting**:
   - All issues tracked in project management tool with public-facing status page (e.g., status.wideframe.com)
   - Weekly support metrics: ticket volume, MTTR (mean time to resolution), satisfaction scores, top issue categories
   - Monthly support review: identify recurring issues, prioritize systemic fixes, update documentation for common problems

### Bug Bounty and Responsible Disclosure

**Security vulnerability reporting**:
- Report to security@wideframe.com with a description of the vulnerability, reproduction steps, and potential impact
- Responsible disclosure policy published on the website and linked from the plugin's Settings panel
- Acknowledgment of receipt within 24 hours
- Assessment and initial response within 72 hours
- Resolution target: 30 days for critical vulnerabilities, 90 days for non-critical

**Scope of responsible disclosure**:
- In scope: plugin code (UXP, Python, Swift), backend server, REST/WebSocket API, authentication flows, credential storage, file path handling, sandbox escape vectors
- Out of scope: third-party APIs (Claude, Gemini, AssemblyAI), NLE host applications, operating system vulnerabilities

**Recognition**:
- No monetary bounty initially (typical for early-stage products)
- Security researchers credited in changelog and acknowledgment page (with permission)
- Swag and extended Pro tier access for significant findings
- As the product matures and revenue allows, transition to a monetary bounty program ($100-$5,000 based on severity)

### Community Building

**Discord community**: The primary community touchpoint. Moderated by team members (founders respond personally during early months, then hired community managers as scale requires). Goals: create a space where professional editors share workflows, help each other, and feel invested in the product's direction.

**Beta testing program**: Active community members who report bugs, suggest features, and participate in discussions are invited to the beta channel. Benefits:
- Early access to new features (1-2 weeks before general release)
- Direct feedback channel to the engineering team
- Credited as beta testers in release notes
- Extended Pro tier access during beta participation

**Feature voting**: A public roadmap with upvote system (Canny, Productboard, or similar). Users can:
- Submit feature requests with descriptions and use cases
- Upvote existing requests to signal demand
- Comment on requests to add context or alternative approaches
- See status updates when features move from "Under Review" to "Planned" to "In Progress" to "Released"
- The engineering team uses vote counts as one input (not the only input) for prioritization

**User showcase**: A channel and website section highlighting creative work made with Agent assistance. Users submit their projects (with permission), and the team writes brief case studies: what was the project, how did Agent help, what was the time savings. Benefits:
- Social proof for potential users
- Recognition for existing users
- Real-world workflow documentation that doubles as marketing content

**Monthly updates**: Email newsletter (opt-in, not mandatory) with:
- New features released in the past month
- Tips and workflow tricks from the team
- Community highlights (showcase, helpful Discord contributions)
- Upcoming features and roadmap updates
- Links to new documentation and tutorials
- Unsubscribe link in every email (CAN-SPAM compliant)

**Office hours**: Monthly live stream (YouTube, Twitch, or Discord Stage) where the team:
- Demonstrates new features with real footage
- Takes live questions from the audience
- Shows behind-the-scenes of feature development
- Invites power users to share their workflows
- Recorded and posted to YouTube for async viewing

---

## Data Migration from Wideframe to Plugin Architecture

### Migration Scope

Existing Wideframe users have accumulated data across multiple storage layers. A complete migration must account for all of the following:

| Data Category | Storage Location | Volume (Typical) | Migration Complexity |
|---------------|-----------------|-------------------|---------------------|
| Workspaces | `~/Documents/Wideframe/` | 5-50 workspaces, 100MB-10GB (mostly symlinks) | Low — directory structure is compatible |
| Sequence files | `[workspace]/sequences/*.wfseq.json` | 10-200 files, 1-50MB | None — format is identical |
| Analysis cache | `[workspace]/analysis/` | 50-500 files, 10-100MB | None — cache key format is identical |
| Transcription cache | `[workspace]/analysis/transcripts/` | 10-100 files, 5-50MB | None — format is identical |
| BRIEF.md files | `[workspace]/BRIEF.md` | 1 per workspace, < 1MB | None — plain markdown |
| API keys | CalUI internal storage | 3-8 keys | Medium — storage mechanism changes |
| Cloud OAuth tokens | CalUI internal storage | 0-4 tokens | Medium — token format may differ |
| Conversation history | CalUI session storage | 10-500 sessions, 10-200MB | Medium — session format conversion |
| User preferences | CalUI settings storage | < 1MB | Low — map to new settings schema |
| Bin symlinks | `[workspace]/bins/` | 10-200 symlinks per workspace | None — symlinks are filesystem-native |
| Rendered outputs | `[workspace]/renders/` | 0-50 files, potentially multi-GB | None — files stay in place |

### Migration Strategy

#### Workspaces

**Full compatibility, zero migration**. The plugin backend uses the exact same workspace directory structure as Wideframe:

```
[workspace root]/
├── source/          # Symlinked source media — identical structure
├── bins/            # Editorial bins — identical structure
├── sequences/       # .wfseq.json files — identical format
├── analysis/        # Content analysis + transcripts — identical cache format
├── renders/         # Exported deliverables — untouched
└── BRIEF.md         # Workspace brief — plain markdown
```

The abstract timeline model (`.wfseq.json`) is the same data structure in both systems. No schema changes, no field renames, no version bumps. A sequence created in Wideframe opens identically in the plugin backend.

The analysis cache is keyed by file content hash (SHA-256 of the first 64KB + file size + modification time). This key format is identical between Wideframe and the plugin backend. Analysis results generated in Wideframe are immediately available to the plugin without re-analysis.

**Workspace directory**: The plugin defaults to `~/Documents/Wideframe/` as its workspace root — the same directory Wideframe uses. If the user has customized the workspace directory in Wideframe, the migration flow detects this and offers to use the same custom path.

#### API Keys

**Migration path**: Wideframe stores API keys in its own application support directory (likely as encrypted JSON or in the macOS Keychain under CalUI's access group). The plugin stores keys exclusively in macOS Keychain under the `com.wideframe.agent.*` access group.

Migration steps:
1. Plugin's first-run setup checks for existing Wideframe key storage
2. If keys are found: "I found API keys from your Wideframe installation. Import them?" with a list of detected keys (service names only, not key values)
3. If user approves: keys are read from Wideframe's storage, validated against each service's API, and written to Keychain
4. If validation fails for any key (expired, revoked): user is prompted to enter a new key for that service
5. After successful import: offer to delete keys from Wideframe's old storage location (optional — user may want to keep both apps running)

On Windows (for Resolve): keys migrate from Wideframe's storage to Windows Credential Manager using the same validation flow.

#### Conversation History

**Session format conversion**: Wideframe's conversation history may use a different internal format (message schema, metadata fields, storage structure) than the plugin backend. Migration converts old sessions to the new format:

1. Read all session files from Wideframe's session storage directory
2. Parse each session: extract messages (user and agent), timestamps, referenced files, workspace associations
3. Convert to the plugin's session schema: map message roles, normalize timestamps, resolve file paths
4. Write converted sessions to the plugin's session database
5. Validate: spot-check 5 random sessions by loading them in the session history panel

Converted sessions are fully searchable via the plugin's session search (`sessions search <query>`). The search index is rebuilt after migration to include all imported sessions.

**Data that may not survive migration**:
- In-flight job state (jobs that were running when Wideframe last closed) — these are re-submittable, not resumable
- UI state (panel positions, sidebar width, scroll position) — reset to defaults in the new UI
- Notification preferences — reset to defaults, user reconfigures

#### Cloud Service Tokens

**OAuth tokens**: Migration depends on storage format:

| Scenario | Migration Action |
|----------|-----------------|
| Tokens stored in macOS Keychain with compatible access group | Tokens carry over automatically — the plugin reads from the same Keychain |
| Tokens stored in Keychain with CalUI-specific access group | Plugin reads tokens from CalUI's access group, re-stores under its own access group |
| Tokens stored in application files (encrypted JSON) | Plugin reads, decrypts, validates, and re-stores in Keychain |
| Tokens expired or revoked | User re-authenticates via OAuth flow (one-time per service) |

For each cloud service (Dropbox, Google Drive, Frame.io, Backblaze B2):
1. Attempt to read token from Wideframe's storage
2. Validate token by making a lightweight API call (e.g., `/2/users/get_current_account` for Dropbox)
3. If valid: store in plugin's Keychain entry, show "Connected" in Settings
4. If invalid: show "Needs reconnection" with a one-click OAuth re-authentication button

### Migration UX

The migration flow is triggered on first launch of the plugin when an existing Wideframe installation is detected:

**Step 1: Detection**
- Plugin scans for Wideframe's workspace directory (`~/Documents/Wideframe/`)
- Checks for Wideframe's application support directory (`~/Library/Application Support/CAL/`)
- If neither found: skip migration entirely, proceed to normal first-run setup
- If found: proceed to step 2

**Step 2: Prompt**
```
┌─────────────────────────────────────────────────┐
│  Welcome to Agent for [Premiere/Resolve/FCP]    │
│                                                 │
│  I found an existing Wideframe installation     │
│  with:                                          │
│    • 12 workspaces                              │
│    • 847 analysis results                       │
│    • 34 conversation sessions                   │
│    • 5 API keys                                 │
│    • 2 cloud service connections                │
│                                                 │
│  Would you like to import this data?            │
│                                                 │
│  [Import Everything]  [Choose What to Import]   │
│                          [Start Fresh]          │
└─────────────────────────────────────────────────┘
```

**Step 3: Import (if chosen)**
- Progress bar with per-category status: "Importing workspaces... (3 of 12)"
- Each category shows a checkmark when complete
- Migration is fast — mostly filesystem reads and Keychain operations (< 30 seconds for typical installations)
- If any category fails: show error for that category, continue with remaining categories, allow retry later from Settings

**Step 4: Completion**
```
┌─────────────────────────────────────────────────┐
│  Migration Complete                             │
│                                                 │
│  ✓ 12 workspaces imported                       │
│  ✓ 847 analysis results available               │
│  ✓ 34 conversation sessions searchable          │
│  ✓ 5 API keys validated and stored              │
│  ✓ 2 cloud services connected                   │
│                                                 │
│  Your data is exactly where you left it.        │
│  Wideframe workspaces are shared — changes      │
│  in either app are visible in both.             │
│                                                 │
│                        [Get Started →]          │
└─────────────────────────────────────────────────┘
```

**Step 5: Post-migration**
- User enters the main plugin interface with all workspaces visible in the workspace browser
- A one-time tooltip: "Your Wideframe workspaces are here. Open one to pick up where you left off."
- Settings panel shows all imported API keys and cloud connections with validation status

### Backward Compatibility

**Plugin reads Wideframe workspaces**: Always maintained. The plugin backend is a strict superset of Wideframe's workspace capabilities. Any workspace created in Wideframe opens in the plugin without conversion.

**Wideframe reads plugin workspaces**: Best effort. The plugin may add new features that extend the workspace format:
- New fields in `.wfseq.json` (e.g., NLE-specific metadata, linked NLE project path): Wideframe ignores unknown fields gracefully (JSON parsing skips unrecognized keys)
- New directories in workspace structure (e.g., `nle-state/` for NLE project snapshots): Wideframe ignores unknown directories
- New analysis types (e.g., NLE-specific clip analysis): Wideframe ignores unknown analysis files

If a user edits a workspace in the plugin and then opens it in Wideframe, no data is lost. Plugin-specific data is invisible to Wideframe but preserved on disk.

**Dual usage**: A user can run both Wideframe standalone and NLE plugins simultaneously. They share the same workspaces directory. Concurrency considerations:
- Workspace files (BRIEF.md, analysis cache) are not locked — both apps can read simultaneously without conflict
- Sequence files: if both apps edit the same sequence simultaneously, the last writer wins. This is an unlikely scenario (the user would be editing the same sequence in two interfaces at once), but if it occurs, the workspace's file modification time resolves the conflict
- Analysis cache: both apps check the cache before submitting analysis jobs. If Wideframe is analyzing a file, the plugin skips it (cache hit on next check). No duplicate work.
- Backend server: if both apps need a backend, they can share one instance (same API contract) or run separate instances on different ports. The plugin backend detects an existing backend on the expected port and connects to it rather than spawning a duplicate.

### Rollback

If migration causes issues, the user can rollback:
1. Settings > Migration > "Revert to Fresh Installation"
2. This removes imported API keys from Keychain (original Wideframe keys are untouched), clears the plugin's session database, and resets preferences to defaults
3. Workspaces are not affected — they were never copied, only referenced
4. The user can re-run migration at any time from Settings > Migration > "Import from Wideframe"

---

## Performance Benchmarking Methodology

### Benchmark Suite

A standardized test suite that runs against defined scenarios on defined hardware, producing comparable numbers across versions. Every benchmark measures a specific user-perceptible latency or resource cost.

#### Startup and Connection Benchmarks

| Benchmark | Description | Target | Measurement Method |
|-----------|-------------|--------|--------------------|
| Backend cold start | Backend process launch to first successful `/health` response | < 2s | Timer from `subprocess.Popen()` to first HTTP 200 on `/health` endpoint |
| Backend warm start (reconnect) | Plugin reconnects to already-running backend | < 500ms | Timer from WebSocket `connect()` to `health.pong` message received |
| Plugin panel open (Premiere) | UXP panel first meaningful paint after user clicks Window > Extensions > Agent | < 500ms | Timer from panel `show` event to `DOMContentLoaded` + first chat message rendered |
| Plugin panel open (FCP) | Workflow Extension first meaningful paint after user clicks sidebar icon | < 500ms | Timer from extension activation to SwiftUI `onAppear` + first view rendered |
| Plugin panel open (Resolve) | Companion app window visible and connected after launch | < 1s | Timer from process spawn to window visible + WebSocket connected |
| Backend health check round-trip | Latency of a single `/health` request-response cycle | < 50ms | Average of 100 consecutive health checks, measured from request send to response received |

#### Timeline Operations

| Benchmark | Description | Target | Measurement Method |
|-----------|-------------|--------|--------------------|
| Timeline read (small) | Read 20-clip NLE timeline into abstract model | < 1s | Timer from API request to complete abstract model returned |
| Timeline read (medium) | Read 100-clip NLE timeline into abstract model | < 3s | Same |
| Timeline read (large) | Read 500-clip NLE timeline into abstract model | < 5s | Same |
| Timeline read (stress) | Read 2000-clip NLE timeline into abstract model | < 15s | Same, with memory profiling |
| Timeline write (small) | Write 10-clip abstract model to NLE timeline | < 2s | Timer from API request to all clips visible in NLE |
| Timeline write (medium) | Write 50-clip abstract model to NLE timeline | < 8s | Same |
| Timeline write (large) | Write 100-clip abstract model to NLE timeline | < 15s | Same |

#### File Generation

| Benchmark | Description | Target | Measurement Method |
|-----------|-------------|--------|--------------------|
| .prproj generation (small) | Generate .prproj from 10-clip sequence | < 1s | Timer from request to valid file on disk (validated by `prproj validate`) |
| .prproj generation (medium) | Generate .prproj from 50-clip sequence | < 2s | Same |
| .prproj generation (large) | Generate .prproj from 100-clip sequence | < 3s | Same |
| .prproj generation (stress) | Generate .prproj from 500-clip sequence | < 10s | Same, with memory profiling |
| FCPXML generation (small) | Generate FCPXML from 10-clip sequence | < 500ms | Timer from request to valid XML on disk (validated against DTD) |
| FCPXML generation (medium) | Generate FCPXML from 50-clip sequence | < 1s | Same |
| FCPXML generation (large) | Generate FCPXML from 100-clip sequence | < 2s | Same |
| FCPXML generation (stress) | Generate FCPXML from 500-clip sequence | < 8s | Same, with memory profiling |
| .prproj edit operation | Single `prproj edit` mutation on a 100-clip project | < 500ms | Timer from request to mutated file on disk + validation pass |

#### LLM and AI Operations

| Benchmark | Description | Target | Measurement Method |
|-----------|-------------|--------|--------------------|
| LLM first token | Time to first streamed token from Claude for a typical editing request | < 2s | Timer from user message send to first `content_block_delta` event |
| LLM full response (simple) | Complete response for "add a cross dissolve between clip 1 and 2" | < 5s | Timer from send to `message_stop` event |
| LLM full response (complex) | Complete response for "analyze this footage and build a 60-second highlight reel" | < 30s | Timer from send to `message_stop` (excludes analysis job time) |
| Analysis batch submit | Submit 10 files for content analysis | < 500ms | Timer from request to all job IDs returned |
| Transcription batch submit | Submit 10 files for transcription | < 500ms | Same |

#### UI Responsiveness

| Benchmark | Description | Target | Measurement Method |
|-----------|-------------|--------|--------------------|
| Chat message append | Render one new chat message in the conversation view | < 100ms | Timer from message received via WebSocket to DOM update complete (measured via `requestAnimationFrame` callback) |
| Chat message stream | Render streamed tokens at 100 tokens/second without dropped frames | 60fps sustained | Frame timing via `performance.now()`, no frame exceeds 16.7ms |
| Workspace browser load | Load workspace tree with 500 files across 20 directories | < 500ms | Timer from workspace selection to tree fully rendered |
| Sequence preview render | Render thumbnail strip for a 50-clip sequence | < 2s | Timer from sequence load to all thumbnails visible |
| Settings panel open | Open Settings panel from any state | < 200ms | Timer from click to panel fully rendered |

#### Resource Usage

| Benchmark | Description | Target | Measurement Method |
|-----------|-------------|--------|--------------------|
| Memory baseline | Backend RSS after startup with no active workspaces | < 200MB | `ps -o rss` sampled 10s after startup |
| Memory loaded (small) | Backend RSS with 1 active workspace (20 files) | < 300MB | Same, after workspace load |
| Memory loaded (medium) | Backend RSS with 5 active workspaces (200 files total) | < 500MB | Same |
| Memory loaded (large) | Backend RSS with 20 active workspaces (1000 files total) | < 800MB | Same |
| Memory during analysis | Peak backend RSS during 10-file analysis batch | < 1GB | Peak RSS tracked via `tracemalloc` during batch |
| CPU idle | Backend CPU usage when no operations are running | < 1% | `top -l 5` average over 30 seconds of idle |
| CPU during chat | Backend CPU usage during streamed LLM response | < 25% (single core) | Same, during active streaming |
| Disk usage (backend) | Backend installation size on disk | < 500MB | `du -sh` of backend directory |
| Disk usage (plugin) | Plugin package size | < 50MB per NLE | `du -sh` of installed plugin directory |

### Baseline Hardware

All benchmarks are recorded on two hardware tiers:

**Minimum specification** (the floor — the product must be usable on this hardware):
- Apple M1, 8GB RAM, 256GB SSD
- macOS 14 Sonoma or later
- Premiere Pro 2025 / DaVinci Resolve 19 / Final Cut Pro 11
- 50% disk space used, 10+ Chrome tabs open, NLE project with 100+ clips (realistic user environment)

**Recommended specification** (the target — the product should feel responsive on this hardware):
- Apple M1 Pro or better, 16GB RAM, 512GB SSD
- macOS 15 Sequoia or later
- Latest NLE versions
- Same "realistic user environment" conditions

**Windows minimum** (for Resolve plugin):
- Intel i7-10700 / AMD Ryzen 7 5800X, 16GB RAM, NVMe SSD
- Windows 11
- DaVinci Resolve Studio 19

Benchmarks run on minimum spec produce the numbers reported in the "Target" column. Recommended-spec benchmarks are tracked separately and expected to be 30-50% faster.

### Regression Detection

Performance regressions are detected automatically in the CI pipeline:

1. **Benchmark execution**: The full benchmark suite runs on every PR merge to the main branch. Results are stored in a time-series database (InfluxDB, or simple JSON files in the repo).

2. **Regression thresholds**:
   | Regression Level | Threshold | Action |
   |-----------------|-----------|--------|
   | No regression | < 5% slower than 10-run rolling average | Green — merge proceeds |
   | Warning | 5-15% slower | Yellow — merge proceeds, notification to #performance Slack channel |
   | Regression | 15-30% slower | Orange — merge blocked, requires justification comment from author |
   | Critical regression | > 30% slower | Red — merge blocked, requires approval from engineering lead |

3. **Noise filtering**: Benchmarks are inherently noisy (OS scheduler, thermal throttling, background processes). To reduce noise:
   - Each benchmark runs 5 times; the median is used (not the mean, which is sensitive to outliers)
   - Regression is measured against a 10-run rolling average (not a single previous run)
   - System load is checked before benchmark execution; runs are skipped if load average > 2.0
   - Benchmarks run on dedicated CI hardware (not shared runners) to minimize variance

4. **Performance dashboard**: A Grafana dashboard (or equivalent) plots benchmark results over time:
   - One panel per benchmark category (startup, timeline, generation, UI, resources)
   - Trend lines with regression threshold markers
   - Drill-down from dashboard to specific PR that introduced a change
   - Weekly automated report emailed to engineering team summarizing trends

5. **Performance budget**: Each component has a fixed performance budget that cannot be exceeded without explicit approval:
   - Backend cold start: 2s budget. If a feature would push this to 2.5s, it must find 0.5s of optimization elsewhere or justify the regression.
   - .prproj generation: 3s budget for 100 clips. Exceeding this blocks the feature.
   - Plugin panel open: 500ms budget. UI framework changes that exceed this are rejected.

### Profiling Tools

When a regression is detected or a feature is being optimized, the following profiling tools are used:

**Python backend**:
- `cProfile` — deterministic profiling for identifying hot functions. Run with `python -m cProfile -o profile.prof server.py`, analyze with `snakeviz profile.prof`.
- `py-spy` — sampling profiler that can attach to a running backend process without restarting it. Produces flame graphs showing where CPU time is spent. Useful for profiling under realistic load.
- `tracemalloc` — memory profiling. Enabled via environment variable (`PYTHONTRACEMALLOC=1`). Snapshots taken at key points (startup, after workspace load, during analysis) and compared to identify memory leaks.
- `line_profiler` — line-by-line timing for critical functions (sequence builder, .prproj generator, FCPXML serializer). Enabled per-function with `@profile` decorator during development.

**JavaScript (UXP panel / web UI)**:
- Chrome DevTools Performance tab — timeline recording of rendering, scripting, and painting. Identifies long tasks that block the main thread.
- `performance.mark()` / `performance.measure()` — custom timing markers embedded in plugin code for specific operations (message render, workspace tree build, settings panel open).
- Memory tab — heap snapshots to identify memory leaks in long-running panel sessions (user has panel open for 8 hours of editing).

**Swift (FCP Workflow Extension)**:
- Xcode Instruments — Time Profiler for CPU hotspots, Allocations for memory usage, Leaks for retain cycles, Network for HTTP/WebSocket profiling.
- `os_signpost` — custom signposts for measuring specific operations in the SwiftUI lifecycle.
- XCTest `measure` blocks — automated performance tests that run in CI and fail if exceeding thresholds.

**Cross-component tracing**:
- Every API request includes a `request_id` header (UUID) that propagates through logs across the plugin, backend, and NLE adapter layers.
- Structured JSON logs include `request_id`, `component`, `operation`, `duration_ms`, and `status`.
- A log aggregation tool (or simple `jq` queries on log files) can trace a single user action from "user clicked send" through "LLM response received" through "timeline updated in NLE" with timing at each hop.

---

## Analytics and Usage Insights (Privacy-Respecting)

### Philosophy

The product's analytics design starts from a position of zero data collection and builds up deliberately, with user consent at every step. This is not a compromise — it is a competitive advantage. Professional editors handle sensitive media (unreleased films, confidential corporate content, legal depositions, medical recordings). An editing tool that phones home with usage data is a non-starter for many professional environments. The analytics system is designed so that a user who never opts in loses zero functionality and receives zero nagging.

**Core principles**:
1. **No telemetry by default.** The plugin collects and sends zero usage data out of the box. No analytics SDK is loaded. No tracking pixels. No network requests to analytics endpoints. The only outbound network traffic is to the LLM and media analysis APIs that the user explicitly configured.
2. **Opt-in only.** Users can choose to share anonymous usage data to help improve the product. The opt-in is a single toggle in Settings, not a dark pattern buried in onboarding.
3. **Transparent.** If opted in, the user can view exactly what data is being sent at any time (Settings > Analytics > View Data). The data is human-readable JSON, not obfuscated binary blobs.
4. **Local-first.** Even when opted in, raw events are processed locally. Only aggregated, anonymized summaries are transmitted. No individual events leave the machine.
5. **Revocable.** The user can opt out at any time. Opting out immediately stops data transmission. Local event data can be deleted separately (Settings > Analytics > Delete Local Data).

### What Can Be Collected (Opt-In Only)

If the user explicitly opts in, the following anonymous data points are collected:

**Feature usage frequency**:
- Which workflows are used: selects, stringouts, multicam sync, ad creation, caption generation, analysis, transcription, AI generation, cloud storage, NLE export
- Frequency per workflow: daily/weekly/monthly counts
- Not collected: what the user said, what the agent responded, what files were involved, what the output looked like

**NLE distribution**:
- Which NLE the plugin is installed in (Premiere, Resolve, FCP)
- NLE version number
- Not collected: NLE project names, file paths, media pool contents

**Error rates by component**:
- Which operations fail most often (e.g., "analysis failed 3 times this week, transcription failed 0 times")
- Error categories (network timeout, API error, file not found, out of memory)
- Not collected: error messages (which could contain file paths or user content), stack traces (which could contain file paths)

**Performance metrics**:
- Latency percentiles for key operations (p50, p90, p99 for: backend startup, LLM first token, analysis submit, .prproj generation)
- Not collected: raw timing data, individual operation traces

**Session metadata**:
- Average session duration (rounded to nearest 5 minutes)
- Sessions per week (count only)
- Not collected: session timestamps, session content, when the user is active

**Workspace scale indicators**:
- Number of workspaces (count only)
- Average number of source files per workspace (rounded to nearest 10)
- Not collected: workspace names, file names, file paths, file sizes, BRIEF.md content

### What Is NEVER Collected

Regardless of opt-in status, the following data is architecturally prevented from leaving the user's machine. There is no code path that transmits this data, and the local aggregation process explicitly strips it before summarization.

- **Media content**: No frames, audio, thumbnails, or any derivative of the user's media files
- **File names and file paths**: No source file names, workspace paths, project paths, or rendered output paths
- **Conversation text**: No user messages, agent responses, or any text from chat sessions
- **API keys and credentials**: No Claude key, Gemini key, cloud OAuth tokens, or any authentication material
- **Cloud storage file listings**: No Dropbox file names, Google Drive folder structures, Frame.io project names
- **User-identifiable information**: No name, email address, IP address, MAC address, or hardware serial number
- **BRIEF.md content**: No workspace descriptions, editing instructions, or creative direction
- **Sequence content**: No clip names, timecodes, track layouts, marker text, or caption text
- **Analysis results**: No content analysis summaries, transcripts, or timestamps
- **NLE project information**: No project names, sequence names, bin structures, or media pool contents

### Implementation

**Opt-in prompt**: After 7 days of active usage (not 7 calendar days — the user must have actually used the plugin on 3+ days), a non-intrusive prompt appears once in the chat panel:

```
┌─────────────────────────────────────────────────┐
│  Help us improve Agent                          │
│                                                 │
│  Share anonymous usage data so we can focus on  │
│  the features you use most. You can review      │
│  exactly what's shared and disable this at any  │
│  time in Settings.                              │
│                                                 │
│  [View What's Shared]  [Enable]  [No Thanks]    │
└─────────────────────────────────────────────────┘
```

- "View What's Shared" opens Settings > Analytics > View Data, showing a sample JSON payload
- "Enable" turns on analytics, shows a confirmation, and the prompt never appears again
- "No Thanks" dismisses the prompt permanently. It never appears again. No reminder, no re-prompt, no guilt trip.

**Local event collection (when opted in)**:
- Usage events are logged locally as JSON lines to `~/.wideframe/analytics/events.jsonl`
- Events are minimal: `{"event": "workflow_used", "workflow": "selects", "timestamp": "2025-03-15T14:00:00Z"}`
- Events accumulate throughout the day. The file is rotated daily (yesterday's events are deleted after aggregation).
- No events are written if the user has not opted in. The event logging code checks the opt-in flag before writing.

**Daily aggregation**:
- Once per day (at backend startup, or at midnight if the backend is running), a local aggregation process reads the day's events and produces a summary:
  ```json
  {
    "period": "2025-03-15",
    "installation_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "nle": "premiere",
    "nle_version": "26.1",
    "os": "macos",
    "os_version": "15.3",
    "plugin_version": "2.3.1",
    "workflows_used": {"selects": 3, "multicam": 1, "analysis": 5, "transcription": 2},
    "errors": {"analysis": 1, "transcription": 0},
    "performance_p50_ms": {"backend_start": 1800, "llm_first_token": 1500, "prproj_gen": 2200},
    "session_count": 2,
    "avg_session_minutes": 45,
    "workspace_count": 8,
    "avg_source_files_per_workspace": 30
  }
  ```
- The summary is the only data that leaves the machine. Individual events are discarded after aggregation.

**Transmission**:
- Summaries are sent via HTTPS POST to `https://analytics.wideframe.com/v1/report`
- The request includes the `installation_id` (a random UUID generated at first opt-in, stored locally, not linked to any account or email)
- No cookies, no browser fingerprinting, no tracking parameters
- If the request fails (network error, server error), the summary is queued locally and retried at the next aggregation cycle. Queued summaries expire after 7 days.
- The analytics endpoint is a simple data sink — it does not return any data to the client, does not set cookies, and does not track requests by IP.

**User control** (Settings > Analytics):
- Toggle: "Share anonymous usage data" — on/off switch
- "View What's Shared" — opens a panel showing the exact JSON payload that would be sent today. The user can inspect every field.
- "View Collection History" — shows a log of when summaries were sent and whether they succeeded
- "Delete Local Analytics Data" — deletes all local event files and queued summaries. Immediate, irreversible, confirmed with a dialog.
- "Reset Installation ID" — generates a new random UUID, making it impossible to link future summaries to past ones

### Alternative: Local-Only Analytics Dashboard

For users who opt out of sending data (or as a standalone feature regardless of opt-in status), the plugin offers a local-only analytics dashboard that helps users understand their own usage patterns.

**Storage**: Usage metrics are tracked locally in `~/.wideframe/analytics.db` (SQLite database). This database exists regardless of opt-in status — it tracks metrics for the user's own benefit, not for transmission.

**Dashboard** (Settings > Analytics > "My Usage"):
- **Most-used workflows**: Bar chart showing workflow frequency over the past 30 days (selects, multicam, analysis, transcription, ad creation, etc.)
- **Session patterns**: Daily usage heatmap (similar to GitHub contribution graph) showing which days the user actively edited with Agent
- **Average session duration**: Line chart over time, showing whether sessions are getting longer or shorter
- **Analysis and transcription volume**: Cumulative count of files analyzed and minutes transcribed, with daily breakdown
- **Error rate trends**: Line chart showing error frequency by category over the past 30 days. Useful for identifying persistent issues.
- **Workspace activity**: Which workspaces have been most active in the past 30 days (by operation count)
- **Time savings estimate**: Based on average manual time for completed workflows vs. agent-assisted time. This is a rough estimate with clear disclaimers, not a precise measurement.

**Data retention**: Local analytics data is retained for 90 days by default. Users can configure retention period in Settings (30, 60, 90, or 180 days). Older data is automatically pruned.

**Export**: Users can export their local analytics data as CSV or JSON for their own records (e.g., freelancers tracking time spent per project for billing purposes).

This local dashboard is never transmitted. It exists purely for the user's self-awareness and is completely independent of the opt-in analytics system.

---

## Expanded Risk Register: Additional Risks

These risks supplement the 18 risks already documented in the existing Risk Register. They cover business risks, regulatory risks, operational risks, and edge cases identified during deeper architectural analysis.

| # | Risk | Likelihood | Impact | Mitigation | Fallback |
|---|------|-----------|--------|------------|----------|
| 19 | **User adoption failure — professional editors reject AI assistance as unreliable or threatening** | Medium | Critical | Focus on time-saving workflows (selects, stringouts, bin organization) that have clear, measurable ROI. Position the agent as an assistant that handles tedious work, not a replacement for editorial judgment. Launch with a closed beta program of 20-30 working editors across genres (documentary, commercial, social, corporate) to validate value propositions before public launch. Collect and publish testimonials with specific time savings ("saved 6 hours on a 2-hour interview stringout"). | If professional editors reject the tool broadly: pivot to specific niches where adoption friction is lower — podcast editors (highly repetitive workflow), social media teams (high volume, low complexity), corporate video departments (non-editors who need to produce video). These segments are less attached to their manual workflows and more receptive to automation. |
| 20 | **GDPR/CCPA regulatory action for media sent to third-party AI APIs for analysis and transcription** | Low | High | Clear, specific consent at API key setup: "Media files you analyze will be sent to Google (Gemini) and AssemblyAI for processing. These services process your media according to their privacy policies. No media is sent to Wideframe servers." Display data processing agreements (DPAs) from Gemini and AssemblyAI. Maintain a privacy policy that explicitly lists every third-party service that receives user data, what data is sent, and the legal basis for processing. Offer the option to disable cloud analysis entirely (future: local-only ML models). | If regulatory action occurs or enterprise customers require data residency: invest in local analysis models (Whisper for transcription, open-source vision models for content analysis) that run entirely on the user's machine. This eliminates third-party data transfer for sensitive workflows. The local models will be lower quality than cloud models initially but address the compliance requirement completely. |
| 21 | **Claude API deprecation, major pricing change, or terms-of-service change that prohibits the use case** | Low | Critical | Abstract the LLM interface behind a provider-agnostic adapter. The backend communicates with a `LLMProvider` interface that can be implemented for Claude, GPT-4, Gemini, Llama, or any future model. Switching providers requires changing a configuration value, not a code change. Maintain working adapters for at least two providers (Claude primary, Gemini fallback) at all times. Monitor Anthropic's changelog, pricing page, and terms of service weekly. | If Claude becomes unavailable: switch to Gemini or GPT-4 as the primary reasoning model. If all commercial APIs become untenable: invest in local model inference (Llama 3, Mistral) running on the user's machine. Apple Silicon hardware is increasingly capable of running 7B-13B parameter models at acceptable speed. Local inference eliminates API dependency entirely at the cost of reasoning quality. |
| 22 | **Anthropic/Google/OpenAI rate limiting during peak usage causes degraded user experience** | Medium | Medium | Client-side rate limiting: the backend tracks API call frequency and proactively throttles before hitting provider limits. Retry with exponential backoff for transient rate limit errors (429 status codes). Queue non-urgent operations (batch analysis, background transcription) at lower priority than user-facing operations (chat responses, immediate timeline edits). Display rate limit status to the user: "Analysis is queued — high demand on the analysis service. Expected wait: ~2 minutes." | If rate limiting is persistent: degrade gracefully. Queue non-urgent analysis and transcription jobs. Prioritize user-facing chat responses (which use Claude API and are rarely rate-limited at typical usage volumes). For Team/Enterprise tiers, explore dedicated API capacity agreements with Anthropic. For free tier users, implement daily limits that prevent any single user from consuming disproportionate API capacity. |
| 23 | **Market saturation — competitors ship similar NLE plugin AI assistants before launch** | Low | High | Move fast. The Premiere plugin is the MVP — launch it before achieving perfection. Iterate based on real user feedback rather than speculating about features. First-mover advantage in the NLE plugin space is significant because users are reluctant to switch AI tools once they have analysis cache, workspaces, and workflow muscle memory. Focus on depth over breadth: a few workflows done exceptionally well beat many workflows done adequately. | If a competitor launches first: study their product, identify gaps (there will be many — no first version covers everything), and position as the "professional-grade" alternative. If the competitor is consumer-focused (likely), the professional positioning is available. If the competitor covers the same professional workflows: compete on NLE coverage (three NLEs vs. one), cross-NLE value, and workflow depth. Consider strategic partnerships or acquisition discussions. |
| 24 | **Plugin performance degrades NLE responsiveness — users perceive Agent as "slowing down Premiere"** | Medium | High | Strict CPU and memory budgets enforced at the architecture level. The plugin UI runs on the NLE's UI thread but performs zero heavy computation — all processing happens in the backend on a separate process. The plugin's UI thread work is limited to DOM updates and WebSocket message parsing. Backend operations never block the NLE process. A watchdog monitors the plugin's CPU and memory usage; if either exceeds thresholds (5% CPU sustained for > 10s, 200MB RSS for the plugin process), the watchdog logs a warning and optionally restarts the plugin. All heavy work (LLM inference, media analysis, file generation) runs on background threads in the backend, never on the NLE's main thread. | If performance degradation is perceived despite architectural separation: implement a "Minimal Mode" toggle in Settings that disables proactive features (automatic timeline re-reads, background workspace scanning, preemptive analysis suggestions) and reduces WebSocket polling frequency from real-time to 5-second intervals. Minimal Mode makes the plugin nearly invisible to the NLE's performance — it only does work when the user explicitly requests it. Document Minimal Mode as a recommendation for low-spec hardware. |
| 25 | **External drive / NAS / SAN media inaccessible from macOS App Sandbox (FCP App Store version)** | High (FCP) | Medium | Security-scoped bookmarks are the primary mechanism. During onboarding, the FCP plugin prompts the user to select their media directories (including external drives and NAS mount points) via `NSOpenPanel`. Each selected directory produces a security-scoped bookmark that is persisted in the plugin's container and reactivated on subsequent launches. The user only needs to grant access once per directory. Support all standard macOS mount points: `/Volumes/*` (external drives, SMB shares, AFP shares), `~/Library/CloudStorage/*` (iCloud, Dropbox, Google Drive). Test with common NAS vendors (Synology, QNAP) and SAN systems (LumaForge Jellyfish, EditShare). | If specific volume types fail (e.g., certain SMB configurations, APFS-encrypted drives, or NAS vendors with non-standard mount behavior): document the limitation with specific volume types affected. For enterprise users on network storage who cannot use the App Store version: offer the direct-download version (Developer ID distribution) which runs outside the App Sandbox and has unrestricted filesystem access. The direct-download version is functionally identical — it just skips App Sandbox restrictions. |
| 26 | **Multi-monitor DPI scaling breaks plugin UI on mixed-DPI setups** | Medium | Low | Design the UI with relative units exclusively: `em`, `rem`, `%`, and `pt` — never `px` for layout or typography. Test on: single 1x display (legacy), single 2x Retina display (common MacBook), single 4K display at 1.5x scaling (common Windows), dual monitors with mixed DPI (e.g., Retina MacBook + 1080p external monitor). Use the NLE's native UI scaling APIs where available (UXP respects Premiere's UI scaling, SwiftUI handles DPI natively). For the Resolve companion app (web-based), use CSS `@media (resolution: 2dppx)` queries and test with `window.devicePixelRatio`. | If specific DPI configurations produce rendering issues: add a manual scale override in Settings ("UI Scale: Auto / 100% / 125% / 150% / 200%"). This lets users compensate for edge cases that automatic detection misses. Log a bug for each misconfigured DPI scenario and fix upstream. The manual override is a temporary workaround, not a permanent solution. |
| 27 | **NLE API breaking changes in minor or point releases (e.g., Premiere 26.1 breaks a UXP API that worked in 26.0)** | Medium | Medium | Pin the plugin to specific minimum NLE versions and test against each supported version in CI. Maintain a test matrix: Premiere 2024 (25.x), Premiere 2025 (26.x); Resolve 18.x, Resolve 19.x; FCP 10.7, FCP 10.8, FCP 11.x. Subscribe to NLE beta programs (Adobe Prerelease, Apple Seed for Developers) and test against beta NLE releases before they ship publicly. Community reporting: Discord #bugs channel where users can quickly flag "Agent broke after updating Premiere to 26.1.2." Defensive API usage: wrap every NLE API call in try-catch, validate return values, never assume an API that worked yesterday still works today. | If a specific NLE point release breaks the plugin: disable the affected feature with a user-visible notification ("Timeline reading is temporarily unavailable after Premiere 26.1.2. We're working on a fix."). Fall back to file interchange (.prproj generation, FCPXML) for affected operations. Ship a hotfix as quickly as possible (target: 48 hours for P1 breakage). Maintain a "known issues" database keyed by NLE version that automatically routes around broken APIs when a specific NLE version is detected. |
| 28 | **Competitor acquires key open-source technology or standard (e.g., Descript acquires OTIO, Adobe acquires a critical open-source transcription model)** | Low | Medium | Do not depend on any single external library, format, or model for critical functionality. The product maintains its own .prproj generator (not dependent on OTIO for Premiere), its own FCPXML generator (not dependent on third-party libraries), its own abstract timeline model (not dependent on OTIO's data model). Transcription uses multiple providers (AssemblyAI, Gemini) and can add more. Content analysis uses Gemini but can switch to other vision models. No single acquisition can remove a critical capability. | If a critical open-source project changes its license (from open to restrictive) or is acquired and taken proprietary: fork the last open-source version if the product depends on it (check license compatibility). If the dependency was optional (OTIO for cross-NLE migration), remove it and use the product's native generators. If the dependency was core (unlikely given the architectural principle above), reimplement the critical functionality in-house — the abstract timeline model provides a clean interface boundary for reimplementation. |
| 29 | **Backend server flagged as malware by antivirus/security software (common for unsigned local servers on Windows)** | Medium (Windows) | Medium | Code-sign the backend executable with an EV (Extended Validation) code signing certificate on Windows. EV certificates provide immediate SmartScreen reputation — unsigned or OV-signed executables trigger Windows Defender warnings. On macOS, notarize the backend via Apple's notarization service (already required for direct-download distribution). Include the backend in the NLE plugin's installer package so it inherits the installer's code signature trust. On Windows, whitelist the backend's hash in the installer's post-install script. Document expected antivirus interactions and provide a FAQ entry: "My antivirus flagged Agent — is it safe?" | If antivirus false positives persist despite code signing: submit the backend to major antivirus vendors (Windows Defender, Norton, Kaspersky, Bitdefender) for whitelisting. Provide a manual bypass guide in documentation. For enterprise deployments, provide IT administrators with the backend's file hash and code signing certificate thumbprint for pre-approval in group policy. |
| 30 | **User runs out of disk space during workspace operations (large renders, analysis cache accumulation)** | Medium | Medium | Check available disk space before operations that produce large files (renders, .prproj generation, proxy creation). If available space is below a threshold (2x the estimated output size, minimum 1GB), warn the user before proceeding: "This render will produce approximately 2.3GB. You have 1.8GB free. Free up space or choose a different output location." Monitor analysis cache size and offer periodic cleanup: "Your analysis cache is 4.2GB. Purge results older than 90 days?" Symlink-over-copy policy prevents the most common cause of unexpected disk usage (copying multi-GB source files). | If disk space runs out mid-operation: the operation fails gracefully with a clear error message ("Render failed — disk full. 0 bytes remaining on /Volumes/SSD. Free up space and try again."). Partial output files are cleaned up automatically. The user's source media and existing workspace data are never affected — they are read-only during all operations. Offer to identify large files in the workspace that could be deleted (old renders, cached analysis for deleted media). |
| 31 | **Session context window overflow — user's conversation history exceeds Claude's context limit** | Medium | Medium | Implement conversation summarization: when the conversation approaches 80% of the context window, the backend summarizes older messages into a compressed context block. The summary preserves: key decisions made, editing instructions given, workspace and sequence state, file paths referenced, and the user's stated goals. Recent messages (last 20 turns) are kept verbatim. The summary is injected at the start of the context window, giving the LLM access to historical context without consuming the full token budget. Display a subtle indicator when summarization occurs: "Earlier context has been summarized to keep the conversation focused." | If summarization quality is insufficient (the agent "forgets" important context): implement retrieval-augmented generation (RAG) over conversation history. Embed all past messages in a vector database. When the user references something from earlier in the conversation, retrieve the relevant messages and inject them into the context window. This is more complex than summarization but preserves arbitrarily long context without quality degradation. As a simpler fallback: the BRIEF.md system captures the most important context (editing instructions, goals, constraints) and is always included in the context window regardless of conversation length. |
| 32 | **Intellectual property concerns — user worried that their media is used to train AI models** | Low | High | No user media is ever sent to Wideframe servers. All analysis is sent directly from the user's machine to the API providers (Google Gemini, AssemblyAI). Both providers offer data processing agreements that explicitly exclude training on customer data: Google's Gemini API terms state that API data is not used for model training; AssemblyAI's enterprise terms include a no-training clause. Document these guarantees prominently in the privacy policy, FAQ, and onboarding flow. The agent's system prompt and BRIEF.md never leave the user's machine — they are injected into Claude API calls, which are covered by Anthropic's API data policy (API data is not used for training). | If a user requires absolute certainty that no media touches any cloud service: offer a "Local Only" mode (future feature) where content analysis runs on local ML models (no cloud API calls). Transcription can use Whisper locally. Chat reasoning can use local LLMs (Llama, Mistral). This eliminates all external data transfer. Quality will be lower than cloud models, but data sovereignty is absolute. For enterprise customers: provide a signed data processing agreement and offer audit logs showing exactly which files were sent to which APIs and when. |
| 33 | **Accessibility compliance failure — plugin UI is inaccessible to users with disabilities** | Medium | Medium | Design the UI with accessibility from the start, not as an afterthought. Requirements: full keyboard navigation (every control reachable without a mouse), screen reader compatibility (VoiceOver on macOS, NVDA/JAWS on Windows), sufficient color contrast (WCAG 2.1 AA minimum, AAA preferred), resizable text (all text scales with system font size), no information conveyed by color alone (always include text labels or patterns). Test with VoiceOver during development. Include accessibility testing in the QA checklist for every release. | If accessibility issues are discovered post-launch: prioritize fixes as P1 (high severity) — accessibility is not a P3 cosmetic issue. Engage an accessibility consultant for a formal audit. Publish an accessibility statement on the website documenting current compliance level, known limitations, and timeline for remediation. Accept user-reported accessibility issues through the standard support channels with priority routing. |
| 34 | **Localization demand — non-English-speaking editors request localized UI** | Low (initially) | Low | The initial release is English-only. All user-facing strings are externalized into a string table (not hardcoded) from day one, making future localization straightforward. The agent's conversational interface naturally handles multiple languages (Claude responds in the user's language), so the chat experience works in any language without UI localization. For the plugin UI (buttons, labels, settings), the string table can be translated incrementally. | If demand for localization materializes: prioritize the top 3 languages by user demand (likely Japanese, Spanish, and Portuguese based on NLE market demographics). Use professional translators, not machine translation, for UI strings. The agent's chat responses do not need separate localization — Claude handles this natively. Community-contributed translations can supplement professional translations for lower-demand languages. |
---

## Detailed Appendices: Section-Level Expansions

The following subsections provide deeper implementation details for sections defined earlier in this document. Each is annotated with the parent section it supplements.

---

## Architecture Deep-Dive: Fallback Chain Decision Logic

### Fallback Chain Decision Logic

The three-tier fallback system requires deterministic decision logic so the `CapabilityRouter` (or its equivalent per NLE) can select the correct tier without human intervention. This section specifies the decision tree, timeout thresholds, retry policy, terminal-failure behavior, and logging requirements.

#### Decision Tree

The router evaluates tiers top-down. Each tier is either **available**, **unavailable**, or **degraded**. The evaluation runs once per operation request and is not re-evaluated mid-execution (no mid-operation tier switching — if a tier is selected and fails, control passes to the next tier as a fresh attempt, not a resume).

```
FUNCTION select_tier(operation, nle_context):

    // ── Tier 1: Live API ──────────────────────────────────
    IF tier1_supported(operation, nle_context):
        IF nle_context.is_connected AND nle_context.api_healthy:
            IF operation.batch_size <= TIER1_BATCH_THRESHOLD:
                RETURN Tier.PRIMARY
            ELSE:
                LOG("Tier 1 skipped: batch size {operation.batch_size} exceeds threshold {TIER1_BATCH_THRESHOLD}")
                // Fall through to Tier 2

    // ── Tier 2: File Interchange ──────────────────────────
    IF tier2_supported(operation, nle_context):
        IF nle_context.interchange_format_available:
            RETURN Tier.FALLBACK

    // ── Tier 3: Export + Manual ────────────────────────────
    RETURN Tier.LAST_RESORT
```

The function `tier1_supported` checks the capability matrix for the current NLE and version. For example, `add_clips` returns `false` for Premiere UXP (no `insertClip()` API), so Tier 1 is skipped entirely and the router jumps to Tier 2 (ExtendScript) without waiting for a timeout.

`tier2_supported` checks whether the interchange format can express the operation. For example, OTIO cannot represent Resolve-specific color node graphs, so an operation targeting color grading in Resolve skips Tier 2.

#### Batch Size Thresholds for Tier Selection

Even when a live API supports an operation, batch size can make it impractical. The following thresholds trigger automatic escalation to Tier 2:

| NLE | Operation Category | Tier 1 Max Batch Size | Rationale |
|-----|--------------------|-----------------------|-----------|
| Premiere | Clip insertion (ExtendScript) | 10 clips | UI thread blocking > 20s is unacceptable |
| Premiere | Property changes (ExtendScript) | 15 properties | Each property set is ~200ms; 15 = ~3s |
| Premiere | Transition application | 5 transitions | QE DOM calls are fragile in rapid succession |
| Resolve | Clip append (Python API) | 50 clips | API is non-blocking; higher tolerance |
| Resolve | Marker addition (Python API) | 200 markers | Fast, reliable API |
| FCP | All write operations | 0 (always Tier 2) | No live write API exists |

#### Timeout Thresholds

Each tier has a timeout that governs how long the system waits before declaring the tier failed and escalating:

| Tier | Timeout | Clock Starts | Clock Stops |
|------|---------|-------------|-------------|
| **Primary (Live API)** | 5 seconds | When the API call is dispatched | When a response (success or error) is received |
| **Fallback (File Interchange)** | 30 seconds | When file generation begins | When the NLE acknowledges the import (or import call returns) |
| **Last Resort (Export + Manual)** | No timeout | N/A | User-driven; the system presents instructions and waits indefinitely |

Timeout details:

- **Primary 5s timeout**: This is per-call, not per-batch. A batch of 10 ExtendScript calls has 5s per call (50s total worst case), but each call is independently timed. If any single call exceeds 5s, that call is considered hung. The batch is aborted at the failure point, and the remaining items are forwarded to Tier 2.
- **Fallback 30s timeout**: Covers both file generation and import. File generation alone (`.prproj`, FCPXML, OTIO) typically completes in under 3s even for large sequences. The remaining budget covers the NLE's import processing time. If import hangs (e.g., Premiere shows a modal dialog that blocks `importSequences()`), the 30s timeout fires and the system escalates to Tier 3.
- **Last Resort has no timeout**: The system generates export files and/or human-readable instructions and returns them to the user through the chat interface. The user proceeds at their own pace. The operation is considered "complete" from the agent's perspective once the instructions are delivered — there is no pending state to track.

#### Total Failure Handling

When all three tiers fail for a single operation, the system performs the following steps in order:

1. **Aggregate error context**: Collect the error from each tier (Tier 1 error, Tier 2 error) along with timing data, operation parameters, and NLE version.

2. **Classify the failure**: Determine the root cause category:
   - `nle_not_running` — The NLE process is not detected. Suggest launching the NLE.
   - `nle_version_unsupported` — The NLE version lacks required API surface. Suggest updating.
   - `media_not_found` — Source media paths do not resolve. List the missing files.
   - `project_locked` — The NLE project is in a read-only state (e.g., Premiere project opened by another user).
   - `api_bug` — The API call should work per documentation but fails consistently. Log a diagnostic bundle.
   - `interchange_parse_error` — The generated file (.prproj/FCPXML/OTIO) was rejected by the NLE on import. Include the file path for manual inspection.
   - `unknown` — No classification matches. Include full error chain.

3. **Present user-facing error**: Display a single, clear message in the chat interface. Format:

   > I wasn't able to [operation description] through any of the available methods. Here's what happened:
   >
   > - Live API: [one-line reason, e.g., "API not available in this Premiere version"]
   > - File import: [one-line reason, e.g., "Premiere rejected the imported project file"]
   >
   > **Suggested next steps:**
   > 1. [First suggestion based on root cause]
   > 2. [Second suggestion]
   >
   > I've saved a diagnostic log at [path] — if this keeps happening, share it with the Wideframe team at founders@wideframe.com.

4. **Persist diagnostic bundle**: Write a JSON file to `~/.wideframe/diagnostics/` containing the full error chain, timing data, operation parameters, NLE version, plugin version, and backend version. This file is referenced in the user-facing error message.

#### Retry Policy

Not all failures are retryable. The router classifies each failure as retryable or terminal before deciding whether to attempt the same tier again or escalate.

| Failure Type | Retryable? | Max Retries | Backoff | Notes |
|-------------|------------|-------------|---------|-------|
| Network timeout (backend <-> NLE) | Yes | 2 | 1s, 2s | Transient; NLE may be temporarily busy |
| ExtendScript hang (>5s no response) | Yes | 1 | 0s (immediate) | Re-execute the same script once; if it hangs again, escalate |
| ExtendScript runtime error | No | 0 | N/A | Terminal at this tier — error indicates a code or state problem, not transience |
| API returns null/None unexpectedly | Yes | 1 | 500ms | Resolve API occasionally returns None on first call after connection |
| File generation error (prproj/FCPXML) | No | 0 | N/A | Terminal — indicates a bug in the generator, not a transient condition |
| Import rejected by NLE | No | 0 | N/A | Terminal — the generated file is structurally invalid for this NLE version |
| Media not found | No | 0 | N/A | Terminal — cannot be resolved by retrying |
| NLE crashed during operation | Yes | 1 | 5s | Wait for NLE to restart; re-detect connection; retry from Tier 1 |
| Disk full (cannot write interchange file) | No | 0 | N/A | Terminal — user must free disk space |

Retries happen within the same tier. The retry count does not reset when escalating — if Tier 1 exhausts its retries and escalates to Tier 2, Tier 2 gets its own independent retry budget.

#### Logging

Every tier attempt is logged with structured data for post-hoc debugging. Logs are written to `~/.wideframe/logs/fallback_chain.jsonl` as newline-delimited JSON.

Each log entry contains:

```json
{
  "timestamp": "2026-06-12T14:23:01.456Z",
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "operation": "add_clips",
  "nle": "premiere",
  "nle_version": "26.2.1",
  "tier": 1,
  "tier_name": "primary_extendscript",
  "outcome": "timeout",
  "duration_ms": 5012,
  "error_message": "ExtendScript execution exceeded 5000ms timeout",
  "error_code": "EXTSCRIPT_TIMEOUT",
  "retry_attempt": 0,
  "batch_size": 12,
  "escalated_to": 2,
  "params_hash": "sha256:abc123..."
}
```

The `params_hash` is a SHA-256 hash of the operation parameters (not the full parameters, to avoid logging source media paths or user content). Full parameters are included only in diagnostic bundles generated on total failure.

Log rotation: files are rotated daily, retained for 14 days, max 50MB per file. Older logs are deleted automatically on backend startup.

---

## Backend Deep-Dive: Concurrency and Process Management

#### Concurrency Model

The backend uses FastAPI with `uvloop` as the event loop implementation, running in a **single-process, single-thread** configuration. This simplification is deliberate:

- **No multi-process coordination.** A single process avoids shared-state problems (file locks, database connections, job queues). The backend serves at most 3 concurrent NLE plugin connections — far below the threshold where multi-process scaling matters.
- **All I/O is async.** HTTP requests to external APIs (Claude, Gemini, AssemblyAI, ElevenLabs, Sora, Veo, cloud storage) use `httpx.AsyncClient`. File I/O uses `aiofiles`. No blocking calls reach the event loop.
- **Heavy work is offloaded.** Media analysis, transcription, and generation are submitted as async jobs that run in external services (Gemini, AssemblyAI, etc.) or in background `asyncio.Task` instances that call `ffmpeg`/`ffprobe` via `asyncio.create_subprocess_exec`. These never block the main event loop.
- **LLM calls use streaming.** Claude API calls use server-sent events (SSE). The backend reads tokens as they arrive and forwards them to the plugin over WebSocket. No request blocks while waiting for a complete LLM response.
- **`run_in_executor` for rare blocking calls.** Keychain access (`security` CLI), file hashing, and ZIP extraction (for `.drp` files) use `loop.run_in_executor(None, blocking_fn)` to offload to the default `ThreadPoolExecutor`. The executor is sized to 4 threads — sufficient for occasional blocking work without contention.

The single-process model also simplifies deployment: one PID file, one port, one log stream, one crash = one restart.

#### Port Selection

The backend attempts to bind to port `9427` on `127.0.0.1` (localhost only — never binds to `0.0.0.0`). If port 9427 is occupied (e.g., another Wideframe backend instance or an unrelated service), the backend increments by 1 and retries, up to port `9437` (11 attempts total).

```python
DEFAULT_PORT = 9427
MAX_PORT = 9437

async def find_available_port() -> int:
    for port in range(DEFAULT_PORT, MAX_PORT + 1):
        try:
            # Attempt to bind
            server = await asyncio.start_server(
                lambda r, w: None, "127.0.0.1", port
            )
            server.close()
            await server.wait_closed()
            return port
        except OSError:
            continue
    raise RuntimeError(
        f"No available port in range {DEFAULT_PORT}-{MAX_PORT}. "
        "Is another Wideframe instance running?"
    )
```

Once a port is selected, the backend writes it to `~/.wideframe/backend.port` as a plain-text integer. Plugins read this file to discover the backend's port on startup. The file is deleted on backend shutdown.

If all 11 ports are occupied, the backend fails to start and writes an error to `~/.wideframe/logs/startup.log`. The plugin detects the missing `.port` file and displays: "Could not start the backend server. Another instance may be running, or ports 9427-9437 are in use."

#### Process Management

The backend writes its PID to `~/.wideframe/backend.pid` on startup. Plugin discovery follows this lifecycle:

1. **Plugin starts** → Reads `~/.wideframe/backend.pid`.
2. **PID file exists** → Checks if the process is alive:
   - macOS: `kill(pid, 0)` (signal 0 checks existence without sending a signal).
   - If alive → Read `~/.wideframe/backend.port`, connect.
   - If dead (stale PID) → Delete `backend.pid` and `backend.port`, launch a new backend instance.
3. **PID file does not exist** → Launch a new backend instance.
4. **Backend launches** → Writes PID file, selects port, writes port file, opens log file, signals readiness via `GET /health` returning 200.

Stale PID detection handles the case where the backend crashed without cleaning up (e.g., `kill -9`, machine power loss, kernel panic). The plugin must not assume the PID file is authoritative — always verify the process is alive.

**Graceful shutdown sequence:**

1. Backend receives SIGTERM (or all plugins disconnect and idle timeout expires).
2. Close the WebSocket connections (send `close` frame with code 1001 "Going Away").
3. Cancel all pending async tasks (jobs in progress are abandoned; they will be retried on next startup if the job source supports idempotent retry).
4. Delete `~/.wideframe/backend.pid` and `~/.wideframe/backend.port`.
5. Flush log buffers.
6. Exit with code 0.

**Forced shutdown:** On SIGKILL, no cleanup occurs. The PID and port files remain. The next plugin startup detects the stale PID and cleans up.

#### Version Compatibility

The backend advertises its version through the health endpoint:

```
GET /health

Response 200:
{
  "status": "ok",
  "version": "1.3.2",
  "version_major": 1,
  "version_minor": 3,
  "version_patch": 2,
  "uptime_seconds": 3847,
  "connected_plugins": 2,
  "python_version": "3.12.4"
}
```

Plugin version-check rules:

| Condition | Behavior |
|-----------|----------|
| Major version match, minor version match | Full compatibility. Proceed normally. |
| Major version match, minor version mismatch (plugin newer) | Allowed. Plugin may use features the backend doesn't support — the plugin must handle `404 Not Found` on new endpoints gracefully. |
| Major version match, minor version mismatch (backend newer) | Allowed. Backend may have new endpoints the plugin doesn't call. No issues. |
| Major version mismatch | **Incompatible.** Plugin displays: "Your Wideframe backend is version X.x.x, but this plugin requires version Y.x.x. Please update [the backend / the plugin]." The message specifies which component is older and links to the update mechanism. |

Major version bumps indicate breaking changes in the REST/WebSocket API contract (removed endpoints, changed request/response schemas, incompatible WebSocket message types). Minor version bumps add new endpoints or optional fields. Patch versions are bug fixes only.

#### State Persistence

The backend is intentionally stateless at the process level — all persistent state lives on the filesystem:

| State Category | Storage Location | Format | Lifecycle |
|----------------|-----------------|--------|-----------|
| Workspaces | `~/Documents/Wideframe/<workspace_name>/` | Directory tree | Created by user/agent. Persist indefinitely. |
| BRIEF.md | `~/Documents/Wideframe/<workspace>/BRIEF.md` | Markdown | Created per workspace. Updated as goals evolve. |
| Session history | `~/.wideframe/sessions/<session_id>.json` | JSON | One file per chat session. Retained for 90 days. |
| Analysis cache | `~/Documents/Wideframe/<workspace>/analysis/` | Markdown + JSON | Per-file analysis results. Invalidated if source file changes (mtime + size check). |
| Transcript cache | `~/Documents/Wideframe/<workspace>/analysis/transcripts/` | JSON | Per-file transcripts. Same invalidation as analysis. |
| API keys | macOS Keychain | Keychain items | Managed via `security` CLI. No filesystem copy. |
| User preferences | `~/.wideframe/settings.json` | JSON | Notification preferences, default workspace root, etc. |
| Job state | In-memory only | Python objects | Lost on crash. Jobs from external services (Gemini, AssemblyAI) are idempotent — re-submitting the same file skips already-processed items. |
| Backend logs | `~/.wideframe/logs/` | JSONL + plain text | Rotated daily, 14-day retention. |
| Diagnostic bundles | `~/.wideframe/diagnostics/` | JSON | Created on total failure. Retained for 30 days. |

On startup, the backend:
1. Creates `~/.wideframe/` if it does not exist.
2. Scans `~/Documents/Wideframe/` for existing workspaces (directories containing a `BRIEF.md` or `sequences/` subdirectory).
3. Loads `~/.wideframe/settings.json` for user preferences.
4. Does **not** pre-load analysis caches — these are loaded lazily when a workspace is accessed.

---

## Backend Deep-Dive: WebSocket Protocol Specification

The WebSocket endpoint at `ws://localhost:PORT/events` provides real-time bidirectional communication between the backend and connected plugins. All messages are JSON-encoded UTF-8 text frames. Binary frames are not used.

#### Message Envelope

Every message conforms to this envelope:

```json
{
  "type": "string",
  "payload": {},
  "timestamp": "2026-06-12T14:23:01.456Z",
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | Message type identifier (dot-separated namespace) |
| `payload` | object | Yes | Type-specific data. May be empty `{}` for signal-only messages. |
| `timestamp` | string (ISO 8601) | Yes | Server-generated UTC timestamp with millisecond precision |
| `request_id` | string (UUID v4) | Conditional | Present on messages that are responses to a specific request. Absent on server-initiated push messages (job progress, timeline changes). Plugins use this to correlate responses with outstanding requests. |

#### Message Types — Server to Plugin

**`chat.token`** — A single streaming token from the LLM response.

```json
{
  "type": "chat.token",
  "payload": {
    "text": "I'll analyze",
    "session_id": "sess_abc123",
    "message_index": 5
  },
  "timestamp": "2026-06-12T14:23:01.456Z",
  "request_id": "req_xyz789"
}
```

Tokens arrive at approximately 30-80ms intervals during streaming. The plugin appends each `text` value to the current message bubble. `message_index` is the ordinal position of this assistant message in the conversation (for ordering and deduplication).

**`chat.complete`** — The LLM response is finished.

```json
{
  "type": "chat.complete",
  "payload": {
    "session_id": "sess_abc123",
    "message_index": 5,
    "total_tokens": 1247,
    "tool_calls_made": 3
  },
  "timestamp": "2026-06-12T14:23:08.912Z",
  "request_id": "req_xyz789"
}
```

Signals that no more `chat.token` messages will arrive for this `request_id`. The plugin transitions the message bubble from "streaming" to "complete" state (e.g., removes the typing indicator).

**`job.progress`** — Progress update for an async job (analysis, transcription, generation).

```json
{
  "type": "job.progress",
  "payload": {
    "job_id": "job_media_analysis_001",
    "job_type": "media_analysis",
    "percent": 45,
    "message": "Analyzing clip 5 of 11...",
    "files_completed": 4,
    "files_total": 11
  },
  "timestamp": "2026-06-12T14:24:15.000Z"
}
```

No `request_id` — this is a push notification. `percent` is an integer 0-100. `message` is a human-readable status string suitable for display in a progress overlay.

**`job.complete`** — An async job finished successfully.

```json
{
  "type": "job.complete",
  "payload": {
    "job_id": "job_media_analysis_001",
    "job_type": "media_analysis",
    "status": "completed",
    "output_path": "/Users/editor/Documents/Wideframe/my_project/analysis/media_analyze_content/",
    "files_processed": 11,
    "duration_seconds": 47.3
  },
  "timestamp": "2026-06-12T14:25:02.300Z"
}
```

**`job.error`** — An async job failed.

```json
{
  "type": "job.error",
  "payload": {
    "job_id": "job_transcription_002",
    "job_type": "transcription",
    "error_message": "AssemblyAI returned 429: rate limit exceeded",
    "error_code": "PROVIDER_RATE_LIMIT",
    "retryable": true,
    "failed_files": [
      "interview_part3.mp4",
      "interview_part4.mp4"
    ]
  },
  "timestamp": "2026-06-12T14:25:10.100Z"
}
```

`retryable` indicates whether the backend will automatically retry. If `true`, the plugin should show a "retrying..." indicator. If `false`, the plugin should surface the error to the user.

**`timeline.changed`** — The NLE's timeline was modified (detected by the backend's polling or event subscription).

```json
{
  "type": "timeline.changed",
  "payload": {
    "change_type": "clips_added",
    "nle": "premiere",
    "sequence_name": "Rough Cut v2",
    "details": {
      "clips_added": 3,
      "track": "V1",
      "position_range": [120.5, 185.3]
    }
  },
  "timestamp": "2026-06-12T14:26:00.000Z"
}
```

Change types: `clips_added`, `clips_removed`, `clips_moved`, `clips_trimmed`, `sequence_created`, `sequence_deleted`, `markers_changed`, `properties_changed`. The backend detects changes by periodically reading the NLE's timeline state and diffing against its cached copy.

**`workspace.updated`** — Workspace state changed (new file, sequence created, analysis complete).

```json
{
  "type": "workspace.updated",
  "payload": {
    "workspace_path": "/Users/editor/Documents/Wideframe/my_project",
    "change_type": "sequence_created",
    "details": {
      "sequence_path": "/Users/editor/Documents/Wideframe/my_project/sequences/rough_cut.wfseq.json"
    }
  },
  "timestamp": "2026-06-12T14:27:00.000Z"
}
```

**`health.pong`** — Response to a `health.ping` from the plugin.

```json
{
  "type": "health.pong",
  "payload": {},
  "timestamp": "2026-06-12T14:28:30.000Z"
}
```

#### Message Types — Plugin to Server

**`health.ping`** — Keepalive probe. The plugin sends this every 30 seconds.

```json
{
  "type": "health.ping",
  "payload": {},
  "timestamp": "2026-06-12T14:28:30.000Z"
}
```

The backend must respond with `health.pong` within 5 seconds. If the plugin does not receive a `pong` within 10 seconds, it considers the connection stale and initiates reconnection.

**`timeline.state`** — Plugin pushes the current NLE timeline state to the backend (used for initial sync and periodic updates).

```json
{
  "type": "timeline.state",
  "payload": {
    "nle": "premiere",
    "sequence_name": "Rough Cut v2",
    "state": { ... }
  },
  "timestamp": "2026-06-12T14:29:00.000Z"
}
```

The `state` object conforms to the abstract timeline model schema.

#### Keepalive and Timeout

- **Ping interval**: Plugin sends `health.ping` every **30 seconds**.
- **Pong deadline**: Backend must respond within **10 seconds**.
- **Stale threshold**: If no `pong` is received after **90 seconds** (3 missed ping cycles), the plugin considers the WebSocket connection dead and initiates reconnection.
- **Backend-side**: If no `ping` is received from a plugin for **120 seconds**, the backend considers that plugin disconnected and removes it from the active connections list. This triggers the idle-timeout countdown if no other plugins are connected.

#### Reconnection Strategy

When the WebSocket connection drops (network error, backend crash, timeout), the plugin uses exponential backoff to reconnect:

| Attempt | Delay | Cumulative Wait |
|---------|-------|-----------------|
| 1 | 1 second | 1s |
| 2 | 2 seconds | 3s |
| 3 | 4 seconds | 7s |
| 4 | 8 seconds | 15s |
| 5 | 16 seconds | 31s |
| 6+ | 30 seconds (cap) | 61s, 91s, 121s, ... |

The backoff resets to 1 second after a successful connection that survives for at least 60 seconds. This prevents rapid reconnection loops when the backend is in a crash-restart cycle.

During reconnection, the plugin UI shows a yellow "Reconnecting..." indicator in the connection status bar. The chat interface remains visible but input is disabled (grayed out with tooltip: "Waiting for backend connection..."). Once reconnected, the plugin:

1. Re-sends `timeline.state` to synchronize the backend with the current NLE state.
2. Queries `GET /jobs?status=active` to re-subscribe to any running jobs.
3. Re-enables the input bar.

Maximum reconnection attempts: unlimited. The plugin keeps trying indefinitely until the user closes the panel or the backend comes back online.

---

## Abstract Model Deep-Dive: Validation, Serialization, and Edge Cases

#### Serialization Format

The abstract timeline model is serialized as JSON with the following conventions:

- **Timestamps**: ISO 8601 format with timezone (`2026-06-12T14:23:01.456Z`). Used for metadata fields (creation date, modification date), not for timeline positions.
- **Timeline positions**: Floating-point seconds (e.g., `120.543`). Precision is maintained to 6 decimal places, which provides sub-frame accuracy at all supported frame rates up to 240fps.
- **Fractions** (frame rate): Serialized as `{"num": 30000, "den": 1001}` rather than a float to preserve exact rational representation. On deserialization, the `Fraction` type is reconstructed from `num`/`den`. The float representation (`29.97`) is also included as a convenience field (`fps_float`) but is never used for calculations.
- **File paths**: Absolute POSIX paths (e.g., `/Users/editor/Media/clip.mp4`). Tilde expansion (`~`) is resolved before serialization. Symlinks are stored as-is (the symlink path, not the target).
- **Colors**: Hexadecimal strings with leading `#` (e.g., `#FFFFFF`, `#00000080` for RGBA). Marker colors use named constants from the NLE's palette (e.g., `"Blue"`, `"Red"`, `"Green"`).
- **File extension**: `.wfseq.json`. This matches the existing Wideframe sequence format for backward compatibility. The abstract model is a superset of the current format — existing `.wfseq.json` files are valid abstract model instances.
- **Encoding**: UTF-8 without BOM. Newlines are `\n` (Unix-style). The file ends with a single newline.

Example serialized clip:

```json
{
  "id": "clip_a1b2c3d4",
  "source_path": "/Users/editor/Documents/Wideframe/project/bins/hooks/opening.mp4",
  "track_id": "track_v1",
  "position_seconds": 0.0,
  "duration_seconds": 5.338667,
  "trim_start_seconds": 12.5,
  "trim_end_seconds": 17.838667,
  "source_width": 3840,
  "source_height": 2160,
  "source_fps": 29.97,
  "source_rotation": 0,
  "transform": {
    "scale_x": 0.5,
    "scale_y": 0.5,
    "position_x": 0.0,
    "position_y": 0.0,
    "rotation": 0.0,
    "anchor_x": 0.0,
    "anchor_y": 0.0
  },
  "volume_db": 0.0,
  "pan": 0.0,
  "speed": 1.0,
  "opacity": 1.0,
  "interpret_fps": null,
  "fade_in_seconds": 0.0,
  "fade_out_seconds": 0.0,
  "color_correction": null,
  "link_id": "link_001"
}
```

#### Validation Rules

All validation is performed on load (deserialization) and before write (serialization). Validation errors are surfaced as structured exceptions with the field path, expected range, and actual value.

**Sequence-level validation:**

| Field | Constraint | Error Message Template |
|-------|-----------|----------------------|
| `fps` | Must be > 0 and <= 240 | "fps must be between 0 (exclusive) and 240 (inclusive), got {value}" |
| `fps.num` | Must be a positive integer | "fps numerator must be a positive integer, got {value}" |
| `fps.den` | Must be a positive integer | "fps denominator must be a positive integer, got {value}" |
| `width` | Must be > 0 and <= 8192 | "width must be between 1 and 8192, got {value}" |
| `height` | Must be > 0 and <= 8192 | "height must be between 1 and 8192, got {value}" |
| `sample_rate` | Must be one of: 22050, 44100, 48000, 88200, 96000 | "sample_rate must be a standard audio sample rate, got {value}" |

**Clip-level validation:**

| Field | Constraint | Error Message Template |
|-------|-----------|----------------------|
| `source_path` | Must be an absolute path. File (or symlink target) must exist. | "source_path '{path}' does not exist or is not accessible" |
| `position_seconds` | Must be >= 0 | "position_seconds must be non-negative, got {value}" |
| `duration_seconds` | Must be > 0 | "duration_seconds must be positive, got {value}" |
| `trim_start_seconds` | Must be >= 0 | "trim_start_seconds must be non-negative, got {value}" |
| `trim_end_seconds` | Must be > `trim_start_seconds` | "trim_end_seconds ({value}) must be greater than trim_start_seconds ({trim_start})" |
| `volume_db` | Must be >= -96.0 and <= +24.0 | "volume_db must be between -96.0 and +24.0, got {value}" |
| `opacity` | Must be >= 0.0 and <= 1.0 | "opacity must be between 0.0 and 1.0, got {value}" |
| `speed` | Must be >= 0.01 and <= 100.0 | "speed must be between 0.01 and 100.0, got {value}" |
| `source_width` | Must be > 0 | "source_width must be positive, got {value}" |
| `source_height` | Must be > 0 | "source_height must be positive, got {value}" |
| `source_rotation` | Must be one of: 0, 90, 180, 270 | "source_rotation must be 0, 90, 180, or 270, got {value}" |

**Cross-clip validation (per track):**

No two clips on the same track may overlap in timeline position. Overlap is defined as:

```python
def clips_overlap(clip_a, clip_b) -> bool:
    a_start = clip_a.position_seconds
    a_end = a_start + clip_a.duration_seconds
    b_start = clip_b.position_seconds
    b_end = b_start + clip_b.duration_seconds
    return a_start < b_end and b_start < a_end
```

If overlap is detected, the validation error includes both clip IDs, their time ranges, and the overlap duration:

> "Clips '{clip_a.id}' ({a_start}s-{a_end}s) and '{clip_b.id}' ({b_start}s-{b_end}s) overlap by {overlap_duration}s on track '{track_id}'"

**Transform validation:**

| Field | Constraint | Notes |
|-------|-----------|-------|
| `scale_x` | Must be > 0 and <= 100.0 | 100.0 = 10000% zoom; anything beyond is likely an error |
| `scale_y` | Must be > 0 and <= 100.0 | Same as scale_x |
| `rotation` | Must be >= -360.0 and <= 360.0 | Values outside this range are normalized (modulo 360) with a warning |
| `position_x` | No constraint (can be off-screen) | Warned if abs(value) > width * 2 |
| `position_y` | No constraint (can be off-screen) | Warned if abs(value) > height * 2 |

#### Coordinate System

The abstract model uses a center-origin coordinate system for clip transforms:

- **Origin**: (0, 0) is the center of the sequence frame.
- **X axis**: Positive X is to the right. A clip at `position_x = 960` in a 1920-wide sequence is flush against the right edge (its center is at the right edge).
- **Y axis**: Positive Y is downward. This matches screen coordinates and is consistent with Premiere Pro and Resolve. It differs from FCPXML, which uses positive-Y-up — the FCP adapter inverts Y coordinates during translation.
- **Scale**: `scale_x = 1.0` and `scale_y = 1.0` mean the clip is displayed at 100% of its source size (not 100% of the sequence size). To fit a 3840x2160 clip into a 1920x1080 sequence, set `scale_x = 0.5, scale_y = 0.5`.
- **Rotation**: Clockwise in degrees. `rotation = 90` rotates the clip 90 degrees clockwise.
- **Anchor point**: `anchor_x` and `anchor_y` define the rotation/scale center, also relative to the sequence center. Default (0, 0) means rotation and scaling happen around the sequence center. Setting anchor to the clip's top-left corner requires calculating the offset based on the clip's scaled dimensions.

Coordinate translation to each NLE:

| Property | Abstract Model | Premiere Pro | DaVinci Resolve | FCP (FCPXML) |
|----------|---------------|-------------|-----------------|--------------|
| Position origin | Center (0,0) | Top-left (0,0) | Center (0,0) | Center (0,0) |
| Position Y direction | Down (+) | Down (+) | Down (+) | Up (+) |
| Scale unit | Multiplier (1.0) | Percentage (100.0) | Multiplier (1.0) | Multiplier (1.0) |
| Rotation direction | Clockwise (+) | Clockwise (+) | Clockwise (+) | Clockwise (+) |

Premiere adapter conversion:
```python
premiere_x = abstract_x + (sequence_width / 2)
premiere_y = abstract_y + (sequence_height / 2)
premiere_scale = abstract_scale * 100.0
```

FCP adapter conversion:
```python
fcp_x = abstract_x
fcp_y = -abstract_y  # Invert Y axis
fcp_scale = abstract_scale
```

#### Edge Case Limits

The abstract model enforces soft and hard limits to prevent resource exhaustion and ensure reasonable NLE import behavior:

| Limit | Soft (Warning) | Hard (Rejected) | Rationale |
|-------|---------------|-----------------|-----------|
| Clips per sequence | 5,000 | 10,000 | Premiere slows significantly above 5K clips. FCP handles 10K but with lag. |
| Timeline duration | 8 hours | 24 hours | Beyond 24h, frame counters overflow at some frame rates. Rational time arithmetic remains correct, but NLE UIs may not display properly. |
| Video tracks | 32 | 64 | FCP's connected-clip model handles unlimited lanes, but Premiere and Resolve have practical track limits. |
| Audio tracks | 32 | 64 | Resolve supports up to 1000 audio tracks, but Premiere and FCP are more constrained. |
| Captions per sequence | 25,000 | 50,000 | Feature-length subtitle files can reach 5K+. 50K covers multi-language bundles. |
| Markers per sequence | 5,000 | 10,000 | Practical limit; more markers degrade NLE timeline rendering performance. |
| Transitions per sequence | 500 | 2,000 | Each transition requires source handle validation; 2K+ is computationally expensive. |
| Source file path length | 200 characters | 1024 characters | macOS supports 1024; Windows (future) supports 260 without long-path opt-in. |
| Clip `duration_seconds` | 3600 (1 hour) | 86400 (24 hours) | A single clip longer than 1 hour is unusual and likely an error. |

When a soft limit is hit, the validator emits a warning but allows the operation. The warning is logged and may be surfaced to the user:

> "This sequence has 6,247 clips. Performance in Premiere Pro may be degraded above 5,000 clips. Consider splitting into multiple sequences."

When a hard limit is hit, the validator rejects the operation with a clear error message explaining the limit and suggesting alternatives.

#### Version Evolution

The abstract model uses semantic versioning embedded in the serialized JSON:

```json
{
  "model_version": "1.3.0",
  "name": "Rough Cut v2",
  "width": 1920,
  ...
}
```

Version evolution rules:

- **Patch version (1.3.x)**: Bug fixes in validation logic or serialization. No schema changes. All files are forward- and backward-compatible.
- **Minor version (1.x.0)**: New optional fields added with defaults. Old files missing the new fields are auto-populated with defaults on load. New files with the extra fields are safely ignored by old readers (unknown fields are preserved but not processed). Examples: adding `color_correction` to clips (default: `null`), adding `link_id` (default: `null`).
- **Major version (x.0.0)**: Breaking changes — required fields added, field types changed, field semantics altered. Old files must be explicitly migrated.

Auto-migration on load:

```python
def migrate(data: dict) -> dict:
    version = data.get("model_version", "1.0.0")
    major, minor, patch = parse_version(version)

    if major == 1 and minor < 1:
        # v1.0 -> v1.1: Added 'link_id' to clips
        for track in data["tracks"]:
            for clip in track["clips"]:
                clip.setdefault("link_id", None)
        data["model_version"] = "1.1.0"

    if major == 1 and minor < 2:
        # v1.1 -> v1.2: Added 'color_correction' to clips
        for track in data["tracks"]:
            for clip in track["clips"]:
                clip.setdefault("color_correction", None)
        data["model_version"] = "1.2.0"

    if major == 1 and minor < 3:
        # v1.2 -> v1.3: Added 'interpret_fps' to clips
        for track in data["tracks"]:
            for clip in track["clips"]:
                clip.setdefault("interpret_fps", None)
        data["model_version"] = "1.3.0"

    return data
```

Migrations are idempotent — running the same migration on an already-migrated file produces no changes. The migrated file is re-saved only if changes were made.

---

## Premiere Deep-Dive: ExtendScript Error Recovery

This subsection details the comprehensive error recovery strategy for the ExtendScript bridge, covering syntax errors, runtime errors, silent failures, timeouts, partial execution, and deprecation fallthrough.

#### Syntax Error Recovery

ExtendScript uses ECMAScript 3 (ES3) syntax. The most common syntax errors are inadvertent use of modern JavaScript features:

| Modern Feature | ES3 Equivalent | Detection |
|---------------|----------------|-----------|
| `let` / `const` | `var` | Script returns "SyntaxError: illegal character" |
| `=>` (arrow function) | `function() {}` | Script returns "SyntaxError: missing }" |
| Template literals (`` ` ``) | String concatenation | Script returns "SyntaxError: illegal character" |
| Destructuring `{a, b} = obj` | `var a = obj.a; var b = obj.b;` | Various syntax errors |
| `for...of` | `for (var i = 0; i < arr.length; i++)` | Script returns "SyntaxError" |
| Default parameters | Manual check + assignment | Script returns "SyntaxError" |

Recovery procedure:

1. `executeScript()` returns an error object (not an exception — UXP wraps ExtendScript errors in the return value).
2. The bridge inspects the error message for known syntax error patterns.
3. The bridge logs the failing script source (first 500 characters) and the full error to `~/.wideframe/logs/extendscript_errors.jsonl`.
4. Syntax errors are **not retried** — they indicate a code defect, not a transient failure. The bridge immediately escalates to the `.prproj` fallback tier.
5. The error log entry includes the `.jsx` filename, the parameter set, and the Premiere version, enabling developers to reproduce and fix the issue.

#### Runtime Error Recovery

All `.jsx` scripts are wrapped in a try/catch envelope by the bridge before execution:

```javascript
// Injected wrapper (added by ExtendScriptBridge.wrapWithParams())
var __params = {"clip_path": "/path/to/clip.mp4", "track": 1, "position": 5.0};
try {
    // --- Original .jsx script content ---
    var seq = app.project.activeSequence;
    if (!seq) throw new Error("NO_ACTIVE_SEQUENCE");
    // ... rest of script ...
    // Return structured result
    JSON.stringify({"status": "ok", "data": resultData});
} catch (e) {
    JSON.stringify({
        "status": "error",
        "error_type": e.name || "UnknownError",
        "error_message": e.message || String(e),
        "error_line": e.line || -1,
        "error_source": e.source || "",
        "script_name": "__SCRIPT_NAME__"
    });
}
```

The bridge parses the returned JSON string. If `status` is `"error"`, it constructs an `ExtendScriptError` with the full context and passes it to the `CapabilityRouter` for fallback evaluation.

Common runtime errors and their handling:

| Error | Cause | Recovery |
|-------|-------|----------|
| `NO_ACTIVE_SEQUENCE` | No sequence is open in Premiere | Surface to user: "Please open a sequence in Premiere Pro first." Do not retry or fall through. |
| `null is not an object` | Clip or track reference is stale (clip was deleted between reads) | Re-read timeline state, identify the changed clips, retry with updated references. Max 1 retry. |
| `Index out of range` | Track index exceeds available tracks | Verify track count via UXP API, adjust index, retry once. |
| `Object is invalid` | Project item reference expired (project was closed/reopened) | Force full project re-scan, rebuild references, retry once. |
| `Cannot set property on locked track` | Track is locked in Premiere UI | Surface to user: "Track {N} is locked. Unlock it in Premiere to continue." Do not retry. |

#### Silent Failure Detection

Some ExtendScript operations return success but produce no visible effect. These are the most dangerous failure mode because they corrupt the agent's internal state model (it believes the operation succeeded).

Detection strategy — **verify after every mutation**:

1. **Before the operation**: Read the current timeline state via `readTimeline.jsx` and record a fingerprint (clip count per track, total duration, marker count).
2. **Execute the operation**: Run the mutating `.jsx` script (e.g., `insertClip.jsx`).
3. **After the operation**: Re-read the timeline state and compute a new fingerprint.
4. **Compare**: Check whether the expected change occurred:
   - For `insertClip`: clip count on target track increased by 1.
   - For `setClipProperties`: the target clip's property value matches the requested value (within tolerance for float values).
   - For `addTransition`: transition exists between the specified clips.
5. **If no change detected**: Log the silent failure with full context (script name, params, before/after fingerprints). Escalate to `.prproj` fallback.

The verification read adds ~200-500ms per operation. For single operations, this is acceptable. For batch operations (5+ items), verification is performed once after the entire batch rather than per-item, comparing the aggregate expected state.

#### Timeout Handling

ExtendScript execution blocks the Premiere UI thread. Operations that exceed the timeout threshold are considered hung:

| Timeout Type | Threshold | Action |
|-------------|-----------|--------|
| Per-call timeout | 10 seconds | Kill the script execution (UXP `script.executeScript` resolves with an error on timeout). Log the timeout. Retry once with the same script. |
| Retry timeout | 10 seconds | If the retry also times out, abandon this tier. Log both timeouts. Escalate to `.prproj`. |
| Batch cumulative timeout | 60 seconds | If a batch of chunked operations exceeds 60s total wall time, abort remaining chunks. Record which chunks completed. Forward remaining items to `.prproj`. |

When a timeout occurs:
1. The UXP runtime cancels the pending `executeScript` promise.
2. The Premiere UI thread is released (Premiere becomes responsive again).
3. The bridge waits 500ms for Premiere to stabilize before any further ExtendScript calls.
4. The bridge logs: `{"event": "extscript_timeout", "script": "insertClip.jsx", "timeout_ms": 10000, "attempt": 1}`.

#### Partial Execution Recovery

When a batch of N operations fails at operation K (where 1 <= K <= N), operations 1 through K-1 have already been applied to the Premiere timeline. The bridge must handle this partial state:

1. **Detect the failure point**: The bridge tracks which items in the batch have been dispatched. When an error occurs at item K, items 1..K-1 are marked as "applied" and items K..N are marked as "pending."

2. **Read the actual state**: Perform a verification read of the timeline to confirm which operations actually took effect. This is necessary because the last operation (K) may have partially executed (e.g., clip inserted but properties not set).

3. **Determine the residual set**: Compare the expected state (all N operations applied) with the actual state (K-1 operations applied, plus potentially a partial Kth operation). The residual set is everything not yet applied.

4. **Forward to `.prproj`**: Pass only the residual set to the `.prproj` fallback. The generated `.prproj` contains only the remaining clips/properties/transitions. On import, the already-placed items remain untouched (they exist on the timeline, not in the imported project).

5. **Never duplicate**: The bridge never re-applies an operation that the verification read confirms was successful. This prevents duplicate clips, double volume adjustments, or stacked transitions.

Example: a batch of 30 clip insertions fails at clip #15 with a timeout.

```
Clips 1-14:  Applied (verified by timeline read)
Clip 15:     Partially applied (clip inserted but volume not set)
Clips 16-30: Not applied

Recovery:
1. Read timeline → confirm clips 1-15 are present
2. For clip 15: set volume via a single targeted ExtendScript call (small, fast, unlikely to timeout)
3. For clips 16-30: generate .prproj with these 15 clips, import into project
```

#### Deprecation Fallthrough

When Adobe fully deprecates ExtendScript (projected September 2026), the bridge must degrade gracefully:

**Kill switch**: The bridge has a configuration flag `EXTSCRIPT_ENABLED` in `~/.wideframe/settings.json`:

```json
{
  "extscript_enabled": true
}
```

Setting this to `false` disables all ExtendScript calls globally. The `CapabilityRouter` skips Tier 2 (ExtendScript) for all operations and falls directly to Tier 3 (`.prproj`).

**Automatic detection**: On startup, the bridge attempts a simple probe script:

```javascript
// Probe: return Premiere version string
app.version;
```

If `executeScript` throws with an error indicating ExtendScript is no longer available (e.g., `"ExtendScript engine not found"`, `"Script execution not supported"`), the bridge:

1. Sets `EXTSCRIPT_ENABLED = false` in memory (does not persist — checked every startup).
2. Logs: `"ExtendScript unavailable in Premiere {version}. All operations will use .prproj fallback."`.
3. All subsequent operations route directly to `.prproj`.

The user is not notified unless a specific operation fails that would have been trivial via ExtendScript (e.g., reading a single clip property that UXP also cannot do). In that case, the agent reports the limitation naturally in conversation.

---

## Resolve Deep-Dive: Python Subprocess Management

The Python bridge is a long-running subprocess managed by the backend server. This subsection specifies launch, health monitoring, crash recovery, Resolve restart handling, and page-switching discipline.

#### Launch Sequence

The backend launches the Python bridge subprocess when a Resolve plugin connection is first requested (lazy startup — not on backend boot):

```python
import asyncio
import signal

async def launch_resolve_bridge(port: int) -> asyncio.subprocess.Process:
    """Launch the Resolve Python bridge as a managed subprocess."""

    # 1. Locate Python 3.12 (required by Resolve's DaVinciResolveScript)
    python_path = await find_resolve_python()  # See "Python Version Management" section
    if not python_path:
        raise ResolveBridgeError(
            "Python 3.12 not found. DaVinci Resolve requires Python 3.12 "
            "to be installed for scripting API access."
        )

    # 2. Set environment variables required by DaVinciResolveScript
    env = os.environ.copy()
    env["RESOLVE_SCRIPT_API"] = "/Library/Application Support/Blackmagic Design/DaVinci Resolve/Developer/Scripting"
    env["RESOLVE_SCRIPT_LIB"] = "/Applications/DaVinci Resolve/DaVinci Resolve.app/Contents/Libraries/Fusion/fusionscript.so"
    env["PYTHONPATH"] = (
        env.get("PYTHONPATH", "") + ":" +
        "/Library/Application Support/Blackmagic Design/DaVinci Resolve/Developer/Scripting/Modules"
    )

    # 3. Launch subprocess
    bridge_script = Path(__file__).parent / "resolve_bridge.py"
    process = await asyncio.create_subprocess_exec(
        python_path, str(bridge_script),
        "--port", str(port),
        "--log-level", "info",
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
        env=env,
    )

    # 4. Wait for readiness (bridge exposes GET /health on its port)
    await wait_for_health(f"http://127.0.0.1:{port}/health", timeout=15)

    return process
```

The bridge port is selected from the range 9440-9450 (separate from the backend's port range of 9427-9437) to avoid collisions.

#### Health Monitoring

The backend pings the bridge every 10 seconds via HTTP:

```
GET http://127.0.0.1:{bridge_port}/health

Response 200:
{
  "status": "ok",
  "resolve_connected": true,
  "resolve_version": "19.1.0.055",
  "resolve_product": "DaVinci Resolve Studio",
  "current_project": "My Documentary",
  "current_page": "edit",
  "uptime_seconds": 847
}
```

Health check outcomes:

| Outcome | Detection | Action |
|---------|-----------|--------|
| Healthy | 200 response with `resolve_connected: true` | No action. Reset missed-ping counter. |
| Bridge alive, Resolve disconnected | 200 response with `resolve_connected: false` | Enter Resolve reconnection loop (see below). |
| Bridge unresponsive | No response within 3 seconds | Increment missed-ping counter. |
| Bridge dead | 3 consecutive missed pings (30 seconds of no response) OR process exit detected via `process.returncode != None` | Kill the process (if still running), wait 2 seconds, relaunch. |

#### Crash Recovery

When the bridge crashes mid-operation:

1. **Detection**: The backend's health monitor detects the crash (either via process exit or 3 missed pings).

2. **In-flight operation**: The operation that was executing when the bridge crashed is marked as failed. The backend returns an error to the plugin:
   ```json
   {
     "type": "job.error",
     "payload": {
       "error_message": "Resolve connection lost during operation. Reconnecting...",
       "error_code": "BRIDGE_CRASHED",
       "retryable": true
     }
   }
   ```

3. **Relaunch**: The backend waits 2 seconds (to avoid rapid restart loops), then launches a new bridge subprocess.

4. **Post-relaunch verification**: After the new bridge reports healthy, the backend verifies that the Resolve project state is consistent:
   - Is the same project still open?
   - Is the same timeline still active?
   - Has the timeline state changed (e.g., did Resolve auto-save during the crash)?

5. **Retry policy**: The failed operation is retried automatically once (after 3 seconds). If it fails again, the error is surfaced to the user without further retry.

6. **Crash loop detection**: If the bridge crashes 3 times within 5 minutes, the backend stops relaunching and reports:
   > "The Resolve connection is unstable and has crashed multiple times. This may indicate a compatibility issue with your Resolve version ({version}). Please restart DaVinci Resolve and try again."

#### Resolve Restart Handling

If Resolve itself is quit and relaunched (or crashes), the bridge loses its connection object. All API calls return `None` or raise exceptions.

Detection: The bridge's internal health check calls `resolve.GetProjectManager()` every 5 seconds. If this returns `None`, Resolve is considered disconnected.

Reconnection loop:

```python
async def reconnect_to_resolve(max_wait: int = 60) -> bool:
    """Attempt to reconnect to Resolve after it restarts."""
    start = time.monotonic()
    attempt = 0

    while time.monotonic() - start < max_wait:
        attempt += 1
        try:
            resolve = dvr_script.scriptapp("Resolve")
            if resolve is not None:
                pm = resolve.GetProjectManager()
                if pm is not None:
                    log.info(f"Reconnected to Resolve on attempt {attempt}")
                    return True
        except Exception as e:
            log.debug(f"Reconnection attempt {attempt} failed: {e}")

        await asyncio.sleep(5)  # Retry every 5 seconds

    log.warning(f"Failed to reconnect to Resolve after {max_wait}s")
    return False
```

During the reconnection loop:
- The bridge's `/health` endpoint returns `{"status": "ok", "resolve_connected": false, "reconnecting": true}`.
- The backend relays this to the plugin, which displays: "Waiting for DaVinci Resolve to become available..."
- Any operations submitted during this period are queued (up to 10 operations). When Resolve reconnects, queued operations are replayed in order.
- If reconnection fails after 60 seconds, queued operations are rejected with `RESOLVE_NOT_AVAILABLE`.

After successful reconnection:
- The bridge re-navigates the object hierarchy (`GetProjectManager()` -> `GetCurrentProject()` -> `GetCurrentTimeline()`).
- The bridge sends a full state update to the backend (`timeline.state` WebSocket message).
- If the user opened a different project after restarting Resolve, the bridge detects this (project name mismatch) and notifies the backend, which updates the plugin UI accordingly.

#### Page Switching Discipline

Some Resolve API operations require the user to be on a specific page. For example, `fu.GetCurrentComp()` requires the Fusion page to have been visited (see Known Bugs section). The bridge handles page switching transparently:

```python
@contextmanager
def on_page(resolve, target_page: str):
    """Context manager that switches to a page and restores the original."""
    original_page = resolve.GetCurrentPage()
    if original_page != target_page:
        resolve.OpenPage(target_page)
        time.sleep(1.0)  # Page switch takes ~1s to stabilize
    try:
        yield
    finally:
        if original_page != target_page:
            resolve.OpenPage(original_page)
            time.sleep(0.5)  # Shorter delay for return
```

Page switching is visible to the user (Resolve's UI flickers as it switches pages). This is acceptable for infrequent operations (Fusion comp access, Fairlight audio operations) but should be minimized:

- **Never switch pages for Edit-page operations.** The Edit page is the default and most common context. All timeline, media pool, and marker operations work from the Edit page.
- **Batch Fusion operations.** If multiple Fusion operations are needed, collect them and execute in a single `on_page("fusion")` context rather than switching per-operation.
- **Inform the user.** If a page switch is necessary, the agent mentions it: "I need to briefly switch to the Fusion page to access the composition — you'll see a quick page change."

---

## FCP Deep-Dive: Connected Clip Attachment Algorithm

The conversion from the abstract model's track-based V2+ clips to FCPXML's connected clips is the most algorithmically complex part of the FCPXML generator. This subsection specifies the exact algorithm, tie-breaking rules, and edge case handling.

#### Core Algorithm

```
FUNCTION attach_connected_clips(spine: Spine, abstract_sequence: Sequence):
    """Convert all V2+ clips to connected clips attached to the spine."""

    FOR track_index FROM 2 TO max_video_track(abstract_sequence):
        track = abstract_sequence.tracks["V" + track_index]
        lane = track_index - 1  // V2 → lane 1, V3 → lane 2, V4 → lane 3

        FOR each overlay_clip IN track.clips:
            overlay_start = overlay_clip.position_seconds
            overlay_end = overlay_start + overlay_clip.duration_seconds

            // Step 1: Find all spine clips that overlap this overlay clip's range
            overlapping = []
            FOR each spine_element IN spine.elements:
                IF spine_element.type == "gap" OR spine_element.type == "clip":
                    elem_start = spine_element.timeline_start
                    elem_end = spine_element.timeline_end

                    // Calculate overlap duration
                    overlap_start = MAX(overlay_start, elem_start)
                    overlap_end = MIN(overlay_end, elem_end)
                    overlap_duration = overlap_end - overlap_start

                    IF overlap_duration > 0:
                        overlapping.append({
                            "element": spine_element,
                            "overlap_duration": overlap_duration,
                            "element_start": elem_start
                        })

            // Step 2: Select the anchor (spine element to attach to)
            IF overlapping is empty:
                // No overlap — clip is beyond the spine or in an uncharted gap
                anchor = find_nearest_spine_element(spine, overlay_start)
            ELSE IF overlapping.length == 1:
                anchor = overlapping[0].element
            ELSE:
                // Multiple overlapping spine elements — select by greatest overlap
                // Tie-break by earliest start time
                overlapping.sort_by(
                    key=(-overlap_duration, element_start)
                )
                anchor = overlapping[0].element

            // Step 3: Calculate the offset relative to the anchor
            // In FCPXML, connected clip offset is relative to the anchor clip's
            // start position in the timeline
            connected_offset = overlay_start - anchor.timeline_start

            // Step 4: Build the connected clip element
            connected_clip = AssetClip(
                ref=get_or_create_asset(overlay_clip.source_path),
                lane=lane,
                offset=to_rational(connected_offset, frame_rate),
                start=to_rational(overlay_clip.trim_start_seconds, frame_rate),
                duration=to_rational(overlay_clip.duration_seconds, frame_rate),
                // ... transform, opacity, volume from overlay_clip properties
            )

            // Step 5: Attach to the anchor
            anchor.add_connected_clip(connected_clip)

    RETURN spine
```

#### Finding the Nearest Spine Element (No Overlap Case)

When a V2+ clip has no overlap with any spine element (e.g., it sits entirely in a region beyond the last spine clip or within an uncharted gap), the algorithm must still find an anchor:

```
FUNCTION find_nearest_spine_element(spine: Spine, target_time: float) -> SpineElement:
    """Find the nearest spine element to attach to when no overlap exists."""

    // Strategy: prefer preceding clip, then following clip, then extend spine

    preceding = None
    following = None

    FOR each element IN spine.elements:
        IF element.timeline_end <= target_time:
            preceding = element  // Keep updating — we want the closest preceding
        ELIF element.timeline_start >= target_time AND following IS None:
            following = element  // First element after target
            BREAK  // No need to continue

    // Preference order:
    // 1. Nearest preceding spine clip (not gap)
    IF preceding IS NOT None AND preceding.type == "clip":
        RETURN preceding

    // 2. Nearest preceding gap (connected clips CAN attach to gaps in FCPXML)
    IF preceding IS NOT None AND preceding.type == "gap":
        RETURN preceding

    // 3. Nearest following spine clip
    IF following IS NOT None AND following.type == "clip":
        RETURN following

    // 4. Nearest following gap
    IF following IS NOT None AND following.type == "gap":
        RETURN following

    // 5. No spine elements exist — create a gap element to serve as anchor
    gap = Gap(
        duration=to_rational(target_time + overlay_clip.duration_seconds, frame_rate)
    )
    spine.prepend(gap)
    RETURN gap
```

#### Tie-Breaking Rules

When multiple spine clips have equal overlap with a V2+ clip, the following deterministic rules apply:

| Scenario | Rule | Rationale |
|----------|------|-----------|
| Two spine clips have exactly equal overlap duration | Select the clip with the **earlier** start time | Deterministic, predictable, matches editorial intuition (overlay "belongs to" the clip it starts over) |
| V2+ clip exactly spans two V1 clips 50/50 | Select the **first** (earlier) clip | Same as above |
| V2+ clip starts at the exact boundary between two spine clips (zero overlap with the first, full overlap with the second) | Select the **second** clip (the one with overlap) | The first clip has zero overlap; the algorithm naturally selects the one with nonzero overlap |
| V2+ clip is entirely within a gap | Attach to the **gap element** | FCPXML allows connected clips on `<gap>` elements. This preserves the overlay's timeline position without forcing it onto a distant clip. |
| Gap and clip have equal overlap | Prefer the **clip** over the gap | Clips are more stable anchors; gaps may be removed during timeline edits in FCP |

#### Audio Track Lane Assignment

Audio tracks below the primary storyline use negative lane values:

```
Audio track mapping:
  A1 (primary audio linked to V1) → Part of the spine clip (no separate lane)
  A2 (standalone audio)           → lane = -1
  A3 (standalone audio)           → lane = -2
  A4 (standalone audio)           → lane = -3
  ...
  An                              → lane = -(n - 1)
```

If A1 audio is linked to a V1 video clip (shared `link_id`), the audio is not a separate connected clip — it is part of the same `<asset-clip>` element in the spine, with appropriate audio role assignment. Only standalone audio clips (no `link_id` match to any V1 clip) become connected clips with negative lanes.

#### Edge Cases

**Edge case 1: V2 clip starts before its anchor spine clip.**

This can happen when a V2 clip starts before the first V1 clip (e.g., a title card that appears before the main content). FCPXML allows negative offsets on connected clips:

```xml
<asset-clip ref="r2" offset="0s" duration="10010/2500s" ...>
    <!-- Connected clip starts 2 seconds BEFORE the anchor -->
    <asset-clip ref="r3" lane="1" offset="-5005/2500s" duration="5005/2500s" .../>
</asset-clip>
```

FCP imports negative offsets correctly. The connected clip appears before its anchor in the timeline. However, this should be validated by testing with the target FCPXML version, as older versions may handle negative offsets differently.

**Edge case 2: V2 clip spans across many V1 clips.**

If a V2 clip spans 5 or more V1 clips (e.g., a long lower-third graphic), it is attached to the V1 clip with the greatest overlap. The connected clip's duration extends beyond its anchor — this is valid in FCPXML. FCP renders the connected clip for its full duration regardless of the anchor's duration.

**Edge case 3: V2 clip entirely within a gap (no V1 clips at that time).**

Create a `<gap>` element in the spine if one doesn't already exist at that position. Attach the V2 clip to the gap:

```xml
<spine>
    <asset-clip ref="r2" offset="0s" duration="10010/2500s" .../>
    <gap offset="10010/2500s" duration="5005/2500s">
        <!-- V2 clip attached to the gap -->
        <asset-clip ref="r3" lane="1" offset="0s" duration="3003/2500s" .../>
    </gap>
    <asset-clip ref="r4" offset="15015/2500s" duration="7507/2500s" .../>
</spine>
```

**Edge case 4: V3+ clips (lane 2, 3, etc.).**

The same algorithm applies. Lane numbers increment with track index:
- V2 → lane 1
- V3 → lane 2
- V4 → lane 3

Multiple connected clips can share the same anchor with different lanes. FCP stacks them vertically in the timeline:

```xml
<asset-clip ref="r2" offset="0s" duration="10010/2500s" ...>
    <asset-clip ref="r3" lane="1" offset="0s" duration="5005/2500s" .../>  <!-- V2 -->
    <asset-clip ref="r4" lane="2" offset="2002/2500s" duration="3003/2500s" .../>  <!-- V3 -->
</asset-clip>
```

**Edge case 5: Overlapping connected clips on the same lane.**

The abstract model forbids overlap on the same track (validated upstream). If this invariant is violated, the FCPXML generator rejects the sequence with:

> "Clips '{clip_a}' and '{clip_b}' overlap on track V{track_index}. FCPXML does not allow overlapping connected clips on the same lane. Split or trim the clips to remove the overlap."

**Edge case 6: Connected clip with zero duration.**

Rejected during validation. Minimum connected clip duration is one frame at the sequence's frame rate.

#### Verification After Generation

After the full connected-clip attachment pass, the generator performs a consistency check:

1. **All V2+ clips accounted for**: Count connected clips across all spine elements. Must equal the total number of V2+ clips in the abstract model.
2. **No orphaned connected clips**: Every connected clip has a valid anchor (not null, not deleted).
3. **Lane uniqueness per time range**: No two connected clips on the same lane overlap in timeline position within the same anchor.
4. **Offset validity**: Every connected clip's offset + duration does not result in a negative timeline position (unless intentionally using a negative offset as described in Edge Case 1).


## Summary

This plan transforms the Wideframe agent from a standalone video editing assistant into a native plugin platform spanning Adobe Premiere Pro, DaVinci Resolve, and Final Cut Pro. The core intelligence — media analysis, transcript processing, sequence building, editing workflows, AI generation, and cloud integrations — transfers directly. The new engineering work centers on three areas: NLE-specific adapter layers (ExtendScript bridge for Premiere, Python scripting bridge for Resolve, FCPXML interchange for FCP), an FCPXML generator that translates the track-based abstract model to FCP's spine-based data model, and a client-server architecture that lets multiple NLE plugins share one backend.

The FCPXML generator is the critical path item and the most significant new engineering effort. It requires a rational time library, a spine construction algorithm, and extensive validation — but once built, it serves both FCP and Resolve (which imports FCPXML for operations its scripting API cannot perform).

Delivery is phased across five milestones: Premiere plugin first (leveraging the existing `.prproj` generator), then FCP (requiring the FCPXML generator), then Resolve (reusing the FCPXML generator plus Python scripting), then cross-NLE features and advanced capabilities. Each milestone produces a shippable product that delivers value independently.

The risk register identifies 18 risks spanning API limitations, platform review processes, performance, competition, and format compatibility. The highest-impact risks (NLE crashes, vendor AI competition, Adobe deprecating ExtendScript) have concrete mitigations and fallback strategies. The most likely risks (UXP API gaps, Resolve requiring Studio, FCP read-only extensions) are already accounted for in the architecture — the plugin is designed to work within these constraints from day one, using interchange files as the reliable fallback when direct API manipulation is unavailable.

The testing strategy is comprehensive: unit tests for core logic, integration tests with actual NLE applications, end-to-end workflow tests simulating real user scenarios, and cross-NLE compatibility tests ensuring the same creative intent produces equivalent results regardless of which NLE the user prefers. A CI/CD pipeline with macOS and Windows runners, automated NLE installations, and a test matrix covering NLE versions and operating systems ensures regressions are caught before they reach users.
