---
title: Linux Installation Guide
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

# Building the SpaceConverter Application on a Linux-based HPC Cluster

This guide explains how to build the **SpaceConverter** application on a Linux-based HPC cluster, such as Karolina (IT4Innovations). The steps below follow the logic of the `scripts/karolina/build_kar_lib.sh` script.

---

## Prerequisites

Before starting, make sure you have:

* CMake
* GCC / CLANG
* OpenMPI / MPICH
* OpenVDB
  * External libraries (Blender Cycles)
  * or own build of OpenVDB with c-blosc, tbb, boost

### External libraries (Blender Cycles)

```bash
cd ~/space_converter/install
git clone -b blender-v4.2-release https://projects.blender.org/blender/lib-linux_x64.git
```

This command clones the specified branch (`blender-v4.2-release`) of the repository into a new directory named `lib-linux_x64`.

## Build Instructions

### 1. Set the root directory

```bash
cd ~/space_converter
ROOT_DIR=${PWD}
```

This sets the working directory as the root of the project.

### 2. Load required modules

```bash
ml CMake/3.24.3-GCCcore-12.2.0
ml OpenMPI/4.1.4-GCC-12.2.0
ml GCC/12.2.0
```

Loads the necessary compiler and libraries via the module system:

- CMake is required for the build system.
- OpenMPI provides parallelization with MPI.
- GCC is the compiler used for building the code.

### 3. Define key paths

```bash
lib_dir=${ROOT_DIR}/install
output=${ROOT_DIR}/install/space_converter_kar
src=${ROOT_DIR}/src
```

Defines paths for:

- `lib_dir`: location of third-party libraries (Cycles lib)
- `output`: final installation path
- `src`: path to the source code

### 4. Set library location and compiler variables

```bash
CYCLES_DIR_LIB=${lib_dir}/lib-linux_x64

export CC='mpicc'
export CXX='mpic++'
```

Points to the directory containing required external libraries.

Sets the C and C++ compilers to use MPI wrappers (`mpicc`, `mpic++`).

### 5. Create build directory

```bash
mkdir ${ROOT_DIR}/build/space_converter_kar
cd ${ROOT_DIR}/build/space_converter_kar
```

Creates a clean directory for the CMake build and navigates into it.

### 6. Configure CMake options

```bash
make_d="${src}/space_converter"
```

Starts defining CMake arguments pointing to the source directory.

Add required include and library paths:

```bash
make_d="${make_d} -DTBB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/tbb/include"
make_d="${make_d} -DOPENVDB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/openvdb/include"
make_d="${make_d} -DOPENVDB_LIBRARIES=${CYCLES_DIR_LIB}/openvdb/lib/libopenvdb.so;${CYCLES_DIR_LIB}/tbb/lib/libtbb.so"
make_d="${make_d} -DOPENVDB_VERSION=11"
```

Includes headers and links to OpenVDB and TBB libraries required for volumetric processing.

```bash
make_d="${make_d} -DZSTD_LIBRARIES=${CYCLES_DIR_LIB}/zstd/lib/libzstd.a"
```

Links Zstandard compression library.

```bash
make_d="${make_d} -DBOOST_INCLUDE_DIRS=${CYCLES_DIR_LIB}/boost/include"
make_d="${make_d} -DBOOST_LIBRARIES=${CYCLES_DIR_LIB}/boost/lib/libboost_iostreams.so;${CYCLES_DIR_LIB}/boost/lib/libboost_regex.so"
```

Links Boost libraries required for file I/O and regex support.

Set simulation data options:

```bash
make_d="${make_d} -DGADGET_READ_ID=OFF"
make_d="${make_d} -DGADGET_MAX_HSML=ON"
```

- `GADGET_READ_ID=OFF`: disables reading of particle IDs.
- `GADGET_MAX_HSML=ON`: enables maximum number of reading values for GADGET data (see `iofields::IO_HSML` in gadget source code).

Set build type and install path:

```bash
make_d="${make_d} -DCMAKE_BUILD_TYPE=RelWithDebInfo"
make_d="${make_d} -DCMAKE_INSTALL_PREFIX=${output}"
```

- Sets the build to `RelWithDebInfo` for a balance between performance and debug symbols.
- Specifies the installation directory.

### 7. Run CMake configuration

```bash
cmake ${make_d}
```

Runs the CMake configuration with all defined flags.

### 8. Build and install

```bash
make -j 32 install
```

Compiles and installs the application using 32 parallel jobs for speed.

## Notes

- If needed, you can switch to Debug or Release mode by changing `CMAKE_BUILD_TYPE`.
- Commented-out lines in the script show alternative library options and debug options.
- You can remove the build folder with `rm -rf` before re-building to ensure a clean state.
- After installation, see the [How to Use](usage-guide/how-to-use) for execution instructions.