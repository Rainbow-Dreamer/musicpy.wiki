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
Now, in addition to the types of midi information already defined in musicpy (including `tempo`, `pitch_bend`, `pan`, `volume`), musicpy can now read more other types of midi information when reading midi files 
are stored in the property `other_messages`, which is a list of `other_messages`. `other_messages` will generally only be read for chord type and piece type.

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
Most of the midi message types have `track` (track number, starting from 0), `channel` (channel number, starting from 0), `time` (start time, starting from 1, in bars), and three parameters.
They are all used in the same way, so they are not described below.

1. controller event  
controller_event(track=0,
                 channel=0,
                 time=1,
                 controller_number=None,
                 parameter=None)
* controller_number: the number of the controller event
* parameter: the parameter of the controller event

2. copyright_event  
copyright_event(track=0, time=1, notice=None)
* notice: the content of the copyright declaration, string

3. call number event  
key_signature(track=0,
              time=1,
              accidentals=None,
              accidental_type=None,
              mode=None)
* accidentals: the number of accidentals in the key, integer
* accidental_type: The type of the ascending (SHARPS) or descending (FLATS) horn used in the tune.
* mode: modulation, you can specify MAJOR or MINOR

4. system-specific data events  
sysex(track=0, time=1, manID=None, payload=None)
* manID: manufacturer's ID
* payload: actual data (load), must be packed in binary value

5. text_event  
text_event(track=0, time=1, text='')
* text: text written, string

6. beat number event  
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

7. Universal system-specific data events  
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

8. Register the parameter number event  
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

9. tuning_bank_events  
tuning_bank(track=0,
            channel=0,
            time=1,
            bank=None,
            time_order=False)
* bank: tuning group number (0 - 127)
* time_order: Whether to order component events in chronological order

10. tuning tone events  
tuning_program(track=0,
               channel=0,
               time=1,
               program=None,
               time_order=False)
* program: the tuning tone number (0 - 127)
* time_order: Whether to order component events in chronological order

11. channel_pressure event  
channel_pressure(track=0, channel=0, time=1, pressure_value=None)
* pressure_value: channel pressure (0 - 127)

12. tone change event  
program_change(track=0, channel=0, time=1, program=0)
* program: tone number (0 - 127)

13. track_name event  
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

* tuningProgram: adjusts the tone number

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
The `clear_tempo` function and the `clear_pitch_bend` function for chord type and piece type now have a `cond` parameter, and you can specify a conditional function (the lambda function is recommended) 
As a filter for the velocity change and pitch bend information you want to clear, the conditional function describes the conditions that need to be met for the information you want to clear to be cleared, and will be cleared if the conditional function returns True.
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
