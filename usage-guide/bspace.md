---
title: How to Use BSPACE Add-on
---












# BSPACE Blender Add-on: UI Guide

## Download and Install BSpace Addon for Blender 4.X

To download the BSpace addon for Blender, use the following link:

[Download BSpace Addon](https://code.it4i.cz/blender/space_converter/-/blob/dev/blender_addons/bspace.zip?ref_type=heads)

### Installation Steps

1. **Download the Addon:**
   - Click on the link above to download the `bspace.zip` file.

2. **Open Blender:**
   - Launch Blender on your computer.

3. **Access Preferences:**
   - Go to `Edit` > `Preferences` to open the Preferences window.

4. **Install the Addon:**
   - In the Preferences window, navigate to the `Add-ons` tab (or `Get Extensions`).
   - Click the `Install` button located at the top of the window.
   - Locate the downloaded `bspace.zip` file and select it.

5. **Enable the Addon:**
   - After installation, find the BSpace addon in the list of installed addons.
   - Check the box next to the BSpace addon to enable it.

6. **Save Preferences:**
   - To ensure the addon is enabled every time you start Blender, click the `Save Preferences` button.

## Description

The **BSPACE** add-on provides an intuitive UI inside Blender to interact with simulation data processed by the **Space Converter**. It allows users to load, configure, and render volumetric datasets (e.g., OpenVDB) directly in Blender.

![bspace_screen](uploads/1471d4c9b684ea50e0a99799eff49ae1/bspace_screen.png){width=200}

---

## Menu Sections

### 1. Local Settings

**Temp:**  
Set the local temporary folder path where cached and intermediate files will be stored. You can use a file browser or manually type a path (e.g., `f:/temp`).

---

### 2. Remote Settings

Used to connect Blender to a running Space Converter server for remote/cluster-based data conversion.

- **Server:** IP address or hostname of the server (default: `localhost` for local runs).
- **Port:** Communication port for the server (default: `8000`).

---

### 3. Environment

**Set World Environment:**  
Automatically configures Blender’s world settings for optimal volume rendering (e.g., background, lighting).

---

### 4. Geometry

Configure and create the 3D bounding box (BBOX) for the volumetric data.

- **BBOX Size:** Size of the bounding box in Blender scene units (default: `1000.00`).
- **Grid Dim:** Resolution of the volume grid (e.g., `100` means 100×100×100 voxels).
- **Create BBOX:** Generates the bounding box using the values above.

---

### 5. Connection

Manage server communication.

- **Connect:** Establish a connection to the remote or local server (Space Converter) for loading and processing data.
- **Disconnect:** Terminates the connection to the Space Converter server.

---

### 6. Extract

Used to choose and extract volumetric data from the connected server.

- **Extract (list box):** Displays extractable data types from the server or loaded scene.
- **Dense Type:** Choose a density interpretation method from the dropdown (e.g., NONE, or other scalar volume options).
- **Particle Radius:** Set radius for particles in the SPH representation.
- **Density:** Multiplier for density conversion (default: `1.00`).
- **Extract Data:** Executes the data extraction with the selected parameters.

---

### 7. Data

Apply and manage extracted data within the Blender scene.

- **Material:** Assign material properties to the bounding box or volumetric object.
- **Select BBOX:** Select an existing BBOX object in the scene.
- **Move BBOX to Cursor:** Reposition the BBOX to the current 3D cursor location.

---

### 8. Select VDB

Displays a list of loaded VDB (OpenVDB) files available for assignment in the scene. Each item represents an individual volume dataset. Select one to apply it to the BBOX or for rendering/inspection.

