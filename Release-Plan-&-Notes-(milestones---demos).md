_Owner: Theodore Morgan | Last updated: 2026-02-05 | Status: Final_

# Release Plan & Notes (milestones/demos)

## Milestones
### ROM component implementation finished — **Done!** (Target: 2026-01-18)
**What’s new**
- ROM class and all associated functions are fully implemented
- ROM class is added to main program loop
- ROM class is called where needed (main loop, CPU)

**How to try it**
1. Compile the program
2. Check output to see that the ROM is successfully loaded
3. Run ROM tests to verify functionality

**Known issues**
- ROM is not used past the first load since the CPU is not fully implemented

### RAM component implementation finished — **Done!** (Target: 2026-01-25)
**What’s new**
- RAM class and all associated functions are fully implemented
- RAM class is added to main program loop and in CPU
- RAM class is called where needed in CPU
- RAM is reset correctly where needed

**How to try it**
1. Compile the program
2. Check output to see that the RAM is successfully reset at the start and is used during CPU instructions
3. Run RAM tests to verify functionality

**Known issues**
- Use is limited and not fully used in main program due to CPU not being finished

### CPU component implementation finished (100% accurate emulation of instructions) — Done! (Target: 2026-02-12)
**What’s new**
- CPU class and all associated functions are fully implemented
- CPU class is added to main program loop and called where needed
- CPU class integrates with the clock
- ROM is now used
- RAM is now used

**How to try it**
1. Compile the program
2. Check output to see that the CPU is successfully loading instructions and executing them
3. Run CPU tests to verify functionality
4. Run test ROM to verify full accuracy

**Known issues**
- N/A

### APU component implementation finished — Done! (Target: 2026-02-12)
**What’s new**
- APU class and all associated functions are fully implemented
- APU class is added to main program loop and called where needed
- APU class integrates with the CPU
- APU pulse audio channel 1 added

**How to try it**
1. Compile the program
2. Check output to see that the CPU is successfully loading instructions and executing them
3. Run CPU tests to verify functionality
4. Run test ROM to verify full accuracy

**Known issues**
- Mostly implemented right now with small bugs affecting time squishing. More work needs to be done in polishing stadge.

## Demo readiness checklist (per milestone)
- [x] Tests passing
- [x] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [x] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)

