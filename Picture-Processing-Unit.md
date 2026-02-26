# Picture Processing Unit (PPU)
The graphics processor used in the NES. This hardware is responsible for rendering game code to the display.

## In Development
* PPU Rendering Output: Link this to the UI implementation (Assigned to: [Tyler](https://www.google.com/search?q=https://github.com/tgrzymalski)).   
* Scrolling Capabilities: Implementation of scrolling for dynamic screen movement (e.g., Super Mario Bros.).   

## Completed
* DMA Access: Direct Memory Access for high-speed sprite data transfers.

* PPU class and associated SpritePipeline, BackgroundPipeline, and Scalene helper classes defined and fully implemented

* Register writes from Memory class implemented

* Framebuffer from PPU exposed to console for output

* Console step function includes three PPU calls per CPU call in accordance with NES hardware behavior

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

## Class Structure
We implement the Picture Processing Unit as four classes. The PPU class defines its step function, reset, and. register reads and writes, including its indirect CPU interface and its bus read and write functions. The CPU reads and writes to Memory and the PPU consumes its instructions via Memory, not through a closely-coupled relationship with the CPU. The PPU is capable of declaring a non-maskable interrupt for the CPU to handle. 

The Scanline class represent the work that the NES does to prepare to draw the NEXT row of pixels on the screen. The NES can have a backdrop color, pixels from background images, and pixels from up to 8 sprites on each scanline. When the PPU steps, it evaluates the sprites that intersect with the scanline, fetches those that hit, and selects to render the pixels of those sprites that correspond to exactly that scanline within the sprite itself. On the next scanline, it outputs the pixels and then begins the evaluation/fetch/select cycle again. 

The output is written to an array holding the frame buffer which the console is able to output to the display.

Like the NES, we implement rendering scanlines (1-239) and non-rendering scantiness, which include the important vblank scanlines which allow for game operations to occur without causing visible glitching. 

## Tests
The ppu_tests target implements important, basic tests to evaluate the implementation of the PPU. PPU reset functionality, sprite flipping, and vblank behaviors are evaluated in current in-house tests. We rely on the famous Blaarg PPU tests from [NES Dev Wiki](https://www.nesdev.org/wiki/Emulator_tests#PPU_Tests) for more robust testing.