# Supported Data Formats

The reader is selected with `--data-type`. GADGET, GADGET_SIMPLE and the two ChaNGa readers are always built. The others need a CMake option when you build SpaceConverter; a binary built without it rejects that data type.

| `--data-type` | Simulation code / format | CMake option | Main input argument |
|---|---|---|---|
| `GADGET` | OpenGADGET3 snapshots (format 2), read with the bundled OpenGADGET3 I/O library | always | `--gadget-file FILE` |
| `GADGET_SIMPLE` | GADGET snapshots (single or multi-file), lightweight reader | always | `--gadget-file FILE` |
| `CHANGA_TIPSY` | ChaNGa Tipsy (standard/XDR) | always | `--tipsy-file FILE` |
| `CHANGA_NCHILADA` | ChaNGa NChilada directory | always | `--nc-dir DIR` |
| `HACC_GENERICIO` | HACC GenericIO | `WITH_HACC` | `--genericio-file FILE` |
| `HACC_BIN` | HACC binary particle files | `WITH_HACC` | `--haccbin-file FILE` |
| `IPIC3D_HDF5` | iPIC3D HDF5 restart output (particles, fields, moments) | `WITH_IPIC3D` (needs HDF5) | `--hdf5-file FILE` |
| `PLUTO_VTK` | PLUTO legacy VTK rectilinear grid | `WITH_PLUTO` (needs VTK) | `--vtk-file FILE` |
| `RAMSES` | RAMSES AMR cells, particles and sinks | `WITH_RAMSES` | `--ramses-output DIR` |
| `BHAC` | BHAC native block-AMR snapshots | `WITH_BHAC` | `--bhac-file FILE --bhac-par FILE` |
| `FIL` | FIL / Einstein Toolkit Carpet HDF5 3D output | `WITH_FIL` (needs HDF5) | `--fil-file FILE` or `--fil-dir DIR` |
| `FIL_GRACE` | GRACE HDF5 volume output | `WITH_FIL_GRACE` (needs HDF5) | `--fil-grace-file FILE` |

## Particle types and data blocks

Every reader presents its data as **particle types** (for example gas, dark matter, stars, or the cells of a grid) and, for each type, a list of **data blocks** (position, mass, density, velocity, and so on). An extraction always picks one type and one block, by number on the command line (`--export-data TYPE BLOCK`) or from the list in the BSPACE add-on. Grid and AMR codes are converted the same way as particle codes: each cell becomes a "particle" at its centre, with the cell size as its radius.

`--info` prints the types and blocks of a dataset with their numbers and exits:

```bash
mpirun -n 4 space_converter --data-type GADGET_SIMPLE --gadget-file snap_081 --info
```

```text
Type: Gas (0)
	Coordinates (0)
	Velocities (1)
	ParticleIDs (2)
	Masses (3)
	InternalEnergy (5)
	Density (6)
	...
Type: DM Halos (1)
	Coordinates (0)
	...
```

Block numbers are the reader's own IDs, so they are not always consecutive.

## Readers

### GADGET and GADGET_SIMPLE

Six standard GADGET particle types (Gas, DM Halos, Disk, Bulge, Stars, Black Holes) with the blocks present in the snapshot. Pass the snapshot base name (for multi-file snapshots `snap_081` reads `snap_081.0`, `snap_081.1`, ...).

- `GADGET` uses the OpenGADGET3 I/O library. Tuning options: `--param-file FILE` (OpenGADGET3 parameter file), `--max-mem-size N` (MB per rank), `--buffer-size N`, `--part-alloc-factor N` and `--bh-count N` (number of black holes to expect).
- `GADGET_SIMPLE` needs only `--gadget-file`. It also passes the redshift and Hubble parameter from the header to the SPH scaling.
- Build options: `GADGET_READ_ID` / `GADGET_READ_ID64` read particle IDs (32 or 64 bit).

### CHANGA_TIPSY and CHANGA_NCHILADA

Types Gas, Dark and Stars. Tipsy blocks: Position, Mass, Velocity, Softening, Potential, Smoothing Length, Density, Temperature, Metals, Formation Time. NChilada exposes the attributes found in the dataset directory.

- `--filter-in FILE` (Tipsy): prefix of auxiliary files with additional per-particle fields.

### HACC_GENERICIO and HACC_BIN

- GenericIO: one type (`HACC`), one block per variable in the file. `--pos-names x y z` and `--vel-names vx vy vz` name the position and velocity fields (defaults `x y z`), and `--mass-name`, `--rho-name` and `--hsml-name` name mass, density and smoothing length (otherwise 0).
- Binary: types DarkMatter, Baryon, BaryonStar, BaryonWind, BaryonGas and DarkMatterAGN (derived from the mask); blocks Pos, Vel, Mass, UU, HH (smoothing length), MU, Rho, Phi, Id, Mask.

### IPIC3D_HDF5

Up to four particle species plus the grid points of the electromagnetic fields and moments. Blocks include Position, Velocity, Charge, ID, electric and magnetic field, charge density and the pressure tensor components. All species, fields and moments are loaded automatically.

- `--settings-file FILE`: grid geometry (default: `settings.hdf` next to `--hdf5-file`)
- `--num-files N`: number of restart files
- `--cycle N`: cycle to load (default: the latest)
- `--particles-group NAME`: particle group, for example `particles_DS` for downsampled output (default `particles`)
- `--no-grid`: read only the particles
- `--periodic-pad N`: add periodic images within N cells of periodic faces, so kernels up to N cells wide are correct at the boundary

### PLUTO_VTK

One type (`PLUTO`) whose "particles" are the cell centres of the rectilinear grid; one block per cell array.

- `--scalar-names NAME...`: cell arrays to load (default: all)

### RAMSES

| Type | Data |
|---:|---|
| 0 | AMR leaf cells |
| 1–5 | particle families DM, Star, Cloud, Debris, Other |
| 6 | sinks from `sink_NNNNN.csv` (extra blocks `birth_time`, `accretion_rate`) |

Blocks are Pos, Mass, Rho, Vel and Level, then the hydro variables and particle fields listed in the output's `*_file_descriptor.txt`. Values are in code units.

- `--ramses-levelmax N`: keep cells up to level N as leaves (0 = all)
- `--ramses-filter FIELD MIN MAX`: keep only cells/particles whose field lies in [MIN, MAX], applied while reading; repeatable (e.g. `--ramses-filter density 1e-6 1e30`)
- `--no-gas`, `--no-particles`: skip the AMR or the particle files
- With `--anim`, `--ramses-output` is a printf pattern of the output number.

### BHAC

Type 0 = leaf cells. Blocks: Pos, Mass, Rho (`d/lfac`), B (`b1 b2 b3` as a Cartesian vector), Level, then the stored variables (`wnames`).

- `--bhac-par FILE` (required): the run's `.par` file (base grid, domain, `typeaxial`, `wnames`)
- `--bhac-coord C`: coordinates of a spherical grid: `mks` (default), `sph` (= `ks`, `bl`) or `cart`
- `--bhac-mks H R0`: MKS parameters `coordpar(h_)`, `coordpar(R0_)`
- `--bhac-rrange RMIN RMAX`: keep only cells with RMIN <= r <= RMAX (RMAX 0 = no limit)

### FIL (Einstein Toolkit / Carpet HDF5)

Type 0 = grid points; where refinement levels overlap, the finest level wins. Blocks: Pos, Mass, Rho, Level, then one block per variable and per vector group.

- `--fil-file FILE` (repeatable) or `--fil-dir DIR` (every 3D output file in DIR; 1D/2D output and checkpoints are skipped)
- `--fil-vars rho,eps,alp,vel`: variables to read, with or without thorn prefix (default: all)
- `--fil-iteration N`: Cactus iteration (default: the latest); with `--anim` the frame number is the iteration and replaces `{}` in the file or directory name
- `--fil-levels MIN MAX`: refinement levels to read (finer levels are dropped, coarser points kept)
- `--fil-ghosts`: keep the inter-process ghost zones (dropped by default)

### FIL_GRACE (GRACE)

Type 0 = cells of the AMR blocks (`volume_out_NNNNNN.h5`). Blocks: Pos, Mass, Rho, Level, then one block per scalar and per vector dataset.

- `--fil-grace-vars rho,press,alp,Bvec`: datasets to read, in this order (default: all)
- `--fil-grace-levels MIN MAX`: refinement levels (MAX -1 = finest)
- `--fil-grace-region X0 Y0 Z0 X1 Y1 Z1`: read only blocks intersecting this box (code units)
- `--fil-grace-mirror AXES`: add mirror images about the planes x, y, z = 0 (e.g. `z` for runs with reflection symmetry; the mirrored vector component changes sign)
- `--fil-grace-block-size N`: cells per block edge (default: derived from the file)
- With `--anim`, `{}` in the file name is replaced by the iteration, zero-padded to 6 digits.
