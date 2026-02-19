# Picture Processing Unit (PPU)
The graphics processor used in the NES. This hardware is responsible for rendering game code to the display.

## In Development
* PPU Rendering Output: Link this to the UI implementation (Assigned to: [Tyler](https://www.google.com/search?q=https://github.com/tgrzymalski)).   
* Scrolling Capabilities: Implementation of scrolling for dynamic screen movement (e.g., Super Mario Bros.).   

## Completed
* DMA Access: Direct Memory Access for high-speed sprite data transfers.

* Frame Buffer Handling: Logic to generate pixels and send them to the [SDL2](https://www.libsdl.org/) framebuffer.   

## Functions
* Memory Architecture
> * Pattern Tables: Implementation of the two 4KB banks used to store tile graphics (CHR-ROM/RAM).

> * Nametables: Support for the four 1KB regions defining background layouts and scrolling.

> * Attribute Tables: Logic for mapping 2-bit color palette indices to 16x16 pixel background areas.

> * Palette RAM: Internal memory for storing the 32 color entries (16 for backgrounds, 16 for sprites).

* Register Interfacing
> * Memory-Mapped I/O: Initial setup for the CPU-to-PPU communication bridge via the 000–007 address range.

> * Internal Latches: Implementation of the w (write toggle), v (current VRAM address), and t (temporary VRAM address) registers essential for [PPU scrolling](https://www.nesdev.org/wiki/PPU_scrolling) logic.