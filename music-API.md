Based on suggestions from Nicholas, this is the planned music API - I plan to start with an implementation that is purely blocking, as a proof of concept, and then add the wait parameter.

#### `music.play(pin, note, wait = True)`

Plays a note, specified in the following way:

`NOTE[octave][:duration]`

If wait is set to true, this function is blocking.

#### `music.pitch(pin, frequency, duration_ms, wait = True)`

Plays a 'note' at the frequency specified for the specified number of milliseconds. 

#### `music.tune(pin, notes, wait = True, loop = False)`

Plays a tune, specified as a list of notes (as defined in `music.play`).

#### `music.stop(pin)`

Stops all music playback on a given pin.