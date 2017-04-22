# MxM Input & Output #
 Enclosed in the MxM MIDI module are a number of tools for dealing with MIDI files- downloading or loading them, converting them to .mxm, playing them, and so on.

## Loading & Downloading ##
MxM wraps Java MIDI's functionality for convenience- allowing 

```Sequence sequence = MidiTools.load("filename.mxm");```

or

```Sequence sequence = MidiTools.download("url.mxm");```

## Reading from MIDI ##
One of MxM's most basic functionalities- reading from a MIDI file into the internal Passage format- is relatively straightforward as well.

```Passage passage = MidiTools.parse(sequence);```

## Playing a MIDI ##
Another useful (and fun) form of MIDI handling is playing a midi file!

```MidiTools.play(midiFile);```

Oh, the beautiful music!

## 