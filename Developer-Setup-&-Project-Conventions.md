_Owner: Christopher Blum| Last updated: 2026-01-11 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Build locally
5. Run locally
6. Run tests

## Prerequisites
- **Operating Systems:** Windows 10+, MacOS 12+, and Linux kernel 5.15+
- **Language:** C++20
- **Build:** CMake (+ Makefile shim)
- **Window/Input/Rendering:** SDL2

## Clone and setup

### macOS
```bash
brew install sdl2 cmake googletest
make build
make run
make test
```

### Ubuntu/Debian
```bash
sudo apt-get update && sudo apt-get install -y libsdl2-dev cmake g++ libgtest-dev libgmock-dev
sudo cmake -S /usr/src/googletest -B /tmp/build-gtest
sudo cmake --build /tmp/build-gtest --config Release
sudo cmake --install /tmp/build-gtest
make build
make run
make test
```

### Windows
PowerShell:
```pwsh
cd C:\
git clone https://github.com/microsoft/vcpkg.git
C:\vcpkg\bootstrap-vcpkg.bat
C:\vcpkg\vcpkg install sdl2:x64-windows gtest:x64-windows
C:\vcpkg\vcpkg integrate install
Switch to local project directory
choco install -y cmake
cmake -S . -B build `
  -G "Visual Studio 17 2022" -A x64 `
  -DBUILD_TESTING=ON `
  -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build --config Release
./build/src/Release/nes_emu.exe
./build/tests/Release/tests.exe
```

## Run locally
### macOS and Linux
```bash
cd CS-461---NES-Enulator
cmake-build-debug/nes_emu <path to game ROM>
```

### Windows
PowerShell:
```pwsh
./build/src/Release/nes_emu.exe <path to game ROM>
```

## Run test ROM locally
### macOS and Linux
```bash
cd CS-461---NES-Enulator
cmake-build-debug/nes_emu tests/test_roms/nestest/nestest.nes
```

### Windows
PowerShell:
```pwsh
./build/src/Release/nes_emu.exe tests/test_roms/nestest/nestest.nes
```

## Repo layout (conventions)
LICENSE : license information
- `/src`: source code
- `/include`: header files 
- `/tests`: test scripts and ROMs


## Wiki editing workflow 
- All wiki edits happen in GitHub UI 
- Revision history managed automatically by GitHub wiki capabilities
- Page ownership is volunteer-based and subject to change based on most recent editor's preferences

