# csaea-project-week-2

### My project: MIDI File Chord Analyzer

For my second project week, I expanded on my scale analyzer project and made a chord analyzer. It still uses [Jmidi](https://github.com/Nit123/JMidi), the open-source MIDI file analyzer, but this time, it obviously analyzes chords instead of scales. Here's what I made different from last time.

## How it works ##

This time, instead of storing the root note and scale notes and matching them with a Scale Patterns 2D array, the notes played on the same tick in the MIDI file are stored in an Array List and then compared with a chord patterns 2D array. The root note isn't stored and doesn't determine what the chord is, since chords can be inverted and start on different notes, whereas the starting note of a scale determines what the scale is. **NOTE:** In order for a chord to be properly analyzed, every note in that chord has to start on the **exact same tick** in a MIDI file. If I had more time, I could have added some leniency, but for now, everything has to start on the same exact spot on the MIDI "grid."

**For example:** if a chord has the notes A, D, F#, A, and D going from bottom to top, even though the bottom note is an A, the pattern itself matches that of a *D Major chord*, and so it analyzes and returns that as a D Major chord.

This code also works for multiple chords. In my scale analyzer, it only worked if a MIDI file contained a scale and only a scale, in perfect order. Now, it should analyze every chord in any MIDI file(so long as the notes start on the same tick).

This analyzer is capable of analyzing the following chord types:
* Major
* Minor
* Diminished
* Augmented
* Dominant 7
* Major 7
* Minor 7
* Half-Diminished
* Full-Diminished
* Minor-Major 7
