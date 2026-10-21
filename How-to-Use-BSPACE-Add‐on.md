# BSPACE Blender Add-on

**BSPACE** (version 1.1.0, Blender 5.0 or newer) is the Blender front end of SpaceConverter. It connects to a running `space_converter` server, shows which particle types and data blocks the dataset contains, sends extraction requests (region, resolution, kernel, filters), and imports the returned volume into the scene with a ready-made material.

## Installation

The add-on is in the repository under [`blender_addons/bspace`](https://github.com/It4innovations/space-converter/tree/main/blender_addons/bspace).

1. Make a zip of the folder so that the archive contains `bspace/__init__.py` (the folder must stay named `bspace`):
   ```bash
   cd space-converter/blender_addons
   zip -r bspace.zip bspace -x "*/__pycache__/*"
   ```
2. In Blender open **Edit > Preferences > Add-ons**, click the **⌄** menu in the top-right corner and choose **Install from Disk…**, then select `bspace.zip`.
3. Enable **BSpace** in the add-on list.
4. Expand the add-on entry and set the preferences (below). Blender saves them automatically unless auto-save is off; then click **Save Preferences**.

BSPACE is a legacy add-on (it is not packaged as a Blender Extension), and it needs no Python packages beyond those bundled with Blender.

## Add-on Preferences

| Setting | Default | Meaning |
|---|---|---|
| **Temp** | empty (system temp directory) | Local folder where received volumes are written (`.vdb`, `.nvdb`, `.cub`). |
| **Server** | `localhost` | Host of the `space_converter` server, or of `cyclesphi_space` in remote mode, or `localhost` when you use an SSH tunnel. |
| **Port** | `5000` | Its port. |
| **NVDB Converter** | empty | Path to `nano2vdb`. Needed only when the server runs with `--nanovdb`: the add-on converts the received NanoVDB file to OpenVDB before importing it. |
| **VDB Merger** | empty | Path to `vdb_merge`, used by **MergeVDB**. |
| **VDB to Histogram** | empty | Path to `vdb2histo`, used by **Histogram VDB**. |
| **VDB to PNG** | empty | Path to `vdb2png`, used by **VDB to PNG**. |

The four tools are built and installed together with `space_converter` (in its `bin` directory). Buttons whose tool path is empty do nothing.

## The BSPACE panel

The add-on adds a **BSPACE** tab to the sidebar of the 3D Viewport (press **N** to show the sidebar). The tab holds seven sub-panels. The schematic shows them all expanded; in Blender, Local Settings, Remote Settings, Environment and Geometry start collapsed. Fields that depend on another setting appear only when that setting has the value noted in orange.

![Layout of the BSPACE panel](images/bspace_layout.svg)

### 1. Local Settings

- **Temp**: the local folder for received files (the same setting as in the preferences).

### 2. Remote Settings

- **Server**, **Port**: where the add-on connects (the same settings as in the preferences). The add-on always opens one TCP connection to this address: to `space_converter` in [Local Mode](Local-Mode), to the `--space-port` of `cyclesphi_space` in [Remote Mode](Remote-Mode), or to the local end of an SSH tunnel.

### 3. Environment

- **Set World Environment**: prepares the scene for volume rendering: black world background with zero strength, the viewport in Rendered shading, EEVEE volumetrics (start 0.001, end 1000, tile size 4, 64 samples), Cycles volume step rate 0.1 and 64 steps, and view clipping 0.1–100000.

### 4. Geometry

- **BBOX Size** [1000]: edge length of the object-space cube onto which the converter maps the whole dataset. It is sent with every request as the object size, and changing it rescales the `BSPACE_BBOX` empty.
- **Grid Dim** [100]: grid resolution per axis of the extracted region.
- **Create BBOX**: (re)creates `BSPACE_BBOX`, a cube-shaped empty that spans 0..BBOX Size on each axis. The region you extract is the volume of this empty: move and scale it to zoom into part of the data. It is created automatically when you first extract.

### 5. Connection

- **Connect**: connects to Server:Port, asks for the dataset description and fills the list in **Extract**. It also reads the animation range of the dataset, if the server was started with `--anim`.
- **Disconnect** (shown while connected): closes the connection. The server keeps running.

If the connection fails, Blender reports "not connected to the BSpace server"; the reason (refused, unknown host) is printed in Blender's system console.

### 6. Extract

The list shows every available **Type – Block** pair (for example `Gas - Density`); the filter field under the list searches it. Select one, set the options and click **Extract Data**.

| Setting | Default | Meaning |
|---|---|---|
| **Extracted Type** | Sparse | **Sparse**: each particle writes its value into one voxel. **Dense**: particles are splatted with an SPH kernel. **Particle**: the particles themselves are imported as a point cloud. |
| **Dense Type** | Cubic | Dense only. SPH kernel: Cubic, Quintic, WendlandC2, C4, C6, C8. |
| **Dense Norm** | NONE | Dense only. **NONE**: sum of value × kernel weight. **Count**: divided by the particle count. **SPHInterpolation**: divided by the kernel-weight sum (an SPH average). **VoxelVolume**: divided by the voxel volume, giving a physical density that stays consistent when you zoom or change the BBOX. |
| **Shader From Min / Max** | 0 / 0 | Only with VoxelVolume. Fixed colour-map range shared by all VoxelVolume extractions; when both are 0 they are taken from the first extraction. |
| **Particle Type** | Geometry Nodes | Particle only. **Geometry Nodes**: a mesh with one vertex per particle and a Geometry Nodes setup that instances spheres scaled by the `radius` attribute. **Point Cloud**: a native point cloud object. |
| **Radius Multiplier** | 0 | Scales each particle's radius; 0 keeps the radius from the data. |
| **Min. Value / Max. Value** | ±3.4·10³⁸ | Only particles whose value lies in this range are used. |
| **Mat. Density** | 1 | Strength of the material created for the result (the Math node that scales emission and alpha). |
| **Anim Type** | NONE, or as reported by the server | **NONE**: one snapshot. **ALL(path)**: the server writes one file per frame on its own file system and sends their path; Blender imports them as a volume sequence. **ALL(merge)**: all frames merged into one volume. **FRAME(extract)**: extract only the frame in **Frame**. |
| **Frame** | 0 | Frame to extract. |
| **Task Counter** | 0 | Increases by one with every extraction; the server uses it in the names of the files it writes. |
| **Start / End** | from the server | Read-only animation range of the dataset. |
| **Replace Path** | off | ALL(path) only. When Blender sees the server's output folder under a different path (for example a mounted cluster file system), replace **Orig Path** with **New Path** in the received file names. |
| **Register** | off | Extract again automatically on every frame change, with **Frame** set to the current frame. The setting is saved in the .blend file. |

**Extract Data** sends the request, waits for the result and imports it:

- The volume is saved to **Temp** as `<Type>-<Block>-out_<date-time>.vdb` and imported as a Volume object named after the data, with its transform locked. All earlier BSPACE objects are hidden, so only the latest result is visible.
- A material is created: the `density` grid → Map Range (set to the result's value range) → Color Ramp (blue–green–red) → emission plus absorption, with the strength from **Mat. Density**.
- A colour bar with the value range and the data name is drawn in the bottom-left corner of the viewport whenever a BSPACE object is active.
- The object stores the request in custom properties (`MIN_VALUE`, `MAX_VALUE`, `GRID_DIM`, `BBOX_MIN`, `BBOX_MAX`, `DENSE_TYPE`, `DENSE_NORM`, `FILTER_MIN`, ...), visible in **Object Properties > Custom Properties**.
- If the server returns no data (remote rendering with `cyclesphi_space`), only a wireframe box `BSPACE_INTERACTIVE_BBOX` is created to show the extracted region.

**Ctrl+W** in the viewport starts a box zoom (**Zoom Border**) and runs **Extract Data** again as soon as the view has changed.

### 7. Data

- **Material › Density**: the material strength of the active BSPACE object, for adjusting it after extraction.
- **Find BBOX**: asks the server for the extent of the selected particle type and fits `BSPACE_BBOX` around it, as a cube.
- **Select BBOX**: selects `BSPACE_BBOX`.
- **Move BBOX to Cursor**: moves `BSPACE_BBOX` to the 3D cursor.
- **Select VDB**: all imported results. Clicking a row shows that object and hides the other BSPACE objects.
- **Merge VDB**: **Deselect All** hides all BSPACE objects; clicking rows in the list shows the objects to merge; **MergeVDB** runs `vdb_merge` on the visible volumes and imports the merged file.
- **Histogram › Histogram VDB**: runs `vdb2histo` on the first visible BSPACE volume and loads the histogram as an image (open it in the Image Editor).
- **2D Image**: **Slice Axis** (X, Y, Z) and **Slice Number** select a slice; **VDB to PNG** runs `vdb2png` on the first visible BSPACE volume, using the colours of its Color Ramp, and loads the PNG as an image.

## Typical session

1. Start `space_converter` in server mode on the cluster (see [How to Use SpaceConverter](How-to-Use-SpaceConverter#run-modes)) and, if needed, an SSH tunnel to it.
2. In Blender: **Set World Environment**, check **Server** and **Port**, then **Connect**.
3. Select a Type – Block pair, keep **Sparse** for a quick look and click **Extract Data**. The whole dataset is shown at the chosen **Grid Dim**.
4. Move and scale `BSPACE_BBOX` around the interesting region (or use **Find BBOX** or Ctrl+W), raise **Grid Dim**, switch to **Dense** with a Wendland kernel and **SPHInterpolation**, and extract again.
5. Adjust **Mat. Density** and the Color Ramp in the Shader Editor; render with EEVEE or Cycles.

## Notes

- The output format is decided by the server: OpenVDB by default, NanoVDB with `--nanovdb` (needs **NVDB Converter**), CUB with `--cub` (saved to Temp but not importable).
- If **Extract Data** fails, the add-on reconnects once and retries the request before showing the error.
