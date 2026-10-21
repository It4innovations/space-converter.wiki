# macOS Installation

These steps build SpaceConverter on macOS with Apple Silicon. They follow [`scripts/space_converter/macos/build.sh`](https://github.com/It4innovations/space-converter/blob/main/scripts/space_converter/macos/build.sh) and [`run.sh`](https://github.com/It4innovations/space-converter/blob/main/scripts/space_converter/macos/run.sh).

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
brew install cmake open-mpi git git-lfs
```

Apple Clang has no OpenMP runtime of its own. The build script uses the `libomp` build from [mac.r-project.org/openmp](https://mac.r-project.org/openmp): download the release that matches your Xcode Clang and unpack it into `~/space_converter/install/openmp/release`, so that `install/openmp/release/usr/local/lib/libomp.dylib` exists.

### Blender libraries (OpenVDB, TBB, Boost)

```bash
cd ~/space_converter/install
git lfs clone -b blender-v4.5-release https://projects.blender.org/blender/lib-macos_arm64.git
```

Set `OPENVDB_VERSION` below to the major version of the OpenVDB in these libraries (see `openvdb/include/openvdb/version.h`; 12 for Blender 4.5).

## 3. Configure

```bash
cd ~/space_converter
ROOT_DIR=${PWD}
lib_dir=${ROOT_DIR}/install
CYCLES_DIR_LIB=${lib_dir}/lib-macos_arm64
output=${ROOT_DIR}/install/space_converter_macos

mkdir -p ${ROOT_DIR}/build/space_converter_macos
cd ${ROOT_DIR}/build/space_converter_macos

cmake ${ROOT_DIR}/src/space-converter \
    -DCMAKE_C_FLAGS="-Xclang -fopenmp" \
    -DCMAKE_CXX_FLAGS="-Xclang -fopenmp" \
    -DOpenMP_C_FLAGS="-I${lib_dir}/openmp/release/usr/local/include" \
    -DOpenMP_CXX_FLAGS="-I${lib_dir}/openmp/release/usr/local/include" \
    -DOpenMP_C_LIB_NAMES="omp" \
    -DOpenMP_CXX_LIB_NAMES="omp" \
    -DOpenMP_omp_LIBRARY="${lib_dir}/openmp/release/usr/local/lib/libomp.dylib" \
    -DTBB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/tbb/include \
    -DOPENVDB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/openvdb/include \
    "-DOPENVDB_LIBRARIES=${CYCLES_DIR_LIB}/openvdb/lib/libopenvdb.dylib;${CYCLES_DIR_LIB}/tbb/lib/libtbb.dylib" \
    -DOPENVDB_VERSION=12 \
    -DZSTD_LIBRARIES=${CYCLES_DIR_LIB}/zstd/lib/libzstd.a \
    -DBOOST_INCLUDE_DIRS=${CYCLES_DIR_LIB}/boost/include \
    -DCMAKE_BUILD_TYPE=RelWithDebInfo \
    -DCMAKE_INSTALL_PREFIX=${output}
```

The `OpenMP_*` and `-Xclang -fopenmp` flags make Apple Clang use the downloaded `libomp`. Optional readers are enabled as on Linux (see [Linux Installation](Linux-Installation#4-configure)); GPU acceleration is not available on macOS.

## 4. Build and install

```bash
make -j 8 install
```

## 5. Run

```bash
export DYLD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:${lib_dir}/openmp/release/usr/local/lib:${CYCLES_DIR_LIB}/boost/lib:$DYLD_LIBRARY_PATH
mpirun -n 4 ${output}/bin/space_converter -h
```

Continue with [How to Use SpaceConverter](How-to-Use-SpaceConverter).

## Notes

- If OpenMP fails to link, check the `libomp` path and the `OpenMP_*` variables.
- The macOS script in the repository takes the Blender libraries from a CyclesPhi checkout (`src/cyclesphi/lib/macos_arm64`); any set of Blender libraries works if `OPENVDB_VERSION` matches it.
