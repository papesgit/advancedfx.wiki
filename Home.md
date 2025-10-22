# HLAE Overlay — Feature Overview

This fork adds a **in-game overlay** for HLAE to make common workflows — camera work, recording, and observing — faster and visual.  
It’s lightweight, keyboard/mouse friendly, and designed to sit on top of CS while you work.

- Toggle overlay: **F8**
- Tabs: **Campath**, **Recording**, **Misc**, **Observing**, **Settings**

## Hotkeys
| Key | Action |
|-----|--------|
| **G** | Set gizmo to *Translate* |
| **R** | Set gizmo to *Rotate* |
| **Space** | Toggle demo pause |
| **C** | Toggle mirv camera control |
| **0–9** | Execute spec commands (when enabled) |

## RMB-passthrough/RMB-Viewport
| Key | Action |
|-----|--------|
| **F** | Adjust FOV|
| **R** | Adjust Roll |
| **Scroll** | Adjust camera speed |

## Smooth-Camera mode
| Key | Action |
|-----|--------|
| **Q** | Lock on player|
| **Shift+Scroll** | Adjust camera speed |
| **Scroll** | Adjust FOV |
| **Ctrl** | Camera down |
| **Space** | Camera up |

---

## What this fork adds (at a glance)

- **Campath tools in-UI** — preview, add/clear points, seek to start, load/save, and quick toggles for interpolation plus helpers like Sequencer/Gizmo/Camera Control.
- **Sequencer and Curve Editor** — can be accessed from Campath helpers for fine timing, gizmo editing or curve work.
- **One-stop Recording tab** — set record path, open recordings folder, apply FPS override, screen capture toggle, HUD visibility switches, and ready-made FFmpeg profiles (ProRes, x264, x265, sequences, depth exports). Start/End are one click.
- **Viewport window** — live game preview (backbuffer or before-UI) with optional HUD display
- **Misc utilities** — quick access to DOF and Attachment windows, Event Browser, and visual tweaks like Near-Z or No-Vis.
- **Observing workflow** — enable observing mode, bind 0–9 to players, manage observing cameras and profiles, and optionally show HUD or radar inside the overlay. A built-in GSI server provides radar/HUD sync.


---

## Tabs

### Campath
Build and preview camera paths:
- Enable/disable preview, add/clear points, go to start, load/save files.
- Quick toggles: Show Sequencer, Camera Control, and Gizmo.

### Recording
Everything you need to capture:
- Set record path (with folder picker) and open the folder directly.
- Start/End Recording buttons (auto pause/resume demos as needed).
- FPS override, X-Ray toggle, record-screen, export-cam, hide HUD/death notices, animation fixes.
- Curated FFmpeg profiles (ProRes, x264/x265, sequences) and depth presets for easy export.

### Misc
Handy extras:
- Open DOF Control and Attachment Control windows.
- Event Browser for demo parsing/browsing.
- Render tweaks: Near-Z (reduce near clipping) and No-Vis (disable out-of-bounds culling).

### Observing
For spectating and broadcast-style workflows:
- Enable observing, bind 0–9 to players (with auto-assign helper).
- Manage observing cameras and profiles.
- Optional overlay HUD and Radar; built-in radar assets are auto-loaded, and a small GSI server can be started/stopped here.

### Settings
Make the overlay comfortable:
- UI scale presets and font choice; demo Open dialog.
- **Viewport** — open/close the viewport window, dim game.
- **workspace mode** — enable external window mode (experimental).

---

## Quick Start

**Campaths**
1. Open a demo from **Settings** and press **F8** if the overlay isn’t visible.  
2. Use **Campath** to drop a few camera points and preview.  
3. Switch to **Recording** to set your output folder and pick an FFmpeg profile, then click **Start Recording**.  

**Observing**
1. In **Settings**, enable "Show Viewport" (and if preferred "Dim Game")
2. In **Observing**, bind **0–9** to players and enable GSI server + HUD/Radar for live switching.
3. Enable **Show Cameras** to show the Observing Cameras window and add profiles with campaths, trigger cinematics by clicking on added cameras, drag to reorder.
> _**Important:** Copy the **gamestate_integration_drweissbrot_hud_paper.cfg** located in the **resources** folder into CS2's **cfg** folder for HUD/Radar to work_

---

## FAQ

### **Q: The overlay flickers?**

**A:** You probably started CS2 with the **-tools** argument, its currently not supported.