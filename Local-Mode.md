# Local Mode (rendering in Blender on your PC)

In local mode SpaceConverter runs where the data is (usually a cluster), and every extracted volume is sent over TCP to Blender on your PC, which renders it with EEVEE or Cycles. Only the extracted grid travels over the network, not the simulation data.

## Step 1: Start SpaceConverter as a server

Run `space_converter` without `--info` and `--export-data`; it loads the dataset and then listens on `--port` (default `5000`):

```bash
srun -n 128 space_converter --data-type GADGET --gadget-file data/snap_091 \
    --max-mem-size 100000 --buffer-size 150.0 --part-alloc-factor 1.2 --output-path out --port 5000
```

See [How to Use SpaceConverter](How-to-Use-SpaceConverter) for all options. Command-line options that the add-on cannot set (for example `--nanovdb`, `--radius-const`, `--calc-radius-neigh`) apply to every request.

## Step 2: Connect to the server

If your PC can reach the compute node directly, use the node's host name in the add-on. On clusters where only the login nodes are reachable, open an SSH tunnel through a login node:

```bash
ssh -L 5000:NODE:5000 user@login.cluster
```

- the first `5000` is the local port, which you enter in BSPACE (with Server `localhost`);
- `NODE:5000` is the compute node running `space_converter` and its `--port`.

## Step 3: Extract data in Blender

1. In the 3D Viewport open the sidebar (**N**) and the **BSPACE** tab ([add-on guide](How-to-Use-BSPACE-Add‐on)).
2. In **Remote Settings** check **Server** and **Port** (`localhost` and `5000` with the tunnel above).
3. Click **Set World Environment**, then **Connect**. The **Extract** list fills with the dataset's Type – Block pairs.
4. Select an entry, choose the extraction options and click **Extract Data**.

The volume is written to the **Temp** folder, imported as a Volume object with a ready-made material, and listed under **Select VDB**. You can view it with EEVEE or Cycles and edit the material in the Shader Editor; the extraction parameters are stored in the object's custom properties. To look at a smaller region in more detail, move or scale `BSPACE_BBOX`, raise **Grid Dim** and extract again.

## Local Mode Overview

![Local mode workflow](uploads/cc6d1f7d355d70f9f25466a1ed0af3bd/spaceconverter_mode_local.png)

### Workflow Description

The workflow starts on an HPC cluster, where the simulation data (particles, or the cells of a grid or AMR code, read by one of the [supported readers](Supported-Data-Formats)) is **loaded** in parallel: each MPI rank reads part of the input.

In the **voxelization** stage each rank converts its particles into a volume grid, either sparse (one voxel per particle) or dense (particles splatted with an SPH kernel), on the CPU or the GPU. The **reducing** stage merges the partial grids of all ranks into one grid on rank 0.

Rank 0 then **converts** the result into OpenVDB (or NanoVDB, with `--nanovdb`) and sends it over TCP to the user's PC.

On the PC, BSPACE writes the received file, **converts** NanoVDB to OpenVDB if needed (with `nano2vdb`), and **imports** it into Blender. The user explores the data in the BSPACE panel and **renders** it with EEVEE or Cycles.

Nothing has to be written on the cluster: each request is converted in memory and sent directly to Blender.
