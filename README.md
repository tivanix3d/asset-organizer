# Asset Organizer — Grid Layout Tool for Blender

[![Blender Version](https://img.shields.io/badge/Blender-3.0_--_5.1+-orange.svg)](https://docs.blender.org/)
[![License](https://img.shields.io/badge/License-GPL_3.0-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Version](https://img.shields.io/badge/Version-1.2.0-green.svg)](./CHANGELOG.md)

Asset Organizer solves the most inefficient part of working with massive 3D asset packs and kitbash collections. Instead of dealing with overlapping meshes piled at the global origin upon import, this add-on instantly arranges every object into a perfectly sorted, ground-aligned presentation grid with one click.

---

## Key Features

* **6 Grid Sort Modes:** Instantly sort assets by vertex count, alphabetical name, or bounding box dimensions (ascending or descending).
* **Normalize Scale:** Automate uniform scaling across assets with wildly different dimensions for accurate visual comparison.
* **Precise World-Space Ground Alignment:** Evaluates the absolute lowest vertex of a mesh to snap assets flush to $Z = 0$, completely bypassing off-center or erratic object origin boundaries.
* **Keyword Exclusion Filter:** Skip processing for underlying structural geometry like "floor", "ground", or "plane" layouts.
* **Procedural Z-Axis Randomization:** Inject subtle, randomized rotational offsets on the Z-axis to break up robotic, repetitive placement lines.
* **Camera Auto-Framing:** Dynamically recalculate active viewport boundaries to fit the entirely generated presentation grid in one click.
* **Full Undo Engine Support:** Native structural integration matching default Blender `Ctrl + Z` undo stacks.

---

## Installation

### For Blender 4.2 and Above (Extensions Platform Format)
1. Download the repository source file packaged as `asset_organizer.zip`.
2. Open Blender and navigate to **Edit > Preferences > Extensions**.
3. Click the drop-down arrow in the top right corner and select **Install from Disk...**
4. Choose the `asset_organizer.zip` file and confirm installation.

### For Blender 3.0 to 4.1
1. Navigate to **Edit > Preferences > Add-ons**.
2. Click **Install...** and select the target zip file.
3. Enable the checkbox next to **Community: Asset Organizer**.

---

## Technical Specifications & Architecture

The tool is written in pure Python via the native `bpy` API with zero external dependencies, maximizing computational portability. 

### Alignment Physics Logic
To counteract erratic local origin offsets standard in imported asset packages, the core matrix calculation queries the world-space coordinate bounds directly from the evaluated dependency graph:

$$Z_{\text{offset}} = obj.location.z - \min(V_z \in \mathbf{M}_{\text{world}})$$

This shifts the absolute minimal world-coordinate vertex array exactly to the $Z$-plane grid boundary without destructively altering the local origin layout data blocks of your asset links.

---

## Repository Structure

```text
asset-organizer/
├── .gitignore
├── LICENSE
├── README.md
├── CHANGELOG.md
└── asset_organizer/
    ├── __init__.py
    └── blender_manifest.toml
