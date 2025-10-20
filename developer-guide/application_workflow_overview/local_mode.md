---
title: Local Mode
---

# How to Run SpaceConverter in Local Mode (Local Means Local Rendering)

In the section [Command-Line Usage](usage-guide/how-to-use#command-line-usage), you can find all parameters for launching the application.

If neither `--info` nor `--export-data` is specified, **SpaceConverter** will start and begin listening on a port defined by the `--port` parameter (default is `7000`).

After launching Blender with the Space addon (see [**BSpace**](usage-guide/bspace)), go to the 3D Viewport, where the `BSPACE` panel is located.

If **SpaceConverter** is running on a remote cluster with login nodes, you first need to create an SSH tunnel using the command:

```bash
ssh -L 5000:node:7000 user@login.cluster
```

Here:

- `5000` is the local port, which should be set in the **BSpace** addon.
- `7000` is the remote port specified when starting **SpaceConverter** using `--port 7000`.

In the `Remote Settings` section of the `BSPACE` panel, check the server address and port to ensure they match the **SpaceConverter** instance.

To connect **BSpace** to **SpaceConverter**:

1. Go to the `Connection` section.
2. Click the `Connect` button.

After connecting, the `Extract` tab will show an overview of the loaded dataset. A `BBOX` object will be created for selecting the data. Once you click `Extract`, the workflow will start in `local mode` (with local rendering).

After data extraction, the data is saved to the directory specified in `Local Settings: Temp` section, and it appears in the helper table under `Select VDB`.

You can view the data using either the Eevee or Cycles renderers. The standard Shader Editor can be used to modify the material. Information about the dataset can be found in the Properties panel of the selected object (standard Blender tab).

# Local Mode Overview

![spaceconverter_mode_local](uploads/cc6d1f7d355d70f9f25466a1ed0af3bd/spaceconverter_mode_local.png)

## Description

The workflow begins on an HPC (High-Performance Computing) Cluster, where raw simulation data, typically in the GADGET or CHANGA particle formats, is first loaded across multiple compute nodes. This stage is referred to as the Loading (particles) step, where each node handles a portion of the input data in parallel to optimize for large-scale datasets.

Once the particle data is loaded, it proceeds to the Voxelization stage. In this step, the particle data is converted into volumetric grid representations—also known as voxels—on each compute node. The voxelized output can be produced in several formats, including NanoVDB, OpenVDB, and dense grid structures, depending on the intended downstream usage.

Following voxelization, the data enters the Reducing stage, where it is aggregated or consolidated across nodes. This reduction step ensures that the voxel data from different nodes is merged efficiently, resulting in a unified volume dataset that remains in either NanoVDB, OpenVDB, or dense format.

The next step is Conversion, which takes place on a single node. Here, the reduced volume data is transformed into a final format suitable for transfer and visualization, specifically NanoVDB or OpenVDB. After this conversion, the data is sent via TCP to the user’s local machine for further use.

On the User PC, the workflow continues with optional additional Conversion, allowing users to switch between NanoVDB and OpenVDB formats based on their preferred visualization tools. The data can then be Imported into a visualization environment using the OpenVDB format.

For interactive exploration, the user can utilize the BSpace GUI, which provides a graphical interface for viewing and manipulating volumetric data. For high-quality visual output, the user can initiate Visualization (Rendering) using Cycles, the rendering engine integrated with Blender. This rendering step specifically utilizes the NanoVDB format for optimized performance and quality.

Throughout the process, the system ensures efficient handling of large-scale volumetric simulation data, from initial loading and voxelization on an HPC cluster to final visualization and rendering on a user’s local machine.