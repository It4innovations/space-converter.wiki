# Space Converter

**SpaceConverter** turns astrophysical and cosmological simulation output into volumetric OpenVDB/NanoVDB grids that Blender and the Cycles renderer can display. It runs on anything from a laptop to many HPC nodes, either as a batch converter that writes files or as a TCP server that the **BSPACE** Blender add-on drives interactively.

## Key Features

- **Particle and grid input.** Readers for OpenGADGET3 (GADGET), ChaNGa (Tipsy and NChilada), HACC (GenericIO and binary), iPIC3D (HDF5), PLUTO (VTK), RAMSES (AMR, particles and sinks), BHAC, the Einstein Toolkit (Carpet HDF5) and GRACE. See [Supported Data Formats](Supported-Data-Formats).
- **Particle-to-voxel conversion.** Sparse grids, or dense grids deposited with cubic, quintic or Wendland C2–C8 SPH kernels and several density normalizations. Per-particle radii can come from the data, a constant, or a k-nearest-neighbour search.
- **OpenVDB, NanoVDB and more.** Output as OpenVDB or NanoVDB, plus raw/VTK dense grids and raw/VDB-points/VTK particle exports.
- **Parallel.** MPI across nodes and OpenMP within a node, with optional NVIDIA (CUDA) and AMD (HIP) GPU acceleration, including GPU-aware MPI.
- **Interactive workflow in Blender.** The BSPACE add-on connects to a running converter, lists the particle types and data blocks, and imports the extracted volume with a ready-made material. In remote mode the grid goes straight to the **CyclesPhi** renderer on the cluster instead.
- **Animation.** Ranges of snapshots, one MPI rank per frame, written as separate files or merged.

## Getting Started

1. Build SpaceConverter: [Installation Guide](Installation-Guide).
2. Check which data types and options you need: [Supported Data Formats](Supported-Data-Formats) and [How to Use SpaceConverter](How-to-Use-SpaceConverter).
3. Install the Blender add-on: [How to Use BSPACE](How-to-Use-BSPACE-Add‐on).
4. Pick a workflow: [Local Mode](Local-Mode) (render in Blender on your PC) or [Remote Mode](Remote-Mode) (render with CyclesPhi on the cluster).

Developer documentation (architecture, protocol, test plans) is in the [docs/](https://github.com/It4innovations/space-converter/tree/main/docs) folder of the repository; see also the [Developer Guide](Developer-Guide).

---

## License

SpaceConverter and the BSPACE add-on are released under the GNU General Public License, version 3 or later (GPL-3.0-or-later). Third-party components (OpenVDB/NanoVDB, c-blosc, nanoflann, cudaKDTree, GenericIO, SZ and others) keep their own licenses; see the [README](https://github.com/It4innovations/space-converter#license).

## References

- Jaros, M., Strakos, P., Barbosa, J., Riha, L., and Rizzi, S. (2026). [Visualizing the Cosmos: Bridging Astrophysical Simulations with Volume Rendering](https://doi.org/10.2312/visgap.20261003). VisGap 2026.
- Jaroš, M., Strakoš, P., & Riha, L. (2026). SpaceConverter: Scientific Simulation Visualization Gallery [Video recording]. Zenodo. https://doi.org/10.5281/zenodo.23394314
- Taffoni, G., et al. (2024). [Redesign of astrophysical codes for exascale computing: the SPACE experience](https://doi.org/10.1117/12.3020361). Proc. SPIE 13101, Software and Cyberinfrastructure for Astronomy VIII, 131010X.

---

## Acknowledgement

This work was supported by the SPACE project under grant agreement No 101093441. The project is supported by the European High-Performance Computing Joint Undertaking and its members (including top-up funding by the Ministry of Education, Youth and Sports of the Czech Republic ID: MC2304).

This work was also supported by the Ministry of Education, Youth and Sports of the Czech Republic through the e-INFRA CZ (ID:90254).
