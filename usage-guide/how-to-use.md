---
title: How to Use SpaceConverter
---


# Running the SpaceConverter Application

This guide explains how to run the **SpaceConverter** application using MPI. 

# Command-Line Usage

The `space_converter` application provides a versatile command-line interface for converting simulation data into volumetric formats. Below is the structure of the command and the available options and arguments:

## Command Structure

```bash
./space_converter --data-type [GADGET, CHANGA_TIPSY, CHANGA_NCHILADA] <options> <args>
```

## Options

- `--grid-dim X`
  - Specifies the grid dimensions. Replace `X` with the desired value.

- `--output-path X`
  - Sets the output file or directory path. Replace `X` with the desired path.

- `--server X`
  - Specifies the server address for remote operations. Replace `X` with the server address.

- `--port X`
  - Defines the port number for server communication. Replace `X` with the port number.

- `--info`
  - Displays information about the simulation data.

- `--nanovdb`
  - Enables processing data in NanoVDB format (default is in OpenVDB format).

- `--dense2file`
  - Writes dense data directly to files.

- `--export-data TYPE DATASET DENSE_TYPE`
  - Exports the simulation data of a specific type and dataset. `TYPE` is the particle type (e.g., 0=gas), `DATASET` is the dataset name (e.g., 1=velocity), and `DENSE_TYPE` specifies the dense data type (e.g., 0=sparse, 1=dense_v1).

- `--simple-density`
  - Uses a simpler density calculation method.

## Arguments by Data Type

### GADGET

- `--param-file X`
  - Specifies the parameter file. Replace `X` with the file path.

- `--gadget-file X`
  - Indicates the GADGET snapshot file. Replace `X` with the file path.

- `--max-mem-size X`
  - Sets the maximum memory size in bytes. Replace `X` with the value.

- `--buffer-size X`
  - Defines the buffer size. Replace `X` with the value.

- `--part-alloc-factor X`
  - Sets the particle allocation factor. Replace `X` with the value.

- `--bh-count X`
  - Specifies the number of black holes to expect in the snapshot. Replace `X` with the value.

### CHANGA_TIPSY

- `--tipsy-file X`
  - Specifies the ChaNGa TIPSY data file. Replace `X` with the file path.

### CHANGA_NCHILADA

- `--nc-dir X`
  - Points to the directory containing ChaNGa NCHILADA data. Replace `X` with the directory path.

---

# Commands examples

The commands below are based on the `run.cmd` or `run.sh` script.

## Linux

```bash
cd ~/space_converter
ROOT_DIR=${PWD}

ml CMake/3.24.3-GCCcore-12.2.0
ml OpenMPI/4.1.4-GCC-12.2.0
ml GCC/12.2.0

lib_dir=${ROOT_DIR}/install
install=${ROOT_DIR}/install/space_converter_kar
src=${ROOT_DIR}/src
data=${ROOT_DIR}/data
out=${ROOT_DIR}/out

CYCLES_DIR_LIB=${lib_dir}/lib-linux_x64
export LD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:${lib_dir}/openmp/release/usr/local/lib:${CYCLES_DIR_LIB}/boost/lib:${LD_LIBRARY_PATH}

out=${ROOT_DIR}/out
out_t=${out}/remote
mkdir -p ${out_t}

srun -u -n 256 ${install}/bin/space_converter --data-type GADGET --gadget-file ${data}/snap_015 --max-mem-size 100000 --buffer-size 150.0 --part-alloc-factor 1.25 --grid-dim 100 --output-path ${out} --info
```

## macOS

```bash
source ~/.zprofile

cd ~/space_converter
ROOT_DIR=${PWD}

lib_dir=${ROOT_DIR}/install
install=${ROOT_DIR}/install/space_converter_macos
src=${ROOT_DIR}/src
data=${ROOT_DIR}/data
out=${ROOT_DIR}/out
out=${ROOT_DIR}/out
out_t=${out}/remote
mkdir -p ${out_t}

CYCLES_DIR_LIB=${PWD}/src/cyclesphi/lib/macos_arm64/
export DYLD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:${lib_dir}/openmp/release/usr/local/lib:${CYCLES_DIR_LIB}/boost/lib:${DYLD_LIBRARY_PATH}

mpirun -n 4 ${install}/bin/space_converter --data-type GADGET --gadget-file ${data}/snap_081 --max-mem-size 100000 --buffer-size 150.0 --part-alloc-factor 1.5 --bh-count 1 --grid-dim 100 --output-path ${out} --info 
```

## Windows

```bash
cd ~/space_converter
set ROOT_DIR=%cd%

set lib_dir=%ROOT_DIR%\install
set install=%ROOT_DIR%\install\space_converter
set src=%ROOT_DIR%\src
set data=%ROOT_DIR%\data
set out=%ROOT_DIR%\out
set out_t=%out%\remote

mpiexec -n 4 %install%/bin/space_converter --data-type GADGET --gadget-file %data%/snap_081 --max-mem-size 10000 --buffer-size 150.0 --part-alloc-factor 1.5 --bh-count 1 --grid-dim 100 --output-path ${out} --info
```