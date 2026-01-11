_Owner: Christopher Blum| Last updated: 2026-01-11 | Status: Draft_

# FAQ

## Purpose
A knowledge base for ongoing project advancement.

## Questions
**Q:** Do you expect to add a ROM downloader?
**A:** No, not worth the effort or potential legal issues

**Q:** What level of accuracy is expected for the CPU emulation? (Cycle-accurate or
instruction-level accurate?)
**A:** Instruction-level accuracy is a minimum. Full cycle accuracy may be explored
after the MVP is created.

**Q:** Are cartridge mappers like MMC1 and MMC3 required for the MVP
**A:** No, but they are highly desired, so they should be added soon after the MVP is
Made.

**Q:** Are there any specific audio latency or synchronization targets?
**A:** Audio should be within approximately 1 frame (±16ms) of video.

**Q:** How should the emulator handle unsupported or corrupted ROM files?
**A:** The emulator should detect invalid headers or data and display an error message
without crashing. Skipping an invalid instruction or returning to a previous save
state may also be options to pursue.

