## Introduction
Information for specific (non-Monome) devices can be found in the sections below.

## Livid Instruments 

### Code V2
Default Midi Mappings

![CodeDefaultMIDI](https://user-images.githubusercontent.com/91087429/164945707-ec9c4d9a-49f6-4cf3-b670-4e23da79ee7a.png)

* On my device, `37` (the largest button in the lower-left corner) switches between Midi channels (`0 - 3`) with each press.
* Buttons (including the encoder buttons) are set to toggle between a value of `0` and `127`.
* Encoders 'sweep' up and down between `0` and `127`.
* When using the `MIDICC` bees op, set `NUM` to the desired encoder/button. 
  * Example: when `NUM` is set to `29`, tuning/pressing the encoder in the upper right corner of Code will produce output on Aleph.
* Additionally, setting `CHAN` to `-1` will allow output to be routed into Aleph regardless of which channel is selected on Code.
