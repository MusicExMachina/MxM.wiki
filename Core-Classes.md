MxM has a number of classes for representation of basic musical concepts. These classes are used within passages and elsewhere for ease of understanding, debugging, and so on. This page assumes that its reader is familiar with standard Western music notation and basic music terminology.

## Pitch ##
### Pitch ###
Pitches internally map to a MIDI-like 120-pitch structure, starting at A0 and running to C0. Pitches are- for memory's sake- singletons which map to pitch classes as mentioned below. A new pitch may be "created" by adding an interval to an old one.

### Pitch Class ###
Pitches fall into one of 12 pitch classes- C, C#, D, D#, and so on- that are represented yet again as singleton classes. Pitch class is perhaps most useful for hashing and analysis given the general assumption of octave equivalence.

### Interval ###
The "distance" between any two pitches is called an interval. Intervals themselves may be added or subtracted to or from one another. Intervals may be positive or negative, positive ones representing an increase in pitch height, negative ones a decrease. Each interval has a corresponding interval class.

### Interval Class ###
Similar to pitch classes, interval classes are a wrapping 12-element set (think unison, minor second, major second) which remove the octave component of regular intervals. They can, of course, be added, and wrap correspondingly. 

## Time ##
### Count ###
Count describes music's time aspect- a fractional depiction of measures. In MxM, measures can be uneven in size but are treated the same in a Count. For instance, Count 4/3 is the same regardless of whether we're in 4/4 time or 3/4.

### Time Signature ###
Representing a musical time signature, the TimeSignature class is like a simplified count. It represents the number of beats in a measure and the size of such beats. Every measure in a passage has an implicit time signature.

### Tempo ###
Tempo is a measure (ha!) of measure length in real-world time. Tempo is represented in beats per minute, just as in traditional musical contexts.

## Other ##
### Dynamic ###
Dynamics are represented on a 0 (niente) - 255 (fortississimo) scale.