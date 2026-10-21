# Remote Mode (rendering with CyclesPhi on the cluster)

Remote mode works like [Local Mode](Local-Mode), but the extracted volume never comes to your PC. It goes to **`cyclesphi_space`**, a [CyclesPhi](https://github.com/It4innovations/cyclesphi) render server with a SpaceConverter extension. CyclesPhi renders the volume on the cluster and streams only the rendered images to Blender, where the **BRaaS-HPC RenderEngine** add-on displays them in the viewport. This suits datasets whose volumes are too large to transfer.

The components:

| Component | Where | Repository |
|---|---|---|
| `space_converter` | cluster, next to the data | [space-converter](https://github.com/It4innovations/space-converter) |
| `cyclesphi_space` | cluster (render nodes) | [cyclesphi](https://github.com/It4innovations/cyclesphi) |
| BSPACE add-on | Blender on your PC | `blender_addons/bspace` in this repository |
| BRaaS-HPC RenderEngine add-on | Blender on your PC | [braas-hpc-renderengine-addon](https://github.com/It4innovations/braas-hpc-renderengine-addon) |
| BRaaS-HPC RenderEngine library (client/server TCP, camera and pixel transfer, used by the add-on and by CyclesPhi) | both sides | [braas-hpc-renderengine](https://github.com/It4innovations/braas-hpc-renderengine) |

and their connections:

| From | To | Port |
|---|---|---|
| BSPACE add-on | `cyclesphi_space` | `--space-port` |
| `cyclesphi_space` | `space_converter` | `--space-server`, `--space-server-port` (= the converter's `--port`) |
| BRaaS-HPC RenderEngine add-on | `cyclesphi_space` | `--port` |

## Step 1: Start SpaceConverter on a remote node

Start `space_converter` in server mode on a node (here `nodeX`) with a known port, for example `--port 7000` (see [How to Use SpaceConverter](How-to-Use-SpaceConverter#run-modes)).

## Step 2: Start `cyclesphi_space`

`cyclesphi_space` is built from CyclesPhi with `-DWITH_SPACE_CONVERTER=ON`, pointing CMake at the installed SpaceConverter package (`-Dspace_converter_DIR=<install>/lib64/cmake/space_converter`). On the rendering machine:

```bash
export CYCLES_VOLUME_GEOM=<volume object in the scene>
export CYCLES_VOLUME_ATTR=density
./cyclesphi_space --scene scene.xml --port 8000 --space-port 5000 --space-server nodeX --space-server-port 7000
```

- `--space-server nodeX`, `--space-server-port 7000`: where `space_converter` runs (defaults `localhost` and `7000`).
- `--space-port 5000`: where BSPACE connects (default `7001`).
- `--port 8000`: where the BRaaS-HPC RenderEngine add-on connects.
- `--scene`: the Cycles XML scene to render, including the camera, lights and the volume material. `CYCLES_VOLUME_GEOM` and `CYCLES_VOLUME_ATTR` name the volume object and attribute that every received grid replaces. The new grid is used from the next render request.

Use SSH tunnels for the ports you need to reach from your PC, as in [Local Mode](Local-Mode#step-2-connect-to-the-server).

## Step 3: Connect BSPACE

In the BSPACE panel set **Server** and **Port** to `cyclesphi_space`'s `--space-port` (or the local end of its tunnel), then **Connect** and **Extract Data** as in local mode ([add-on guide](How-to-Use-BSPACE-Add‐on)). The extracted grid stays on the cluster; Blender shows the extracted region as the wireframe box `BSPACE_INTERACTIVE_BBOX`.

## Step 4: Render with the BRaaS-HPC RenderEngine add-on

Install the add-on from its [releases](https://github.com/It4innovations/braas-hpc-renderengine-addon/releases) (requirements and preferences are described in its README), then:

1. In **Render Properties** select the render engine **BRaaS-HPC**.
2. In its **Server** section set **Server** and **Port** to `cyclesphi_space`'s `--port` (or the local end of its tunnel).
3. Switch the 3D Viewport to **Rendered** shading. The add-on connects, sends the camera, and shows the frames rendered by CyclesPhi, with the remote and local frame rates.

**Load BBox** creates a box object with the extent of the volume reported by the server. **Command Script** can name a Blender text block whose commands are sent to the render server.

## Remote Mode Overview

![Remote mode workflow](uploads/bb0f345f05962a140550eae78d61b91a/spaceconverter_mode_remote.png)

### Workflow Description

On **HPC cluster 1** the simulation data is **loaded** in parallel by the MPI ranks, **voxelized** (sparse or dense, CPU or GPU), and **reduced** to one grid, as in local mode. The result is **converted** to OpenVDB, or to NanoVDB when the converter runs with `--nanovdb`, and sent over TCP.

On the **user's PC**, the BSPACE add-on is the interface for choosing what to extract. The BSPACE extension of CyclesPhi connects the two sides: it passes the requests from BSPACE to SpaceConverter and receives the volume.

On **HPC cluster 2** (which can be the same cluster), CyclesPhi **imports** the volume into the XML scene and **renders** it. The rendered images are streamed back over the BRaaS-HPC RenderEngine connection and displayed in Blender's viewport by the BRaaS-HPC RenderEngine add-on.
