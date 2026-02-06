_Owner: Theodore Morgan | Last updated: 2026-01-13 | Status: Final_

# Team Standards for Development

## Team Communication Standards
- **Primary channel**: Discord
- **Response expectations**: within 48 hours, 24 hours if the deadline is less than 48 hours away
- **Meeting cadence**: Async messaging throughout the week, sync meeting before all major deadlines

## Coding Standards
- **Languages**: C++20
- **Style**: Default CLion config for style checking
- **Formatting**: General "make it readable" rules. Checks will be made when PR is submitted
- **Linting**: Default CLion config for linting checking
- **Commenting & documentation**: Wiki will be kept up to date during development by whoever pushes the changes after PR is accepted
- **Static analysis**: Clang duing CMake

## Testing Plan & How to Run Tests
### What we test
- **Unit tests**: Done via googletest using testing ROMs before any PR is accepted
- **Manual checks / smoke tests**: Run by whoever is testing a PR to varify change works as intended
- **Test data**: Test ROMs obtained from [NESdev wiki] (https://www.nesdev.org/wiki/Emulator_tests)

### How to run tests
##### Ubuntu
```bash
sudo apt-get update && sudo apt-get install -y libsdl2-dev cmake g++ libgtest-dev libgmock-dev
sudo cmake -S /usr/src/googletest -B /tmp/build-gtest
sudo cmake --build /tmp/build-gtest --config Release
sudo cmake --install /tmp/build-gtest
make build
make run
make test
```

##### macOS
```
brew install sdl2 cmake googletest
make build
make run
make test
```

##### Windows
``` Powershell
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

## Branching & Release
- Branch model: Trunk-Based Development
- Branch naming: feature-x, bugfix-x, issue-x, and main
- Release checklist:
  - [x] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: Yes
- Required approvals: At least 1 other member must approve before PR is accepted
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: Devs are encouraged to join Discord VC while writing code for others to join in.

## CI/CD
- Pipeline triggers: PR merge
- Stages: build → lint → test → Deply/Run
- Toolchain: GitHub Actions
- Environments: Windows, MacOS, Linux (Ubuntu)
