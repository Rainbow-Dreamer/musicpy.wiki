## Contents

- [Transpose the whole piece type](#Transpose-the-whole-piece-type)
- [The play function can be abbreviated when selecting an instrument](#The-play-function-can-be-abbreviated-when-selecting-an-instrument)
- [When reading a midi file with all the notes of different instruments in one midi track, how to convert it to a piece type](#When-reading-a-midi-file-with-all-the-notes-of-different-instruments-in-one-midi-track-how-to-convert-it-to-a-piece-type)
- [Added support for lowercase note names](#Added-support-for-lowercase-note-names)
- [eval_time function has been added to return time value](#eval_time-function-has-been-added-to-return-time-value)
- [Redesign of the reverse function](#Redesign-of-the-reverse-function)
- [Added the ability to read other types of midi messages](#Added-the-ability-to-read-other-types-of-midi-messages)
- [Change the temperament of chord type and piece type](#Change-the-temperament-of-chord-type-and-piece-type)
- [Improvement of the function to clear tempo changes and pitch bends for chord type and piece type](#Improvement-of-the-function-to-clear-tempo-changes-and-pitch-bends-for-chord-type-and-piece-type)
- [Stop all currently playing sounds](#Stop-all-currently-playing-sounds)
- [Use of interval names](#Use-of-interval-names)
- [Modify the properties of the music theory type and return the new piece type](#Modify-the-properties-of-the-music-theory-type-and-return-the-new-music-theory-type)



## Transpose the whole piece type

You can use the `modulation` function of a piece type to transpose the entire piece type, returning the new piece type after transposition.

```python
modulation(old_scale, new_scale, mode=1, inds='all')

# old_scale: the previous scale type
# new_scale: the new scale type
# mode: when mode is 1, tracks with channel number 9 (drum tracks) will not be transposed
# inds: when inds is 'all', convert all tracks, also can be a list of indexes, convert the indexes in the list corresponding to the tracks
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

## When reading a midi file with all the notes of different instruments in one midi track, how to convert it to a piece type

I was recently reading some official midi files from Touhou Project and found that ZUN seems to basically put all the notes of all the different instruments in one midi track, generally speaking, a midi file can have up to 16 midi channels, multiple midi tracks, each midi track can have its own instruments settings, notes played by its own instruments, and each midi track can have its own name, and midi channel number. Each midi channel can have its own instrument settings, its own notes, and each midi channel can also have its own name and midi channel number. However, when I tried to read some of ZUN's official midi files (downloaded from THBWiki), I found that ZUN's midi files put all the notes of all the midi channels of different instruments in one midi track, and each note has a midi channel number attribute to distinguish which midi channel each note belongs to, and there are program change messages at the beginning of the midi file to specify the instrument types of each midi channel number, but there is only one midi track actually, so I had to design some algorithm to assign these notes to the midi track they belong to, and set the instruments for each midi track, and then it was easy to convert the midi file to the piece type. And since ZUN puts all the notes of all the different midi channels (corresponding to different instruments) in one midi track, the interval between notes is not the interval between the notes in each midi track after separation, I need to recalculate the correct interval of notes for each midi track, as well as the length of the notes, and the start time of each midi track start time. If you encounter this situation when reading a midi file, set `split_channels` to True when using the read function to do the above.

(That said, so far, I have used musicpy to read all kinds of midi files, only ZUN's midi file is like this lol, but it also helps me to improve the special case handling functionality of the read function, which is not a bad thing)

```python
# Read the official midi file of the first piece of "Touhou Koumakyou",
# which is the title theme piece "Scarlet Beyond a Crimson Dream", that is,
# the midi file that ZUN made itself and made public in the game

# th06 refers to the sixth Touhou Project series official work games,
# the first five works as the old work, all released in the late 90s.
# "Touhou Koumakyou", the sixth work, is also the first work of the new works.

a = read('th06_01.mid', split_channels=True)
>> print(a)
[piece] th06_01
BPM: 142.0
track 1 channel 9 Channel 10 | instrument: Celesta | start time: 13.479166666666664 | [D#3, D#3, D#3, D#3, D#3, C2, C2, C2, C2, D#3, D2, D#3, D2, D#3, D2, D2, C2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, C2, G#2, C2, G#2, D2, G#2, G#2, G#2, C2, G#2, C2, G#2, G#2, D2, D2, G#2, C2, G#2, C2, G#2, G#2, D2, G#2, C2, G#2, G#2, C2, G#2, C2, G#2, C2, D#3, D2, C2, G#2, D#3, D2, D#3, D2, G#2, D2, G#2, E2, G#2, D2, C2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, C2, G#2, C2, G#2, D2, G#2, G#2, G#2, C2, G#2, C2, G#2, G#2, D2, D2, G#2, C2, G#2, C2, G#2, G#2, D2, G#2, C2, G#2, G#2, C2, G#2, C2, G#2, C2, D#3, D2, C2, G#2, E2, D#3, D2, E2, E2, D#3, D2, G#2, D2, G#2, E2, E2, G#2, D2, C#3, C2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, C2, G#2, C2, G#2, D2, G#2, G#2, G#2, C2, G#2, C2, G#2, G#2, D2, D2, G#2, C2, G#2, C2, G#2, G#2, D2, G#2, C2, G#2, G#2, C2, G#2, C2, G#2, C2, D#3, D2, C2, G#2, D#3, D2, D#3, D2, G#2, D2, G#2, E2, G#2, D2, C2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, G#2, C2, G#2, G#2, D2, G#2, G#2, C2, G#2, C2, G#2, D2, G#2, G#2, G#2, C2, G#2, C2, G#2, G#2, D2, D2, G#2, C2, G#2, C2, G#2, G#2, D2, G#2, C2, G#2, G#2, C2, G#2, C2, G#2, C2, D#3, D2, C2, G#2, D#3, D2, D#3, D2, G#2, D2, G#2, E2, G#2, D2, tempo change to 142.0000710000355 starts at 0.0, tempo change to 141.00030315065177 starts at 13.375, tempo change to 146.00032120070665 starts at 13.479166666666666, tempo change to 147.0000955500621 starts at 34.479166666666664] with interval [0.375, 0.375, 0.75, 0.75, 0.625, 0.25, 0.125, 0.125, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.125, 0, 0.125, 0, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0, 0.125, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0, 0.0625, 0.0625, 0, 0.125, 0, 0.0625, 0, 0.0625, 0, 0.0625, 0, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.125, 0, 0.125, 0, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0, 0.125, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0, 0.0625, 0.0625, 0, 0, 0.0625, 0.0625, 0, 0, 0.0625, 0, 0.0625, 0, 0.0625, 0, 0, 0.0625, 0, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.125, 0, 0.125, 0, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0, 0.125, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0, 0.0625, 0.0625, 0, 0.125, 0, 0.0625, 0, 0.0625, 0, 0.0625, 0, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0, 0.0625, 0.1875, 0, 0.0625, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.125, 0, 0.125, 0, 0.0625, 0.0625, 0, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.125, 0, 0.125, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0, 0.0625, 0.0625, 0, 0.125, 0, 0.0625, 0, 0.0625, 0, 0.0625, 0, 0.0005208333333333333, 0, 0, 0, 0]
track 2 channel 1 Channel 2 | instrument: Synth Bass 1 | start time: 17.229166666666664 | [C3, G#2, G#2, G2, G2, F2, F2, D#2, D#2, D2, D2, D2, D2, C#2, C#2, D#2, D#2, G#2, G#2, G2, G2, F2, F2, D#2, D#2, D2, D2, D2, D2, C#2, C#2, D#2, D#2, G#2, F3, C3, F3, G#2, F3, C3, F3, G2, F3, C3, F3, G2, F3, C3, F3, F2, C3, F2, F3, F2, F3, C3, F3, D#2, F3, C3, F3, D#2, F3, C3, F3, D2, A#2, D2, D3, A#2, D3, D2, D3, D2, D3, A#2, D3, D2, D3, A#2, D3, C#2, G#2, C#3, G#2, C#2, G#2, C#3, G#2, D#2, A#2, D#3, A#2, D#2, D#3, A#2, G2, G#2, F3, C3, F3, G#2, F3, C3, F3, G2, F3, C3, F3, G2, F3, C3, F3, F2, C3, F2, F3, F2, F3, C3, F3, D#2, F3, C3, F3, D#2, F3, C3, F3, D2, A#2, D2, D3, A#2, D3, D2, D3, D2, D3, A#2, D3, D2, D3, A#2, D3, C#2, G#2, C#3, G#2, C#2, G#2, C#3, G#2, D#2, A#2, D#3, A#2, D#2, D#3, A#2, G2, pitch bend up by 0.0 cents starts at 17.229166666666668, pitch bend down by 3.125 cents starts at 17.322916666666668, pitch bend down by 6.25 cents starts at 17.354166666666668, pitch bend down by 9.375 cents starts at 17.375, pitch bend down by 12.5 cents starts at 17.385416666666668, pitch bend down by 15.625 cents starts at 17.395833333333332, pitch bend down by 18.75 cents starts at 17.40625, pitch bend down by 21.875 cents starts at 17.411458333333332, pitch bend down by 25.0 cents starts at 17.416666666666668, pitch bend down by 31.25 cents starts at 17.427083333333332, pitch bend down by 34.375 cents starts at 17.432291666666668, pitch bend down by 37.5 cents starts at 17.4375, pitch bend down by 43.75 cents starts at 17.442708333333332, pitch bend down by 50.0 cents starts at 17.447916666666668, pitch bend down by 53.125 cents starts at 17.453125, pitch bend down by 62.5 cents starts at 17.458333333333332, pitch bend down by 68.75 cents starts at 17.463541666666668, pitch bend down by 78.125 cents starts at 17.46875, pitch bend down by 87.5 cents starts at 17.473958333333332, pitch bend up by 0.0 cents starts at 17.479166666666668] with interval [0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0005208333333333333, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
track 3 channel 2 Channel 3 | instrument: Acoustic Grand Piano | start time: 1.4791666666666667 | [F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F5, A#5, C6, D#6, C6, A#5, F3, G3, G#3, G#3, C4, G#3, C4, G3, C4, G3, C4, F3, C4, F3, C4, D#3, C4, D#3, C4, D3, A#3, D3, A#3, D3, A#3, D3, F3, G#3, A#3, C#3, G#3, C#3, G#3, D#3, G3, A#3, D#4, F3, G3, A#3, D#3, G3, G#3, C4, G#3, C4, G3, C4, G3, C4, F3, C4, F3, C4, D#3, C4, D#3, C4, D3, A#3, D3, A#3, D3, A#3, D3, F3, G#3, A#3, C#3, G#3, C#3, G#3, D#3, G3, A#3, D#4, F3, G3, A#3, D#3, G3, G#3, C4, G#3, C4, G3, C4, G3, C4, F3, C4, F3, C4, D#3, C4, D#3, C4, D3, A#3, D3, A#3, D3, A#3, D3, F3, G#3, A#3, C#3, G#3, C#3, G#3, D#3, G3, A#3, D#4, F3, G3, A#3, D#3, G3, G#3, C4, G#3, C4, G3, C4, G3, C4, F3, C4, F3, C4, D#3, C4, D#3, C4, D3, A#3, D3, A#3, D3, A#3, D3, F3, G#3, A#3, C#3, G#3, C#3, G#3, D#3, G3, A#3, D#4, F3, G3, A#3, D#3, G3] with interval [0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.75, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.06302083333333333]
track 4 channel 3 Channel 4 | instrument: Acoustic Grand Piano | start time: 1.4791666666666667 | [F3, C4, G#4, F3, G#3, F4, D#3, F3, C3, C4, G#4, F3, C4, G#4, G#4, F5, G4, D#5, F4, C5, G#3, C4, G#4, D#3, A#3, G4, C#3, G#3, F4, F4, G4, G#4, A#4, C5, G4, C#3, G#3, F4, D#3, A#3, G4, C#3, G#3, F4, G#4, A#4, C5, D#5, F5, G5, G#3, F4, C#5, A#3, G4, D#5, F3, C4, G#4, F3, G#3, F4, D#3, F3, C3, C4, G#4, G#5, F6, G5, F6, F5, C6, D#5, C6, D5, A#5, C#5, G#5, D#5, A#5, G#5, F6, G5, F6, F5, C6, D#5, C6, D5, A#5, C#5, G#5, D#5, A#5, G#5, F6, G5, F6, F5, C6, D#5, C6, D5, A#5, C#5, G#5, D#5, A#5, G#5, F6, G5, F6, F5, C6, D#5, C6, D5, A#5, C#5, G#5, D#5, A#5] with interval [0, 0, 1.5, 0.1875, 0.1875, 0.125, 0.1875, 0.1875, 0.125, 0, 0.5, 0, 0, 1.5, 0.1875, 0.1875, 0.125, 0.1875, 0.1875, 0.125, 0, 0, 0.25, 0, 0, 0.25, 0, 0, 1.5, 0.1875, 0.1875, 0.125, 0.1875, 0.1875, 0.125, 0, 0, 0.25, 0, 0, 0.25, 0, 0, 1.5, 0.1875, 0.1875, 0.125, 0.1875, 0.1875, 0.125, 0, 0, 0.25, 0, 0, 0.25, 0, 0, 1.5, 0.1875, 0.1875, 0.125, 0.1875, 0.1875, 0.125, 0, 1.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 1.0, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 1.0, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 1.0, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 1.0, 0, 0.5, 0, 0.43802083333333336]
track 5 channel 4 Channel 5 | instrument: Bright Acoustic Piano | start time: 1.4791666666666667 | [F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, G5, G#5, A#5, G#5, G5, F5, D#5, F5, G#4, G#4, G#4, G#4, G#4, A#4, C5, D#5, C5, A#4, C5, A#4, G#4, G#4, G#4, G#4, G#4, A#4, C5, D#5, C5, A#4, C5, A#4, G#4, G#4, G#4, G#4, G#4, A#4, C5, D#5, C5, A#4, C5, A#4, G#4, G#4, G#4, G#4, G#4, A#4, C5, D#5, C5, A#4, C5, A#4, G#4] with interval [0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.0625, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.5, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.625, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.625, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.625, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.06302083333333333]
track 6 channel 5 Channel 6 | instrument: Flute | start time: 2.479166666666667 | [C5, G#5, C5, G#5, C#5, F5, C#5, F5, G#3, G#3, F5, G#5, G5, G#5, F5, G#5, D#5, G#5, D5, G#5, G5, A#5, G#5, C6, A#5, D#6, G#5, C6, G5, A#5, G#5, C6, G5, A#5, F5, G#5, G5, G#5, F5, G#5, D#5, G#5, D5, G#5, G5, A#5, G#5, C6, A#5, D#6, G#5, C6, G5, A#5, G#5, C6, G5, A#5, G#5, F6, G5, F6, F5, F6, D#5, F6, D5, F6, A#5, G6, C6, G#6, F6, C7, C6, G#6, A#5, G6, C6, G#6, A#5, G6, G#5, D#6, F6, G5, F6, F5, F6, D#5, F6, D5, F6, A#5, G6, C6, G#6, F6, C7, C6, G#6, A#5, G6, C6, G#6, A#5, G6, G#5, F6] with interval [0, 2.9999999999999996, 0, 2.9999999999999996, 0, 2.9999999999999996, 0, 2.0, 1.5, 2.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.875, 0, 0.25, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.625, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.875, 0, 0.25, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.625, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.875, 0, 0.25, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0.5, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0.875, 0, 0.25, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.125, 0, 0.06302083333333333]
track 7 channel 6 Channel 7 | instrument: Bright Acoustic Piano | start time: 13.479166666666664 | [C6, G6, G#6, A#6, G#6, G6, C6, G6, G#6, A#6, G#6, G6, C6, G6, G#6, A#6, G#6, G6, C6, G6, G#6, A#6, G#6, G6, C6, G6, G#6, A#6, G#6, G6, C6, A#5, C6, D#6, C6, A#5, G#5, G5, G#5, G#5, G#5, G#5, G#5, G#5, A#5, C6, D#6, C6, A#5, C6, A#5, G#5, G#5, G#5, G#5, G#5, A#5, C6, D#6, C6, A#5, C6, A#5, G#5, G#5, G#5, G#5, G#5, A#5, C6, D#6, C6, A#5, C6, A#5, G#5, G#5, G#5, G#5, G#5, A#5, C6, D#6, C6, A#5, C6, A#5, G#5] with interval [0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.0625, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.5, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.625, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.625, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.625, 0.5, 0.5, 0.5, 0.875, 0.25, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.06302083333333333]
track 8 channel 7 Channel 8 | instrument: Acoustic Guitar (nylon) | start time: 1.4791666666666667 | [F3, G#3, C4, F4, C4, G#4, G4, A#3, G4, F4, G#3, F3, G#3, C4, F4, C4, G#3, G3, F3, D#3, A#2, C3, C#3, F3, G#3, C#4, F3, G#3, C#4, D#4, F4, G#4, F4, C#3, F3, G#3, C#4, G#3, C#4, F4, G#4, A#4, C#5, A#4, F3, A#3, C4, D#4, C4, A#3, F3, A#3, C4, D#4, C4, A#3, F3, A#3, C4, D#4, C4, A#3, F3, A#3, C4, D#4, C4, A#3, F3, A#3, C4, D#4, C4, A#3, F3, A#3, G#4, G#4, F5, G#4, G4, G4, F5, G4, F4, F4, C5, F4, D#4, D#4, C5, D#4, D4, D4, A#4, D4, D4, F4, A#4, D4, C#4, F4, G#4, C#5, D#4, G4, A#4, D#5, G#4, G#4, F5, G#4, G4, G4, F5, G4, F4, F4, C5, F4, D#4, D#4, C5, D#4, D4, D4, A#4, D4, D4, F4, A#4, D4, C#4, F4, G#4, C#5, D#4, G4, A#4, D#5, G#4, G#4, F5, G#4, G4, G4, F5, G4, F4, F4, C5, F4, D#4, D#4, C5, D#4, D4, D4, A#4, D4, D4, F4, A#4, D4, C#4, F4, G#4, C#5, D#4, G4, A#4, D#5, G#4, G#4, F5, G#4, G4, G4, F5, G4, F4, F4, C5, F4, D#4, D#4, C5, D#4, D4, D4, A#4, D4, D4, F4, A#4, D4, C#4, F4, G#4, C#5, D#4, G4, A#4, D#5] with interval [0.010416666666666666, 0.010416666666666666, 0.010416666666666666, 1.46875, 0.1875, 0.1875, 0.1875, 0.1875, 0.1875, 0.1875, 0.375, 0.010416666666666666, 0.010416666666666666, 0.010416666666666666, 1.46875, 0.25, 0.125, 0.1875, 0.25, 0.25, 0.1875, 0.25, 0.010416666666666666, 0.010416666666666666, 0.010416666666666666, 1.46875, 0.1875, 0.1875, 0.1875, 0.1875, 0.1875, 0.1875, 0.375, 0.010416666666666666, 0.010416666666666666, 0.010416666666666666, 1.46875, 0.25, 0.125, 0.1875, 0.25, 0.25, 0.1875, 0.25, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 0.09375, 1.09375, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.06302083333333333]
track 9 channel 8 Channel 9 | instrument: Bright Acoustic Piano | start time: 17.229166666666664 | [C4, G#3, G#3, G3, G3, F3, F3, D#3, D#3, D3, D3, D3, D3, C#3, C#3, D#3, D#3, G#3, G#3, G3, G3, F3, F3, D#3, D#3, D3, D3, D3, D3, C#3, C#3, D#3, D#3, G#2, F3, C3, F3, G#2, F3, C3, F3, G2, F3, C3, F3, G2, F3, C3, F3, F2, C3, F2, F3, F2, F3, C3, F3, D#2, F3, C3, F3, D#2, F3, C3, F3, D2, A#2, D2, D3, A#2, D3, D2, D3, D2, D3, A#2, D3, D2, D3, A#2, D3, C#2, G#2, C#3, G#2, C#2, G#2, C#3, G#2, D#2, A#2, D#3, A#2, D#2, D#3, A#2, G2, G#2, F3, C3, F3, G#2, F3, C3, F3, G2, F3, C3, F3, G2, F3, C3, F3, F2, C3, F2, F3, F2, F3, C3, F3, D#2, F3, C3, F3, D#2, F3, C3, F3, D2, A#2, D2, D3, A#2, D3, D2, D3, D2, D3, A#2, D3, D2, D3, A#2, D3, C#2, G#2, C#3, G#2, C#2, G#2, C#3, G#2, D#2, A#2, D#3, A#2, D#2, D#3, A#2, G2, pitch bend up by 0.0 cents starts at 17.229166666666668, pitch bend down by 3.125 cents starts at 17.322916666666668, pitch bend down by 6.25 cents starts at 17.354166666666668, pitch bend down by 9.375 cents starts at 17.375, pitch bend down by 12.5 cents starts at 17.385416666666668, pitch bend down by 15.625 cents starts at 17.395833333333332, pitch bend down by 18.75 cents starts at 17.40625, pitch bend down by 21.875 cents starts at 17.411458333333332, pitch bend down by 25.0 cents starts at 17.416666666666668, pitch bend down by 31.25 cents starts at 17.427083333333332, pitch bend down by 34.375 cents starts at 17.432291666666668, pitch bend down by 37.5 cents starts at 17.4375, pitch bend down by 43.75 cents starts at 17.442708333333332, pitch bend down by 50.0 cents starts at 17.447916666666668, pitch bend down by 53.125 cents starts at 17.453125, pitch bend down by 62.5 cents starts at 17.458333333333332, pitch bend down by 68.75 cents starts at 17.463541666666668, pitch bend down by 78.125 cents starts at 17.46875, pitch bend down by 87.5 cents starts at 17.473958333333332, pitch bend up by 0.0 cents starts at 17.479166666666668] with interval [0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.25, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.0005208333333333333, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
track 10 channel 12 Channel 13 | instrument: Acoustic Grand Piano | start time: 1.4791666666666667 | [F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, A#4, C5, D#5, C5, A#4, F4, G4, G#4, G#4, C5, G#4, C5, G4, C5, G4, C5, F4, C5, F4, C5, D#4, C5, D#4, C5, D4, A#4, D4, A#4, D4, A#4, D4, F4, G#4, A#4, C#4, G#4, C#4, G#4, D#4, G4, A#4, D#5, F4, G4, A#4, D#4, G4, G#4, C5, G#4, C5, G4, C5, G4, C5, F4, C5, F4, C5, D#4, C5, D#4, C5, D4, A#4, D4, A#4, D4, A#4, D4, F4, G#4, A#4, C#4, G#4, C#4, G#4, D#4, G4, A#4, D#5, F4, G4, A#4, D#4, G4, G#4, C5, G#4, C5, G4, C5, G4, C5, F4, C5, F4, C5, D#4, C5, D#4, C5, D4, A#4, D4, A#4, D4, A#4, D4, F4, G#4, A#4, C#4, G#4, C#4, G#4, D#4, G4, A#4, D#5, F4, G4, A#4, D#4, G4, G#4, C5, G#4, C5, G4, C5, G4, C5, F4, C5, F4, C5, D#4, C5, D#4, C5, D4, A#4, D4, A#4, D4, A#4, D4, F4, G#4, A#4, C#4, G#4, C#4, G#4, D#4, G4, A#4, D#5, F4, G4, A#4, D#4, G4] with interval [0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.75, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0.0625, 0.1875, 0.125, 0.125, 0.0625, 0.0625, 0.0625, 0.0625, 0, 0.0625, 0.0625, 0, 0.06302083333333333]
```

## Added support for lowercase note names

In April 2021, support for lowercase names was added. Now the latest version of musicpy can write lowercase names when building any music type, and it works fine, for example

```python
a = note('A', 5)
a = note('a', 5)

b = note('Gb', 5)
b = note('gb', 5)

c = N('A6')
c = N('a6')

d = chd('Bb3', 'm11')
d = chd('bb3', 'm11')

e = C('Bbm11', 3)
e = C('bbm11', 3)

f = S('A major')
f = S('a major')

g = chord('C5, Eb5, G5, A#5, D#6, Bb6, F5')
g = chord('c5, eb5, g5, a#5, d#6, bb6, f5')
```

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

## Added the ability to read other types of midi messages

Now, in addition to the types of midi messages already defined in musicpy (including `tempo`, `pitch_bend`, `pan`, `volume`), musicpy can now read more other types of midi messages when reading midi files are stored in the property `other_messages`, which is a list of `other_messages`. `other_messages` will generally only be read for chord type and piece type.

You can also set `other_messages` to put other midi messages you want to write into the `other_messages` list when building chord type and piece type.
When using the `play` or `write` functions, the midi messages stored there will be written by default.

When using the `read` function, if you choose to return the chord type, then `other_messages` will be added to the chord type attribute, so that if you don't want other midi messages, then you can read them and then add the `other_messages` to the chord type attribute. If you don't want other midi messages, you can clear the `other_messages` of the chord type using the `clear` method of the list, e.g. `a.other_messages.clear()`.

If you choose to return the track type, then `other_messages` will be added to the chord type of each track, and the other midi messages of all the tracks will be merged as a whole `other_messages` and added to the track type property. When extracting a track for a read track type, the `content` of the extracted track type (which is a chord type) will also have the `other_messages` added during the previous read.

Since the other midi messages defined in musicpy includes `program_change`, that is, information about changing the instrument, if you modify the instrument of the piece type or track type, it is very likely that the instrument will not change after writing to the midi file because `other_messages` has the information of `program_change`. You can set the `nomsg` parameter in the `play` and `write` functions to True to ignore the `other_messages` (i.e., no writing), which will allow the instrument to change. Or you can clear the list of `other_messages`. If you still want to keep the other midi messages in `other_messages`, you can remove the midi messages in `other_messages` that are of type 'program_change', e.g. `a.other_messages = [i for i in a if type(i) ! = program_change]`

When using the `play` function or the `write` function, when the chord type or the piece type (or other music theory type) written does not have the `other_messages` attribute or the list of `other_messages` is empty/None, you can specify the `msg` parameter and it will write the midi messages in the list of `msg` parameters. If the written piece type has the attribute `other_messages` and is not empty/None, it will write the piece type's own `other_messages`, and the `msg` argument of the `play` function or `write` function will be ignored.

If you don't want to write any `other_messages`, then you can set the `nomsg` parameter to True (the default is False), which will ignore the `other_messages` of the incoming piece type and the `other_messages` of the specified `msg` parameter.

### Other types of midi messages currently defined by musicpy

The types of other midi messages are standardized on General MIDI.
Most of the midi message types have three parameters `track` (track number, starting from 0), `channel` (channel number, starting from 0), `time` (start time, starting from 0, in bars), they are all used in the same way, so they are not described below.

1. controller event  
   controller_event(track=0,
                 channel=0,
                 time=0,
                 controller_number=None,
                 parameter=None)

* controller_number: the number of the controller event
* parameter: the parameter of the controller event

2. copyright event  
   copyright_event(track=0, time=0, notice=None)

* notice: the content of the copyright declaration, string

3. key signature event  
   key_signature(track=0,
              time=0,
              accidentals=None,
              accidental_type=None,
              mode=None)

* accidentals: the number of accidentals in the key, integer
* accidental_type: The type of the ascending (SHARPS) or descending (FLATS) horn used in the tune.
* mode: modulation, you can specify MAJOR or MINOR

4. sysex event  
   sysex(track=0, time=0, manID=None, payload=None)

* manID: manufacturer's ID
* payload: actual data (load), must be packed in binary value

5. text event  
   text_event(track=0, time=0, text='')

* text: text written, string

6. time signature event  
   time_signature(track=0,
               time=0,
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
                time=0,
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
    time=0,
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
            time=0,
            bank=None,
            time_order=False)

* bank: tuning group number (0 - 127)
* time_order: Whether to order component events in chronological order

10. tuning program event  
    tuning_program(track=0,
               channel=0,
               time=0,
               program=None,
               time_order=False)

* program: the tuning program number (0 - 127)
* time_order: Whether to order component events in chronological order

11. channel pressure event  
    channel_pressure(track=0, channel=0, time=0, pressure_value=None)

* pressure_value: channel pressure (0 - 127)

12. program change event  
    program_change(track=0, channel=0, time=0, program=0)

* program: program number (0 - 127)

13. track name event  
    track_name(track=0, time=0, name='')

* name: name assigned to the track, string

### You can use the event function to generate any other types of midi messages

You can use the `event` function to get any other types of midi messages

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
When you write the chord type and piece type to the midi file, the midi messages of the changed temperament will be written to the midi file as well.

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

## Improvement of the function to clear tempo changes and pitch bends for chord type and piece type

The `clear_tempo` function and the `clear_pitch_bend` function for chord type and piece type now have a `cond` parameter, and you can specify a conditional function (the lambda function is recommended) as a filter for the velocity change and pitch bend information you want to clear, the conditional function describes the conditions that the messages you want to clear needed to satisfy, and will be cleared if the conditional function returns True.

```python
# Clear the velocity change and bend information for chord type, using the cond argument, analogous to the piece type
a.clear_tempo(cond=lambda s: s.start_time == 1 and s.bpm == 120)
a.clear_pitch_bend(cond=lambda s: s.start_time == 1 and s.value == 0)
```

## Stop all currently playing sounds

You can use the `stopall` function to stop all currently playing sounds, specifically the sounds played by the `play` function.

```python
play(C('C') % 8)
stopall() # Stop the currently playing sound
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
semitone = halfstep = 1
wholetone = wholestep = tone = 2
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
