## In this section I'll talk about some new syntax features that have been added in the last month or two (typed now as of 2020/12/28)
## Contents
  - [chord function can parse the string of notes](#chord-function-can-parse-the-string-of-notes)
  - [The toNote function can now parse strings of note names without a specified pitch number](#The-toNote-function-can-now-parse-strings-of-note-names-without-a-specified-pitch-number)
  - [How to build an empty chord](#How-to-build-an-empty-chord)
  - [Advanced syntax for setting length and volume of notes](#Advanced-syntax-for-setting-length-and-volume-of-notes)
  - [Advanced syntax for chord setting note length and note interval and note volume](#Advanced-syntax-for-chord-setting-note-length-and-note-interval-and-note-volume)
  - [The play function can be abbreviated when selecting an instrument](#The-play-function-can-be-abbreviated-when-selecting-an-instrument)
  - [Constructing a piece type can be done using an alternative syntax that is a bit more intuitive](#Constructing-a-piece-type-can-be-done-using-an-alternative-syntax-that-is-a-bit-more-intuitive)
  - [Get a list of all the notes of a scale according to the standard notation](#Get-a-list-of-all-the-notes-of-a-scale-according-to-the-standard-notation)
  - [Get the negative harmony of a piece of music about a key](#Get-the-negative-harmony-of-a-piece-of-music-about-a-key)
  - [Get the retrograde and inversion of a piece of music](#Get-the-retrograde-and-inversion-of-a-piece-of-music)


## chord function can parse the string of notes
For example, now we want a C major seventh chord with C5 as the root note, so we can write
```python
chord('C5, E5, G5, B5')
```
or
```python
chord('C, E, G, B', rootpitch=5)
```
The value of rootpitch defaults to 4, so if you want a C major seventh chord with C4 as the root note, you can just write
```python
chord('C, E, G, B')
```
The chord function takes a string with no pitch number at all, and normalizes the chord output according to the standardize function.
That is, it arranges the pitches of the notes in the string in the order of their names, and then forms the chord in the original position, for example
```python
chord('C, E, G, B, D')
```
will give you
```python
[C4, E4, G4, B4, D5] with interval [0, 0, 0, 0, 0]
```
The chord function can take either a string of sound names or a list of strings of sound names, for example
```python
chord(['C', 'E', 'G', 'B', 'D'])
```
will get
```python
[C4, E4, G4, B4, D5] with interval [0, 0, 0, 0, 0, 0]
```
Of course, it's most straightforward to receive a list of note types, like
```python
chord([N('C'), N('E'), N('G'), N('B'), N('D')])
```
Note, however, that if the chord function receives a list of note types or strings with a definite number of pitches  
then no chord normalization is performed, because the pitch numbers of all notes are determined at this point.  
If you want to receive a string without chord normalization in the chord function, you can specify the pitch of the notes manually, for example
```python
chord(['C4', 'E4', 'G4', 'B4', 'D4'])
```
or
```python
chord('C4, E4, G4, B4, D4')
```
In addition, the chord function can take strings or lists of strings that are a mixture of notes without a specified pitch number and notes with a specified pitch number.

## The toNote function can now parse strings of note names without a specified pitch number
Previously, the string received by the toNote function (or by the N function) for a note name had to specify a pitch number, for example
```python
N('C5')
```
Now, with my modification, you can enter a string that does not specify a pitch number, and then you can specify the pitch number using the pitch parameter.
The default value of pitch is 4, and you can choose to set it or not, for example
```python
N('B')
```
will get the note type B4, and
```python
N('B5')
```
and
```python
N('B', pitch=5)
```
will both get the note type B5.

## How to build an empty chord
If you want to build an empty chord with no notes, you can write
```python
chord([])
```
will give you
```python
[] with interval []
```
An empty chord can be used as an initial chord for adding new chords in a loop, or as a chord type when treated as a piece (you can add new melodies or chord notes to it), for example
```python
chord([]) | C('Am') | C('F') | C('G')
```

## Advanced syntax for setting length and volume of notes
When using the toNote function or the N function, it is possible to write the note length and volume in a string with a new syntax
For example, now we want a note type with note length of 1 and volume of 80 for C5, so we can write
```python
N('C5(1;80)')
```
If you only want to set the note length, then you can write
```python
N('C5(1)')
```
Note that the symbol separating the arguments inside the brackets must be `;`.
Then the brackets can be any of parentheses(), middle brackets[], or curly brackets{}, for example
```python
N('C5(1;80)')
```
can also be written as
```python
N('C5[1;80]')
```
or
```python
N('C5{1;80}')
```
All arguments inside the brackets can have spaces between them, except for the left bracket after the note name, which must be immediately after the note name.
Note length and volume can be integers, decimals or fractions. I also added a syntactic sugar here, if you want to input notes like 2nd, 4th, 8th, 16th, etc.
then you can write `.n` for nth note, which is the equivalent of 1/n note length. If it's a note length like 3/4, then you can just write 3/4, because the toNote function supports fractional representation.
For example, now we want a D5 quarter note with no volume setting (the default is 100), so we can write
```python
N('D5(.4)')
```
In addition, it is also supported that the string indicating the name of the note without specifying the pitch is followed by these setting parameters, and the specific number of pitches can be specified with pitch, which has a default value of 4, for example
```python
N('D(.4)', pitch=5)
```
will get the note type D5, with a note length of 1/4 bar (quarter note)

## Advanced syntax for chord setting note length and note interval and note volume
When using the chord function, when writing a string of note names or a list of string of note names, it is possible to write the note length, note interval and volume in the string with a new syntax.
For example, now we want to write a melody
```python
example = chord('G5, F5, E5, F5, E5, E5, D5, E5, D5, C5, B4, G4')
```
The list of note lengths for this melody is
```python
example_duration = [3/4, 1/8, 1/8, 3/4, 1/8, 1/8, 1/4, 1/4, 1/4, 1/2, 1/2, 1/2]
```
The list of note intervals for this melody is the same as the list of note lengths
```python
example_interval = example_duration.copy()
```
If the traditional approach is
```python
example % (example_duration, example_interval)
```
With the new syntax it can be written as
```python
example = chord('G5[3/4;3/4], F5[.8;.8], E5[.8;.8], F5[3/4;.3/4], E5[.8;.8], D5[.8;.8], E5[.4;.4], D5[.4;.4], C5[.2;.2], B4[.2;.2], G4[.2;.2]')
>>> example
[G5, F5, E5, F5, E5, D5, E5, D5, C5, B4, G4] with interval [0.75, 0.125, 0.125, 0.75, 0.125, 0.125, 0.25, 0.25, 0.5, 0.5, 0.5]
```
The format and syntactic sugar of the chord function to receive the sound name string of this new syntax is the same as that of the toNote function written before, which also uses `;` as the separator between arguments, and can also use any of the parentheses, brackets, or braces, and can also have spaces between arguments, and also has `.n` for the syntactic sugar of n notes, and the order of the arguments is [note length The order of the parameters is [note length; note interval; note volume], and the parameters are also variable, so you can set only the note length, or only the note length and note interval, or all three parameters. The biggest advantage of this new syntax is that if you need to change the note length of a note or the note interval between a note and the next note when writing a melody, you can change it directly after the note name, instead of going to the note length list and the note interval list to find the position of the note you want to change. chord function also supports this new syntax for the note name string The chord function also supports this new syntax for the list of note names.

In addition, the new syntax of the chord function has a unique syntactic sugar, that is, when the note length and note interval are the same, the note interval can be abbreviated as `. `, and you can follow this abbreviation with any addition, subtraction, multiplication or division operation, such as `. *2`, `. /2`, and the chord function will also do the calculation. When the note interval is abbreviated as `. `, it means that the note interval takes the same value as the note length. For example
```python
chord('G5[3/4;.] , F5[.8;.] , E5[.8;.]')
```
To insert rests, you can use syntax like `r[duration]` as notes in the string, the nth note syntactic sugar is also accepted, the unit of the duration of rests is bar, for example
```python
example = chord('G5[3/4;3/4], F5[.8;.8], E5[.8;.8], F5[3/4;1/4], r[.2], E5[.8;.8], D5[.8;.8], E5[.4;.4], D5[.4;.4], C5[.2;.2], B4[.2;.2], G4[.2;.2]')
>>> example
[G5, F5, E5, F5, E5, D5, E5, D5, C5, B4, G4] with interval [0.75, 0.125, 0.125, 0.75, 0.125, 0.125, 0.25, 0.25, 0.5, 0.5, 0.5]
```

## The play function can be abbreviated when selecting an instrument
When using the play function to specify an instrument to play, you can use instrument=instrument, and now add another, shorter argument, such as play a, a chord type, and you can write
```python
play(a, i=instrument)
```
is equivalent to
```python
play(a, instrument=instrument)
```
## Constructing a piece type can be done using an alternative syntax that is a bit more intuitive
For example, we now use the piece function to construct a musical type
```python
A1 = C('Cmaj7') % (1, 1/8)
B1 = chord('A2') % (1,)
C1 = chord('C,D,E,F,G') % (1/8, 1/8)
D1 = chord('C5')

new_piece = piece([A1, B1, C1, D1],
                  ['Acoustic Grand Piano', 'Electric Bass (finger)', 'Orchestral Harp', 'Synth Drum'],
                  150,
                  [0, 2, 2, 4],
                  ['piano', 'bass', 'harp', 'drum'])
```
Using the `build` function, it is possible to construct piece types with an alternative syntax, one that puts all the information for one track in a list as track 1, all the information for the next track in the next list as track 2 and so on, with the order of the parameters for each track's information being:  
`[chord type, instrument (optional), start time (in bars) (optional), track number (optional), track name (optional), pan (optional), volume (optional)]`  
The build function can receive a list of any number of tracks. The default value for the speed of the track (BPM) is 120. To specify the tempo of the piece, you must use the keyword argument `bpm`, other parameters of the piece type could also be specified using the keyword arguments, which can be written, for example, as
```python
new_piece = build([A1, 'Acoustic Grand Piano', 0, 1, 'piano'],
                  [B1, 'Electric Bass (finger)', 2, 2, 'bass'],
                  [C1, 'Orchestral Harp', 2, 3, 'harp'],
                  [D1, 'Synth Drum', 4, 4, 'drum'],
                  bpm=150)
```
In addition, the build function can also take the track types as arguments to build the piece type. The track types and the track information lists could be input mixedly.  
You can also pass in a list of track types or track information lists (could be mixed), which could also construct the piece type.
```python
# construct the piece type with multiple track types
new_piece = build(track(A1, instrument='Acoustic Grand Piano', start_time=0, channel=1, track_name='piano'),
                  track(B1, instrument='Electric Bass (finger)', start_time=2, channel=2, track_name='bass'),
                  track(C1, instrument='Orchestral Harp', start_time=2, channel=3, track_name='harp'),
                  track(D1, instrument='Synth Drum', start_time=4, channel=4, track_name='drum'),
                  bpm=150)

# construct the piece type with a list of track types
new_piece = build([track(A1, instrument='Acoustic Grand Piano', start_time=0, channel=1, track_name='piano'),
                  track(B1, instrument='Electric Bass (finger)', start_time=2, channel=2, track_name='bass'),
                  track(C1, instrument='Orchestral Harp', start_time=2, channel=3, track_name='harp'),
                  track(D1, instrument='Synth Drum', start_time=4, channel=4, track_name='drum')],
                  bpm=150)
```

## Get a list of all the notes of a scale according to the standard notation
When we represent a scale, most commonly the major and minor scales, we usually prefer to use the standard notation to represent each note of the scale, which is a seven-note scale in which  
C, D, E, F, G, A, B, all seven letters of the alphabet must appear once, and can be preceded by sharp signs, flat signs, double sharp signs, double flat signs, natural signs, etc., as long as they are equivalent to the corresponding notes in the scale.  
It doesn't matter if it's not a natural note like `A#`, `Eb`. For example, the notes of the Eb major scale is represented by the standard notation
```
Eb, F, G, Ab, Bb, C, D
```
The notes of the G# major scale are represented by the standard notation
```
G#, A#, B#, C#, D#, E#, Fx
```
In musicpy, if you just use the scale function or the S function to build a scale, then the names of the scales are all represented by default according to the standard 12-note notation in database.py.  
For example, if you type `S('D# major')` the first note is `D#`, and if you type `S('Eb major')` the first note is `Eb`, then all subsequent notes are sharp signed notes only.  
For example, the sound of `S('D# major')` is `scale notes: [D#4, F4, G4, G#4, A#4, C5, D5, D#5]`,  
`S('Gb major')` is `scale notes: [Gb4, G#4, A#4, B4, C#5, D#5, F5, F#5]`. This representation is intended to minimize the amount of arithmetic involved in processing note types, and to try to keep  
note names have one and only one, making the arithmetic logic more concise. However, if you want to get the scale's notes according to the standard notation of note names, you can use the built-in function standard for the scale type, for example
```python
S('Gb major').standard()
>>> ['Gb', 'Ab', 'Bb', 'Cb', 'Db', 'Eb', 'F']
S('D# major').standard()
>>> ['D#', 'E#', 'Fx', 'G#', 'A#', 'B#', 'Cx']
S('Eb major').standard()
>>> ['Eb', 'F', 'G', 'Ab', 'Bb', 'C', 'D']
S('C# minor').standard()
>>> ['C#', 'D#', 'E', 'F#', 'G#', 'A', 'B']
S('Ab minor').standard()
>>> ['Ab', 'Bb', 'Cb', 'Db', 'Eb', 'Fb', 'Gb']
S('C minor').standard()
>>> ['C', 'D', 'Eb', 'F', 'G', 'Ab', 'Bb']
```
There is also the relative_note function, which takes two arguments, both of which are strings that represent the sound name, and can return the name of the subsequent sound using the standard sound name notation for the preceding sound name. For example
```python
relative_note('C', 'D')
>>> Dbb
relative_note('A', 'A#')
>>> A♮
relative_note('F', 'E')
>>> E#
relative_note('B', 'C')
>>> Cb
relative_note('G', 'F')
>>> Fx
```

## Get the negative harmony of a piece of music about a key
The `negative_harmony` function converts a chord type to a negative harmony in the specified key, for example, if you want to convert the chord type a to a negative harmony in C major, the syntax is
```python
negtaive_harmony(S('C major'), a)
```
Gets the new chord type a after converting it to the negative harmony of the C major scale.
The 1st parameter is the scale type, the 2nd parameter is the chord type you want to convert, the 3rd parameter is whether to rearrange the chords from lowest to highest after the conversion (for example, if you just convert a chord, it is important to rearrange the pitch), the default value is False, and the 4th parameter is whether to return the mapping dictionary for the negative harmony of the specified key after the conversion, if it is True, the mapping dictionary will be returned directly and no chord type will be converted, the default value is False.  
In addition, the second parameter can be left out, and the default value is None. If the second parameter is left out and the fourth parameter is False, the scale type of the negative harmony of the specified key is returned, i.e. the mirror scale.  
Another way to write it is
```python
a.negative_harmony(S('C major'))
```
The abbreviated way is
```python
a @ S('C major')
# If you have other arguments, you can use a tuple
a @ (S('C major'), True)
```

## Get the retrograde and inversion of a piece of music
There are two very important concepts in the twelve-tone technique, retrograde and inversion, the specific definition I do not describe here, you can go online to check, here mainly about how to write.  
```python
# The retrograde of the chord type a
a.retrograde()
# The inverse of chord type a
a.pitch_inversion()
# Combine the two
a.retrograde().pitch_inversion()
a.pitch_inversion().retrograde()
```
## Next chapter [Basic syntax of musicpy Part 5](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-5)

