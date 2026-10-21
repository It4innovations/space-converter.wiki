# Linux Installation

These steps build SpaceConverter on a Linux workstation or an HPC cluster. They follow [`scripts/space_converter/karolina/build_kar.sh`](https://github.com/It4innovations/space-converter/blob/main/scripts/space_converter/karolina/build_kar.sh); the same folder has scripts for Barbora, LUMI, Leonardo, Polaris, Aurora and an ARM system (`cs`).

## 1. Directory layout

The scripts expect one workspace folder with `src`, `build`, `install`, `data` and `out`:

```bash
mkdir -p ~/space_converter && cd ~/space_converter
mkdir -p src build install data out
```

The build and run scripts work from the current directory, or from the folder in the `SPACE_ROOT` environment variable if it is set.

## 2. Get the source

Clone the repository with its submodules (OpenVDB/NanoVDB, c-blosc, nanoflann, cudaKDTree, braas-hpc-renderengine):

```bash
cd ~/space_converter/src
git clone --recursive https://github.com/It4innovations/space-converter.git
```

In an existing clone, run `git submodule update --init --recursive`.

## 3. Prerequisites

- CMake 3.20 or newer
- GCC or Clang with C++17 and OpenMP
- MPI (OpenMPI, MPICH, Cray MPICH, Intel MPI)
- OpenVDB with TBB and Boost: the precompiled Blender libraries below, or your own OpenVDB build
- Optional: HDF5 (iPIC3D, FIL, FIL_GRACE readers), VTK (PLUTO reader), CUDA (NVIDIA GPUs) or ROCm (AMD GPUs)

On a cluster load them as modules, for example on Karolina:

```bash
ml CMake/3.24.3-GCCcore-12.2.0
ml GCC/12.2.0
ml OpenMPI/4.1.6-NVHPC-24.1-CUDA-12.4.0
```

### Blender libraries (OpenVDB, TBB, Boost)

```bash
cd ~/space_converter/install
git lfs clone -b blender-v4.5-release https://projects.blender.org/blender/lib-linux_x64.git
```

This needs [Git LFS](https://git-lfs.com). Set `OPENVDB_VERSION` below to the major version of the OpenVDB in these libraries (12 for the Blender 4.5 libraries; see `openvdb/include/openvdb/version.h`).

## 4. Configure

```bash
cd ~/space_converter
ROOT_DIR=${PWD}
lib_dir=${ROOT_DIR}/install
CYCLES_DIR_LIB=${lib_dir}/lib-linux_x64
output=${ROOT_DIR}/install/space_converter

mkdir -p ${ROOT_DIR}/build/space_converter
cd ${ROOT_DIR}/build/space_converter

cmake ${ROOT_DIR}/src/space-converter \
    -DTBB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/tbb/include \
    -DOPENVDB_INCLUDE_DIRS=${CYCLES_DIR_LIB}/openvdb/include \
    "-DOPENVDB_LIBRARIES=${CYCLES_DIR_LIB}/openvdb/lib/libopenvdb.so;${CYCLES_DIR_LIB}/tbb/lib/libtbb.so" \
    -DOPENVDB_VERSION=12 \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=${output}
```

Add the options for the readers and features you need, for example:

- `-DWITH_HACC=ON -DWITH_RAMSES=ON -DWITH_BHAC=ON`
- `-DWITH_IPIC3D=ON -DWITH_FIL=ON -DWITH_FIL_GRACE=ON` (need HDF5, e.g. `ml HDF5`)
- `-DWITH_PLUTO=ON` (needs VTK)
- `-DWITH_NANOFLANN=ON` (CPU k-NN radii, `--calc-radius-neigh`)
- `-DGADGET_READ_ID=ON` (read GADGET particle IDs)

GPU builds:

| Hardware | Options |
|---|---|
| NVIDIA | `-DWITH_GPU_CUDA=ON` (and `-DWITH_CUDAKDTREE=ON` for GPU k-NN; `-DWITH_CUDA_AWARE_MPI=ON` with a CUDA-aware MPI) |
| AMD | `-DWITH_GPU_HIP=ON` (and `-DWITH_HIP_AWARE_MPI=ON` with a GPU-aware MPI such as Cray MPICH with GTL); see `scripts/space_converter/lumi/build_lumi.sh` |

The full list of options is in the [Developer Guide](Developer-Guide#building-with-optional-features) and [Supported Data Formats](Supported-Data-Formats).

## 5. Build and install

```bash
make -j 32 install
```

`${output}/bin` then contains `space_converter` and the tools `nano2vdb`, `vdb2nano`, `nano2float3`, `vdb_merge`, `vdb2histo` and `vdb2png`.

## 6. Run

The OpenVDB and TBB libraries must be on the library path:

```bash
export LD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:$LD_LIBRARY_PATH
mpirun -n 4 ${output}/bin/space_converter -h
```

Continue with [How to Use SpaceConverter](How-to-Use-SpaceConverter).

## Notes

- `CMAKE_BUILD_TYPE=RelWithDebInfo` keeps debug symbols at almost the same speed; `Debug` for development.
- Delete the build folder before re-configuring with different libraries.
- `ctest` in the build folder runs the smoke tests (`SPACE_CONVERTER_TESTS=ON`); on a cluster run it on a compute node.
