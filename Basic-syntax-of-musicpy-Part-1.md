## Contents

- [Basic syntax of note types](#Basic-syntax-of-note-types)
  - [Construct a note using its name and octave number](#Construct-a-note-using-its-name-and-octave-number)
  - [Construct a note by entering the note name directly (note name + number of octaves)](#Construct-a-note-by-entering-the-note-name-directly-note-name--number-of-octaves)
  - [Set the note length and volume for existing notes](#Set-the-note-length-and-volume-for-existing-notes)
  - [Converting pitch numbers of notes to note types and getting pitch numbers from note types](#Converting-pitch-numbers-of-notes-to-note-types-and-getting-pitch-numbers-from-note-types)
  - [To raise or lower a note](#To-raise-or-lower-a-note)
  - [The sharp and flat signs of notes are converted into each other](#The-sharp-and-flat-signs-of-notes-are-converted-into-each-other)
  - [Combining multiple notes to form a chord](#Combining-multiple-notes-to-form-a-chord)
- [Basic syntax of chord types](#Basic-syntax-of-chord-types)
  - [Setting the interval and length of a chord](#Setting-the-interval-and-length-of-a-chord)
  - [Get a chord based on its root note and chord name](#Get-a-chord-based-on-its-root-note-and-chord-name)
  - [Constructing chords by entering note names, note lengths and note spacing](#Constructing-chords-by-entering-note-names-note-lengths-and-note-spacing)
  - [Chord representation](#Chord-representation)
  - [Get the inversion of a chord](#Get-the-inversion-of-a-chord)
  - [Splicing of two chords](#Splicing-of-two-chords)
  - [Adding notes to a chord](#Adding-notes-to-a-chord)
  - [Removing a note from a chord](#Removing-a-note-from-a-chord)
  - [Repeating a chord a certain number of times](#Repeating-a-chord-a-certain-number-of-times)
  - [Arranging a chord in reverse order](#Arranging-a-chord-in-reverse-order)
  - [Get the interval relationship of a chord](#Get-the-interval-relationship-of-a-chord)
  - [Indexing a chord, slicing (by indexing worth to a certain note of a chord, or a fragment of a range)](#Indexing-a-chord-slicing-by-indexing-worth-to-a-certain-note-of-a-chord-or-a-fragment-of-a-range)
  - [Play a chord, a note, or any piece of musicpy language code](#Play-a-chord-a-note-or-any-piece-of-musicpy-language-code)
  - [Raise or lower a chord](#Raise-or-lower-a-chord)
  - [Sequencing a chord](#Sequencing-a-chord)
  - [Transpose a chord (or a piece)](#Transpose-a-chord-or-a-piece)

# Basic syntax of note types

## Construct a note using its name and octave number
```python
a = note('D', 6)
```
a is the note D6.
Other parameters of note are duration (note length in bars), volume (note strength, corresponding to midi 0~127, i.e. any integer between 0 and 127 (including 0 and 127))
For example
```python
a = note('C', 5, 0.5, 100)
```
means that a is note C5, the note length is 0.5 bars, and the note strength is 100.

## Construct a note by entering the note name directly (note name + number of octaves)
We can use the toNote function
```python
toNote('E5')
```
The note E5 is obtained.

A shortened version of the toNote function would be
```python
N('E5')
```
N is the initial capitalization of the note note

## Set the note length and volume for existing notes
```python
a.set(duration, volume) # Returns a new chord type
a % (duration, volume) # Advanced syntax
a = a % (duration, volume) # Write it this way if you want to replace the original note type directly, or just use it alone
```
duration is the note length in bars, volume is the note strength, corresponding to midi 0~127, any integer between 0 and 127 (including 0 and 127)

You can set only one of these parameters, (you can leave it blank if you don't set it) or you can set both of them. Using the built-in function set for note types returns a new note type with modified parameters. It is completely independent from the previous note type, because when writing musicpy code, you can build blocks to write parameters such as pitch, note interval, note duration, volume level, etc. in one sentence. This is also one of my requirements for the syntax design of musicpy. The set methods for other music types such as chord types are similar to this, I will explain this in more detail when I talk about chord types.

## Converting pitch numbers of notes to note types and getting pitch numbers from note types
You can convert an integer to a note using the degree_to_note function, for example
```python
degree_to_note(60)
```
Gets a note type C5.


To get the number of pitches of a note type a, you just need
```python
a.degree
```
and that's it


## To raise or lower a note
```python
a.up(n)
```
Raises the a note by n semitones
```python
a.down(n)
```
means lower the a note by n semitones

Advanced syntax:
```python
+++a #(note a raised by 3 semitones)
---a #(note a lowered three semitones)
a + n #(note a raised by n semitones)
a - n #(note a lowered by n semitones)
```
(analogous to the rising and falling notes of the chord class)

## The sharp and flat signs of notes are converted into each other
For example, if the note a has the note name C#, then
```python
~a
```
gets the flat representation of the note a
```python
Db
```
For example, if the note b has the sound name Eb, then
```python
~b
```
gets the sharp representation of the note b
```python
D#
```


## Combining multiple notes to form a chord
For example, if you have four notes a, b, c, and d, you can join them with a + sign to form a chord with the notes a, b, c, and d in that order.
```python
A = a + b + c + d
```
The chord A is composed of the notes a, b, c, d

At this point, one may ask how to set the note interval for a chord obtained by joining multiple notes with a + sign. (The note length is a property of each note itself)
Here I will explain how to set the note interval and note length for a chord.


# Basic syntax of chord types

## Setting the interval and length of a chord
For example, if you have a chord A and you want to set the note interval to 1 bar and the note length to 1.5 bars, you can use the built-in method set of the chord class. The first parameter of set is the note length duration, and the second parameter is the note interval interval.
```python
A.set(1.5, 1)
```
The result is a new chord type with all the note lengths of chord A set to 1.5 and all the note intervals set to 1. Note that instead of modifying the internal properties of chord A, a new chord is returned with the modified internal properties of chord A. If you have different settings for note length or note spacing for each note, you can pass in a list, for example
```python
A.set([0.5, 0.5, 1, 1], [1, 1, 2, 2])
```
Returns a chord with note lengths of 0.5, 0.5, 1, 1 (in bars) and note intervals of 1, 1, 2, 2 (in bars).

Advanced syntax:
```python
A % (1.5, 1)
```

## Get a chord based on its root note and chord name

Introducing a very handy function: getchord. This function allows you to get the type of chord you want, simply by giving the root note of the chord and the chord type. Since the name of this function is relatively a bit long, you can also call getchord with the name chd (short for chord). e.g.
```python
Am7 = chd('A', 'm7')
```
This way we create a minor seventh chord of A. It is represented as
```python
[A5, C6, E6, G6] with interval [0, 0, 0, 0]
```
There are many types of chord types, which can be found in the chordTypes file in database.py. You can also add your own chord types by writing the chord name and the corresponding chord interval in the same format as in chordTypes.
The first parameter of the chd function is the root note of the chord, and if no specific pitch is specified (e.g. C5, D6 is a note with a specific pitch), then by default it is treated as the 4th octave, e.g. chd('A', 'm7'), which is equivalent to
chd('A4', 'm7'), and if you specify a specific pitch for the root note, for example, if you now want to write a major 7th chord with root note D6, you can write.
```python
Dmaj7 = chd('D6', 'maj7')
```
In addition, the chd function has a very large number of parameters that can be used to set the chord's omission, altered notes, added notes, as well as the exact length of each note of the chord, the interval of the notes, etc. You can even enter the intervals of the notes to build the chords (you can also set the value of cummulative to determine whether you want to enter the interval of each note to the root note or the interval between each two notes). In musicpy, the name of each interval is already defined and can be used directly, for example, the value of major_third is 4, which is the number of semitones in the major third. For example, to construct a C major seventh chord according to the intervals, you can write it like this

```python
chd('C', interval=[major_third, perfect_fifth, major_seventh])
```
The result is
```python
[C5, E5, G5, B5] with interval [0, 0, 0, 0]
```
When a chord has an interval of all 0s, the chord is all notes together at the same time. If an interval is 0, it means that two notes start playing together at the same time.

## Constructing chords by entering note names, note lengths and note spacing

For example, if we want to build a major seventh chord with a root note of C5, a note spacing of one bar between each note, and a note length of two bars, then we can write it like this
```python
chord(['C5','E5', 'G5', 'B5'], interval=1, duration=2)
```

If the note spacing and note length are not the same, then you can pass a list in, e.g.

```python
chord(['C5','E5', 'G5', 'B5'], interval=[0.5, 0.5, 0, 2], duration=[1, 2, 0.5, 1])
```


## Chord representation

In musicpy, a chord type is represented as
```python
[note1, note2, note3, ...] with interval [interval1, interval2, interval3, ...]
```
For example, A is a C major seventh chord with a root note of C5.
```python
A = chd('C5', 'maj7')
```
The chord A is represented as
```python
[C5, E5, G5, B5] with interval [0, 0, 0, 0]
```


## Get the inversion of a chord

inversion gets the inversion of a chord, with a parameter num representing the inversion of the chord. For example.
```python
chd('A', 'm7').inversion(1) 
```
You can get the first inversion of the minor seventh chord of A, expressed as follows.
```python
[C6, E6, G6, A6] with interval [0, 0, 0, 0]
```
Advanced syntax: (I designed symbolic syntax for many functions of musicpy to write faster)
```python
chd('A', 'm7') / 1
```
The result is the same as chd('A', 'm7').inversion(1).
You can also write the note you want to invert after '/', and if the note is within a chord it will invert that note to the lowest note, e.g.
```python
chd('A', 'm7') / 'E'
```
The result obtained is
```python
[E6, G6, A6, C7] with interval [0, 0, 0, 0]
```
Which is the second inversion of the A minor seventh chord.


## Splicing of two chords

If you want to splice two chords (say a and b), then you just need
```python
a + b
```
and that's it. What you get is the new chord after splicing.

## Adding notes to a chord

If you want to add a note x to chord A, then just
```python
A + x
```
and that's it. What you get is a new chord with the note x added.

## Removing a note from a chord

If you want to remove a note x from a chord A, then you just need
```python
A - x
```
and that's it. What you get is a new chord with the note x removed.

## Repeating a chord a certain number of times

If you want to repeat a chord A n times, then you just need
```python
A * n
```
and that's it. What you get is a new chord repeated n times.

Note that if chord A is a chord with all intervals of 0 (all notes start playing together at the same time), then A * n will make the notes of the repeated A's overlap.
In this case, if you want to make multiple chord A repeats not overlap, then you need to write
```python
A % n
```
This syntax will make A repeat without overlapping the previous chord.


## Arranging a chord in reverse order

If you want to arrange the notes inside a chord A in reverse order, then simply
```python
A.reverse()
```
and that's it. What you get is the new chord in reverse order.

Advanced syntax:
```python
~A
```
You can also get the chord A in reverse order.

```python
'''
Note that chord A here is not necessarily just a chord in music theory, but can be a melody, or even a melody with a chord underlay. This is because the definition of a chord class in musicpy is "a collection of notes". Therefore, an instance of a chord class in musicpy can store information about a whole piece. This information includes all the notes in the piece, the length of each note, the velocity, and the interval between each two notes.
'''
```

## Get the interval relationship of a chord

The intervalof function returns the interval relationship between the constituent notes of a chord. The parameter cumulative is set to True to return the interval between all the constituent notes of the chord (except the root note) and the root note, and False to return the interval between the lowest and highest notes of the chord. The default value is True, e.g.

```python
chd('C','maj').intervalof()
```

You will get [4,7], which means that there are four semitones between the second note and the root note inside the C major triad (C,E,G) (major third), and seven semitones between the third note and the root note (pure fifth). If you want to see the names of the intervals in music theory, then you can set the parameter translate to True, then you can see the names of the corresponding intervals. For example.

```python
chd('C','maj').intervalof(translate = True)
```

will get ['major third', 'perfect fifth'], which means major third and pure fifth.

When cummulative is set to False returns the interval between every two notes of the chord from low to high, e.g.

```python
chd('C','maj').intervalof(translate = True, cummulative=False)
```

will get ['major third', 'minor third'], which means that a C major third chord is composed of a major third and a minor third.

## Indexing a chord, slicing (by indexing worth to a certain note of a chord, or a fragment of a range)
For example, now we have a chord A.
```python
A = chd('C', 'maj7')
```
If we want to get the 1st note of the chord A, then we write
```python
A[0]
```
If we want to get the 2nd note of the chord A, then write.
```python
A[1]
```
If we want to get the last note of chord A, then write.
```python
A[-1]
# Note that the index value of the chord starts from 0 as the first note, that is, 0 corresponds to the first note of the chord, 1 corresponds to the second note of the chord, and so on.
# To get the penultimate first note of the chord, the index value is -1, the penultimate note is -2, and so on.
```
If you want to intercept a part of a chord/melody/track A, then just A
```python
[start position:end position]
```
and that's it. What you get is a new chord with the notes in it as the intercepted part.

For example, if chord B has 6 notes, and you want to get the first 5 notes of chord B, then you can write.
```python
B[:5]
# The ending position 6 is not included, so it corresponds to the 1st, 2nd, 3rd, 4th, and 5th notes of B
```

If you want to get the 2nd to 5th notes of chord B, then you can write.
```python
B[1:5]
# Note that here the left is closed and the right is open, which means that the ending position 5 is not included in the result, so B[1:5] is extracting the 2nd to the 5th note of B, for a total of 4 notes.
```

If you want to get the 2nd note of chord B and all the notes after it, then you can write.
```python
B[1:]
```

To get the last 3rd to the last 1st note of the chord B, write
```python
B[-3:]
```


## Play a chord, a note, or any piece of musicpy language code

musicpy has a function called `play`, which plays any sentences that matches the correct syntax of musicpy, and generates a midi file at the same time.
The first argument of the `play` function is sentences which results in musicpy data structures, followed by several important keyword arguments: `bpm` (tempo), `name` (name of the midi file), `instrument` (the type of instrument). For other parameters, you can refer to the parameters of the `write` function, which I will talk about in the documentation later.

**Note: In some IDEs (e.g. VS Code) this play function may not make sound, this is because the program exits early before the playing starts. You can set the `wait` parameter in the `play` function to True, this will allow the program to wait before the playing is guaranteed to finish and you will be able to hear the sound.**

* ### Play notes
```python
a = note('A', 5)
play(a)
```
Run it and you'll hear the piano sound of note A5.
```python
# in some IDEs you need to set the `wait` parameter to True in order to hear the sound
a = note('A', 5)
play(a, wait=True)
```

* ### Play the chords
```python
b = chd('C', 'maj7', intervals=1, duration=2)
play(b, 150)
```
Play a broken chord of a C major seventh chord at 150 BPM.

* ### Play any piece of musicpy language code
As long as the code matches the musicpy syntax, the result can be played as long as it is a note type or a chord type, e.g.
```python
c = chd('D', 'm7', intervals=1)*2 + chd('E', 'maj9', intervals=0.5).reverse()
play(c, 100)
```
Play the D minor seventh chord twice at 100 BPM (each note spacing is 1 bar), then play the E major ninth chord backwards (each note spacing is 0.5 bars).
There is much, much more grammar left to cover, so the examples given here can only be demonstrated by taking what we have covered first.

* ### Selecting the instrument type
The instrument argument in the play function is the instrument name, which defaults to None and corresponds to the list of instruments in General Midi. In addition to entering the instrument name, you can also directly enter the instrument number (any integer between 0 and 127), for example
```python
play(c, 100, instrument='Violin')
```
will play the same thing as before with the midi sound of a violin.

* ### The mechanism for running the play function
When the play function is run, it automatically generates a midi file in the musicpy folder, which contains the musicpy code that the play function receives.

In fact, the mechanism of the play function is to write the content of the musicpy code to a new midi file, and then call pygame's function to play the midi file (previously, the local player was called.

Recently, it has been improved to play directly internally with pygame, without calling the local player).

This generated midi file is also easy to keep in the sequencer for later viewing and use.

In addition, any of the note and chord types can also be played by calling their own play function, for example, to play chord A, you can write
```python
A.play(150)
```
play chord A with 150 BPM

## Raise or lower a chord
If you want to raise or lower a chord (or of course a melody or musical fragment), then you can use the up and down functions. Given a chord A, the
```python
A.up(x)
```
means to raise the overall chord A by x semitones (x can also be a negative number, which means to lower the absolute value of x by one semitone), and

```python
A.down(x)
```
means to lower the chord A by x semitones.

Advanced syntax:
```python
+A
```
means to raise the whole chord A by one semitone, as many plus signs as there are semitones, e.g.
```python
+++A
```
means raise the chord A by three semitones overall, but since the chord A will be overwritten again with each plus sign, (equivalent to A.up().up().up())

So I also devised a one-step writeup that
```python
A + 3
```
means to raise the chord A by three semitones overall, which is equivalent to A.up(3),
```python
-A
```
means to lower the overall chord A by one semitone, as many minus signs as there are semitones, e.g.
```python
---A
```
means to lower the chord A by three semitones, which is equivalent to A.down().down().down()
```python
A - 3
```
means to lower the chord A by three semitones overall, which is equivalent to A.down(3)

If you only want to raise a certain note in the chord, then just
```python
A.up(x, k)
```
or
```python
A + (x, k)
```
Lowering then is
```python
A.down(x, k)
```
or
```python
A - (x, k)
```
where k denotes the index of the note. For example
```python
chd('C','maj').up(1)
```
gives a new chord, each note of which is a semitone higher than the previous chord.
The notes of the chord are C#, F, G#.

```python
chd('C','maj').up(1,1)
```
will get a new chord with only the first note raised a semitone and the notes of the chord are C#, E, G.

If you want to raise and lower each note differently, then you can let x equal a list where each element of the list is the number of chromatic notes raised and lowered.
For example.
```python
A.up([1,2,0,-1])
```
or
```python
A + [1,2,0,-1]
```
means to raise the first four notes of the chord A by one semitone, raise them by two semitones, leave them unchanged, and lower them by one semitone.
The down case goes on like that.

## Sequencing a chord
If you want to sequence the constituent notes of a chord A, then just
```python
A.sort(x)
```
where x is a list documenting the order.
For example, if you have a minor seventh chord of A, and for its 4 constituent notes A,C,E,G you want to sort them in the order of CEAG, then write
```python
A.sort([2, 3, 1, 4])
```
and that works.

Advanced syntax:
```python
A / [2, 3, 1, 4]
```
Equivalent to A.sort([2, 3, 1, 4])

## Transpose a chord (or a piece)
If you want to transpose a melody (including the chord underlay), then you can use the modulation function. For example, if you want to transpose a piece of music A right now, then you can
```python
A.moulation #(the previous key, the key to transpose to)
```
We'll talk about how to represent a tonic next.
For example, if you have a music clip p in the key of A major, and you want to shift to A minor, you can write:
```python
p.modulation(scale('A', 'major'), scale('A', 'minor'))
```
This will shift the music clip p from A major to A minor.


## Next chapter [Basic syntax of musicpy Part 2](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-2)

