---
title: MacOS Installation
---




# Setting Up the SpaceConverter Directory Structure

Follow these steps to set up the necessary directory structure and clone the SpaceConverter repository. 

### 1. Create the main directory

First, create the main directory for the SpaceConverter project and navigate into it:

```bash
mkdir ~/space_converter
cd ~/space_converter
```

### 2. Create subdirectories

Inside the main directory, create the following subdirectories: `src`, `build`, `install`, `data`, and `out`:

```bash
mkdir -p src build install data out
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

# macOS Installation Guide

This guide explains how to build the **SpaceConverter** application on macOS (Apple Silicon). The following steps are based on the `scripts/macos/build.sh` script.

---

## Prerequisites

Before starting, make sure you have:

* CMake
* CLANG
* OpenMPI
* OpenVDB
  * External libraries (Blender Cycles)
  * or own build of OpenVDB with c-blosc, tbb, boost  

First, make sure the following tools are installed via [Homebrew](https://brew.sh):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install gcc
brew install open-mpi
brew install git
brew install git-lfs
brew install cmake

source ~/.zprofile
```

More information about installing openmp without Homebrew can be found here: [mac.r-project](https://mac.r-project.org/openmp).

### External libraries (Blender Cycles)

```bash
cd ~/space_converter/install
git clone -b blender-v4.2-release https://projects.blender.org/blender/lib-macos_arm64.git
```

This command clones the specified branch (`blender-v4.2-release`) of the repository into a new directory named `lib-macos_arm64`.

---

## Build Instructions

### 1. Set the root and library paths

```bash
ROOT_DIR=${PWD}
CYCLES_DIR_LIB=${lib_dir}/lib-macos_arm64/
```

- `ROOT_DIR` sets the current directory as the root.
- `CYCLES_DIR_LIB` points to where third-party precompiled libraries are stored.

### 2. Define paths for output and source

```bash
lib_dir=${ROOT_DIR}/install
output=${ROOT_DIR}/install/space_converter_macos
src=${ROOT_DIR}/src
```

These paths define:
- `lib_dir`: where to install dependencies (unused in this build but needed for OpenMP config).
- `output`: installation target for SpaceConverter.
- `src`: location of the source code.

### 3. Create the build directory

```bash
mkdir ${ROOT_DIR}/build/space_converter_macos
cd ${ROOT_DIR}/build/space_converter_macos
```

Creates and navigates to a fresh build directory.

### 4. Define CMake options

Start with the source path:

```bash
make_d="${src}/space_converter"
```

Add include and library paths:

```bash
make_d="${make_d} -DTBB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/tbb/include"
make_d="${make_d} -DOPENVDB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/openvdb/include"
make_d="${make_d} -DOPENVDB_LIBRARIES=${CYCLES_DIR_LIB}/openvdb/lib/libopenvdb.dylib;${CYCLES_DIR_LIB}/tbb/lib/libtbb.dylib"
make_d="${make_d} -DOPENVDB_VERSION=11"
```

These link to OpenVDB and TBB, essential for volumetric rendering.

```bash
make_d="${make_d} -DZSTD_LIBRARIES=${CYCLES_DIR_LIB}/zstd/lib/libzstd.a"
```

Links the Zstandard compression library.

```bash
make_d="${make_d} -DBOOST_INCLUDE_DIRS=${CYCLES_DIR_LIB}/boost/include"
```

Adds Boost headers (libraries can be added as needed).

### 5. Set simulation options

```bash
make_d="${make_d} -DGADGET_READ_ID=OFF"
make_d="${make_d} -DGADGET_MAX_HSML=ON"
```

- `GADGET_READ_ID=OFF`: disables reading particle IDs.
- `GADGET_MAX_HSML=ON`: enables maximum number of reading values for GADGET data (see `iofields::IO_HSML` in gadget source code).


These control how GADGET simulation data is interpreted.

### 6. Define build type and install prefix

```bash
make_d="${make_d} -DCMAKE_BUILD_TYPE=RelWithDebInfo"
make_d="${make_d} -DCMAKE_INSTALL_PREFIX=${output}"
```

- `RelWithDebInfo` is used to optimize while preserving debugging info.
- `CMAKE_INSTALL_PREFIX` sets the install destination.

### 7. Run CMake with OpenMP support

```bash
cmake \
    -DCMAKE_C_FLAGS="-Xclang -fopenmp" \
    -DCMAKE_CXX_FLAGS="-Xclang -fopenmp" \
    -DOpenMP_C_FLAGS="-I$lib_dir/openmp/release/usr/local/include" \
    -DOpenMP_CXX_FLAGS="-I$lib_dir/openmp/release/usr/local/include" \
    -DOpenMP_C_LIB_NAMES="omp" \
    -DOpenMP_CXX_LIB_NAMES="omp" \
    -DOpenMP_omp_LIBRARY="$lib_dir/openmp/release/usr/local/lib/libomp.dylib" \
    ${make_d}
```

This configures CMake for macOS with explicit flags for enabling OpenMP, which is not always enabled by default on Apple Clang (see [mac.r-project](https://mac.r-project.org/openmp)).

### 8. Build and install

```bash
make -j 1 install
```

Builds and installs the application using 1 thread (you can increase the `-j` value based on your CPU).

---
## Notes

- Adjust library versions or paths if your local setup differs.
- If errors occur during OpenMP linking on macOS, double-check the libomp path and CMake variables.
- After installation, see the [How to Use](usage-guide/how-to-use) for execution instructions.