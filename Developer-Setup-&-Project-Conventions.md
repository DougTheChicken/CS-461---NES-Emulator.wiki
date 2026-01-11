_Owner: Christopher Blum| Last updated: 2026-01-11 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Runtime(s): TBD
- Package manager(s): TBD
- Database(s): TBD
- Tooling (Docker/Make/etc.): TBD

## Tech
- **Language:** C++20
- **Build:** CMake (+ Makefile shim)
- **Window/Input/Rendering:** SDL2
- **CI:** GitHub Actions (Linux/macOS/Windows)
- **Tests:** simple placeholder test binary

## Quick Start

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


## Clone and setup
```bash
git clone TBD
cd TBD
TBD
```

## Environment variables
- `TBD` = TBD
- `TBD` = TBD

## Run locally
```bash
# start deps
TBD

# run app
TBD
```

## Repo layout (conventions)
- `/src`: TBD
- `/docs`: TBD
- `/scripts`: TBD
- `/infra`: TBD

## Wiki editing workflow (optional but recommended)
- Decide whether edits happen in GitHub UI or via a local git workflow.
- If using git locally, clone the wiki repo and push changes to the default branch to publish.

