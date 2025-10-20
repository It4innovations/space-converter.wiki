---
title: Remote Mode
---





# How to Run SpaceConverter in Remote Mode (Remote Means Remote Rendering)

This mode is similar to running **SpaceConverter** in Local mode — see [Local Mode](developer-guide/application_workflow_overview/local_mode).

The key difference is that Remote mode also utilizes the remote **CyclesPhi** renderer (see [CyclesPhi repository](https://code.it4i.cz/raas/cyclesphi.git)), which includes an extension for communication with both **BSpace** and **SpaceConverter**.

## Step 1: Start **SpaceConverter** on a Remote Node

First, run **SpaceConverter** on a remote machine (e.g., a node named `nodeX`) using a specific port (e.g. `7000`) - see [Command Line Usage](usage-guide/how-to-use#command-line-usage).

## Step 2: Launch **CyclesPhi** with Space Extension

On the machine that will perform the rendering, launch `cyclesphi_space` with parameters like:

```bash
./cyclesphi_space --port 8000 --space-port 5000 --space-server nodeX --space-server-port 7000
```

Here’s what the parameters mean:

- `--space-server nodeX`: The hostname where **SpaceConverter** is running.
- `--space-server-port 7000`: The port used by **SpaceConverter**.
- `--port 8000`: The port for **CyclesPhi** rendering (used by the **CyclesPhi** addon in Blender).
- `--space-port 5000`: The port for BSpace communication.

Once launched, **CyclesPhi** will listen:

- On port `8000` for rendering requests from Blender's **CyclesPhi** addon.
- On port `5000` for connections from the **BSpace** addon.

## Step 3: Connect via **BSpace** Addon

The usage and controls of the BSpace addon are the same as in Local mode (see [Local Mode](developer-guide/application_workflow_overview/local_mode)).

## Step 4: Set Up **CyclesPhi** in Blender

After installing the **CyclesPhi** addon:

1. Select **CyclesPhi** as the renderer in Blender’s standard render settings menu.
2. Check that the port number is correct.
3. Enable interactive rendering in the 3D viewport.

## BBOX and Material Setup for Remote Rendering

In remote mode, rendering is based on a special `BBOX` object that holds the current material/shader mapping. While materials can be modified interactively, you must first assign the chosen material to the `BBOX` in the **CyclesPhi** renderer section. Once assigned, the material is sent to the remote **CyclesPhi** instance for rendering.

For more detailed information on the remote mode workflow, see the section below. Additional documentation about **CyclesPhi** with the Space extension is available [CyclesPhi Wiki](https://code.it4i.cz/raas/cyclesphi/-/wikis/home).

# Remote Mode Overview

![spaceconverter_mode_remote](uploads/bb0f345f05962a140550eae78d61b91a/spaceconverter_mode_remote.png)

## Workflow Description

The workflow begins in HPC Cluster 1, where raw simulation data in GADGET or CHANGA particle format is loaded in parallel across multiple nodes during the Loading (particles) stage. This parallelism (MPI) allows for efficient handling of large-scale datasets.

Once loaded, the data proceeds to the Voxelization stage, where each node converts the particle-based data into a volumetric format. The output of this stage is either in NanoVDB or a dense volume format. The voxel data is then passed to the Reducing stage, where it is aggregated across nodes to produce a more compact, unified representation. The reduced output also remains in either NanoVDB or dense format.

After reduction, the data enters the Conversion stage, where it is transformed into the NanoVDB format for portability and rendering. This converted data is then transmitted via TCP to the next stage of the pipeline.

On the User PC, the workflow includes several components designed to enable visualization, GUI interaction, and rendering. The GUI component, using a tool called [**BSpace**](usage-guide/bspace), allows the user to explore the data interactively. At the same time, a Shader Editor—enhanced by an **XMLMaterial** addon—lets users design and export rendering shaders in XML format (see [CyclesPhi:XMLMaterial Wiki](https://code.it4i.cz/raas/cyclesphi/-/wikis/usage-guide/xmlmaterial_addon)).

The **BSpace** extension of **CyclesPhi** acts as a bridge between the GUI and rendering systems, sending both the volume data (from the HPC cluster) and the user-defined shader (XML) to a remote rendering service over TCP.

This rendering service is handled on HPC Cluster 2, which is optimized for rendering tasks. The Importing module receives the NanoVDB data and prepares it for the rendering stage. In the Rendering stage, the NanoVDB volume is processed along with the shader (XML) definitions, and the resulting rendered image is sent back to the User PC.

On the user’s side, **CyclesPhi**—a customized Blender rendering addon—is used to handle and display the rendered image, completing the workflow with final Visualization of the volumetric data.