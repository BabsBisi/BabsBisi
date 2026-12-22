# Pinpoint 3D — Open-Source 3D Pipeline Bridges & Spatial Review Spec

**Pinpoint 3D** (by **BabsBisi Tech**) is an open-core, cross-tool, cross-engine 3D spatial review and live asset-sync pipeline connecting any 3D creation tool (**Blender, Autodesk Maya, 3ds Max, Cinema 4D, ZBrush**) directly into any real-time engine (**Unreal Engine, Unity, Godot**) and the browser.

- **Download Pinpoint 3D Blender Add-on (v0.3.3) — Free (Windows, macOS & Linux · Blender 3.6+):** https://github.com/BabsBisi/Pinpoint-3D-Pipeline/releases/download/v0.3.3/Pinpoint3D_addon.py
- **Live Browser 3D Spatial Review Hub:** https://orbit-pin-review.lovable.app
- **Live Engine Hot-Reload Demo (0:24):** https://youtu.be/OMLk2HR8ulA
- **Full Platform & Spatial Review Walkthrough (1:36):** https://youtu.be/5cH8YX5hYo8
- **Repositories:** https://github.com/BabsBisi?tab=repositories
- **Pinpoint 3D:** https://github.com/BabsBisi/Pinpoint-3D-Pipeline

---

## Repository Structure

```text
Pinpoint-3D-Pipeline/
├── blender/   # Blender Python add-on (v0.3.3): 1-click scale/pivot/naming/UCX prep & live sync sender
├── unreal/    # Unreal Engine 5 receiver script/plugin: in-place live viewport hot-reload
└── spec/      # Open JSON specification for surface-locked 3D spatial pins & sync manifests
```

## Core Open-Source Capabilities

1. **Automated 1-Click Mesh Prep (`blender/`):**
   - Applies scale and rotation transforms cleanly (`1.0` uniform scale).
   - Snaps object origin pivot to **bottom-center** of the bounding box for accurate level placement.
   - Standardizes mesh naming (`SM_` / `SK_`) and generates convex collision hulls (`UCX_`).
   - Packs PBR textures cleanly and exports UE-ready `.FBX` + JSON sync manifests (plus `.GLB` for browser review).
2. **Live In-Place Viewport Hot-Reload and Safe Mode pull alerts + 1-Click Rollback (`unreal/` — Unity & Godot next):**
   - Pushes updated assets directly into an open game engine level without breaking actor transforms or spawning duplicate assets with notification and option to 1-Click Rollback version
3. **Open Spatial Pin JSON Schema (`spec/`):**
   - Engine-agnostic coordinate, surface-normal, camera-angle, and v1-to-v2 revision schema so any 3D tool or viewer can read/write spatial review notes without vendor lock-in.

---

## Roadmap

- [x] **Phase 1:** Zero-login browser 3D spatial review hub + surface-locked pins + v1-to-v2 comparison
- [x] **Phase 2 (Active Prototype):** Blender 1-click mesh normalization **Live Now** & Unreal Engine 5 live viewport hot-reload **Final Testing**
- [ ] **Phase 3a:** Unity (C# Editor Window) & Godot (GDScript/C# EditorPlugin) live hot-reload receivers
- [ ] **Phase 3b:** Autodesk Maya & 3ds Max Python pipeline exporters
- [ ] **Phase 4:** Cinema 4D, ZBrush & open-source AI mesh/rigging integrations.

---

## License

All DCC plugins, engine receiver bridges, and JSON spatial specifications in this repository are open-source under the **Apache License 2.0**.
