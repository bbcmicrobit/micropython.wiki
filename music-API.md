This is the planned music API - we plan to start with an implementation that is purely blocking, as a proof of concept, and then add the wait parameter.

## Musical DSL

An individual note is specified thus:

`NOTE[octave][:duration]`

For example, `A1:4` refers to the note "A" in octave 1 that lasts for four ticks (a tick is an arbitrary length of time defined by a tempo setting function - see below). If the note name `R` is used then it is treated as a rest (silence).

**Note names are case-insensitive.**

The `octave` and `duration` parameters are states that carry over to subsequent notes until re-specified. The default states are `octave = 3` (containing middle C) and `duration = 4` (a crotchet, given the default tempo settings - see below).

For example, if 4 ticks is a crotchet, the following list is crotchet, quaver, quaver, crotchet based arpeggio: 

`['c1:4', 'e:2', 'g', 'c2:4']`

The opening of Beethoven's 5th Symphony would be encoded thus:

`['r3:2', 'g', 'g', 'g', 'eb:8', 'r:2', 'f', 'f', 'f', 'd:8']`

## Functions

#### `music.set_tempo(ticks=4, bpm=120)`

Sets the approximate tempo for playback.

A number of ticks (expressed as an integer) constitute a beat. Each beat is to be played at a certain frequency per minute (expressed as the more familiar BPM - beats per minute - also as an integer).

Suggested default values allow the following useful behaviour:

* `music.set_tempo()` - reset the tempo to default of ticks = 4, bpm = 120
* `music.set_tempo(ticks=8)` - change the "definition" of a beat
* `music.set_tempo(bpm=180)` - just change the tempo

To work out the length of a tick in milliseconds is very simple arithmetic: 60000/bpm/ticks-per-beat. For the default values that's 60000/120/4 = 125 milliseconds or 1 beat = 500 milliseconds.

#### `music.get_tempo()`

Gets the current tempo as a tuple of integers: `(ticks, bpm)`.

#### `music.note(pin, note, wait=True)`

Plays a note, specified as a string containing the musical DSL defined above (e.g. `'c1:4'`).

If `wait` is set to `True`, this function is blocking.

#### `music.pitch(pin, frequency, length=None, wait=True)`

Plays a pitch at the integer frequency given for the specified number of milliseconds. For example, if the frequency is set to 440 and the length to 1000 then we hear a standard concert A for one second.

If `wait` is set to `True`, this function is blocking.

If no length is given the pitch is played continuously until either the blocking call is interrupted or, in the case of a background call, a new frequency is set or `stop` is called (see below).

#### `music.tune(pin, notes, wait=True, loop=False)`

Plays a tune, specified as a list of notes (as defined in the section on the musical DSL, above). The `reset` method (see below) is tacitly called before the notes are played to reset musical state.

If `wait` is set to `True`, this function is blocking.

If `loop` is set to `True`, the tune repeats until `stop` is called (see below) or the blocking call is interrupted.

#### `music.stop(pin)`

Stops all music playback on a given pin.

#### `music.reset()`

Resets the state of the following attributes in the following way:

* ticks = 4
* bpm = 120
* duration = 4
* octave = 3