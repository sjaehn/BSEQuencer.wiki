## Play mode
B.SEQuencer may run in two different modes:
* Autoplay or
* Host controlled

The sequencer can be stopped or restarted by pressing the play / stop button.

### Autoplay
In the autoplay mode, B.SEQuencer continuously runs until it will be stopped by pressing the stop button or a stop button in the control field is reached. Technically, a virtual MIDI input continuously plays the root note (see global properties) in autoplay mode.

You can set up the autoplay parameters:
* Beats per min
* Beats per bar

### Host controlled
In this mode, all relevant data (beats per minute, beats per bar, speed) will provided by the host system. Playing will be controlled via an incoming MIDI input signal (= key pressed). This mode requires Jack transport.

In the host controlled mode you can set up the parameter:
* MIDI input channel

## Global properties
In the global properties section, you can set the: 
* The total number of steps (for both, played and displayed)
* Number of steps per beat, and the
* Key by setting its
  * Root note,
  * Root note signature,
  * Root note octave, and
  * Scale.


