# Neon Vortex

A 2D arcade space shooter built with the [Gorgon](https://github.com/darkgazeorg/Gorgon) C++ framework, featuring procedural CGI sprites, Gaussian glow halos, procedural WAV audio synthesis, JSON save/high-score storage, and a built-in feature self-test.

## Windows download

Get `Neon-Vortex-1.0.0-windows-x86_64.zip` from the [releases page](https://github.com/Efendiminati/neon-vortex/releases), unzip it and run `NeonVortex.exe`. Needs 64-bit Windows 10 or 11 and a graphics driver with Vulkan support. The file is not code-signed, so SmartScreen may show a warning on first start.

## Linux download

Get `Neon-Vortex-1.0.0-linux-x86_64.tar.gz` from the [releases page](https://github.com/Efendiminati/neon-vortex/releases), then:

```bash
tar xzf Neon-Vortex-1.0.0-linux-x86_64.tar.gz
cd Neon-Vortex-1.0.0-linux-x86_64
./NeonVortex
```

Needs glibc 2.39 or newer (Ubuntu 24.04, Debian 13, Fedora 40), a Vulkan driver, X11 or XWayland, and PulseAudio or PipeWire. The packages to install are listed in the `README.txt` inside the archive.

## Building

Requires an installed Gorgon SDK (`find_package(Gorgon REQUIRED)`) and a C++17 compiler (MSVC / Visual Studio 2022 on Windows, GCC 11+ / Clang 14+ on Linux):

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

The executable is written to `Bin/NeonVortex.exe` (or `Bin/NeonVortex` on Linux).

On Ubuntu 24.04 the distro has no CMake config for FLAC and Ogg, which Gorgon's package asks for. Empty files are enough:

```bash
mkdir -p ~/gorgon-stubs && touch ~/gorgon-stubs/{FLACConfig,OggConfig}.cmake
cmake -B build -DCMAKE_BUILD_TYPE=Release -DFLAC_DIR=$HOME/gorgon-stubs -DOgg_DIR=$HOME/gorgon-stubs
```
