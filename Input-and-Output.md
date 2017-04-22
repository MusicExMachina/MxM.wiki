# MxM Input & Output #
 Enclosed in the MxM MIDI module are a number of tools for dealing with MIDI files- downloading or loading them, converting them to .mxm, playing them, and so on.

## Loading & Downloading ##
MxM wraps Java MIDI's functionality for convenience- allowing you to load a file from a file location or download a file from a url.

``Sequence sequence = MidiTools.load("filename.mxm");``

``Sequence sequence = MidiTools.download("url.mxm");``

## Reading from MIDI ##
One of MxM's most basic functionalities- reading from a MIDI file into the internal Passage format- is relatively straightforward as well. I 

``Passage passage = MidiTools.parse(sequence);``

## Playing a MIDI ##
Another useful (and fun) form of MIDI handling is playing a midi file!

``MidiTools.play(midiFile);``

Oh, the beautiful music! Note that you may need something like ``Thread.sleep(1000);`` (an admitted workaround) to prevent the program from closing _before_ the playing stops.

## Visualizing a Passage ##
To see a nice piano roll-style visualization of a given midi file, simply create a PassageVisualizer, which takes in a passage, and displays a little window representing the given piece.

``PassageVisualizer visualizer = new PassageVisualizer(passage);``


## Debug ##
If you suspect that something's up with your device's MIDI synth, MxM has a method to allow quick debugging (by printing a good amount of Java MIDI's information pertaining to the current device). To call it:

``MidiTools.printInfo();``