# Central Processing Unit (CPU)
The main processing unit of the NES that is based on the MOS Technology 6502 architecture. The CPU is responsible for executing game code, manages memory, and coordinates interactions between other system components.

## In Development
> [CPU Clock Cycle](https://github.com/users/DougTheChicken/projects/4/views/1?pane=issue&itemId=148847094&issue=DougTheChicken%7CCS-461---NES-Emulator%7C21) - Implementing the timing and synchronization logic for the processor.
***


## Functions
> [CPU Initialization](https://github.com/users/DougTheChicken/projects/4/views/1?pane=issue&itemId=148846981&issue=DougTheChicken%7CCS-461---NES-Emulator%7C19) - Sets the initial state of registers and memory upon startup.  
> [CPU Reset](https://github.com/users/DougTheChicken/projects/4/views/1?pane=issue&itemId=148847068&issue=DougTheChicken%7CCS-461---NES-Emulator%7C20) - Handles the reset interrupt vector to restart program execution.  
> [Instruction Parsing](https://github.com/users/DougTheChicken/projects/4/views/1?pane=issue&itemId=148847102&issue=DougTheChicken%7CCS-461---NES-Emulator%7C18) - Decodes and executes the instruction set.  
> [RAM Implementation](https://github.com/users/DougTheChicken/projects/4/views/1?pane=issue&itemId=148846898) - Provides the 2KB of internal work RAM available to the CPU.  
***

## 6502 Opcode Table
| Instruction | Description | Addressing Mode | Opcode | Bytes | Cycles |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ADC** | Add with Carry | Immediate | `$69` | 2 | 2 |
| **ADC** | Add with Carry | Zero Page | `$65` | 2 | 3 |
| **AND** | Logical AND | Immediate | `$29` | 2 | 2 |
| **ASL** | Arithmetic Shift Left | Accumulator | `$0A` | 1 | 2 |
| **BCC** | Branch if Carry Clear | Relative | `$90` | 2 | 2* |
| **BCS** | Branch if Carry Set | Relative | `$B0` | 2 | 2* |
| **BEQ** | Branch if Equal | Relative | `$F0` | 2 | 2* |
| **BIT** | Bit Test | Zero Page | `$24` | 2 | 3 |
| **BMI** | Branch if Minus | Relative | `$30` | 2 | 2* |
| **BNE** | Branch if Not Equal | Relative | `$D0` | 2 | 2* |
| **BPL** | Branch if Plus | Relative | `$10` | 2 | 2* |
| **BRK** | Force Interrupt | Implied | `$00` | 1 | 7 |
| **BVC** | Branch if Overflow Clear | Relative | `$50` | 2 | 2* |
| **BVS** | Branch if Overflow Set | Relative | `$70` | 2 | 2* |
| **CLC** | Clear Carry Flag | Implied | `$18` | 1 | 2 |
| **CLD** | Clear Decimal Mode | Implied | `$D8` | 1 | 2 |
| **CLI** | Clear Interrupt Disable | Implied | `$58` | 1 | 2 |
| **CLV** | Clear Overflow Flag | Implied | `$B8` | 1 | 2 |
| **CMP** | Compare | Immediate | `$C9` | 2 | 2 |
| **CPX** | Compare X Register | Immediate | `$E0` | 2 | 2 |
| **CPY** | Compare Y Register | Immediate | `$C0` | 2 | 2 |
| **DEC** | Decrement Memory | Zero Page | `$C6` | 2 | 5 |
| **DEX** | Decrement X Register | Implied | `$CA` | 1 | 2 |
| **DEY** | Decrement Y Register | Implied | `$88` | 1 | 2 |
| **EOR** | Exclusive OR | Immediate | `$49` | 2 | 2 |
| **INC** | Increment Memory | Zero Page | `$E6` | 2 | 5 |
| **INX** | Increment X Register | Implied | `$E8` | 1 | 2 |
| **INY** | Increment Y Register | Implied | `$C8` | 1 | 2 |
| **JMP** | Jump | Absolute | `$4C` | 3 | 3 |
| **JSR** | Jump to Subroutine | Absolute | `$20` | 3 | 6 |
| **LDA** | Load Accumulator | Immediate | `$A9` | 2 | 2 |
| **LDX** | Load X Register | Immediate | `$A2` | 2 | 2 |
| **LDY** | Load Y Register | Immediate | `$A0` | 2 | 2 |
| **LSR** | Logical Shift Right | Accumulator | `$4A` | 1 | 2 |
| **NOP** | No Operation | Implied | `$EA` | 1 | 2 |
| **ORA** | Logical Inclusive OR | Immediate | `$09` | 2 | 2 |
| **PHA** | Push Accumulator | Implied | `$48` | 1 | 3 |
| **PHP** | Push Processor Status | Implied | `$08` | 1 | 3 |
| **PLA** | Pull Accumulator | Implied | `$68` | 1 | 4 |
| **PLP** | Pull Processor Status | Implied | `$28` | 1 | 4 |
| **ROL** | Rotate Left | Accumulator | `$2A` | 1 | 2 |
| **ROR** | Rotate Right | Accumulator | `$6A` | 1 | 2 |
| **RTI** | Return from Interrupt | Implied | `$40` | 1 | 6 |
| **RTS** | Return from Subroutine | Implied | `$60` | 1 | 6 |
| **SBC** | Subtract with Carry | Immediate | `$E9` | 2 | 2 |
| **SEC** | Set Carry Flag | Implied | `$38` | 1 | 2 |
| **SED** | Set Decimal Flag | Implied | `$F8` | 1 | 2 |
| **SEI** | Set Interrupt Disable | Implied | `$78` | 1 | 2 |
| **STA** | Store Accumulator | Zero Page | `$85` | 2 | 3 |
| **STX** | Store X Register | Zero Page | `$86` | 2 | 3 |
| **STY** | Store Y Register | Zero Page | `$84` | 2 | 3 |
| **TAX** | Transfer A to X | Implied | `$AA` | 1 | 2 |
| **TAY** | Transfer A to Y | Implied | `$A8` | 1 | 2 |
| **TSX** | Transfer SP to X | Implied | `$BA` | 1 | 2 |
| **TXA** | Transfer X to A | Implied | `$8A` | 1 | 2 |
| **TXS** | Transfer X to SP | Implied | `$9A` | 1 | 2 |
| **TYA** | Transfer Y to A | Implied | `$98` | 1 | 2 |
