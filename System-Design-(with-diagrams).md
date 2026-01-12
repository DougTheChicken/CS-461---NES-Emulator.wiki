_Owner: Christopher Blum | Last updated: 2026-01-12 | Status: Draft_

# System Design (with diagrams)

> The internal architecture of the NES Emulator is based on the integration of several emulated hardware modules. The main EmulatorController class coordinates communication between the CPU, PPU, and APU classes. The CPU executes ROM instructions, manages memory, and synchronizes timing with the PPU and APU. The PPU handles graphical rendering to the display buffer, while the APU generates audio signals corresponding to the current game state. Input from the Controller Interface is read by the CPU through memory-mapped I/O, ensuring real-time responsiveness. The System Clock ensures synchronization across all components, maintaining a 60 Hz playback rate.


## Big picture
### Components
- Client/UI: The core UI for the NES Emulator is a menu-driven system. Each menu item needs a title and a description of the activity to maximize accessibility and address the needs of the several dimensions of three different GenderMag personas: Abi, Pat, and Tim [8]. Current menu prototypes and relationships are designed using a simple, accessible, and extensible design system. As stretch goals are completed in areas of Graphics, Audio, or Controller settings, for example, consistently designed menu selection options can be implemented to expose those features without disruption to the accessibility of the primary, default requirements as exposed in the Main Menu, ROM Loaded Menu, and Locate ROM Menu.
- No API or direct services will be implemented. All operations are internal to the compiled, native client.
- Data store(s): Preferences and any saved state will be managed via simple text files 
- External dependencies: The major depedency for building the client is the SDL2 library. This is a compile-time dependency. Run-time dependencies are the game ROMs that users intended to play. These are not provided by NES Emulator.
- Emulation Structure: The NES Emulator will be developed in C++17 and will use the SDL2 library to ensure cross-platform compatibility. The system will emulate the three main NES hardware components, the CPU, PPU, and APU. It will manage communication between them through a shared memory bus. The emulator will be capable of loading NES ROMs that conform to the standard iNES file format. It will accurately emulate the Ricoh 2A03 processor, which is based on the 6502 instruction set, and will support all valid opcodes. The Picture Processing Unit will render backgrounds and sprites at a resolution of 256 by 240 pixels with proper scrolling and palette handling. The Audio Processing Unit will simulate core sound channels, including pulse, triangle, and noise, to produce recognizable NES audio. The system will accept input from both keyboards and external game controllers.


### Data flow
1. EmulatorController controls audio via APU, synchronizes timing with system clock, receives input via input controller, manages execution of the CPU, and controls rendering of the PPU. It manages starting the console, stopping console, and performing resets of the system. Finally, it reads ROM files, any saved settings or configuration, and intiates execution of the game ROM.
2. System clock sends timing pulses to the CPU, allows for syncing audio with the APU and frames with the PPU.
3. Input controller writes to I/O registers to flow data to the CPU.
4. CPU reads input controller button preses via I/O registers.
5. CPU sends sound data to the APU, exclusively reads/writes to the memory bus, and coordinates rendering of the screen via the PPU.
6. APU sends sound output via the audio output functions
7. PPU sends frames to the screen via display output functions.

## Diagram

The following high-level user interaction diagram reflects a familiar NES console experience loop.

<img width="1714" height="480" alt="User Interaction UML Diagram" src="https://github.com/user-attachments/assets/62441e99-0e22-4e4a-aa06-b5851a3f3993" />

## Key assumptions
- User has read/write access to filesystem
- User has operating system permissions to execute graphical applications (i.e., not merely a terminal shell account).


