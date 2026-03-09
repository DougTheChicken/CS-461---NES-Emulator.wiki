_Owner: TBD | Last updated: 2026-03-09 | Status: Draft_

# Decision Log (short design notes)

> Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.

## Decision entries
Use short entries so decisions are easy to audit and do not require re-hashing.

---

## Template

- **Date:** YYYY-MM-DD
- **Owner:** @name
- **Question:** TBD
- **Options considered:** A) TBD, B) TBD, C) TBD
- **Decision:** TBD
- **Why:** TBD
- **Consequences:** TBD

---

## Entries

### 2026-02-14 — Framework shift
- **Owner:** TBD
- **Question:** Should the UI be rewritten and overhauled to use Qt to enable menubar functionality?
- **Options considered:**  
  A) Yes  
  B) No  
  C) Maybe in the future?
- **Decision:** B) No
- **Why:** This is too large of a framework shift and would also break our dependencies, which we laid out at the start of the term.
- **Consequences:** All emulator functions need to be handled via keybinds rather then a clickable UI.

---

### 2026-01-10 — Sprint Structure and Scope
- **Owner:** TBD
- **Question:** How should the emulator be divided across sprints?
- **Options considered:**  
  A) Implement full emulator end-to-end immediately  
  B) Focus on graphics and audio first  
  C) Incremental core-first approach (CPU, RAM, ROM)
- **Decision:** C) Incremental core-first approach
- **Why:** The team agreed that building foundational components first (CPU, RAM, ROM) is achievable within Sprint #1 and creates a stable base for future PPU/APU work.
- **Consequences:** Graphics and sound are deferred, but core correctness and debuggability are prioritized.

---

### 2026-01-10 — Sprint #1 Goals Definition
- **Owner:** TBD
- **Question:** What constitutes success for Sprint #1?
- **Options considered:**  
  A) Full NES game execution  
  B) Partial CPU prototype only  
  C) CPU, RAM, and ROM implementations capable of running test ROMs
- **Decision:** C) CPU, RAM, and ROM implementations capable of running test ROMs
- **Why:** This aligns with MVP progression while remaining realistic for the sprint timeline.
- **Consequences:** Emulator output will be debug/log-based with no visible graphics.

---

### 2026-01-10 — CPU Feature Scope
- **Owner:** TBD
- **Question:** What CPU functionality should be implemented in Sprint #1?
- **Options considered:**  
  A) Full 6502 instruction set with optimizations  
  B) Minimal instruction stubs only  
  C) Core 6502 instruction parsing, registers, and memory access
- **Decision:** C) Core 6502 instruction parsing, registers, and memory access
- **Why:** Core instruction execution is required to validate memory mapping and ROM loading.
- **Consequences:** Advanced CPU timing and optimizations may be incomplete or refined later.

---

### 2026-01-10 — ROM Support Level
- **Owner:** TBD
- **Question:** What level of ROM support is required for Sprint #1?
- **Options considered:**  
  A) Full mapper and bank-switching support  
  B) No ROM support until PPU/APU complete  
  C) Basic ROM header parsing and simple mapper support
- **Decision:** C) Basic ROM header parsing and simple mapper support
- **Why:** Simple mapper support allows test ROMs to load and validates memory access without added complexity.
- **Consequences:** Most commercial ROMs will not run yet.

---

### 2026-01-10 — RAM Implementation Scope
- **Owner:** TBD
- **Question:** How complete should RAM implementation be for Sprint #1?
- **Options considered:**  
  A) Stubbed RAM reads/writes  
  B) Fully mapped RAM with debug output  
  C) RAM implementation deferred
- **Decision:** B) Fully mapped RAM with debug output
- **Why:** RAM correctness is critical to validating CPU behavior and ROM execution.
- **Consequences:** Enables meaningful debugging but requires careful address handling.

---

### 2026-01-10 — Output and Validation Strategy
- **Owner:** TBD
- **Question:** How will emulator behavior be validated without graphics or audio?
- **Options considered:**  
  A) No validation until PPU implemented  
  B) Visual placeholders  
  C) Debug logging and test ROM execution
- **Decision:** C) Debug logging and test ROM execution
- **Why:** Debug output provides immediate feedback on CPU execution, memory access, and ROM loading.
- **Consequences:** Validation is developer-focused and not user-facing at this stage.

---

### 2026-01-10 — Task Management Approach
- **Owner:** TBD
- **Question:** How will tasks be tracked during Sprint #1?
- **Options considered:**  
  A) Informal coordination only  
  B) Static task list  
  C) Kanban board with backlog and sprint allocation
- **Decision:** C) Kanban board with backlog and sprint allocation
- **Why:** Prior sprint issues highlighted the need for clearer task tracking and ownership.
- **Consequences:** Requires ongoing maintenance but reduces confusion and conflicts.

---

### 2026-01-10 — Team Communication Model
- **Owner:** TBD
- **Question:** How will the team coordinate during the sprint?
- **Options considered:**  
  A) Asynchronous communication only  
  B) Synchronous meetings only  
  C) Hybrid synchronous and asynchronous communication via Discord
- **Decision:** C) Hybrid synchronous and asynchronous communication via Discord
- **Why:** Accommodates availability constraints while maintaining real-time collaboration when possible.
- **Consequences:** Requires clear documentation of decisions for asynchronous participants.

---

### 01-12-2026 — Sprint Ordering Strategy
- **Owner:** TBD
- **Question:** In what order should emulator components be implemented across sprints?
- **Options considered:**  
  A) Frontend first (UI/PPU/APU)  
  B) Mixed frontend and backend each sprint  
  C) Backend first, frontend second, polish last
- **Decision:** C) Backend first, frontend second, polish last
- **Why:** Completing ROM, RAM, and CPU first establishes a correct execution foundation before adding rendering and audio complexity.
- **Consequences:** No visual output in early sprints, but reduced rework and clearer debugging.

---

### 01-12-2026 — MVP vs Alpha Definition
- **Owner:** TBD
- **Question:** What is the distinction between MVP and Alpha for this project?
- **Options considered:**  
  A) MVP and Alpha are the same  
  B) MVP requires full UI and controller support  
  C) MVP focuses on correctness; Alpha focuses on usability
- **Decision:** C) MVP focuses on correctness; Alpha focuses on usability
- **Why:** The MVP validates core emulation correctness, while the Alpha adds broader ROM support and basic usability.
- **Consequences:** Alpha may lack polish but demonstrates functional completeness.

---

### 01-12-2026 — Emulation Accuracy Goal
- **Owner:** TBD
- **Question:** What level of emulation accuracy is required?
- **Options considered:**  
  A) Best-effort execution  
  B) Partial instruction correctness  
  C) 100% accurate CPU instruction emulation
- **Decision:** C) 100% accurate CPU instruction emulation
- **Why:** Accuracy is essential for reliable ROM execution and is a stated project milestone.
- **Consequences:** Increases implementation and testing effort but ensures correctness.

---

### 01-12-2026 — Deferred Features at Alpha
- **Owner:** TBD
- **Question:** Which features are intentionally deferred beyond Alpha?
- **Options considered:**  
  A) All features completed by Alpha  
  B) Defer UI polish only  
  C) Defer controller support, save states, and advanced UI features
- **Decision:** C) Defer controller support, save states, and advanced UI features
- **Why:** Deferring non-core features allows focus on correctness and ROM compatibility.
- **Consequences:** Alpha is playable but incomplete from a user-experience perspective.

---

### 01-12-2026 — Testing Schedule
- **Owner:** TBD
- **Question:** When should comprehensive testing be emphasized?
- **Options considered:**  
  A) Only during early development  
  B) Equally across all sprints  
  C) Focused testing sprint after feature completion
- **Decision:** C) Focused testing sprint after feature completion
- **Why:** Concentrating testing after full instruction and component coverage allows meaningful validation using test ROMs.
- **Consequences:** Bugs may surface later but can be addressed systematically.

