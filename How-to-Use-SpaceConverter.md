# How to Use SpaceConverter

`space_converter` is an MPI program. Start it with `srun`, `mpirun` or `mpiexec` and as many ranks as you need; the input is split across the ranks, and the result is reduced on rank 0. Each rank also uses OpenMP threads (set `OMP_NUM_THREADS` or `srun -c`).

```bash
space_converter --data-type TYPE <reader arguments> <options>
```

`TYPE` is one of `GADGET`, `GADGET_SIMPLE`, `CHANGA_TIPSY`, `CHANGA_NCHILADA`, `HACC_GENERICIO`, `HACC_BIN`, `IPIC3D_HDF5`, `PLUTO_VTK`, `RAMSES`, `BHAC`, `FIL`, `FIL_GRACE`. The reader arguments are listed in [Supported Data Formats](Supported-Data-Formats). `space_converter -h` prints the full option list of your build (options of features that were not compiled in are hidden).

Unknown flags, missing values and invalid numbers stop the program with an error.

## Run modes

| Mode | How to select it | What it does |
|---|---|---|
| Info | `--info` | Prints the particle types and data blocks (with their numbers) and exits. |
| Batch | `--export-data TYPE BLOCK` (alias `--export`) | Converts particle type `TYPE`, data block `BLOCK` and writes the result to `--output-path`, then exits. |
| Server | neither of the above | Loads the data, then listens on `--port` (default 5000) for the [BSPACE add-on](How-to-Use-BSPACE-Add‐on) or `cyclesphi_space`. It handles any number of requests and runs until it is killed. |

In server mode the add-on sends, with every request, the region (bounding box), grid resolution, particle type and block, extraction type, kernel and normalization, radius multiplier and value filters. Options set on the command line that the protocol does not carry (for example `--nanovdb`, `--radius-const`, `--calc-radius-neigh`, `--block-comp`) still apply to every request.

## Coordinates

The converter maps the dataset's bounding box onto an *object space* cube of size 1000 (in server mode the add-on's **BBOX Size**). The cube's edge is the longest axis of the data, so the aspect ratio is kept. `--bbox` and the add-on's BBOX select a region in this object space; `--bbox-orig` fixes the data-space box that is mapped, which keeps the mapping identical across particle types, filters and animation frames.

## Options

Defaults are in brackets.

### Grid and output

| Option | Description |
|---|---|
| `--grid-dim N` | Grid resolution per axis [100] |
| `-o`, `--output-path DIR` | Output directory |
| `-f`, `--output-file FILE` | Output base name without extension, instead of the automatic `<type>_<dataset>`. Frame/rank suffixes and the extension are still appended; a relative name is placed in `--output-path`. |
| `--nanovdb` | Write NanoVDB instead of OpenVDB |
| `--cub` | Write the GPU sort/reduce sparse format (`.cub`, GPU builds) |
| `--dense-file N` | Also write the dense grid: 0 = off, 1 = RAW, 2 = VTI [0] |
| `--raw-particles N` | Export the particles themselves: 0 = none, 1 = RAW, 2 = VDB points, 3 = VTP [0] |
| `--save-mpi-rank` | Also save each rank's partial grid |
| `--port N` | TCP port in server mode [5000] |

### Extraction

| Option | Description |
|---|---|
| `--dense-type N` | 0 = sparse grid (each particle sets its voxel); 1 = Cubic, 2 = Quintic, 3–6 = Wendland C2, C4, C6, C8: dense grid with the particles splatted by that SPH kernel [0] |
| `--dense-norm N` | Normalization of the dense grid: 0 = none (sum of value × kernel weight), 1 = divide by particle count, 2 = SPH interpolation (divide by the kernel-weight sum), 3 = divide by the voxel volume (a physical density that does not change with zoom) [0] |
| `--simple-density` | Deposit 1 per particle instead of the block value (particle-number density; implies dense mode) |
| `--no-norm-value` | Store vector blocks as 3-component grids instead of their magnitude |
| `--block-comp N` | Use component N of a multi-component block (a vector component, or one bin of a spectrum) instead of the magnitude |
| `--block-exp10` | The block stores log10 of the quantity: decode it before depositing |
| `--block-scale K` | Multiply the block value by K before depositing (for units outside the float range) |
| `--filter-min V`, `--filter-max V` | Skip particles whose value is below / above V |

### Region

| Option | Description |
|---|---|
| `--bbox x1 y1 z1 x2 y2 z2` | Zoom box in object space [the whole cube] |
| `--bbox-sphere x y z r` | Keep only particles inside this sphere (world space) |
| `--offset-position X Y Z` | Subtract this offset from all positions |
| `--bbox-orig x1 y1 z1 x2 y2 z2` | Fixed data-space box mapped onto the object space |

### Particle radius

| Option | Description |
|---|---|
| `--radius-const R` | Fixed radius in voxels for all particles (0 = use the per-particle radius) [0] |
| `--radius-mult M` | Scale the per-particle radius (0 = leave it) [0] |
| `--calc-radius-neigh N` | Compute each particle's radius from its N nearest neighbours (needs nanoflann or cudaKDTree) |
| `--calc-radius-neigh-rho-kernel N` | Kernel for the k-NN density estimate [6 = Wendland C6] |
| `--calc-radius-neigh-file FILE` | Read or write the computed radii (per-type `.N.bin` files) |
| `--nanoflann`, `--cudakdtree`, `--cudakdtree-cpu` | Choose the k-NN implementation |
| `--dense-loop-over-voxels` | Dense grid computed per voxel with KD-tree queries instead of per particle (needs `--calc-radius-neigh`) |

### Animation

| Option | Description |
|---|---|
| `--anim START END STEP` | Process a range of snapshots. `{}` in the input file name is replaced by the frame number. Start one MPI rank per frame. |
| `--anim-merge` | Merge all frames into one output |

### Performance

| Option | Description |
|---|---|
| `--gpu` | Use the GPU (CUDA or HIP, depending on the build) |
| `--skip-cache-manager` | Stream particles from the reader instead of caching them (CPU only, lower memory) |
| `--sort-by-radius` | Sort particles by radius before splatting |
| `--sort-by-non-overlap` | Sort particles spatially (Morton order) to reduce atomic contention |

## Output

Scalar grids are named `density` and stored as fog volumes; Blender and Cycles read them directly. Without `-f`, files are named after the particle type and block (for example `Gas_Density.vdb`). The run prints the number of particles used and the value range of the result.

## Examples

Dataset info:

```bash
mpirun -n 4 space_converter --data-type GADGET_SIMPLE --gadget-file data/snap_081 --info
```

Batch export of block 1 of particle type 0 (sparse OpenVDB):

```bash
srun -n 64 space_converter --data-type CHANGA_TIPSY --tipsy-file data/snap.00995 \
    --output-path out --grid-dim 500 --export-data 0 1
```

Dense SPH grid (Wendland C6, SPH interpolation) of a zoom region:

```bash
srun -n 64 space_converter --data-type GADGET_SIMPLE --gadget-file data/snap_091 --output-path out \
    --grid-dim 500 --export-data 0 6 --dense-type 6 --dense-norm 2 --bbox 450 500 470 510 560 530
```

Radii from the 32 nearest neighbours on the GPU (CUDA build with cudaKDTree), one rank per GPU:

```bash
srun -n 8 --gpus-per-node 8 scripts/space_converter/karolina/gpu.sh space_converter \
    --data-type CHANGA_TIPSY --tipsy-file data/snap.03280 --grid-dim 1000 --output-path out \
    --calc-radius-neigh 32 --cudakdtree --gpu --export-data 0 1 --dense-type 6
```

RAMSES gas density from the AMR cells above a density threshold:

```bash
srun -n 32 space_converter --data-type RAMSES --ramses-output data/output_00080 --output-path out \
    --grid-dim 512 --export-data 0 2 --dense-type 6 --dense-norm 2 --ramses-filter density 1e-3 1e30
```

Animation of 100 GADGET snapshots, one rank per frame:

```bash
srun -n 100 space_converter --data-type GADGET --gadget-file data/snapdir_{}/snap_{} \
    --grid-dim 500 --output-path out --anim 0 99 1 --export-data 0 0 --simple-density
```

Server for the BSPACE add-on:

```bash
srun -n 128 space_converter --data-type GADGET --gadget-file data/snap_091 \
    --max-mem-size 100000 --buffer-size 150.0 --part-alloc-factor 1.2 --output-path out --port 5000
```

### Environment per platform

The build scripts in [`scripts/space_converter/`](https://github.com/It4innovations/space-converter/tree/main/scripts/space_converter) have matching `run_*.sh` scripts. What they set up:

**Linux cluster** (modules as used for the build; OpenVDB and TBB from the Blender libraries):

```bash
ml OpenMPI/4.1.6-NVHPC-24.1-CUDA-12.4.0   # the MPI used for the build
export LD_LIBRARY_PATH=${ROOT_DIR}/install/lib-linux_x64/openvdb/lib:${ROOT_DIR}/install/lib-linux_x64/tbb/lib:$LD_LIBRARY_PATH
srun -n 16 ${ROOT_DIR}/install/space_converter/bin/space_converter --data-type GADGET_SIMPLE \
    --gadget-file ${ROOT_DIR}/data/snap_081 --grid-dim 100 --output-path ${ROOT_DIR}/out --info
```

**macOS**:

```bash
export DYLD_LIBRARY_PATH=${CYCLES_DIR_LIB}/openvdb/lib:${CYCLES_DIR_LIB}/tbb/lib:${ROOT_DIR}/install/openmp/release/usr/local/lib:$DYLD_LIBRARY_PATH
mpirun -n 4 ${ROOT_DIR}/install/space_converter_macos/bin/space_converter --data-type GADGET_SIMPLE \
    --gadget-file ${ROOT_DIR}/data/snap_081 --grid-dim 100 --output-path ${ROOT_DIR}/out --port 5000
```

**Windows** (the OpenVDB and TBB DLLs copied next to the executable, see [Windows Installation](Windows-Installation)):

```bat
mpiexec -n 4 %ROOT_DIR%\install\space_converter\bin\space_converter.exe --data-type GADGET_SIMPLE ^
    --gadget-file %ROOT_DIR%\data\snap_081 --grid-dim 100 --output-path %ROOT_DIR%\out --port 5000
```
