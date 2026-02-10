The NES APU functions are detailed at https://www.nesdev.org/wiki/APU

The NES APU provides 5 audio channels: two pulse audio channels (square wave), one triangle wave channel, one noise channel, and one channel for playing audio samples. 

Our implementation of the APU pulse channels define an accurate representation of the underlying components of each channel, such as volume envelopes, sweep units for changing pitch of the sounds, length counters for correct durations, and sequencers. 

NES Emulator structures the APU emulation with a single APU.hpp header file and a single APU.cpp implementation file. The header defines eight distinct classes in order to model the original NES APU:
1. APU - The core audio processor and its attendant operations
* Allows parallel operation of up to five simultaneous channels
* Operates in parallel to the CPU and consumes input from the CPU
* Solely outputs one single signal value
* Step function in sync with the CPU on a 1:1 cycle
* Write register capability to consume input from CPU operations
* Memory access for the sample channel to read audio samples from memory (see DMC)
* Mixer for combining all audio channels into a single signal for output
2. Envelope - A standalone helper class used by Noise and PulseChannel classes to define audio channel volume as a static or changing value
* Divider which allows for changing volume over time
* Output volume 
* Flags and values for keep the current volume for fixed periods of time
3. SweepUnit - A standalone helper class used by the PulseChannel to create pitch bends
* Pitch behavior sweeps up or down based on which of the two pulse channels is in operating
* Relies on a 3-bit shift counter creating a 1-2-4-8 duration change which controls the rate of pitch sweep 
4. LengthCounter - A standalone helper class used by Noise, PulseChannel, and Triangle classes to define the duration of a sound to be played
* A table of 32 duration values provides a variety of non-linear durations
* Each sound to be played provides an index into the table of values
* Noise, PulseChannel and Triangle each respect the provided duration 
5. PulseChannel - A square wave channel definition whose pulse width varies to creating sweeping pitches of varying volumes and duration
* APU class has two PulseChannel instantiations which can be thought of as one that sweeps in the positive direction and one that sweeps in the negative direction
* Clock function to operate every other CPU cycle
* Consumes pulse-width, duration, volume, sweep, and halt information from registers 
* Instantiates one SweepUnit, Envelope, and LengthCounter class each from CPU-provided registers
6. Triangle - A triangle (like a saw-tooth) wave channel that sweeps up and down at a constant linear rate defined by a sequence table.
* APU class instantiates a single Triangle class channel
* Triangle timer-period can vary the steepness of the linear sweep at configuration time but once established, it sweeps at a constant rate

