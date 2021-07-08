### The third chapter of the basic syntax continues with some syntax for other note, chord, and scale types, as well as introducing a new data type that needs to be used when writing pieces with multiple voices and multiple instruments: the piece class (musical class).

## Contents
  - [Extracting the notes within a chord by index value, including the higher and lower octaves of the note shift](#Extracting-the-notes-within-a-chord-by-index-value-including-the-higher-and-lower-octaves-of-the-note-shift)
  - [Build a set of chord processing rules for any chord type](#Build-a-set-of-chord-processing-rules-for-any-chord-type)
  - [View a list of note intervals and note lengths for a chord type](#View-a-list-of-note-intervals-and-note-lengths-for-a-chord-type)
  - [View a list of note volumes for a chord type](#View-a-list-of-note-volumes-for-a-chord-type)
  - [piece class (music type) for dealing with multiple tracks and each track with its own instrument](#piece-class-music-type-for-dealing-with-multiple-tracks-and-each-track-with-its-own-instrument)


## Extracting the notes within a chord by index value, including the higher and lower octaves of the note shift

For example, if chord A is a C major triad with C5, E5, G5, we want to get a string of Alberti basses, i.e. a left-hand arpeggio accompaniment of a triad played in alternating root, fifth, third and fifth, we want to get a string of notes C5, G5, E5, G5, C6, G5, E5, G5 ( Note that the fifth note is C6, an octave above the root note, which is a typical left-hand arpeggio accompaniment of Alberti's bass. This string of notes can be easily extracted from chord A using the get function of the chord type.

```python
A.get([1, 3, 2, 3, 1.1, 3, 2, 3])
```

The result obtained is

```python
[C5, G5, E5, G5, C6, G5, E5, G5] with interval [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

Here 1, 2, 3 are the notes in chord A. The decimal numbers 1.1 indicate the number of octaves (the number before the decimal point) that the first note (the number after the decimal point) is raised.

If you want a note to be lowered by a few octaves, then just write a negative decimal number, for example -2.1 for the note after lowering the second note by one octave.

Advanced writing method.

```python
A @ [1, 3, 2, 3, 1.1, 3, 2, 3]
```

## Build a set of chord processing rules for any chord type

The easiest way to do this is to use the syntax of python's own lambda function, e.g.

```python
rules = lambda x: C(x) @ [1, 2, 3, 1.1, 2.1, 3, 1.1, 2.1] % (1/8, 1/8) * 2
```
Now rules is a chord processing rule (used as a function) that allows you to enter a chord name and then form a new chord type (a chord accompaniment) with this chord in the order of 1st note, 2nd note, 3rd note, 1st note 1 octave higher, 2nd note 1 octave higher, 3rd note, 1st note 1 octave higher, 2nd note 1 octave higher, and then put this Then set the length of each note of the chord accompaniment to 0.5 bars and the interval of each note to 0.5 bars, and repeat the chord accompaniment twice.

```python
A = rules('Cmajor') | rules('C7sus4') | rules('G7/B') - octave | rules('Cmajor')
```

Now we can use the chord processing rules rules to process the C major triad, the C7sus4 chord, the G7/B chord, and the C major triad, and then connect them with the '|' sign to form a little piece of music.

Play part A at 115 BPM (speed)

```python
play(A, 115)
```

In addition to the lambda function that comes with python, you can also use the function exp inside musicpy to implement the construction of chord rules.

The exp function has two modes, 'tail' and 'whole'. In the tail mode, a processing rule is passed in that follows a chord type, for example

```python
rules = exp('up(2).reverse()', mode='tail')
```

At this point rules is a function that takes a chord type and raises it by two semitones overall, then arranges the notes in reverse order. rules itself is a function that can be passed directly into the chord type, e.g.

```python
rules(C('Dmaj7'))
```

In whole mode, just write the same as the expression of the lambda function. The argument obj_name is the name of the lambda variable, and the default value is 'x', for example

```python
rules = exp('(x / 1) % ([1/4, 1/2, 1/2], [1/4, 1/4, 1/2])', mode='whole')
```

At this point rules is a chord processing rule (which is a function that can be passed directly into the chord type) that gets a chord type inversion 1, and then sets the note lengths of the chords to 1/4, 1/2, 1/2 (in bars), respectively.

The note intervals are set to 1/4, 1/4, 1/2 (in bars).

Using the lambda function to express this is

```python
rules = lambda x: (x / 1) % ([1/4, 1/2, 1/2], [1/4, 1/4, 1/2])
```

## View a list of note intervals and note lengths for a chord type
```python
a = C('Dmaj7')
## View a list of note intervals for a chord type
>>> print(a.interval)
[0, 0, 0, 0]

# View a list of note lengths for a chord type
>>> print(a.get_duration())
[0.25, 0.25, 0.25, 0.25]
```

## View a list of note volumes for a chord type
```python
a = C('Dmaj7')
a.setvolume([80,80,100,100])
# View a list of note volumes for a chord type
>>> print(a.get_volume())
[80, 80, 100, 100]
```

## piece class (music type) for dealing with multiple tracks and each track with its own instrument

Let's say you now want to write a piece which is divided into four voices, the main melody (instrument: piano), the bass (instrument: electric bass), the chordal and ornamental notes (instrument: harp), and the drums (instrument: drum set).

This way you have four instruments, each responsible for four different tracks, making up a complete piece of music. And each of these four tracks has its own start time (in bars).

Now let's say you have written melodies for each of the four voices, stored in their respective chord types, called A, B, C, and D. You want the B part of the piece to have a chord.

You want the piece to have a BPM of 150 and the four voices to start at 0, 2, 2, 4 (in bars), with 0 meaning from the very beginning of the piece.

The instrument section of the music type corresponds to instruments 0 to 127 of the General Midi, you can directly enter the numbers 0 to 127 to select the corresponding instrument, or you can enter the name of the instrument.

The dictionary of the 128 instruments of General Midi can be viewed in the file database.py.

The composition of the music types (in order of precedence) is

tracks: a list of chord types for each track

instruments_list: a list of instruments for each track

tempo: the tempo of the track (BPM)

start_times: a list of the start times of each track (in bars)

track_names: the name of each track (can be left blank)

channels: a list of channel numbers corresponding to each track (can be left blank)

name: the name of the piece (can be left blank)

pan: a list of pan messages of each channel (can be left blank)

volume: a list of volume messages of each channel (can be left blank)

other_messages: other messages of the piece (you can see supported types of midi messages at Basic Syntax 8) (can be left blank)

For our current requirements, we can build a music type like this.
```python
new_piece = piece([A, B, C, D],
                  ['Acoustic Grand Piano', 'Electric Bass (finger)', 'Orchestral Harp', 'Synth Drum'],
                  150,
                  [0, 2, 2, 4],
                  ['piano', 'bass', 'harp', 'drum'])
```
where the drum track can also be made to correspond to channel 9, so that the instrument can choose the type of drums specialized in General Midi, such as Standard, Room, Electronic, etc.

When the number of the instrument is 1, it is the Standard drum set (when the corresponding channel is 9).

Now the new_piece is an instrument type that stores the information we want about the piece, and the four tracks are named piano, bass, harp, drum.

To write this piece to a midi file, you just need

```python
play(new_piece)
# or
new_piece.play()
```

That is, the play function is written to the midi file and then played directly, you can hear the music immediately, if you just write the midi file without playing, then write

```python
write(the name of the midi file you want, new_piece)
```

The play and write functions will check if what you pass in is the type of music, and if it is, then they will write the full information about the type of music to the midi file.

That is, each part is written to a separate track, each track has its own separate instrument, its own start time, its own name (if one is given), and the channel of each track corresponds to the channel you gave it (if given). So the written midi file is a complete piece of music with multiple instruments and voices.

```python
piece(...) could be written in simplified form as
P(...)
```
## Next chapter [Basic syntax of musicpy Part 4](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-4)

