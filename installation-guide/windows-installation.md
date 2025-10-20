---
title: Windows Installation
---







# Setting Up the SpaceConverter Directory Structure on Windows

Follow these steps to set up the necessary directory structure and clone the SpaceConverter repository on a Windows operating system.

### 1. Create the main directory

First, create the main directory for the SpaceConverter project and navigate into it:

```bash
mkdir %USERPROFILE%\space_converter
cd %USERPROFILE%\space_converter
```

### 2. Create subdirectories

Inside the main directory, create the following subdirectories: `src`, `build`, `install`, `data`, and `out`:

```bash
mkdir src build install data out
```

### 3. Clone the SpaceConverter repository

Navigate to the `src` directory, clone the SpaceConverter repository, and initialize its submodules:

```bash
cd src
git clone https://code.it4i.cz/blender/space_converter.git
cd space_converter
```

These steps will set up the directory structure and clone the necessary code to start working on the SpaceConverter project.

---

# Windows Installation Guide

This guide describes how to build the **SpaceConverter** application on Windows using `CMake` and precompiled third-party libraries. The following steps are based on the `scripts/windows/build.cmd` script.

---

## Prerequisites

Make sure the following tools are installed:

- [CMake](https://cmake.org/)
- [Visual Studio 2019 or newer](https://visualstudio.microsoft.com/) with C++ workload
- Git (optional, for cloning repositories)
- Precompiled libraries from `Blender Cycles` or an equivalent source
- Microsoft MPI

### Installing MPI on Windows

This guide provides step-by-step instructions for installing MPI (Message Passing Interface) on a Windows operating system.

**Step 1: Download Microsoft MPI**
1. Visit the [Microsoft MPI download page](https://docs.microsoft.com/en-us/message-passing-interface/microsoft-mpi).
2. Download the latest version of Microsoft MPI (MS-MPI) installer.

**Step 2: Install Microsoft MPI**
1. Locate the downloaded installer file (e.g., `msmpisetup.exe`).
2. Double-click the installer file to start the installation process.
3. Follow the on-screen instructions to complete the installation.

**Step 3: Verify Installation**

1. Open the Command Prompt.
2. Type the following command and press Enter:

    ```bash
    mpiexec -help
    ```

3. If the installation was successful, you should see the MPI execution help menu.

### External libraries (Blender Cycles)

```bash
cd ~/space_converter/install
git clone -b blender-v4.2-release https://projects.blender.org/blender/lib-windows_x64.git
```

This command clones the specified branch (`blender-v4.2-release`) of the repository into a new directory named `lib-windows_x64`.

---

## Build Instructions

### 1. Define key directories

Open a Command Prompt and set the following environment variables:

```bash
set ROOT_DIR=%CD%
set lib_dir=%ROOT_DIR%\install
set output=%ROOT_DIR%\install\space_converter
set src=%ROOT_DIR%\src
set CYCLES_DIR_LIB=%lib_dir%\lib-windows_x64
```

- `ROOT_DIR` sets the current directory.
- `lib_dir` specifies where the third-party libraries are located.
- `output` is the target path where the app will be installed.
- `src` is the source code directory.
- `CYCLES_DIR_LIB` points to the precompiled library set (TBB, OpenVDB, Boost, etc.).

### 2. Create the build directory

Create a dedicated build folder if it doesn't exist and change directory into it:

```bash
if not exist %ROOT_DIR%\build\space_converter mkdir %ROOT_DIR%\build\space_converter
cd /d %ROOT_DIR%\build\space_converter
```

### 3. Configure CMake options

Set the base path for the CMake project:

```bash
set make_d=%src%\space_converter
```

Add include and library paths:

```bash
set make_d=%make_d% -DTBB_INCLUDE_DIRS=%CYCLES_DIR_LIB%\tbb\include
set make_d=%make_d% -DOPENVDB_INCLUDE_DIRS=%CYCLES_DIR_LIB%\openvdb\include
set make_d=%make_d% -DOPENVDB_LIBRARIES=%CYCLES_DIR_LIB%\openvdb\lib\openvdb.lib;%CYCLES_DIR_LIB%\tbb\lib\tbb.lib
set make_d=%make_d% -DOPENVDB_VERSION=11
```

Links to OpenVDB and TBB headers/libraries for volumetric rendering.

```bash
set make_d=%make_d% -DZSTD_LIBRARIES=%CYCLES_DIR_LIB%\zstd\lib\zstd.lib
```

Links to the Zstandard compression library.

```bash
set make_d=%make_d% -DBOOST_INCLUDE_DIRS=%CYCLES_DIR_LIB%\boost\include
set make_d=%make_d% -DBOOST_LIBRARIES=%CYCLES_DIR_LIB%\boost\lib\boost_iostreams-vc142-mt-x64-1_82.lib;%CYCLES_DIR_LIB%\boost\lib\boost_regex-vc142-mt-x64-1_82.lib
```

Links required Boost libraries.

### 4. Configure simulation options

```bash
set make_d=%make_d% -DGADGET_READ_ID=OFF
set make_d=%make_d% -DGADGET_MAX_HSML=ON
```

- `GADGET_READ_ID=OFF`: disables reading particle IDs.
- `GADGET_MAX_HSML=ON`: enables maximum number of reading values for GADGET data (see `iofields::IO_HSML` in gadget source code).

### 5. Define install path

```bash
set make_d=%make_d% -DCMAKE_INSTALL_PREFIX=%output%
```

Sets the installation destination.

### 6. Run CMake configuration

Initialize the build system using all defined options:

```bash
cmake %make_d%
```

### 7. Build and install the application

Build the application using the Release configuration and install it into the specified output directory:

```bash
echo "************************* build"
cmake --build . --config Release -j8

echo "************************* install"
cmake --build . --target install --config Release -j8
```

- `-j8` runs 8 parallel build jobs; adjust based on your CPU.

### 8. Copy runtime DLLs

Copy the required runtime DLLs for OpenVDB and TBB to the output bin folder to ensure the executable can run independently:

```bash
copy %CYCLES_DIR_LIB%\openvdb\bin\openvdb.dll %output%\bin
copy %CYCLES_DIR_LIB%\tbb\bin\*.dll %output%\bin
```

---

## Notes

- Ensure your paths do not contain spaces (e.g., avoid using `C:\Program Files` for the project root).
- You may modify the CMake generator (`-G`) if you're using a non-default Visual Studio version.
- The Boost `.lib` filenames might need adjustment depending on your Boost version and compiler.
- If you receive errors related to missing DLLs when running the app, verify that the copied `.dll` files are present in `output\bin`.
- After installation, see the [How to Use](usage-guide/how-to-use) for execution instructions.