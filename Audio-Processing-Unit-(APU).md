The NES APU functions are detailed at https://www.nesdev.org/wiki/APU

The NES APU provides 5 audio channels: two pulse audio channels (square wave), one triangle wave channel, one noise channel, and one channel for playing audio samples. 

Our implementation of the APU pulse channels define an accurate representation of the underlying components of each channel, such as volume envelopes, sweep units for changing pitch of the sounds, length counters for correct durations, and sequencers. 

As additional types of of the APU channels are implemented, this page will continue to be updated. 