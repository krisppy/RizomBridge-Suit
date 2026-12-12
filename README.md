# RizomBridge Suit

![RizomBridge Suit](artworks/rizombridge_suit.jpg)

Seamless 1-click **RizomUVLiveLink** and UV data exchange between **Blender**, **Cinema 4D**, **Autodesk Maya**, **Autodesk 3ds Max**, and **RizomUV**—powered by a unified `core/` LiveLink & exchange engine.

> **[Get RizomBridge Suit v1.0.0 on Gumroad ($15)](https://pkrisppy.gumroad.com/l/pdthbl)** — Includes all 4 DCC bridges (Blender, Cinema 4D, Maya, 3ds Max) + full installation guide.

---

## Included Packages

| Host DCC | Release Archive | Version | Default Orientation | Key Features |
|---|---|---|---|---|
| **Blender** (`4.2 LTS – 5.3+`) | `rizom_bridge_blender_v1.0.0.zip` | `v1.0.0` | `Z`-up / `-Y`-forward | Native Blender Extension (`blender_manifest.toml`), Transfer/Settings N-panel tabs, auto Object-Mode switch on Export/Import, in-place BMesh UV transfer, custom suite icon. |
| **Cinema 4D** (`2024 – 2027`) | `rizom_bridge_c4d_v1.0.0.zip` | `v1.0.0` | `Y`-up / `+Z`-forward | Native `.pyp` command plugin (`GeDialog`), background document round-trip, `UVWTag` transfer with single-step Undo. |
| **Autodesk Maya** (`2025 – 2027`) | `rizom_bridge_maya_v1.0.0.zip` | `v1.0.0` | `Y`-up / `+Z`-forward | Native `maya.cmds` UI, temporary namespace import, `polyTransfer` (`vertexColor=0`) + partial history bake, one-click shelf installer. |
| **Autodesk 3ds Max** (`2024 – 2027`) | `rizom_bridge_max_v1.0.0.mzp` | `v1.0.0` | `Y`-up / `+Z`-forward | Drag-and-drop `.mzp` installer, quad-preserving `Editable Poly` export, flicker-free pure-Python binary FBX/OBJ UV reader, direct `polyop` UV baking (`Map Channel 1–99`), and clean modifier stack handling. |

---

## Compatibility Matrix

### RizomUV Version Compatibility

All four plugins support both modern **RizomUVLiveLink** builds and legacy **RizomUV** releases:

| RizomUV Version | Connection Mode | How It Works |
|---|---|---|
| **RizomUV 2022.2 – 2026.x+** (Current & Recent Releases) | **RizomUVLiveLink** (TCP, Default) | Dynamically loads the `RizomUVLink` Python module directly from the detected RizomUV installation folder (no hardcoded version DLLs). Updates meshes in-place inside a single RizomUV window and auto-saves before importing back into your DCC. |
| **RizomUV 2018 – 2022.1** (Legacy Releases) | **Lua Script Fallback (`-cfi`)** | Automatically launches `rizomuv.exe -cfi rizombridge_load.lua` using `ZomLoad(...)` when `RizomUVLink` is unavailable or disabled in **Settings**. Press **Ctrl+S** in RizomUV before clicking **Import** in your DCC. |

> **Using Multiple RizomUV Versions Side-by-Side:** By default, **Auto-Detect RizomUV** scans the Windows Registry, `Program Files`, and `PATH` and selects the newest installed version. To target an older RizomUV build instead, open **Settings** (or Add-on Preferences in Blender), uncheck **Auto-Detect RizomUV**, and browse to that build's `rizomuv.exe`.

### DCC Host & OS Compatibility

* **Operating System:** Windows 10 / 11 (x64) with automatic Registry & installation folder detection (`macOS` / `Linux` supported via manual executable path in **Settings**).
* **Exchange Formats:** `FBX` (default, preserves multi-channel UVs, smoothing groups, and quad/n-gon topology) and `OBJ`.
* **Python / Qt Runtimes:** Automatically supports both **PySide6 / shiboken6** (Maya 2025+, 3ds Max 2025+) and **PySide2 / shiboken2** (Maya 2022–2024, 3ds Max 2024).

---

## Installation & Quick Start

### 1. Blender (`rizom_bridge_blender_v1.0.0.zip`)
1. Open Blender (`4.2 LTS` or newer) and go to **Edit → Preferences → Get Extensions**.
2. Click the top-right dropdown (`⌄`) and choose **Install from Disk...**, then select `rizom_bridge_blender_v1.0.0.zip`.
3. Open the **3D Viewport** sidebar (`N` key) → **Rizom Bridge** tab.
4. Select your mesh(es) and click **Export** to unwrap in RizomUV, then click **Import** to update your active UV map in place.

### 2. Cinema 4D (`rizom_bridge_c4d_v1.0.0.zip`)
1. Extract `rizom_bridge_c4d/` into your Cinema 4D `plugins` folder (e.g., `%APPDATA%\Maxon\Maxon Cinema 4D <version>\plugins\`).
2. Restart Cinema 4D and launch **Extensions → Rizom Bridge C4D**.
3. Select editable polygon object(s) (`C` key if parametric), click **Export**, unwrap/pack in RizomUV, and click **Import**.

### 3. Autodesk Maya (`rizom_bridge_maya_v1.0.0.zip`)
1. Extract `rizom_bridge_maya/` into your Maya `scripts` folder (`Documents\maya\<version>\scripts\`).
2. Run the following in Maya's Python Script Editor:
   ```python
   import rizom_bridge_maya
   rizom_bridge_maya.show()
   ```
   *(Optional)* Add a shelf button with the suite icon to your active shelf:
   ```python
   rizom_bridge_maya.install_shelf_button()
   ```
3. Select your mesh transform(s) and click **Export** / **Import**.

### 4. Autodesk 3ds Max (`rizom_bridge_max_v1.0.0.mzp`)
1. Drag and drop `rizom_bridge_max_v1.0.0.mzp` directly into any 3ds Max viewport.
   * Installs `rizom_bridge_max/` to `$userScripts`, MacroScript `RizomBridgeMax` (`Category: RizomBridge`) to `$userMacros`, and toolbar BMP icons to `$userIcons`.
   * On **3ds Max 2025–2027**, add it to your menu bar or toolbar via **Customize → Menu Editor...** or **Customize → Customize User Interface...** (`Category: RizomBridge`).
2. Select your geometry object(s), choose your target **Map Channel** (`1–99`), and click **Export** / **Import**.
3. Keep **Bake UVs into Editable Poly/Mesh (Clean Stack)** checked (default) for flicker-free, modifier-clutter-free UV updates.

---

## Troubleshooting

* **Polygon count mismatch on Import:** Ensure you do not add/delete faces or apply destructive topology changes inside RizomUV before importing back, or click **Export** once to re-sync the mesh.
* **Custom RizomUV install location:** Open **Settings**, uncheck **Auto-Detect RizomUV**, and click `...` next to **Rizom Path** to pick `rizomuv.exe` manually.
