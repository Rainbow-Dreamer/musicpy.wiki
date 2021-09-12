## Contents
- [eval_time function has been added to return time value](#eval_time-function-has-been-added-to-return-time-value)
- [Redesign of the reverse function](#Redesign-of-the-reverse-function)
- [Conversion between notes and frequencies](#Conversion-between-notes-and-frequencies)
- [Some new syntax for piece type](#Some-new-syntax-for-piece-type)
- [Some new syntax for track type](#Some-new-syntax-for-track-type)
- [Added the ability to read other types of midi information](#Added-the-ability-to-read-other-types-of-midi-information)
- [Change the temperament of chord type and piece type](#Change-the-temperament-of-chord-type-and-piece-type)
- [Unify accidentals of chord type](#Unify-accidentals-of-chord-type)
- [Improvement of the function to clear tempo changes and pitch bends for chord type and piece type](#Improvement-of-the-function-to-clear-tempo-changes-and-pitch-bends-for-chord-type-and-piece-type)
- [Clear pan and volume of piece type](#Clear-pan-and-volume-of-piece-type)
- [Filter the notes that meet the specified conditions in the chord type](#Filter-the-notes-that-meet-the-specified-conditions-in-the-chord-type)
- [Filter the notes within the specified pitch range of the chord type](#Filter-the-notes-within-the-specified-pitch-range-of-the-chord-type)
- [Note type adds the function of generating chords according to the interval relationship](#Note-type-adds-the-function-of-generating-chords-according-to-the-interval-relationship)
- [Generate chord types according to the interval relationship](#Generate-chord-types-according-to-the-interval-relationship)
- [Use of interval names](#Use-of-interval-names)
- [Find a certain degree of a chord type](#Find-a-certain-degree-of-a-chord-type)
- [Confirm that a note is what degree of a chord](#Confirm-that-a-note-is-what-degree-of-a-chord)
- [Obtain the chord voicing according to the degree of the chord](#Obtain-the-chord-voicing-according-to-the-degree-of-the-chord)
- [Adjust the notes of the current chord type to a place closer to the notes of another chord type](#Adjust-the-notes-of-the-current-chord-type-to-a-place-closer-to-the-notes-of-another-chord-type)

## eval_time function has been added to return time value
When the parameter mode of `eval_time` is set to `number`, the value of seconds is returned, and the value type is decimal.  
Also, in addition to chord type, the `eval_time` function also works with piece type.
```python
>>> a.eval_time(80, mode='number') # Calculate the length of time for a chord type, returning a numeric value
92.56
```

## Redesign of the reverse function
In June 2021, the `reverse` function has been redesigned. The redesigned algorithm of the `reverse` function gives results that are essentially the same as the reverse of the audio file (except for the sound of the beginning and end of the reverse). 
If you want to use the algorithm of the previous reverse function, you can use the `reverse_chord` function. This change is used for chord type, piece type and track type.

## Conversion between notes and frequencies
You can use the `get_freq` function to get the frequency of a note, and you can set the frequency of the standard pitch A4 to get the frequency of a note at a different standard.  
You can use the `freq_to_note` function to convert a frequency to the note closest to that frequency, and you can set the frequency of standard pitch A4 to get the note closest to that frequency under different standards.
```python
# The arguments to the get_freq function can be either a string representing a note or a note type
>>>> get_freq('C5') # Get the frequency of the note C5, the default standard pitch A4 is 440 hz
523.2511306011972

>> get_freq('C5', standard=415) # Get the frequency of the note C5, using the baroque standard pitch of 415 hz
493.5209527261292

>>> freq_to_note(500) # Get the frequency of the note closest to 500 hz, the default standard pitch A4 is 440 hz, the type of note is returned
B4

>>> freq_to_note(500, to_str=True) # Set to_str parameter to True, return the string representing the note
B4

>>>> >>> freq_to_note(500, standard=415) # Get the note with the frequency closest to 500 hz, using the baroque standard pitch of 415 hz
C5
```

## Some new syntax for piece type

### Replace a track in a piece type
```python
a[i] = new_track # Replace the i-th track (starting from 1) of a track type a with new_track, where new_track is the track type
```

### Delete a track from a piece type
```python
del a[i] # Delete the i-th track (starting from 1) of track type a
```

### Mute a track of a piece type
You can use the `mute` function to mute a track of a track type, and the `unmute` function to unmute it.
```python
a.mute(i=None) # mute all tracks if i is not specified, or mute the ith track (starting from 1) if i is specified
a.unmute(i=None) # unmute, the use of parameters and mute function is the same
```

## Some new syntax for track type
The syntax for `a + i`, `a - i`, `a | i`, `a & i`, `a % i` in the chord type has now been added to the track type as well, see the usage in the chord type.

## Added the ability to read other types of midi information
Now, in addition to the types of midi information already defined in musicpy (including `tempo`, `pitch_bend`, `pan`, `volume`), musicpy can now read more other types of midi information when reading midi files are stored in the property `other_messages`, which is a list of `other_messages`. `other_messages` will generally only be read for chord type and piece type.

You can also set `other_messages` to put other midi messages you want to write into the `other_messages` list when building chord type and piece type.
When using the `play` or `write` functions, the midi information stored there will be written by default.

When using the `read` function, if you choose to return the chord type, then `other_messages` will be added to the chord type attribute, so that if you don't want other midi messages, then you can read them and then add the `other_messages` to the chord type attribute. 
If you don't want other midi information, you can clear the `other_messages` of the chord type using the `clear` method of the list, e.g. `a.other_messages.clear()`.

If you choose to return the track type, then `other_messages` will be added to the chord type of each track, and the other midi information of all the tracks will be merged as a whole `other_messages` and added to the track type property. When extracting a track for a read track type, the `content` of the extracted track type (which is a chord type) will also have the `other_messages` added during the previous read.

Since the other midi information defined in musicpy includes `program_change`, that is, information about changing the instrument, if you modify the instrument of the piece type or track type, it is very likely that the instrument will not change after writing to the midi file because `other_messages` has the information of `program_change`. You can set the `ignore_other_messages` parameter in the `play` and `write` functions to True to ignore the `other_messages` (i.e., no writing), which will allow the instrument to change. Or you can clear the list of `other_messages`. If you still want to keep the other midi messages in `other_messages`, you can remove the midi messages in `other_messages` that are of type 'program_change', e.g. `a.other_messages = [i for i in a if type(i) ! = program_change]`

When using the `play` function or the `write` function, when the chord type or the piece type (or other music theory type) written does not have the `other_messages` attribute or the list of `other_messages` is empty/None
You can specify the `other_messages` parameter and it will write the midi information in the list of `other_messages` parameters. If the written piece type has the attribute `other_messages` and is not empty/None, the piece type's own 
`other_messages`, and the `other_messages` argument of the `play` function or `write` function will be ignored.

If you don't want to write any `other_messages`, then you can set the `ignore_other_messages` parameter to True (the default is False), which will ignore the `other_messages` of the incoming piece type and the `other_messages` of the specified
`other_messages` parameter.

### Other types of midi messages currently defined by musicpy
The types of other midi messages are standardized on General MIDI.
Most of the midi message types have three parameters `track` (track number, starting from 0), `channel` (channel number, starting from 0), `time` (start time, starting from 1, in bars), they are all used in the same way, so they are not described below.

1. controller event  
controller_event(track=0,
                 channel=0,
                 time=1,
                 controller_number=None,
                 parameter=None)
* controller_number: the number of the controller event
* parameter: the parameter of the controller event

2. copyright event  
copyright_event(track=0, time=1, notice=None)
* notice: the content of the copyright declaration, string

3. key signature event  
key_signature(track=0,
              time=1,
              accidentals=None,
              accidental_type=None,
              mode=None)
* accidentals: the number of accidentals in the key, integer
* accidental_type: The type of the ascending (SHARPS) or descending (FLATS) horn used in the tune.
* mode: modulation, you can specify MAJOR or MINOR

4. sysex event  
sysex(track=0, time=1, manID=None, payload=None)
* manID: manufacturer's ID
* payload: actual data (load), must be packed in binary value

5. text event  
text_event(track=0, time=1, text='')
* text: text written, string

6. time signature event  
time_signature(track=0,
               time=1,
               numerator=None,
               denominator=None,
               clocks_per_tick=None,
               notes_per_quarter=8)
* numerator: numerator of the clocks
* denominator: denominator of the clocks
* clocks_per_tick: ticks for each metronome click
* notes_per_quarter: the number of 32nd notes in a quarter

7. universal sysex event  
universal_sysex(track=0,
                time=1,
                code=None,
                subcode=None,
                payload=None,
                sysExChannel=127,
                realTime=False)
* code: the code of the event
* subcode: subcode of the event
* payload: the actual data (load), must be the value packed in binary
* sysExChannel: SysEx channel (0 - 127)
* realTime: Set the real time flags

8. registered parameter number event  
rpn(track=0,
    channel=0,
    time=1,
    controller_msb=None,
    controller_lsb=None,
    data_msb=None,
    data_lsb=None,
    time_order=False,
    registered=True)
* controller_msb: The highest valid byte of the controller
* controller_lsb: The lowest valid byte of the controller
* data_msb: The highest valid byte of the controller's parameters
* data_lsb: The lowest valid byte of the controller's parameters
* time_order: whether to order the control events chronologically
* registered: if True, returns RPN (Registered Parameter Number), if False, returns NRPN (Non-Registered Parameter Number)

9. tuning bank event  
tuning_bank(track=0,
            channel=0,
            time=1,
            bank=None,
            time_order=False)
* bank: tuning group number (0 - 127)
* time_order: Whether to order component events in chronological order

10. tuning program event  
tuning_program(track=0,
               channel=0,
               time=1,
               program=None,
               time_order=False)
* program: the tuning program number (0 - 127)
* time_order: Whether to order component events in chronological order

11. channel pressure event  
channel_pressure(track=0, channel=0, time=1, pressure_value=None)
* pressure_value: channel pressure (0 - 127)

12. program change event  
program_change(track=0, channel=0, time=1, program=0)
* program: program number (0 - 127)

13. track name event  
track_name(track=0, time=1, name='')
* name: name assigned to the track, string

### You can use the event function to generate any other types of midi information
You can use the `event` function to get any other types of midi information
```python
event(mode='controller', *args, **kwargs)
# mode: indicates the type of MIDI event you want to generate, can be 'controller', 'copyright', 'key signature', 'sysex',
# 'text', 'time signature', 'universal sysex', 'nrpn', 'rpn', 'tuning bank', 'tuning program',
# one of 'channel pressure', 'program change', 'track name'

# *args, **kwargs: arguments for the MIDI event of your choice

new_event = event('controller', track=1, channel=2, controller_number=12, parameter=30)
```

## Change the temperament of chord type and piece type
You can use the `tuning` type to change the temperament (customize the frequency of each note) by inserting it as a note into the track of the chord type and the tune type. 
When you write the chord type and piece type to the midi file, the midi information of the changed temperament will be written to the midi file as well.
```python
tuning(tuning_dict,
       track=0,
       sysExChannel=127,
       realTime=True,
       tuningProgam=0)

* tuning_dict: A dictionary representing the rhythm system, in the form of note:frequency, the note can be a string or a note type, e.g.: {'C5': 530, 'D5': 590}

* track: number of tracks

* sysExChannel: SysEx channel (0 - 127)

* realTime: Set the real time flags

* tuningProgram: adjusts the program number

part1 = C('C')
part1.append(tuning({'C5': 530, 'D5': 590}))
>>> part1
[C4, E4, G4, tuning: {'C5': 530, 'D5': 590}] with interval [0, 0, 0, 0]
```

## Unify accidentals of chord type
You can use the chord type `same_accidentals` function to unify the ascending and descending notes of a chord type,
```python
a = chord('C5, D#5, F5, Ab5, E5, D5, C#5')
>>> a.same_accidentals('#')
[C5, D#5, F5, G#5, E5, D5, C#5] with interval [0, 0, 0, 0, 0, 0, 0, 0]
>>> a.same_accidentals('b')
[C5, Eb5, F5, Ab5, E5, D5, Db5] with interval [0, 0, 0, 0, 0, 0, 0, 0, 0]
```

## Improvement of the function to clear tempo changes and pitch bends for chord type and piece type
The `clear_tempo` function and the `clear_pitch_bend` function for chord type and piece type now have a `cond` parameter, and you can specify a conditional function (the lambda function is recommended) as a filter for the velocity change and pitch bend information you want to clear, the conditional function describes the conditions that the messages you want to clear needed to satisfy, and will be cleared if the conditional function returns True.
```python
# Clear the velocity change and bend information for chord type, using the cond argument, analogous to the piece type
a.clear_tempo(cond=lambda s: s.start_time == 1 and s.bpm == 120)
a.clear_pitch_bend(cond=lambda s: s.start_time == 1 and s.value == 0)
```

## Clear pan and volume of piece type
You can use the `clear_pan` function of the track type to clear the pan information of the track type (left and right channel mix position) and the `clear_volume` function of the track type to clear the volume information of the track type (overall volume level of the track).
```python
a.clear_pan()
a.clear_volume()
```

## Filter the notes that meet the specified conditions in the chord type
You can use the `filter` function of the chord type to filter out the notes that do not meet the conditions in the chord type by specifying conditions, and filter the notes that meet the specified conditions in the chord type.
For example, filter notes with a volume between 20 and 80, notes with a note length between 1/16 bar and 1 bar, notes with a pitch between A0 and C8, and so on. You can also specify a function to operate on the filtered notes.
```python
filter(self, cond, action=None, mode=0, action_mode=0)

# cond: The filter condition function must be a function whose parameter is a note and the return value is a Boolean value. It is recommended to use the lambda function

# action: Operation function, if it is not None, the operation of this function is performed on the filtered notes, but the filtered notes are not extracted separately.
# Returns the modified chord type, if it is None, it returns the chord type composed of the filtered notes and the start time of the first filtered note

# mode: If it is 1, it returns the index list of the filtered notes

# action_mode: If it is 0, the return value of the action function will replace the note it is acting on. If it is 1, the action function will directly act on the note.

a = chord('C, E, G, B') # Initialize a chord
a.setvolume([10, 20, 50, 90]) # Set the volume of the note
>>> a.filter(lambda s: 20 <= s.volume <80) # Filter the notes with a volume between 20 and 80 in the chord type
([E4, G4] with interval [0, 0], 0) # Return the chord type composed of the filtered notes and the start time of the first filtered note

# For notes with a volume between 20 and 80, the volume is set to 50
b = a.filter(lambda s: 20 <= s.volume <80, action=lambda s: s.setvolume(50), action_mode=1)
>>> b
[C4, E4, G4, B4] with interval [0, 0, 0, 0] # Return the chord type whose volume is modified by the action function
>>> b.get_volume() # Get the volume of the new chord type
[10, 50, 50, 90] # The volume of the notes between 20 and 80 are now 50
```

## Filter the notes within the specified pitch range of the chord type
You can use the `pitch_filter` function of the chord type to filter the notes within the specified pitch range of the chord type. This function is very important in many occasions, such as when you read a midi file,
It is necessary to map the notes of the midi file to a piano in the software for display. Generally speaking, the piano has 88 keys and the pitch range is A0 ~ C8, but the midi file can store notes that exceed this pitch range.
It may be lower than A0 or higher than C8, so we need to limit the pitch of the notes of the read midi file to between A0 and C8, and the notes that do not belong to this range need to be removed. This function can do this,
And it will recalculate the interval of all the notes after filtering, so it will not affect the position of the notes when outputting to midi files again. The more generalized `filter` function also recalculates the interval of all notes.
```python
pitch_filter(self, x='A0', y='C8')

# x: The lowest pitch of the pitch range, the default value is A0

# y: The highest pitch of the pitch range, the default value is C8

a = chord('Ab0, C5, E5, G5, B5, G10') # this is a chord with 2 notes that the pitches do not belong to A0 ~ C8
>>> a.pitch_filter() # Use the default pitch range A0 to C8 to filter the notes of the chord type
([C5, E5, G5, B5] with interval [0, 0, 0, 0], 0)
# Return the chord type composed of the filtered notes within the specified pitch range, and the start time of the first filtered note

b = chord('Ab0, C5, E5, G5, A5, C7, G10')
>>> b.pitch_filter('C5','C6') # Filter the notes whose pitch is between C5 and C6
([C5, E5, G5, A5] with interval [0, 0, 0, 0], 0)
# Return the chord type composed of the filtered notes within the specified pitch range, and the start time of the first filtered note
```

## Note type adds the function of generating chords according to the interval relationship
You can use the `with_interval` function of the note type to specify an interval to form a chord type with two notes. The two notes are the current note type and the note type that forms the specified interval relationship with this note type.
```python
a = N('C5')
>>> a.with_interval(major_seventh) # form a chord representing the major seventh interval of C5
[C5, B5] with interval [0, 0]
```

## Generate chord types according to the interval relationship
You can use the `getchord_by_interval` function to generate chord types from a list of interval relations. You can select the interval relationship with the root note or the interval relationship between every two adjacent notes.
The note type can also use this function, and the note type itself will be used as the starting note when used.
```python
getchord_by_interval(start,
                     interval1,
                     duration=0.25,
                     interval=0,
                     cummulative=True)

# start: The starting note of the chord type, which can be a string representing a note or a note type
# interval1: Represents a list of interval relations, the elements are integers
# duration: the note length of the generated chord type
# interval: The note interval of the generated chord type
# cummulative: If True, the interval relationship is the interval relationship with the initial note. If False, the interval relationship is the interval relationship between every two adjacent sounds. The default value is True

>>> getchord_by_interval('C5', [major_third, perfect_fifth, major_seventh])
# Obtain the chord type composed of the initial note C5, and C5 in turn to form the major third, the complete fifth and the major seventh
[C5, E5, G5, B5] with interval [0, 0, 0, 0] # Get the C major seventh chord

>>> getchord_by_interval('C5', [major_third, minor_third, major_third], cummulative=False)
# Get the chord type composed of the initial note C5 and the adjacent intervals as the major third, minor third, and major third.
[C5, E5, G5, B5] with interval [0, 0, 0, 0] # Get the C major seventh chord

a = N('C5')
a.getchord_by_interval([major_third, perfect_fifth, major_seventh]) #The note type calls this function
[C5, E5, G5, B5] with interval [0, 0, 0, 0]
```

## Use of interval names
There is a complete global definition of interval names in musicpy, which can be used directly. For example, the value of `major_third` (major third) is 4 (semitones), and the value of `perfect_eleventh` (complete elevenths) is 17 (semitones) ).
In addition, the global definition of abbreviated interval names has recently been added. For example, you can use `M3` instead of `major_third` (major third), `m3` instead of `minor_third` (small third),
`M7` instead of `major_seventh` (major_seventh) and so on. Here I will show the complete global definition of interval names in musicpy, where all interval names can be used as global constants.
```python
perfect_unison = diminished_second = P1 = d2 = 0
minor_second = augmented_unison = m2 = A1 = 1
major_second = diminished_third = M2 = d3 = 2
minor_third = augmented_second = m3 = A2 = 3
major_third = diminished_fourth = M3 = d4 = 4
perfect_fourth = augmented_third = P4 = A3 = 5
diminished_fifth = augmented_fourth = tritone = d5 = A4 = 6
perfect_fifth = diminished_sixth = P5 = d6 = 7
minor_sixth = augmented_fifth = m6 = A5 = 8
major_sixth = diminished_seventh = M6 = d7 = 9
minor_seventh = augmented_sixth = m7 = A6 = 10
major_seventh = diminished_octave = M7 = d8 = 11
perfect_octave = octave = augmented_seventh = diminished_ninth = P8 = A7 = d9 = 12
minor_ninth = augmented_octave = m9 = A8 = 13
major_ninth = diminished_tenth = M9 = d10 = 14
minor_tenth = augmented_ninth = m10 = A9 = 15
major_tenth = diminished_eleventh = M10 = d11 = 16
perfect_eleventh = augmented_tenth = P11 = A10 = 17
diminished_twelfth = augmented_eleventh = d12 = A11 = 18
perfect_twelfth = tritave = diminished_thirteenth = P12 = d13 = 19
minor_thirteenth = augmented_twelfth = m13 = A12 = 20
major_thirteenth = diminished_fourteenth = M13 = d14 = 21
minor_fourteenth = augmented_thirteenth = m14 = A13 = 22
major_fourteenth = diminished_fifteenth = M14 = d15 = 23
perfect_fifteenth = double_octave = augmented_fourteenth = P15 = A14 = 24
minor_sixteenth = augmented_fifteenth = m16 = A15 = 25
major_sixteenth = diminished_seventeenth = M16 = d17 = 26
minor_seventeenth = augmented_sixteenth = m17 = A16 = 27
major_seventeenth = M17 = 28
```

## Find a certain degree of a chord type
Now, for example, you have a C minor eleventh chord, and you want to get its 3rd and 9th degrees. At this time, you can use the `interval_note` function of the chord type and enter a degree to find it. If the current chord type does not contain notes of the specified degree, then `None` will be returned. The number of degrees supported for search includes from 1 degree (root note) to 13 degrees, as well as the case of changing sounds, such as `#5`, `b9`.
```python
interval_note(self, interval, mode=0)

# interval: The degree you want to find, it can be an integer or a string representing the degree

# mode: When it is 0, if the note of the specified degree cannot be found, None will be returned. When it is 1, the starting note of the chord type plus the note type of the specified degree will be returned.

>>> C('Cm11') # C minor eleven chord
[C4, D#4, G4, A#4, D5, F5] with interval [0, 0, 0, 0, 0, 0]

>>> C('Cm11').interval_note(3) # Find the 3rd note of the C minor eleventh chord
D#4 # Return to the 3rd of the C minor eleventh chord. If it is more musically rigorous, it should be Eb4.
# The reason why this is D#4 is because musicpy’s default note representation is to give priority to the # number

>>> C('Cm11').interval_note(9) # Find the 9th note of the C minor eleventh chord
D5 # Returns the 9th degree of the C minor eleventh chord

>>> C('Cm11').interval_note(d5, mode=1) # Returns the first 5th of the C minor eleventh chord,
# Note that the degree here cannot be a string, because the note type plus the string will be interpreted as forming a chord type
F#4 # Return to the first note of the C minor eleventh chord with a 5th falling pitch (here, strictly speaking, it should be Gb4, for the same reason as before)
```

## Confirm that a note is what degree of a chord
What is done here is the reverse of `Find a certain degree of a chord type`. You can use the `note_interval` function of the chord type to confirm the degree of a note in a chord type.
If the specified note is not in the chord type, the relationship between the initial note of the chord type and the degree of this note will also be returned.
```python
note_interval(self, current_note, mode=0)

# current_note: The note whose degree you want to confirm, it can be a string or a note type

# mode: When it is 0, it will return the degree expressed by the rise and fall signs and numbers, when it is 1, it will return to the pure English interval representation

>>> C('Cm11') # C minor eleven chord
[C4, D#4, G4, A#4, D5, F5] with interval [0, 0, 0, 0, 0, 0]

>>> C('Cm11').note_interval('Eb4') # Confirm that the note Eb4 is a few degrees of the original C minor eleventh chord starting with C4
'b3' # The returned result is 3 degrees (b3 means 3 degrees lower, or 3 degrees lower, because the 3 degrees that are not lowered are 3 degrees higher)

>>> C('Cm11').note_interval('D5') # Confirm that the note D5 is a few degrees of the original C minor eleventh chord starting with C4
'9' # The returned result is 9th (large 9th)

>>> C('Cm11').note_interval('Db5') # Confirm that the note Db5 is a few degrees of the original C minor eleventh chord starting with C4
'b9' # C minor eleventh chord does not include the note Db, but this function will also return the interval relationship formed by the initial note C4 and Db5 of the chord, which is b9 (lower nine degrees or minor nine degrees)

>>> C('Cm11').note_interval('D5', mode=1) # Confirm that the note D5 is a few degrees of the original C minor eleventh chord with C4 as the starting note, and return to the pure English representation
'major ninth'
```

## Obtain the chord voicing according to the degree of the chord
There are many ways to arrange and combine the notes of a chord. Each unique combination is a kind of voicing. By placing the notes of the chord in different orders and octaves, a chord can have various voicings, each kind of voicing has a unique sense of hearing, whether it is columnar chords, split chords or arpeggios, you can hear different tastes. For example, a Cm11 chord can be played in the order of 1, 3, 5, 7, 9, and 11th degree in the original position.
You can also follow the order of 1, 5, 9, 3, 7, and 11th degree to create a more dreamy and beautiful sense of hearing. Therefore, we need a convenient function to obtain a chord's voicing by the degree of the chord, including the order of the sound, the omission of the sound, and the repetition of the sound in a higher octave all need to be considered. The chord type's `get_voicing` function I designed recently can do this.
```python
get_voicing(self, voicing)

# voicing: A list of chord vocal positions, that is, a list that indicates the order of the degree of the chord. The element can be an integer or a string indicating the degree

# It should be noted that the chord vocal position list must all have the degrees of the current chord type

>>> C('Cm11').get_voicing([1,5,9,3,11,7]) # C minor eleventh chord according to root, 5th, 9th, 3rd, 11th, 7th degree,
# and redistribute the octaves of all notes according to the rule that the following notes are higher than the preceding notes
[C4, G4, D5, D#5, F5, A#5] with interval [0, 0, 0, 0, 0, 0]
# Return to the voicing chord type of the C minor eleven chord arranged according to the specified chord vocal position list

play(C('Cm11').get_voicing([1,5,9,3,11,7])% (1, 1/8), 150) # Play with fast arpeggios
```

## Adjust the notes of the current chord type to a place closer to the notes of another chord type
When considering the arrangement of chord parts, if you want a smoother connection between the next chord and the previous chord, then one of the ways is to place the sound of the next chord closer to the sound of the previous chord.
In this way, the connection of different parts in a chord progression will be smoother, because the movement of the parts is relatively small. For example, the original position of the Am chord is connected to the original position of the F chord, that is, A C E is connected to F A C. If you want to connect these two chords more smoothly,
You can adjust the order of the notes of the F chord so that each note of the F chord is as close as possible to the original position of the Am chord. For example, adjust it to ACF so that the first two notes of the F chord are in the original position of the Am chord. The first two notes of are the same,
The third note F is only one semitone higher than the original third pitch of the Am chord, so the two chords connected will sound smoother and smoother.

You can use the `near_voicing` function of a chord type to adjust the sound of the current chord type to the order of the pitch of another chord type. If the pitch difference between the two chords is relatively large,
Then it will also move the pitch of the current chord type to the pitch range of another chord type. You can also fix the lowest note of the current chord type without adjusting the closest pitch distance, because sometimes the lowest note changes
The chord inversion obtained is not what we want.
```python
near_voicing(self, other, keep_root=True, root_lower=False)

# other: The chord type used as a standard for adjusting the pitch of the current chord type

# keep_root: When it is True, keep the lowest note of the current chord type after the adjustment is still the lowest note

# root_lower: When you choose to keep the lowest note of the current chord type, when it is True,
# The lowest note of the current chord type will be below the lowest note of the standard chord type, and above it when it is False.

>>> C('F').near_voicing(C('Am'), keep_root=False) # Get the voicing of the closest distance to the original position of the F chord with respect to the original position of the Am chord, without keeping the lowest pitch
[A4, C5, F5] with interval [0, 0, 0]

# Write a smooth voice type connection of the 2516 chord progression in C major
chord1 = C('Dm7', 3).get_voicing([1, 7, 3])% (1,[1/4,1/4,1/2])
chord2 = C('G7, omit5', 4).near_voicing(chord1, keep_root=True, root_lower=True)% (1,[1/4,1/4,1/2])
chord3 = C('Cmaj7, omit5', 4).near_voicing(chord1, keep_root=True)% (1,[1/4,1/4,1/2])
chord4 = C('Am7, omit5', 4).near_voicing(chord1, keep_root=True)% (1,[1/4,1/4,1/2])
play(chord1 | chord2 | chord3 | chord4, 165)
```

## Next chapter [Basic syntax of musicpy Part 9](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-9)
