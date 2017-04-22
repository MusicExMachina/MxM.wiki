MxM has a number of classes for representation of basic musical concepts. These classes are used within passages and elsewhere for ease of understanding, debugging, and so on. This page assumes that its reader is familiar with standard Western music notation and basic music terminology.

## Pitch ##
Pitches internally map to a MIDI-like 120-pitch structure, starting at A0 and running to C0.

## Interval ##
The "distance" between any two Pitches is called an Interval. Intervals themselves may be added or subtracted to or from one another.

## Count ##
Count describes music's time aspect- a fractional depiction of measures. In MxM, measures can be uneven in size but are treated the same in a Count. For instance, Count 4/3 is the same regardless of whether we're in 4/4 time or 3/4.

## Time Signature ##
Representing a musical time signature, the TimeSignature class is like a simplified Count.

## Tempo ##
Tempo is represented in beats per minute.

## Dynamic ##
Dynamics are represented on a 0 (niente) - 255 (fortississimo) scale.