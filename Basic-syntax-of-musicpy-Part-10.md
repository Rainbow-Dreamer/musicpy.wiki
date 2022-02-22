## Contents
- [Transpose the whole piece type](#Transpose-the-whole-piece-type)
- [Apply function to the piece type as a whole](#Apply-function-to-the-piece-type-as-a-whole)
- [Reset MIDI channel number and track number](#Reset-MIDI-channel-number-and-track-number)
- [Chord type extracts notes from the index list to form a new chord type](#Chord-type-extracts-notes-from-the-index-list-to-form-a-new-chord-type)
- [Modify the properties of the music theory type and return the new piece type](#Modify-the-properties-of-the-music-theory-type-and-return-the-new-music-theory-type)
- [Get the total number of notes in a piece instance](#Get-the-total-number-of-notes-in-a-piece-instance)

## Transpose the whole piece type
You can use the `modulation` function of a piece type to transpose the entire piece type, returning the new piece type after transposition.
```python
modulation(old_scale, new_scale, mode=1, inds='all')

# old_scale: the previous scale type
# new_scale: the new scale type
# mode: when mode is 1, tracks with channel number 9 (drum tracks) will not be transposed
# inds: when inds is 'all', convert all tracks, also can be a list of indexes, convert the indexes in the list corresponding to the tracks
```

## Apply function to the piece type as a whole
Use the `apply` function for a piece type to apply a function to each track of the piece type.
```python
apply(func, inds='all', mode=0, new=True)

# func: the function to apply to each track

# inds: when inds is 'all', apply the function to all tracks, also as an index or a list of indexes

# mode: when mode is 0, the track to which the function is applied is replaced by the result of the application, when mode is 1, only the step of applying the function to the track is performed

# new: when new is True, the new track type is returned, when new is False, the track type is modified directly on the original one
```

## Reset MIDI channel number and track number
The chord type and the track type have the `reset_channel` and `reset_track` functions, which reset the MIDI channel number and MIDI track number of all notes, pitch bend messages, and other MIDI messages. Both of these functions are modified directly on the original object.
```python
# chord type
reset_channel(channel,
              reset_msg=True,
              reset_pitch_bend=True,
              reset_note=True)

# channel: MIDI channel number
# reset_msg: whether to reset the MIDI channel number of all other MIDI messages
# reset_pitch_bend: whether to reset the MIDI channel number of all bend messages
# reset_note: whether to reset the MIDI channel number of all notes

reset_track(track, reset_msg=True, reset_pitch_bend=True)

# track: MIDI track number
# reset_msg: whether to reset the MIDI track number of all other MIDI messages
# reset_pitch_bend: whether to reset the MIDI track number of all bend messages


# piece type
reset_channel(channels,
              reset_msg=True,
              reset_pitch_bend=True,
              reset_pan_volume=True,
              reset_note=True)

# channels: a list of MIDI channel numbers, which can also be an integer, set each track's MIDI channel number to this integer
# reset_msg: whether to reset the MIDI channel numbers of all other MIDI messages
# reset_pitch_bend: whether to reset the MIDI channel numbers of all bend messages
# reset_pan_volume: whether to reset the MIDI channel numbers of all sound phases and track volumes
# reset_note: whether to reset the MIDI channel number of all notes

reset_track(tracks,
            reset_msg=True,
            reset_pitch_bend=True,
            reset_pan_volume=True)

# tracks: a list of MIDI track numbers, or an integer to which each track's MIDI track number will be set
# reset_msg: whether to reset the MIDI track numbers of all other MIDI messages
# reset_pitch_bend: whether to reset the MIDI track number of all bend messages
# reset_pan_volume: whether to reset the MIDI track numbers of all the sound phases and track volumes
```

## Chord type extracts notes from the index list to form a new chord type
When you have picked some notes from the chord type by index and want to take them out, but still want to keep the distance relationship between the original notes, then you can use the `pick` function of the chord type, which returns a new chord type composed of the extracted notes.
```python
pick(indlist)

# indlist: a list of the indices of the notes
```

## Modify the properties of the music theory type and return the new music theory type
The `reset` function can be used to reset any number of properties of a common music theory type and return a new music theory type, accepting only keyword arguments.
```python
reset(**kwargs)

a = C('C')
>>> a
[C4, E4, G4] with interval [0, 0, 0]
>>> a.reset(interval=[1,1,1])
[C4, E4, G4] with interval [1, 1, 1]
```

## Get the total number of notes in a piece instance
You can use `total` function of the piece type to get the total number of notes in a piece instance. This is useful when you want to count the total number of notes in a MIDI file, you can read the MIDI file into a piece instance and use this function. This function will calculate the sum of the number of notes of all tracks in the piece instance.
```python
total(mode='all')

# mode: If it is 'all', then return the total number of notes including pitch bend and tempo change messages of the piece instance,
# if it is 'notes', then return the total number of notes only. The default is 'all'.

>>> a = P([C('C'), C('Cmaj7')])
>>> a.total()
7
```
