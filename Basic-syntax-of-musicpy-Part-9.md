## Contents
- [Make arpeggios quickly](#Make-arpeggios-quickly)
- [Reset the overall octave of chord type](#Reset-the-overall-octave-of-chord-type)
- [Construct chord types with other midi messages](#Construct-chord-types-with-other-midi-messages)
- [Clear midi messages of program changes](#Clear-midi-messages-of-program-changes)
- [Clear other midi messages](#Clear-other-midi-messages)
- [Quickly change the instruments of tracks of the piece type](#Quickly-change-the-instruments-of-tracks-of-the-piece-type)
- [Write chord types by polyphony](#Write-chord-types-by-polyphony)
- [Concatenate chord types in a list](#Concatenate-chord-types-in-a-list)
- [Distribute multiple notes evenly in proportion to their length to the specified bar length](#Distribute-multiple-notes-evenly-in-proportion-to-their-length-to-the-specified-bar-length)
- [Usage of dotted notes](#Usage-of-dotted-notes)
- [Scale type extracts chords according to scale degrees expressed using Roman numerals](#Scale-type-extracts-chords-according-to-scale-degrees-expressed-using-Roman-numerals)
- [Generate chord progressions from scale types](#Generate-chord-progressions-from-scale-types)
- [Use translate function to write chord types according to drum syntax](#Use-translate-function-to-write-chord-types-according-to-drum-syntax)
- [Stop all currently playing sounds](#Stop-all-currently-playing-sounds)
- [Move the position of tracks of the piece type by bar length](#Move-the-position-of-tracks-of-the-piece-type-by-bar-length)
- [Reset the overall pitch of chord types](#Reset-the-overall-pitch-of-chord-types)
- [Filtering a type of MIDI message in chord type and piece type](#filtering-a-type-of-midi-message-in-chord-type-and-piece-type)

## Make arpeggios quickly
New in August 2021 is the function `arpeggio` to quickly create chord arpeggios. You can specify the chord type, the octave range of the chord arpeggio, the note length and the note interval, and you can choose to play either the top line arpeggio or the bottom line arpeggio, or both. You can also use `arp` as shorthand.
```python
arpeggio(chord_type,
          start=3,
          stop=7,
          durations=1 / 4,
          intervals=1 / 32,
          first_half=True,
          second_half=False)

# chord_type: String indicating the chord type, either using the syntax supported by the C function, or the chord type

# start: the number of octaves the chord arpeggio starts in

# stop: the number of octaves the chord arpeggio ends in

# durations: note length of the chord arpeggio

# intervals: note intervals of the chord arpeggio

# first_half: the chord arpeggio that generates the top line

# second_half: generates the lower chord arpeggio

Cmaj7_arpeggio = arpeggio('Cmaj7')

>>> Cmaj7_arpeggio
[C3, E3, G3, B3, C4, E4, G4, B4, C5, E5, G5, B5, C6, E6, G6, B6] with interval [0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125]

Cmaj7_arpeggio = arp('Cmaj7', 3, 6)

>>> Cmaj7_arpeggio
[C3, E3, G3, B3, C4, E4, G4, B4, C5, E5, G5, B5] with interval [0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125]
```

## Reset the overall octave of chord type
You can use the `reset_octave` function to set the overall octave of a chord type to the octave of the 1st note of the chord type and move the chord type to the octave you set, returning a new chord type. This method is useful in cases where you don't know the overall octave of the original chord.
```python
a = C('Cmaj7', 5)

>>> a
[C5, E5, G5, B5] with interval [0, 0, 0, 0]

b = a.reset_octave(3)

>>> b
[C3, E3, G3, B3] with interval [0, 0, 0, 0]
```

## Construct chord types with other midi messages
Generally, you can pass in the `other_messages` attribute to add other midi messages when building a chord type, but if you want to add other midi messages after the chord type is built, you can either set the `other_messages` attribute of the chord type directly, or you can use the chord type's `with_other _messages` function to get a new chord type with additional midi messages. Note that `other_messages` is a list of other midi messages.
```python
a = C('Cmaj7')

b = a.with_other_messages([controller_event(controller_number=1, parameter=50)])

>>> b.other_messages

[<musicpy.structures.controller_event object at 0x000001AA05730188>]
```

## Clear midi messages of program changes
When you read a midi file, often other midi messages is read into `other_messages` as attributes of the musicpy data structure it was converted to. If there is `program_change` messages in it, it will be written to the midi file the same way when it is written again, forcing the instrument of the track to change, which will be done before This can cause problems when you reset the instruments written to the midi file. You can set the value of `nomsg` to `True` in the `write` function that writes to the midi file, so that no other midi messages will be written, but sometimes you want to keep the midi messages of other instruments that are not changed, so what can you do? To solve this problem, you can use the `clear_program_change` function to clear the `program_change` messages of a chord type or a piece type individually, so that when you write the midi file again, each track of the midi file will be played according to the instrument you set.
```python
a = read('test.mid') # Read a midi file and convert it to an instrument type

a.clear_program_change() # Clear the program_change messages for the piece type

# The clear_program_change function for a track type has one parameter apply_tracks, if True,
# Clears the program_change messages for the track type itself as well as the program_change messages for each track,
# If False, only the program_change messages of the track type itself will be cleared, the default value is True

a.clear_program_change(apply_tracks=False)

b = a.tracks[0] # extracts the first track of track type a, which is a chord type
b.clear_program_change() # clear program_change messages for chord types
```

## Clear other midi messages
You can use the `clear_other_messages` function to clear all other midi messages for a chord type or a track type, or to filter the clearing by midi message type.  
If you just want to clear all other midi messages for a chord type or a piece type, you can just clear the list of their `other_messages` attributes, or reassign them to an empty list.
```python
# Both of these methods can completely empty other midi messages for a chord type or a piece type
a.other_messages.clear()
a.other_messages = []

a.clear_other_messages() # Clear all other midi messages
a.clear_other_messages(program_change) # clear other midi messages of type program_change

# When a is a piece type, similar to the clear_program_change function, there is an apply_tracks argument
# The usage is similar, and the default value is True
```

## Quickly change the instruments of tracks of the piece type
You can use the `change_instruments` function of a track type to quickly change the instruments of each track of the track type as a whole or the instruments of a single track without having to modify the `instruments_list` and `instruments_numbers` properties to make changes to the instruments of the track. You can pass in the instrument name or the midi number of the instrument, and you can do the replacement of instruments for all tracks as a whole, or specify the replacement of instruments for a particular track. Note: If you want to change the instrument of a track by modifying the attributes, you have to change the midi numbers in `instruments_numbers`, because they are the real valid messages when writing to the midi file, and changes to `instruments_list` only affect the instrument names when the track type is displayed.
```python
change_instruments(instruments_list, ind=None)

# instruments_list: list of instruments (instrument substitution for all tracks) or individual instruments, either by instrument name or midi number.
# General MIDI instrument name and midi number correspondence can be seen by printing the variable 'instruments' or 'reverse_instruments'

# ind: If None, then the whole instrument of the track of the type of music is replaced, and the instrument_list must be a list or a tuple.
# If it is an integer, then the instrument of the track with the corresponding index is replaced, the index starts from 0

piece1 = P([C('C'), C('D')], [1, 49])
>>> piece1
[piece] 
BPM: 120
track 1 | instrument: Acoustic Grand Piano | start time: 0 | [C4, E4, G4] with interval [0, 0, 0]
track 2 | instrument: String Ensemble 1 | start time: 0 | [D4, F#4, A4] with interval [0, 0, 0]

piece1.change_instruments([2, 47]) # Change the instrument of the overall track
>>> piece1
[piece] 
BPM: 120
track 1 | instrument: Bright Acoustic Piano | start time: 0 | [C4, E4, G4] with interval [0, 0, 0]
track 2 | instrument: Orchestral Harp | start time: 0 | [D4, F#4, A4] with interval [0, 0, 0]

# Or you can write
piece1.change_instruments(['Bright Acoustic Piano', 'Orchestral Harp'])

piece1.change_instruments(5, 0) # Change the instrument on track 1 to the midi number 5
>>> piece1
[piece] 
BPM: 120
track 1 | instrument: Electric Piano 1 | start time: 0 | [C4, E4, G4] with interval [0, 0, 0]
track 2 | instrument: Orchestral Harp | start time: 0 | [D4, F#4, A4] with interval [0, 0, 0]

# Or you can write
piece1.change_instruments('Electric Piano 1', 0)
```

## Write chord types by polyphony
You can use the `multi_voice` function to combine multiple chord types as multiple voices, returning the new chord type after the multiple voices are combined. This method is useful when writing polyphonic melodies and harmonies for the same instrument, such as when writing A cappella and complex drums.
```python
multi_voice(*current_chord, method=chord, start_times=None)

# *current_chord: you can pass in any number of chord types as voices

# method: If you pass in a string that represents a chord, you can choose the syntax of the chord parsing here, you can choose chord, translate and drum

# start_times: a list of the start times of the chord types after the first chord type.
# If you want to set the start times of the other voices after the first chord type relative to the first chord type, you can set this parameter in bars

a = multi_voice(chord('C2') % (1, 1) % 2,
                C('G') % (1/8, 1/8) % 4)

>>> a
[C2, G4, B4, D5, G4, B4, D5, G4, B4, C2, D5, G4, B4, D5] with interval [0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0, 0.125, 0.125, 0.125, 0.125, 0.125]
```

## Concatenate chord types in a list
You can use the `concat` function to merge all the chord types in a list by specifying a merge method, resulting in a new merged chord type, which can be specified as `tail`, `head`, `after`, with `+`, `&`, `|` respectively.
```python
concat(chordlist, mode='+', extra=None, start=None)

# chordlist: list of chord types to merge

# mode: mode of concatenation, can receive values '+', '&', '|', corresponding to 'tail', 'head', 'after' respectively, default value is '+'

# extra: extra interval to be added when merging two adjacent chord types, in bars

# start: The start value of the concatenation, if it is None, then use the first element of the list as the start value

chord_list = [C('C'), C('D'), C('E')]
>>> chord_list
[[C4, E4, G4] with interval [0, 0, 0], [D4, F#4, A4] with interval [0, 0, 0], [E4, G#4, B4] with interval [0, 0, 0]]

combined_chord = concat(chord_list, '|')

>>> combined_chord
[C4, E4, G4, D4, F#4, A4, E4, G#4, B4] with interval [0, 0, 0.25, 0, 0, 0, 0.25, 0, 0, 0, 0]
```

## Distribute multiple notes evenly in proportion to their length to the specified bar length
You can use the `distribute` function to distribute multiple notes evenly over a specified bar length in proportion to their length. This is useful when writing special rhythmic patterns and polyrhythms.
```python
distribute(current_chord,
           length=1 / 4,
           start=0,
           stop=None,
           method=translate,
           mode=0)

# current_chord: string or list of notes representing the chord

# length: total length of the chord to be assigned, in bars

# start: index of the note in the chord to start assigning, starting from 0, default starts from the 1st note

# stop: index of the end note of the chord to be assigned, starting from 0 and ending with the last note if it is None, default is None

# method: The method used to parse the chord when the string is passed in, the default value is translate, you can choose chord, translate

# mode: when 0, the notes are equally distributed in proportion to their respective lengths and intervals to the specified bar length.
# with 1, the note interval takes the same value as the note length.

# Distribute the 5 notes of the Cmaj9 chord evenly over 1/2 bar length, with the same note length and interval for the 5 notes before distribution
a = distribute(C('Cmaj9') % (1/8, 1/8), 1/2)

>>> a
[C4, E4, G4, B4, D5] with interval [0.1, 0.1, 0.1, 0.1, 0.1]

>>> a.get_duration()
[0.1, 0.1, 0.1, 0.1, 0.1, 0.1]

# Distribute the note lengths of 2 notes in 2 cents, 2 notes in 4 cents respectively (repeated 2 times) evenly over 1/2 bar length
b = distribute('C[.2;.] , D[.4;.] , {2}', 1/2)

>>> b
[C4, D4, C4, D4] with interval [0.1666666666666666666666666, 0.083333333333333333333, 0.166666666666666666666666666, 0.08333333333333333]

>>> b.get_duration()
[0.16666666666666666666666, 0.08333333333333333, 0.16666666666666666666666, 0.0833333333333333333]
````

## Usage of dotted notes
There are several ways you can use dotted notes. First, note types can use the `dotted` function to change the length of a note to the length of a dotted note, allowing you to customize the number of dots attached. Chord types can also use the `dotted` function to change a note, some notes or all notes in a chord type to dotted notes, and you can also customize the number of dots.

In addition, when using the advanced syntax and translate functions to construct chord types and drum types, you can also use dotted notes, with the syntax of adding `. `, you can add as many dots as you want, and the length and spacing of the notes will be calculated based on the number of dots you add.
```python
a = N('C5')

>>> a.duration
0.25

b = a.dotted() # Get the dotted notes of note type a (single dotted)

>>> b.duration
0.375

c = a.dotted(2) # Get the dotted notes of note type a (double dotted)

>>> c.duration
0.4375

# The dotted function for the chord type
dotted(ind=-1, num=1, duration=True, interval=False)

# ind: index of the note that becomes dotted, can be an integer index, starting from 0
# or 'all', which means all notes become dotted, or a list of indices, starting from 0, default is -1

# num: the number of dots, the default is 1

# duration: whether to change the length of the note to a dotted note, default is True

# interval: whether to change the note interval to the length of the dotted notes, the default value is False

a = C('C')

>>> a.get_duration()
[0.25, 0.25, 0.25]

b = a.dotted() # change the last note of chord type a to dotted (single dotted)

>>> b.get_duration()
[0.25, 0.25, 0.375]

c = a.dotted([0, 2]) # turns the 1st and 3rd notes of chord type a into dotted notes (single dotted)

>>> c.get_duration()
[0.375, 0.25, 0.375]

a = chord('C5[.8.;.] , D5[.8;.] , E5[.8.;.] , F5[.8;.]')
# The first and third notes are dotted eighth notes, the second and fourth notes are normal eighth notes

a = translate('C5[.8.;.] , D5[.8;.] , E5[.8.;.] , F5[.8;.]') # Same as above, using the translate function

a = drum('0[.8.;.] , 1, 2[.8.;.] , 1') # Same as above, drum type
```

## Scale type extracts chords according to scale degrees expressed using Roman numerals
You can use the `get_chord` function of the scale type to extract chords according to scale degrees expressed using Roman numerals.
```python
get_chord(degree, chord_type=None, natural=False)

# degree: string of chord grades using Roman numerals, e.g.: 'IM7', 'ii7', 'IIm7', 'V7'.
# can be a chord that does not occur naturally in the type of scale being called. It can also be a combination of numbers and chord names, e.g.: '1M7', '2m7'

# chord_type: You can write the number of steps and the chord type separately, where degree is a string indicating the number of steps, which can be Roman numerals, e.g.: 'I', 'II',
# can also be numbers, e.g. '1', '2', chord_type is the chord type, e.g. 'M7', 'm7'

# natural: whether or not the chord occurs naturally in the scale type, if True
# If True, then if the chord obtained is not a chord that can occur naturally in the scale type, then
# The natural chord is extracted within the scale type according to the number of notes and steps of the chord, e.g. 'Im7' in C major becomes 'IM7' after the natural conversion.
# The default value is False

Cmajor_scale = S('C major')

>>> Cmajor_scale.get_chord('IM7')
[C4, E4, G4, B4] with interval [0, 0, 0, 0]

>>> Cmajor_scale.get_chord('ii', '7')
[D4, F4, A4, C5] with interval [0, 0, 0, 0]
```

## Generate chord progressions from scale types

```python
chord_progression(chords,
                  durations=1 / 4,
                  intervals=0,
                  volumes=None,
                  chords_interval=None,
                  merge=True)

# chords: A list of strings representing chord progressions, either Roman numerals or a combination of numerals and chord names.
# or a list or tuples with 2 values, Roman numerals/numbers, chord names.

# durations: note lengths for each chord type

# intervals: note intervals for each chord type

# volumes: the volume of each note of each chord type

# chords_interval: the interval in bars between adjacent chord types

# merge: whether to merge into a new chord type, True returns the merged chord type, False returns a list of chord types, default is True

Cmajor_scale = S('C major')

>> Cmajor_scale.chord_progression(['IM7', 'Vsus', 'vi7', 'IVM7'])
[C4, E4, G4, B4, G4, C5, D5, A4, C5, E5, G5, F4, A4, C5, E5] with interval [0, 0, 0, 0, 0.25, 0, 0, 0, 0, 0, 0, 0, 0, 0.25, 0, 0, 0, 0, 0, 0, 0]

>>> Cmajor_scale.chord_progression([('I', 'M7'), ('V', 'sus'), ('vi', '7'), 'IV'], intervals=[1/8, [1/8,1/8,1/4], 1/8, 1/8])
[C4, E4, G4, B4, G4, C5, D5, A4, C5, E5, G5, F4, A4, C5] with interval [0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125]

>>> Cmajor_scale.chord_progression(['1M7', '5sus', '6m7', '4M7'])
[C4, E4, G4, B4, G4, C5, D5, A4, C5, E5, G5, F4, A4, C5, E5] with interval [0, 0, 0, 0, 0.25, 0, 0, 0, 0, 0, 0, 0, 0, 0.25, 0, 0, 0, 0, 0, 0, 0]
```

## Use translate function to write chord types according to drum syntax
As mentioned in the previous section on drumming syntax, you can use the `translate` function to apply drumming syntax to notes, enabling you to write chord types in drumming syntax. Here's a more detailed explanation. One of the differences between the `translate` function and the drum type construction is that the default note spacing for the `translate` function is 0, while the default note spacing for the drum type is 1/8, and the default note length for both the `translate` function and the drum type is 1/8. Here I will give a few examples of using the `translate` function to write chord types .
```python
a = translate('A2[1](2),[1],D3[1](2)')

>>> a
[A2, A2, D3, D3] with interval [1, 1, 1, 0]

b = translate('C5[.8;.] (3), D5[.16;.] (2), E5[.8;.] , {2}')

>>> b
[C5, C5, C5, D5, D5, E5, C5, C5, C5, D5, D5, D5, E5] with interval [0.125, 0.125, 0.125, 0.0625, 0.0625, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.125]

c = translate('C5, E5, G5')

>> c
[C5, E5, G5] with interval [0, 0, 0]
```


## Stop all currently playing sounds
You can use the `stopall` function to stop all currently playing sounds, specifically the sounds played by the `play` function.
```python
play(C('C') % 8)
stopall() # Stop the currently playing sound
```

## Move the position of tracks of the piece type by bar length
You can use the `move` function of a track type to move the entire track of the track type or a specified track to the right or left by a specified measure length. The return value is a new piece type.
```python
move(time=0, ind='all')

# time: the length of the move in bars, positive means move to the right, negative means move to the left

ind: index of the track to move, if 'all', then move all tracks, if integer, then move the track with the corresponding index, starting from 0

>>> a.start_times
[0, 2, 3]

b = a.move(2) # The piece type a moves the entire length of 2 bars to the right

>>> b.start_times
[2, 4, 5]

c = a.move(2, 1) # the length of the 1st track of the piece type a moved 2 bars to the right

>>> c.start_times
[2, 2, 3]
```

## Reset the overall pitch of chord types
You can use the `reset_pitch` function of a chord type to move the overall pitch of the chord type to another pitch, using the 1st note of the chord type as the standard, and the return is a new chord type. The argument can be a string representing a note or a note type. For example a Cmaj7 chord that you want to move to an Emaj7 chord, but you don't want to use `up` or `+` to do the shifting because it requires counting the number of semitones from C to E, then you can use this method.
```python
a = C('Cmaj7')

>>> a
[C4, E4, G4, B4] with interval [0, 0, 0, 0]

>>> a.reset_pitch('E')
[E4, G#4, B4, D#5] with interval [0, 0, 0, 0]

>>> a.reset_pitch('E3')
[E3, G#3, B3, D#4] with interval [0, 0, 0, 0]
```

## Filtering a type of MIDI message in chord type and piece type
You can use the `get_msg` function to filter for a type of MIDI message in a chord type, which returns a list of MIDI messages, for example
```python
a.get_msg(program_change) # Filter program_change messages in chord type a
```
The piece type also has the `get_msg` function, which you can use to extract a type of MIDI message from a track by specifying the `ind` parameter, or from all tracks if you don't specify it.
```python
a.get_msg(program_change, ind=0) # Filter program_change messages in the first track
```

## Next chapter [Basic syntax of musicpy Part 10](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-10)
