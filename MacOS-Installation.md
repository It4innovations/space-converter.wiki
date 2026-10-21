# macOS Installation

These steps build SpaceConverter on macOS with Apple Silicon and Apple Clang. They follow [`scripts/space_converter/macos/build.sh`](https://github.com/It4innovations/space-converter/blob/main/scripts/space_converter/macos/build.sh) and [`run.sh`](https://github.com/It4innovations/space-converter/blob/main/scripts/space_converter/macos/run.sh).

## 1. Directory layout and source

```bash
mkdir -p ~/space_converter && cd ~/space_converter
mkdir -p src build install data out
cd src
git clone --recursive https://github.com/It4innovations/space-converter.git
```

## 2. Prerequisites

Install the tools with [Homebrew](https://brew.sh):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install cmake open-mpi git git-lfs libomp
```

Apple Clang has no OpenMP runtime of its own; `libomp` from Homebrew provides it (keg-only, in `$(brew --prefix libomp)`). The `libomp` builds from [mac.r-project.org/openmp](https://mac.r-project.org/openmp) work as well: unpack the release that matches your Xcode Clang and point `OMP` below to its `usr/local` directory.

### Blender libraries (OpenVDB, TBB)

```bash
cd ~/space_converter/install
git lfs clone -b blender-v4.5-release https://projects.blender.org/blender/lib-macos_arm64.git
```

Any recent set of Blender libraries works (OpenVDB 12 for Blender 4.5, OpenVDB 13 for Blender 5.x).

### Optional: HDF5 and VTK

The iPIC3D, FIL and FIL_GRACE readers need HDF5, the PLUTO reader needs VTK (modules CommonCore, CommonDataModel, IOLegacy, IOXML, IOParallelXML):

```bash
brew install hdf5 vtk
```

Both can also be built from source into any prefix, e.g. HDF5 with `./configure --prefix=<prefix> --disable-fortran` (this also installs `h5cc`, which the smoke tests use) and a VTK with only the modules above enabled.

## 3. Configure

```bash
cd ~/space_converter
ROOT_DIR=${PWD}
lib_dir=${ROOT_DIR}/install
CYCLES_DIR_LIB=${lib_dir}/lib-macos_arm64
OMP=$(brew --prefix libomp)
output=${ROOT_DIR}/install/space_converter_macos

mkdir -p ${ROOT_DIR}/build/space_converter_macos
cd ${ROOT_DIR}/build/space_converter_macos

cmake ${ROOT_DIR}/src/space-converter \
    -DCMAKE_C_FLAGS="-Xclang -fopenmp" \
    -DCMAKE_CXX_FLAGS="-Xclang -fopenmp" \
    -DOpenMP_C_FLAGS="-I${OMP}/include" \
    -DOpenMP_CXX_FLAGS="-I${OMP}/include" \
    -DOpenMP_C_LIB_NAMES="omp" \
    -DOpenMP_CXX_LIB_NAMES="omp" \
    -DOpenMP_omp_LIBRARY="${OMP}/lib/libomp.dylib" \
    -DTBB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/tbb/include \
    -DOPENVDB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/openvdb/include \
    "-DOPENVDB_LIBRARIES=${CYCLES_DIR_LIB}/openvdb/lib/libopenvdb.dylib;${CYCLES_DIR_LIB}/tbb/lib/libtbb.dylib" \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DCMAKE_INSTALL_PREFIX=${output}
```

The `OpenMP_*` and `-Xclang -fopenmp` flags make Apple Clang use the external `libomp`. Homebrew LLVM (`brew install llvm`, configure with `CC=$(brew --prefix llvm)/bin/clang CXX=$(brew --prefix llvm)/bin/clang++` and without these flags) has OpenMP built in and works too.

Optional readers are enabled as on Linux (see [Linux Installation](Linux-Installation#4-configure)), for example:

```bash
    -DWITH_HACC=ON -DWITH_RAMSES=ON -DWITH_BHAC=ON -DWITH_NANOFLANN=ON \
    -DWITH_IPIC3D=ON -DWITH_FIL=ON -DWITH_FIL_GRACE=ON -DHDF5_ROOT=$(brew --prefix hdf5) \
    -DWITH_PLUTO=ON -DVTK_DIR=$(brew --prefix vtk)/lib/cmake/vtk-<version>
```

GPU acceleration is not available on macOS.

## 4. Build and install

```bash
make -j 8 install
```

`${output}/bin` then contains `space_converter` and the tools `nano2vdb`, `vdb2nano`, `nano2float3`, `vdb_merge`, `vdb2histo` and `vdb2png` (plus `genericio_print` with `WITH_HACC`).

## 5. Run

The binary has no run path to the Blender libraries, so set `DYLD_LIBRARY_PATH` (add the HDF5 and VTK `lib` directories if they are not in a standard location):

```bash
export DYLD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:${OMP}/lib:$DYLD_LIBRARY_PATH
mpirun -n 4 ${output}/bin/space_converter -h
```

Continue with [How to Use SpaceConverter](How-to-Use-SpaceConverter).

## 6. Test (optional)

The smoke tests ([`tests/README.md`](https://github.com/It4innovations/space-converter/blob/main/tests/README.md)) run on macOS with `mpirun` from Homebrew. System Integrity Protection removes `DYLD_LIBRARY_PATH` when `/bin/bash` starts, so pass the library path as `SC_DYLD_LIBRARY_PATH`:

```bash
cd ${ROOT_DIR}/src/space-converter
SC_BIN=${output}/bin/space_converter \
SC_DYLD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:${OMP}/lib \
SC_OUT=${ROOT_DIR}/out/tests \
    bash tests/run_smoke_tests.sh
```

The HDF5 readers are tested only when `h5cc` is in `PATH`.

## Notes

- If OpenMP fails to link, check the `libomp` path and the `OpenMP_*` variables.
- The macOS script in the repository takes the Blender libraries from a CyclesPhi checkout (`src/cyclesphi/lib/macos_arm64`); any set of Blender libraries works.
- If `space_converter` stops with `Library not loaded: @rpath/libopenvdb.dylib`, `DYLD_LIBRARY_PATH` is not set (or was removed by a `/bin/bash` or `/bin/sh` script).
