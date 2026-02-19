# NES APU

Reference: [NESDev APU](https://www.nesdev.org/wiki/APU)

The NES APU provides 5 audio channels: two pulse channels (square wave), one triangle wave channel, one noise channel, and one channel for playing audio samples (DMC).

## In Development

* SDL audio output
* Unit tests 
* apu_test ROM tests
* apu_mixer tests
* APU audio sound tests

## Completed

* APU modeling
* Core APU function implementation
* APU wiring to console memory
* Envelope implementation
* Length Counter implementation
* Sweep Unit implementation
* Pulse Channels implementation
* Noise Channel implementation
* Triangle Channel implementation
* Delta Modulation Channel (DMC) implementation
* Mixer implementation

This project models the APU with a single header and implementation pair:

- include/nes/apu.hpp
- src/nes/apu.cpp

The header defines eight distinct classes that correspond to the hardware blocks. The implementation follows the NESDev timing model and register map.

1. APU - The core audio processor and its attendant operations.
* Allows parallel operation of up to five simultaneous channels.
* Operates in parallel to the CPU and consumes input from the CPU.
* Solely outputs one single signal value.
* Step function in sync with the CPU on a 1:1 cycle.
* Write register capability to consume input from CPU operations.
* Memory access for the sample channel to read audio samples from memory (see DMC).
* Mixer for combining all audio channels into a single signal for output.
* Frame counter provides quarter-frame and half-frame clocks; 4-step mode ends with IRQ unless inhibited, 5-step mode adds a silent step and no IRQ.
* Timing details: `Triangle` ticks every CPU cycle; `Pulse`, `Noise`, and `DMC` tick every other CPU cycle (APU rate).
* Register behavior: `015` write enables/disables channels and clears DMC IRQ; `015` read reports channel activity + IRQs and clears the frame IRQ flag; `017` write sets frame counter mode/IRQ inhibit and immediately clocks quarter + half frame in 5-step mode.

2. Envelope - A standalone helper class used by Noise and PulseChannel classes to define audio channel volume as a static or changing value.
* Divider which allows for changing volume over time.
* Output volume.
* Flags and values for keep the current volume for fixed periods of time.
* Clocked on the quarter frame; `constant_volume_flag` chooses fixed volume vs decay.

3. SweepUnit - A standalone helper class used by the PulseChannel to create pitch bends.
* Pitch behavior sweeps up or down based on which of the two pulse channels is in operating.
* Relies on a 3-bit shift counter creating a 1-2-4-8 duration change which controls the rate of pitch sweep.
* Pulse 1 uses ones' complement negation; Pulse 2 uses twos' complement negation.
* Mutes if target period causes sound to be outside audible range; updates only when enabled and necessary .

4. LengthCounter - A standalone helper class used by Noise, PulseChannel, and Triangle classes to define the duration of a sound to be played.
* A table of 32 duration values provides a variety of non-linear durations.
* Each sound to be played provides an index into the table of values.
* Noise, PulseChannel and Triangle each respect the provided duration.
* Counts down on half-frame clocks unless halted.

5. PulseChannel - A square wave channel definition whose pulse width varies to creating sweeping pitches of varying volumes and duration.
* APU class has two PulseChannel instantiations which can be thought of as one that sweeps in the positive direction and one that sweeps in the negative direction.
* Clock function to operate every other CPU cycle.
* Consumes pulse-width, duration, volume, sweep, and halt information from registers.
* Instantiates one SweepUnit, Envelope, and LengthCounter class each from CPU-provided registers.
* Output is silenced if disabled, length is zero, width is 0, frequency is outside audible range, or sweep muting is triggered.

6. Triangle - A triangle (like a saw-tooth) wave channel that sweeps up and down at a constant linear rate defined by a sequence table.
* APU class instantiates a single Triangle class channel.
* Triangle timer-period can vary the steepness of the linear sweep at configuration time but once established, it sweeps at a constant rate.
* Sequencer advances only when both the linear counter and length counter are non-zero.

7. Noise - A pseudo-random noise channel using a 15-bit linear feedback shift register (LFSR).
* Timer is selected from a 16-entry period table and ticks every other CPU cycle.
* Mode flag selects between long and short LFSR taps (bit 1 vs bit 6: bit positions that affect the next state).
* Uses Envelope and LengthCounter for volume and duration.

8. DeltaModulationChannel (DMC) - One channel for playing audio samples using delta modulation (a stream of 1-bit deltas).
* Reads samples from CPU memory space `$C000-$FFFF`.
* Sample address: `0xC000 | (raw << 6)` from `012`.
* Sample length: `(raw << 4) + 1` from `013`.
* Output level is clamped between 0 and 127, changed by ±2 per delta bit.
* Sample fetch stalls the CPU for ~4 cycles due to bus contention; optional looping or IRQ on completion.

## Mixer

The mixer combines pulse output and triangle/noise/DMC output using a lookup-free approximation:

```text
pulse_out = 95.88 / ((8128 / (p1 + p2)) + 100)

 tnd_out = 159.79 / ((1 / (t/8227 + n/12241 + d/22638)) + 100)

 output = pulse_out + tnd_out
```

The result is a single floating-point signal (roughly `0.0` to `~1.0`).

