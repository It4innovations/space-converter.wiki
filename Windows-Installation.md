# Windows Installation

These steps build SpaceConverter on Windows with Visual Studio, CMake, Microsoft MPI and the precompiled Blender libraries. The repository has no Windows build script; the commands below are the manual equivalent of the Linux build.

## 1. Directory layout and source

In a **x64 Native Tools Command Prompt for VS**:

```bat
mkdir %USERPROFILE%\space_converter
cd /d %USERPROFILE%\space_converter
mkdir src build install data out
cd src
git clone --recursive https://github.com/It4innovations/space-converter.git
```

Use a path without spaces (avoid `C:\Program Files`).

## 2. Prerequisites

- [CMake](https://cmake.org/) 3.20 or newer
- [Visual Studio 2019 or newer](https://visualstudio.microsoft.com/) with the C++ workload (OpenMP comes from MSVC's LLVM OpenMP runtime, `/openmp:llvm`)
- [Git](https://git-scm.com/) with [Git LFS](https://git-lfs.com)
- Microsoft MPI

### Microsoft MPI

1. Download both the runtime (`msmpisetup.exe`) and the SDK (`msmpisdk.msi`) from the [Microsoft MPI page](https://learn.microsoft.com/en-us/message-passing-interface/microsoft-mpi).
2. Install both.
3. Check the installation in a new Command Prompt: `mpiexec -help` prints the usage.

### Blender libraries (OpenVDB, TBB, Boost)

```bat
cd /d %USERPROFILE%\space_converter\install
git lfs clone -b blender-v4.5-release https://projects.blender.org/blender/lib-windows_x64.git
```

## 3. Configure

```bat
cd /d %USERPROFILE%\space_converter
set ROOT_DIR=%CD%
set lib_dir=%ROOT_DIR%\install
set CYCLES_DIR_LIB=%lib_dir%\lib-windows_x64
set output=%ROOT_DIR%\install\space_converter

if not exist %ROOT_DIR%\build\space_converter mkdir %ROOT_DIR%\build\space_converter
cd /d %ROOT_DIR%\build\space_converter

cmake %ROOT_DIR%\src\space-converter ^
    -DTBB_INCLUDE_DIRS=%CYCLES_DIR_LIB%\tbb\include ^
    -DOPENVDB_INCLUDE_DIRS=%CYCLES_DIR_LIB%\openvdb\include ^
    "-DOPENVDB_LIBRARIES=%CYCLES_DIR_LIB%\openvdb\lib\openvdb.lib;%CYCLES_DIR_LIB%\tbb\lib\tbb.lib" ^
    -DOPENVDB_VERSION=12 ^
    -DZSTD_LIBRARIES=%CYCLES_DIR_LIB%\zstd\lib\zstd.lib ^
    -DBOOST_INCLUDE_DIRS=%CYCLES_DIR_LIB%\boost\include ^
    -DCMAKE_INSTALL_PREFIX=%output%
```

- `OPENVDB_VERSION` is the major version of the OpenVDB in the libraries (`openvdb\include\openvdb\version.h`; 12 for Blender 4.5).
- If the linker asks for Boost libraries, add `-DBOOST_LIBRARIES=...` with the `boost_iostreams-*.lib` and `boost_regex-*.lib` files from `%CYCLES_DIR_LIB%\boost\lib`; their names depend on the Boost and compiler versions.
- Optional readers are enabled as on Linux (see [Linux Installation](Linux-Installation#4-configure)).

## 4. Build and install

```bat
cmake --build . --config Release -j 8
cmake --build . --target install --config Release
```

## 5. Copy the runtime DLLs

```bat
copy %CYCLES_DIR_LIB%\openvdb\bin\openvdb.dll %output%\bin
copy %CYCLES_DIR_LIB%\tbb\bin\*.dll %output%\bin
```

Then `mpiexec -n 4 %output%\bin\space_converter.exe -h` should print the usage. Continue with [How to Use SpaceConverter](How-to-Use-SpaceConverter).

## Notes

- To use a different Visual Studio version, pass a generator with `-G`.
- If `space_converter.exe` reports missing DLLs, check that the copied `.dll` files are in `%output%\bin`.
