# Quick Start
> [!NOTE]
> These are the current working installation steps needed to run this emulator. If you run into any problems, please open an [issue](https://github.com/DougTheChicken/CS-461---NES-Emulator/issues/new) .

## macOS
```bash
brew install sdl2 cmake googletest
make build
make run
make test
```

## Ubuntu/Debian
```bash
sudo apt-get update && sudo apt-get install -y libsdl2-dev cmake g++ libgtest-dev libgmock-dev
sudo cmake -S /usr/src/googletest -B /tmp/build-gtest
sudo cmake --build /tmp/build-gtest --config Release
sudo cmake --install /tmp/build-gtest
make build
make run
make test
```

## Windows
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

## User Guide
[nes_emulator_user_guide.pdf](https://github.com/user-attachments/files/25840938/nes_emulator_user_guide.pdf)