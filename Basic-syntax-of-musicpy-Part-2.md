## Contents
- [Basic syntax of chord types](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-1#Basic-syntax-of-chord-types)
  - [Get the names of all notes of a chord](#Get-the-names-of-all-notes-of-a-chord)
  - [Merge and join two chords or two musical fragments (voices merge, voices splice)](#Merge-and-join-two-chords-or-two-musical-fragments-voices-merge-voices-splice)
  - [Making changes to the notes within a chord](#Making-changes-to-the-notes-within-a-chord)
  - [Deleting some notes of a chord, or inserting a new note in a certain position](#Deleting-some-notes-of-a-chord-or-inserting-a-new-note-in-a-certain-position)
  - [Adding a lowest note to a chord (adding a bass note)](#Adding-a-lowest-note-to-a-chord-adding-a-bass-note)
  - [Find what note is the first note in a chord](#Find-what-note-is-the-first-note-in-a-chord)
  - [Adding a rest to the end of a chord](#Adding-a-rest-to-the-end-of-a-chord)
  - [Chord name parsing structure](#Chord-name-parsing-structure)
  - [More advanced manipulation of a chord (alterations, omissions, polychords)](#More-advanced-manipulation-of-a-chord-alterations-omissions-polychords)
  - [Invert a note of a chord to the highest note](#Invert-a-note-of-a-chord-to-the-highest-note)
  - [Invert a note of a chord to the lowest note](#Invert-a-note-of-a-chord-to-the-lowest-note)
  - [Transpose all the notes of a chord to within one octave](#Transpose-all-the-notes-of-a-chord-to-within-one-octave)
  - [Normalizing a chord](#Normalizing-a-chord)
  - [Sorting a chord by pitch number](#Sorting-a-chord-by-pitch-number)
  - [Get the negative harmony of a chord according to the set scale](#Get-the-negative-harmony-of-a-chord-according-to-the-set-scale)
- [Basic syntax of the scale types](#Basic-syntax-of-the-scale-types)
  - [Construct scales according to interval relationships or key names](#Construct-scales-according-to-interval-relationships-or-key-names)
  - [A concrete example of modulation](#A-concrete-example-of-modulation)
  - [An introduction to some important built-in methods of the scale class](#An-introduction-to-some-important-built-in-methods-of-the-scale-class)
  - [Selecting the chords according to the number of steps in the scale](#Selecting-the-chords-according-to-the-number-of-steps-in-the-scale)
  - [modulation according to the circle of fifths](#modulation-according-to-the-circle-of-fifths)
  - [Selecting chords of a scale according to the harmony function](#Selecting-chords-of-a-scale-according-to-the-harmony-function)
  - [Get the relative and parallel keys of a mode](#Get-the-relative-and-parallel-keys-of-a-mode)
  - [The up/down transposition of a scale (overall up/down or up/down of individual notes)](#The-updown-transposition-of-a-scale-overall-updown-or-updown-of-individual-notes)
  - [Parsing of a scale (mode) name](#Parsing-of-a-scale-mode-name)
  - [Extract chord progressions by chord scale](#Extract-chord-progressions-by-chord-scale)

## Get the names of all notes of a chord

First, if you just get a list of the notes of chord A, then you just need
```python
A.notes
```
to get a list of the notes of chord A. For example, if A is an A minor seventh chord, then you get
```python
[A5, C6, E6, G6]
```
If you want to get a list of all the note names of the chord A, then you can use one of the built-in functions names of the chord, for example
```python
chd('A','m7').names()
```
and you get
```python
['A', 'C', 'E', 'G']
```

## Merge and join two chords or two musical fragments (voices merge, voices splice)
The built-in function add of the chord type can merge two chords (or two music fragments).
For example, there are two pieces of music (the chord type itself can also be a piece of music) A and B.

The parameter mode can be used to select the mode of merging.

When mode == 'head', the

```python
A.add(B, mode='head')
```

You can get the new music clip after merging the two music clips A and B. The beginning of B is aligned to the beginning of A, that is, the music clip where both A and B are playing from the beginning at the same time.

The mechanism of the merge is to recalculate the interval of the merged notes, and then to reorder the notes of A and B according to the calculated interval.
The add function also has a parameter, start, which can be used to set where B should be merged from A, i.e. where the beginning of B should be aligned to A.
The unit is bars, in other words, how many bars after the beginning of A does B start to play. For example.

```python
A.add(B, mode='head', start=8)
```

You can get the merged piece of music that B plays from bar 8 of A.

Advanced writing.
```python
A & B
A & (B, start)
```

When mode == 'tail', the

```python
A.add(B, mode='tail')
```

You can get the new music clip after the music clip B is appended to the music clip A. Note, however, that this mode appends the note list of B directly to the note list of A after
If the last few notes of music clip A have 0 intervals, then the beginning notes of music clip B may overlap with the last few notes of A. If you are sure that the last few notes of A are not 0 intervals, then this mode can be used safely.
Equivalent to
```python
A + B
```

When mode == 'after', the

```python
A.add(B, mode='after')
```

You can get the new music clip after the music clip B is appended to the music clip A. The difference with the tail mode is that this mode will specifically calculate whether more notes need to be spaced between A and B
This mode differs from the tail mode in that it specifically calculates whether more notes need to be spaced between A and B to avoid the situation where the end of A and the beginning of B overlap in some cases in the tail mode. So it is best to use this mode when you are not sure if the last few notes of A are zero.

Advanced writing.
```python
A // B
```
or
```python
A | B
```

## Making changes to the notes within a chord

I've already talked about how to access the notes within a chord by index value, e.g. A[1] will give you the first note of chord A.
If you want to modify the notes within a chord, for example, if chord A is a C major seventh chord

(in the original form, C, E, G, B) We want to change the second note (third) of chord A to F, that is, turn chord A into a maj7sus4 chord, we can write it like this
```python
A[2] = 'F5'
```
Then we print the chord A, again
```python
[C5, F5, G5, B5] with interval [0, 0, 0, 0]
```
You will see that the second note of chord A has changed from E5 to F5.
Note that the changed note can be either a note type (note('A', 5) as obtained by the note initialization function) or a string representing the note.
But it must have an octave, not just the note name, like 'F' can't be used here, it must have an octave, like 'F5'.

## Deleting some notes of a chord, or inserting a new note in a certain position
You can refer to the logic of python's list, using
```python
del A[n]
```
You can delete the nth note of a chord A, using
```python
A.pop()
```
You can remove the last note of a chord A and return the last note of the chord A, using
```python
A.insert(i, b)
```
The note b can be inserted at the i-th position of the chord A
```python
A.append(b)
```
You can add the note b to the chord A
In addition, the extend, remove functions use the same logic as the built-in methods of the same name in the list.
When you want to remove a note from chord A, you can use the '-' sign to do so, for example
```python
A - 'B5'
```
If the chord A has the note B5, a new chord with the note B5 removed is returned, if not, the unmodified chord A is returned.
## Adding a lowest note to a chord (adding a bass note)
For example, if chord A is a G major chord (G major triad) with the notes G5, B5, D6, and we want to add a C note as the lowest note to the chord A.
Then we can write (the parameter could be a string or a note instance)
```python
A.on('C5')
```
The result is a new chord with C5 as the lowest note.
This is expressed as
```python
[C5, G5, B5, D6] with interval [0, 0, 0, 0]
```

Advanced writing.
```python
A % 'C5'
```

## Find what note is the first note in a chord

For example, if the chord A is an Fmaj9 chord with the root note F5, in the original position, and you want to find what note 'E6' is in, then you can write
```python
A.index('E6')
```
The result is 4, which means that the note E is on the 4th note of the Fmaj9 chord.
If the note is not in the chord, -1 is returned,
You can also omit the number of octaves and just write the name of the note to find it, returning the position of the first note with the same name, e.g.

```python
A.index('G')
```
The result is 5, which means that the note G is on the fifth note of the Fmaj9 chord.

## Adding a rest to the end of a chord
If you want to add an n-bar rest to the chord A, then you can use the built-in function rest of the chord class
```python
A.rest(n)
```
which adds a rest of n bars to chord A. The result is a new chord with chord A plus a rest of n bars.

Advanced writing.
```python
A // n
```
or
```python
A | n
```
Regarding the current definition of rest in musicpy, rest itself is a data structure that can be constructed with `rest(duration)` and can be added to chord types, but it is only reflected in the note interval and does not exist in the note list of the chord type itself; rests are only meaningful when constructing chord types.

## Chord name parsing structure

The trans function can be used to parse the full chord name and return the corresponding chord. It supports root position chord representation, inverted chord representation, polychord representation, etc.
The first parameter of the trans function is the chord name, the second parameter is the pitch of the root note of the chord (the default value is 4), and the third parameter is the duration.
The third parameter is duration (the length of the note, default is 0.25), and the fourth parameter is interval (the interval of the note, default is None, the returned chord interval is 0).
For example

```python
trans('Dmaj7')
```
You can get the Dmaj7 chord
```python
[D5, F#5, A5, C#6] with interval [0, 0, 0, 0]
```

```python
trans('F/C')
```
You can get the second inversion of the F major triad
```python
[C5, F5, A5] with interval [0, 0, 0]
```

The inversion parsing can also take numbers, for example
```python
trans('C/1')
```
You can get the first inversion of the C major triad E, G, C

```python
trans('C/-1')
```
You can get the C major triad by putting the 1st note to the highest note of the chords E, G, C

```python
trans('C/1!')
```
You can get the inversion E, C, G for a C major triad that puts the second note to the lowest note (as opposed to the traditional inversion)

```python
trans('C')
```
You can get a C major triad
```python
[C5, E5, G5] with interval [0, 0, 0]
```

```python
trans('Am/Gm')
```
You can get a polychord with the A minor triad over the G minor triad
```python
[G5, A#5, D6, A6, C7, E7] with interval [0, 0, 0, 0, 0, 0, 0]
```

```python
trans('G/C', 6, 1, 1)
```
You can get a G major triad plus a C chord on the lowest note
```python
[C6, G6, B6, D7] with interval [1, 1, 1, 1]
```
A shortened way of writing the trans function.
```python
C(chord name, other arguments)
```
C is the initial capitalization of chord

## More advanced manipulation of a chord (alterations, omissions, polychords)
For example, if chord A is a C7 chord, then to get a C7#9 chord, you can write it like this

```python
A('#9')
```
The result is
```python
[C5, E5, G5, A#5, D#6] with interval [0, 0, 0, 0, 0]
```

The C7b9 chord is
```python
A('b9')
```

For example, if B is a Cmaj9 chord, then if you want to omit the third, you can write it like this
```python
B('omit3')
```
or
```python
B('no3')
```

Multiple altered and omitted notes can be separated by English commas, for example
```python
A('#5, b9, omit3')
```
If chord A is a C7 chord, then what you get is a C7#5b9 chord omitting a third.

To build a polychord, you only need to join two chords with '/', except in the case of two chords stacked on top of each other
There is also a polychord formed by adding a lowest note underneath a chord, in both cases a '/' is sufficient.
For example

```python
C('Amaj7') / 'D'
```
The result is
```python
[D5, A5, C#6, E6, G#6] with interval [0, 0, 0, 0, 0]
```
That is, the Amaj7 chord with D as the lowest note underneath.
The case of a polychord of two chords, e.g.

```python
C('A') / C('G')
```
yields
```python
[G5, B5, D6, A5, C#6, E6] with interval [0, 0, 0, 0, 0, 0, 0]
```
This is a polychord of G major triad superimposed under A major triad.

In the chord name parsing structure, it is possible to enter and parse the advanced operations of the chord directly by simply separating them with commas, for example, the C major 7th chord omitting the 5th
```python
C('Cmaj7,no5')
```
The result is
```python
[C4, E4, B4] with interval [0, 0, 0]
```

## Invert a note of a chord to the highest note
For example, if chord A is a C major triad in the original positions C, E, G, and you want to invert E to the highest note, then you can write
```python
A.inversion_highest(2)
```
That is, put the second note of the chord A to the highest note, and the resulting chord will have the notes C, G, E

Advanced writing.
```python
A / -2
```
or
```python
A ^ 2
```
(A / -n means invert the nth note of chord A to the highest note)

## Invert a note of a chord to the lowest note
For example, if chord A is a C major triad in the original position C, E, G, and you want to invert E to the lowest note, then you can write
```python
A.inv(2)
```
or
```python
A.inv('E')
```
That is, putting the second note of the chord A to the lowest note gives a chord with the notes E, C, G.
Note that this is different from the normal first inversion of a C major triad (E, G, C).

Generally speaking, a chord is inversioned in the classical sense by raising the lowest note (the root note in the first inversion) by an octave.

However, a more generalized inversion requires only that the lowest note is the one inversioned.

Advanced writing.
```python
A @ 2
```

```python
A @ 'E'
```

## Transpose all the notes of a chord to within one octave
For example, if chord A has 5 notes, and the highest ones are distributed in octaves higher than the lower ones, then
```python
A.inoctave()
```
will return a chord type that puts all the notes of chord A into the same octave, with the number of octaves being the number of octaves of the first note of chord A.

## Normalizing a chord
To normalize a chord A, you can use the standardize function
```python
A.standardize()
```
The new chord is obtained after standardizing chord A.

The definition of standardization here is

    1. If there are repeated note names within the chord (even in different octaves),
       then only the lowest pitch (smallest number of octaves) is kept.
    2. Limit all notes to within two octaves, i.e. to the 15th of the lowest note,
       and if there are any notes that are more than two octaves higher than the lowest note,
       then subtract these notes by an octave down until all the notes are within two octaves from the lowest note.
    3. Standardize all the note names into a format with no sharp and flat signs or only # signs,
       and if there are b signs, convert them to equal pitch names with # signs in the 12 equal temperament.
After standardization, the pitch of the lowest note of the chord is the same as before standardization. The chord returned is the new chord after the chord A has been normalized.

## Sorting a chord by pitch number
If the notes in a chord are not sorted by pitch, for example, if the notes of chord A are E5, C5, G5, then you can write
```python
A.sortchord()
```
The return is a new chord with the notes of chord A sorted from lowest to highest in pitch.

## Get the negative harmony of a chord according to the set scale

For example, if chord A is a C major 7th chord and you want to get the negative harmony of chord A with respect to the C major scale, then you can write.

```python
negative_harmony(scale('C', 'major'), A)
```

What you get is a new chord composed of the notes of chord A about the negative harmony of the C major scale after the transformation.

Other parameters of the negative_harmony function.

get_map_dict, when True, returns a dictionary of the notes of the first parameter scale mapped to the negative harmony.

When False, if no chord type is passed in, then the negative harmonic scale type is returned for the passed in scale type, e.g.

```python
negative_harmony(scale('C', 'major'))
```

gets

```python
scale name: C5 minor scale
scale intervals: [2, 1, 2, 2, 1, 2, 2]
scale notes: [C5, D5, D#5, F5, G5, G#5, A#5, C6]
```

There is also a parameter sort, which, when True, will sort the notes by pitch from lowest to highest after converting the chord a to a negative harmonic version. The default value is True.

# Basic syntax of the scale types

## Construct scales according to interval relationships or key names

scale class (scale class), this class can represent a specific scale.

Using this class, you can quickly build a scale according to the interval of the notes, for example, the arrangement of notes in a major key is all-all-half-all-all-half (all for whole notes, half for semitones).

So if you want to build a C major scale, you can write

```python
scale('C5', interval = [2,2,1,2,2,2,2,1])
```

This gives us the C major scale with C5 as the root note.

Of course, for most of the well-known scales, you only need to enter the name of the scale. For example

```python
scale('C5', 'major')
```

and you get the C major scale with C5 as the root note.

```python
scale('C5', 'minor')
```

Get the C minor scale with C5 as the root note.

The scaleTypes inside database.py are all the scales that musicpy comes with, and users can also customize the scales themselves.

## A concrete example of modulation

For example, if you have a music clip p in A major, and you want to convert it to A minor, you can write:

```python
p.modulation(scale('A', 'major'), scale('A', 'minor'))
```

This will shift the music clip p from A major to A minor.

## An introduction to some important built-in methods of the scale class

## Selecting the chords according to the number of steps in the scale

For example, if the 4th triad of C major is F and the 6th triad is Am, you can use the pickchord_by_degree function, where the parameter degree-1 is the number of chord steps and num is the number of chord steps. 

num is the number of notes to pick, and step is the number of notes in the scale to span each time. By default, the

```python
scale('C', 'major').pickchord_by_degree(5)
```

will get a G major triad.

The function pickchord_by_degree, which picks the corresponding chord according to the step of the scale, can be abbreviated as a scale type followed by parentheses with arguments inside.

Advanced writing.
```python
S('C major')(5)
```
pickchord_by_degree has many other parameters that can be used to extract natural triads, natural seventh chords, natural ninth chords, etc. You can also set whether to stack in thirds or other degrees each time, as well as set the note length and note spacing of the returned chord type, etc.

The parameters of pickchord_by_degree are, in order
```python
degree1: the degree of the chord to pick, as a positive integer
duration: the length of the returned note of the chord type, default is 1/4
interval: the interval of the chord type, default is 0
num: the number of notes of the extracted chord, the default value is 3, i.e. the natural triad is extracted, if it is 4, the natural 7th chord is extracted, and so on.
step: the number of steps of the extracted chord to find the next chord note in the scale, the default value is 2, i.e. stacking by thirds.
```
Since the pickchord_by_degree function can be abbreviated to a pair of parentheses, you can add a pair of parentheses directly after a scale type, and then write the parameters of the pickchord_by_degree function inside, which is more concise, for example
```python
# Build a C major scale called c_major_scale
c_major_scale = S('C major')
# Extract the 3rd degree natural 7th chord of the C major scale
a = c_major_scale(3, num=4)
>> print(a)
# Show the chord. The natural 7th chord of the 3rd degree of the C major scale is the Em7 chord
[E4, G4, B4, D5] with interval [0, 0, 0, 0]
```

## Modulation according to the circle of fifths

The `fifth` function transposes the current mode by a circle of fifths, where the parameter `step` is the number of steps along the circle of fifths, if step is greater than 0 then it will be clockwise, if step is less than 0 then it will be counterclockwise. `fourth` function is the same, but with a circle of fourths instead.

## Selecting chords of a scale according to the harmony function

The scale class has a built-in set of more complete tonal chord picking functions. For example, if you have a mode A, then the major chord of mode A is

```python
A.tonic_chord()
```

The subordinate chord is

```python
A.subdom_chord()
```

The subordinate chord is 

```python
A.dom_chord()
```

and so on. To get the secondary dominant chord of a degree within a mode you can use

```python
A.secondary_dom(degree)
```

where degree is the number of steps.

## Get the relative and parallel keys of a mode

The relative_key function gets a relative key, such as a relative minor key for a major key or a relative major key for a minor key.

The parallel_key function gets the same major key as the dominant major key.

## The up/down transposition of a scale (overall up/down or up/down of individual notes)

The up and down functions for note types, chord types and their advanced syntax are also available for scales.

## Parsing of a scale (mode) name

The toScale function allows you to parse a scale (mode) by entering its name directly, returning the type of scale corresponding to the entered scale (mode) name, the octave of the dominant (also the octave of the scale)

is determined by the second parameter pitch, the default value is 4. For example

```python
toScale('C major')
```

You can get the major scale with C5 as the major note.

```python
toScale('G lydian', 6)
```

You can get the lydian scale with G6 as the dominant.

The abbreviation is

```python
S('C major')
```

S is the initial capitalization of the scale

## Extract chord progressions by chord scale

Using the built-in pattern function of the scale type, you can extract the chord progression of a mode by entering a string or integer representing the chord scale, for example

```python
S('C major').pattern(6451)
```

You can get a list of chords in the 6,4,5,1 progression of the C major scale.

It is also possible to write

```python
S('C major').pattern('6451')
```

Other parameters of the pattern function (in order of precedence).

duration is the length of each note of the chord in the chord progression, the default value is 0.25, which means that the notes are 1 bar long.

interval is the interval between the notes of each chord in the chord progression, the default value is 0, i.e. the notes of each chord are played together.

num is the number of notes extracted for each chord in the mode by step, e.g. num = 3 is a triad, num = 4 is a 7th chord, etc.

The default value of step is 2, which means that 2 notes of the scale are skipped each time (count one note by yourself), for example, the natural triad C E G of the C major scale at step 1.

Each time it skips two notes in the scale, C, two notes to E, then two notes to G. (Here, skipping a few notes means taking a few steps forward, each step is to the next note in the scale)

Advanced writing method.

```python
S('C major') % 6451
S('C major') % (6451, 1/2, 0)
```

## Next chapter [Basic syntax of musicpy Part 3](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-3)

