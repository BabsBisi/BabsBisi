# Pinpoint 3D — 1-Click Blender-to-Unreal Pipeline & 3D Spatial Review

Pinpoint 3D (by BabsBisi Tech) eliminates manual export cleanup and scattered feedback loops. Prep meshes in Blender, hot-reload assets directly into Unreal Engine 5, and collect surface-locked 3D review notes in the browser—built on an open-core JSON specification ready to expand across engines and DCCs.

•**Live Browser 3D Spatial Review Hub:** https://orbit-pin-review.lovable.app

•**Blender Add-on (v0.3.3): Download for Windows, macOS & Linux (Blender 3.6+):** https://github.com/BabsBisi/Pinpoint-3D-Pipeline/releases/download/v0.3.3/Pinpoint3D_addon.py

•**Pinpoint 3D for Unreal Engine (v0.2.0): Download for Windows, macOS & Linux (Unreal Engine 5.2 - 5.5+):** https://github.com/BabsBisi/Pinpoint-3D-Pipeline/releases/download/v0.2.0/Pinpoint3D_UE.zip

•**Live Engine Hot-Reload Demo (0:24):** Watch the Blender-to-UE5 sync in action.  https://youtu.be/OMLk2HR8ulA

•**Full Walkthrough (1:36):** See spatial pins and v1-to-v2 revision comparisons. https://youtu.be/5cH8YX5hYo8

•**Core Repository:** View the source code and open JSON spec. https://github.com/BabsBisi/Pinpoint-3D-Pipeline

---

## Repository Structure

```text
Pinpoint-3D-Pipeline/
├── blender/   # Blender Python add-on (v0.3.3): 1-click scale/pivot/naming/UCX prep & live sync sender.
├── unreal/    # Unreal Engine 5 receiver script/plugin: in-place live viewport hot-reload.
└── spec/      # Open JSON specification for surface-locked 3D spatial pins & sync manifests.
```

## Core Open-Source Capabilities

1. **Automated 1-Click Mesh Prep (`blender/`):**
   - Applies scale and rotation transforms cleanly (`1.0` uniform scale).
   - Snaps object origin pivot to **bottom-center** of the bounding box for accurate level placement.
   - Standardizes mesh naming (`SM_` / `SK_`) and generates convex collision hulls (`UCX_`).
   - Packs PBR textures cleanly and exports UE-ready `.FBX` + JSON sync manifests (plus `.GLB` for browser review).
2. **Live In-Place Viewport Hot-Reload and Safe Mode pull alerts + 1-Click Rollback (UE5):**
   - Pushes updated assets directly into an open game engine level without breaking actor transforms or spawning duplicate assets with notification and option to 1-Click Rollback version.
3. **Open Spatial Pin JSON Schema (`spec/`):**
   - Engine-agnostic coordinate, surface-normal, camera-angle, and v1-to-v2 revision schema so any 3D tool or viewer can read/write spatial review notes without vendor lock-in.

---

## Roadmap

- [x] **Phase 1:** Zero-login browser 3D spatial review hub + surface-locked pins + v1-to-v2 comparison.
- [x] **Phase 2 (Active Prototype):** Blender 1-click mesh normalization & Unreal Engine 5 live viewport hot-reload **(Live Now)**.
- [ ] **Phase 3:** Cross-DCC & All-in-One AI Suite. Expanding to Unity, Godot, Maya, 3ds Max, ZBrush, and Cinema 4D alongside built-in AI Auto-Retopo, Auto-Rigging, Auto-UV Unwrapping, and Mocap Cleanup under one affordable plan based on user demands via requesting studio beta access at https://orbit-pin-review.lovable.app/

---

## License

All DCC plugins, engine receiver bridges, and JSON spatial specifications in this repository are open-source under the **Apache License 2.0**.
