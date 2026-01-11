# Hardware At A Glance
This page acts as a quick overview of the hardware being emulated in this project. Detailed pages will be added and linked as development progresses.

## CPU - _**[Central Processing Unit](https://github.com/DougTheChicken/CS-461---NES-Emulator/wiki/Central-Processing-Unit)**_
Goal - Emulate the NES\'s 8-bit 6502 processor, handling all the instructions, addressing modes, and interrupt handling to run the game logic.
### Cycle-Accurate Emulation
Quality of Life Goal - Ensure timing is precise for each instructions cycle, emulating the NES hardware at a low level for highly accurate performance.

## PPU - _**[Picture Processing Unit](https://github.com/DougTheChicken/CS-461---NES-Emulator/wiki/Picture-Processing-Unit)**_
Goal - Emulate the Picture Processing Unit to render sprites, backgrounds, and manage the memory for video output.
### CRT Display Functionality
Quality of Life Goal - CRT TVs were commonly used with early game systems like the NES. Developers of these early games even designed visuals to take advantage of the blurred effect the CRT display gave. While the emulator will work perfectly fine without this stretch goal, the nostalgic factor that many users look for in these types of emulators would be lost without this filter.

## APU
Goal - Emulate the Audio Processing Unit, which manages multiple sound channels and generates the music and sound effects in NES games.

## Memory and Mapper
Goal - Implement in multiple stages, starting with Mapper 0 support to run the earliest NES games. This first stage allows 32 KB PRG-ROM and 8 KB CHR-ROM games to run. Additional mapper support allows newer and more dynamic NES games to be played. Implementation can run parallel to the development of additional NES game support.

## Controller Input
Goal - Base support will include the ability to utilise keystrokes to mimic a standard NES controller. The buttons to map are: A, B, Select, Start, Up, Down, Left, and Right.
### Controller Remapping
Quality of Life Goal - Accessibility in gaming is huge and being able to remap/reconfigure the user\'s input allows for a larger audience to enjoy a game (or in this case, an emulator).

## Game Support
Goal - Simple games should be playable once the **_Core Functionality_** of the emulator is completed. This means that games handled by the NES Mapper 0, like \"_Donkey Kong_\" and \"_Excitebike_\", should be executable. As development progresses, more complex games (i.e., side scrolling, more memory intensive, etc.) should become executable. Each major grouping type should have its own linked page.
### ROM Selection Menu
Quality of Life Goal - As seen with Nintendo\'[s own online emulators, a ROM selection menu that the user can return to allows the user to stay within the application and encourages \"user retention\". This menu can also act as a library of the currently loaded ROMs, allowing the user to add a visual element to organisation.
### Save State Functionality
Quality of Life Goal - Add the ability to save and restore the emulator\'s state at any point in the game.

## Potential Extras
> [!NOTE]
> These features are extras to be added if there is time in the initial development cycle and may not appear at all.
* Joy Pad Support
* Rewind Functionality
* Additional Game Support (iNES Format, \"Tricky\" Games | NES 2.0 Format \+ others)
* and more! (_probably_)