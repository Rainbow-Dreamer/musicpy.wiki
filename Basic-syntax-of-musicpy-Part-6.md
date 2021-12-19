## Contents
- [Unify all sharp and flat signs of notes of a chord type](#Unify-all-sharp-and-flat-signs-of-notes-of-a-chord-type)
- [Re-quantize the chord type with note length and note interval according to the tempo change inside](#Re-quantize-the-chord-type-with-note-length-and-note-interval-according-to-the-tempo-change-inside)
- [Merge a piece type into a chord type](#Merge-a-piece-type-into-a-chord-type)
- [When reading a midi file with all the notes of different instruments in one midi track, how to convert it to a piece type](#When-reading-a-midi-file-with-all-the-notes-of-different-instruments-in-one-midi-track-how-to-convert-it-to-a-piece-type)
- [New attribute of piece name and BPM display for piece type](#New-attribute-of-piece-name-and-BPM-display-for-piece-type)
- [Added support for lowercase note names](#Added-support-for-lowercase-note-names)
- [Added support for adjusting the left and right mix position of a track and the overall volume of a track](#Added-support-for-adjusting-the-left-and-right-mix-position-of-a-track-and-the-overall-volume-of-a-track)
- [Added track type](#Added-track-type)
- [Calculating the range of bars between two indices in a chord type](#Calculating-the-range-of-bars-between-two-indices-in-a-chord-type)
- [Extracting real-time tempo changes or pitch bends in a chord type](#Extracting-real-time-tempo-changes-or-pitch-bends-in-a-chord-type)

## Unify all sharp and flat signs of notes of a chord type
```python
# Let's say a chord type has notes C5, Eb5, G5, A#5, D#6, Bb6, F5 (a random melody).
# If we want to unify the notes with a rising and falling sign,
# convert all the notes with a falling sign to the equivalent of the notes with a rising sign in pitch
# that is, C5, D#5, G5, A#5, D#6, A#6, F5, then we can write
a = chord('C5, Eb5, G5, A#5, D#6, Bb6, F5')
>> print(a)
[C5, Eb5, G5, A#5, D#6, Bb6, F5] with interval [0, 0, 0, 0, 0, 0, 0, 0]
a = a.standard_notation()
>> print(a)
[C5, D#5, G5, A#5, D#6, A#6, F5] with interval [0, 0, 0, 0, 0, 0, 0, 0, 0]
```

## Re-quantize the chord type with note length and note interval according to the tempo change inside
For example, now we have a chord type that holds a piece with some tempo types (tempo change types), i.e. different parts of a piece will have different tempos. If we want to unify the tempo of the whole piece, but still want to keep the different tempos of the previous parts, then we need to re-quantize the different tempos of each part in proportion to the tempo we want to unify If we want to unify the tempo of the whole piece, but still want to keep the different tempo of the previous parts, then we need to recalculate the note length and note spacing of each part in proportion to the different tempo of each part relative to the desired unified tempo. In some classical music midi files, there are many complex, frequent, fast and subtle tempo changes, and unifying the tempo of the whole piece can facilitate the music theory processing afterwards, because unifying the tempo is equivalent to recalculating the note lengths and note intervals of each part to the actual equivalent of the relatively unified tempo. The note lengths and note intervals of each tempo are recalculated to their actual equivalents, which facilitates algorithmic processing during the analysis of the music theory (since there is no need to consider the actual playing time changes due to tempo changes in each part)
```python
# Use the built-in function normalize_tempo to re-quantize notes according to the tempo change type stored in a chord type.
# The normalize_tempo function supports both chord types (chord types) and piece types (piece types)
a = read('example.mid', mode='all', to_piece=True) # a is the piece type converted to after reading the midi file example.mid
a.normalize_tempo() # parameter bpm, default value is None, if bpm is None, use the tempo parameter that comes with the piece type
a.normalize_tempo(100) # set bpm to 100, unify bpm to 100 for the whole piece, re-quantize each part of the notes

bpm, b, start_time = read('example.mid', mode='all', merge=True) # b is the chord type after reading the midi file example.mid and merging all the tracks
b.normalize_tempo(bpm=100, start_time=0) # The bpm parameter is the tempo you want to normalize, and the start_time parameter is the time in bars when the chord type starts playing, the default is 0
# Here we unify the speed of the chord type b to 100 BPM
```
## Merge a piece type into a chord type
Sometimes we need to merge all the notes of a piece type, i.e. a music theory type with many 
different tracks and many different instruments, into one chord type, to facilitate the 
manipulation of some editing and music theory functions (since many music theory functions are unique to chord types), 
then we can use the built-in function `merge` of the piece type.
```python
a = read('example.mid', mode='all', to_piece=True) # a is the piece type to convert to after reading
# the midi file example.mid

a.merge(add_labels=True, add_pan_volume=False)

# add_labels: when set to True, adds a new attribute track_num to each note of each track of the
# piece type with the value of index of the current channel, index is the current number of channels
# starting with 0 for the first channel, and track_num can be called later for each note in each channel,
# you can record which channel the notes came from before the merging

# add_pan_volume: When set to True, the pan and volume messages will be converted to MIDI CC messages,
# and stored in other_messages in the returned chord type

bpm, b, start_time = a.merge()
# Use the built-in function merge of the piece type to get the tuple of
# (bpm, merged chord type, start_time), with the start_time in bars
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

a = read('th06_01.mid', mode='all', to_piece=True, split_channels=True)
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

## New attribute of piece name and BPM display for piece type
When building a piece type, you can use the name parameter to set the name of the piece type, that is, the piece name.
In the second line, the BPM of the piece will be displayed.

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

## Added support for adjusting the left and right mix position of a track and the overall volume of a track
When you build a piece type, each track has its own individual instrument and you want to adjust the left and right channel placement of each track.  
For example, for track 1 I want to move the channel to the very left side, for track 2 I want to stay in the middle, and for track 3 I want to move to the slightly right side.  
At this point you can use the built-in function `add_pan` of type piece to set the left and right channel mix position for the specified track.  
The pan type is a special type used to store the left and right channel mix positions.
### The composition of pan type
```python
pan(value, start_time=0, mode='percentage', channel=None, track=None)
```
- value: When mode == 'percentage', value refers to the percentage of the left and right channels, and the value is an integer or decimal number from 0 to 100, indicating 0% to 100%, 0% means the leftmost channel, 100% means the rightmost channel, and 50% means right in the middle. When mode == 'value', value refers to the value of MIDI CC 10, which is the value of the pan position message, from 0 to 127, the value is a positive integer, also from the leftmost channel to the rightmost channel.
- start_time: the time, in bars, when the left and right channel mixes start to adjust
- mode: used to set the unit of value
- channel: MIDI channel number
- track: MIDI track number
```python
a = piece([A, B, C, D], [1, 47, 35, 2], 150, [0, 2, 2, 8]) # a is a piece type
a.add_pan(value, ind, start_time=0, mode='percentage') # value, start_time, mode are all construction parameters for the corresponding pan type,
# ind is the index of the track you want to add to the left/right mix, with 0 as the first track
```

If you want to adjust the overall volume level of a given track, i.e. the angle of the volume knob of one of the tracks in the sequencer, you can use the built-in function `add_volume` of type piece to set the overall volume level for the specified track.  
The volume type is used to store the overall volume level of a track.
### The composition of volume type
```python
volume(value, start_time=0, mode='percentage', channel=None, track=None)
```
- value: When mode == 'percentage', value refers to the overall volume as a percentage, with values ranging from 0 to 100 as integers or decimals, indicating 0% to 100%, 0% means minimum volume (mute), 100% means maximum volume, and 50% means right in the middle. When mode == 'value', value refers to the value of MIDI CC 7, which is the value of the volume message, from 0 to 127, value is a positive integer, also from the smallest overall volume (mute) to the largest overall volume.
- start_time: the time, in bars, when the left and right channel mixes start to adjust.
- mode: used to set the unit of value
- channel: MIDI channel number
- track: MIDI track number
```python
a = piece([A, B, C, D], [1, 47, 35, 2], 150, [0, 2, 2, 8]) # a is a piece type
a.add_volume(value, ind, start_time=0, mode='percentage') # value, start_time, mode are all construction parameters for the volume type,
# ind is the index of the track you want to add to the overall volume adjustment, with 0 as the first track
```

In addition, when building the piece type, two new parameters `pan` and `volume` have been added, which can be used to set the left and right channel mixes and the overall volume level of each track. The values of both parameters are a list with the pan/volume types as elements, which represents the pan/volume settings of each track. If not set, the default value is None, which will be converted to a list of empty lists when building the piece type, with the number of elements being the number of tracks contained in the constructed piece type. When you pass in the pan/volume list when constructing a piece type, the pan/volume of each track could be a single pan/volume type or a list of pan/volume types.

Note: If you want to set the value of the pan and volume parameters, make sure the number of elements in the list is exactly the same as the number of tracks, and if there are some tracks you don't want to set, you can write an empty list in that track's place.

## Added track type
The piece type can contain several different tracks. The new track types currently added represent the information contained in each track, including chord type, instrument type, start time, tempo (bpm), pan and volume, etc.

### The composition of track type
```python
track(content,
      instrument=1,
      start_time=0,
      channel=None,
      track_name=None,
      pan=None,
      volume=None,
      bpm=120,
      name=None,
      sampler_channel=None)
```
- content: chord type, the content of the track type
- instrument: the instrument type
- start_time: the start time of the track
- channel: the channel number
- track_name: the name of the track
- pan: the pan of the track
- volume: the volume of the track
- bpm: the tempo (BPM)
- name: the name of the piece the track belongs to
- sampler_channel: the sampler channel number the track corresponds to in sampler module


The `__getitem__` built-in function of the piece type (that is, the syntax of `a[index]`, where a is the track type and index is the index of the track, with 0 being the first track) now returns the track type (track type). It has the same complete information as the piece type and can be used to extract type information.  
In the build function, the track type can now also be passed as a parameter to build the track type.  
Now when displaying the piece type and track type, it will show at the beginning whether the currently displayed music type is a piece type or a track type, as follows: `[piece]` for the piece type and `[track]` for the track type.
```python
A1, B1, C1, D1 = [C('C') for i in range(4)]
a = piece([A1, B1, C1, D1], [1, 47, 35, 2], 150, [0, 2, 2, 8], name='demo') # a is a piece type (track type)
print(a)
>> [piece] demo
    BPM: 150
    track 1 | instrument: Acoustic Grand Piano | start time: 0 | [C4, E4, G4] with interval [0, 0, 0]
    track 2 | instrument: Orchestral Harp | start time: 2 | [C4, E4, G4] with interval [0, 0, 0]
    track 3 | instrument: Electric Bass (pick) | start time: 2 | [C4, E4, G4] with interval [0, 0, 0]
    track 4 | instrument: Bright Acoustic Piano | start time: 8 | [C4, E4, G4] with interval [0, 0, 0]

print(a[0]) # Print out the first track
>> [track] demo
    BPM: 150
    instrument: Acoustic Grand Piano | start time: 0 | [C4, E4, G4] with interval [0, 0, 0]

c = build(track(A1, 1, 0),
          track(B1, 1, 2),
          track(C1, 47, 2),
          track(D1, 35, 8),
          bpm=150,
          name='demo') # Use the build function to build the piece type, you can pass any number of track types as parameters

b = track(C('D'), 5, 12)
a.append(b) # Track types can be added to a track type using the track type's built-in function append. this line adds track type b to track type a
print(a)
>> [piece] demo
    BPM: 150
    track 1 | instrument: Acoustic Grand Piano | start time: 0 | [C4, E4, G4] with interval [0, 0, 0]
    track 2 | instrument: Orchestral Harp | start time: 2 | [C4, E4, G4] with interval [0, 0, 0]
    track 3 | instrument: Electric Bass (pick) | start time: 2 | [C4, E4, G4] with interval [0, 0, 0]
    track 4 | instrument: Bright Acoustic Piano | start time: 8 | [C4, E4, G4] with interval [0, 0, 0]
    track 5 | instrument: Electric Piano 1 | start time: 12 | [D4, F#4, A4] with interval [0, 0, 0]

# The track type can also be played separately, also using the play function, if the track type has a set tempo.
# then use the tempo of the track type, otherwise set the tempo according to the bpm parameter of the play function
play(b)
b.play()
```
A track type (track type) is a type that can store information about a track individually, and can be added to a piece type, and a piece type is composed of several different tracks, although the data structure is not implemented as a collection of track types, but as a summary of the same kind of information for each of the multiple tracks, but I have implemented a track type that can be added to a music function, and a way to extract any track from a track type and rebuild it into a track type, and the track types themselves can be played separately. The build function allows you to pass any number of track types to be built into a track type.

The track types represent the information contained in each track, including chord type, instrument type, start time, tempo (bpm), pan and volume, etc.

## Calculating the range of bars between two indices in a chord type
Using the built-in function `count_bars` of a chord type, you can calculate the range of bars between two indices, for example, if there is a chord type with 100 notes.  
We want to calculate the range of bars between the 2nd note and the 10th note, i.e. the range that starts with the number of bars where the 2nd note is and ends with the number of bars where the 10th note is.  
Or maybe we want the number of bars (the range of bars) that pass between the 2nd note and the 10th note. We can write it like this.

```python
count_bars(ind1, ind2, bars_range=True)
# ind1, ind2 is the index (the first note) of the beginning and ending note, as an integer
# ind1 is the index of the first note, and bars_range is True, which returns the range of bars as a list [number of starting bars, number of ending bars]
# False returns the length of the bars elapsed between the two indices, the value is a numeric value
a = chord('A5, B5, C6, G5, G#5, ...') % (duration, interval) # chord a has 100 notes
bar_length = a.count_bars(2, 10)
print(bar_length)
>>> [1.5, 7.5]
bar_length = a.count_bars(2, 10, False)
print(bar_length)
>>> 6
# The values here are for example only
```
## Extracting real-time tempo changes or pitch bends in a chord type
Using the built-in function `split` of a chord type, you can extract any music theory type contained in a chord type, i.e. from the list of notes of the chord type.  
This function makes it easy to extract note types, tempo types, pitch_bend types, and other musical types from a chord type by passing in the type name.
```python
split(return_type, get_time=False, sort=False)
# return_type is the musicpy data structure you want to extract, and the return value is the chord type consisting of this music theory type contained in the list of notes in the specified chord type.
# get_time is True to calculate the start time for a tempo type or a pitch_bend type that does not have a specified start time, and to specify the start time.
# sort is True to sort the tempo types or pitch_bend types in order of their start times.
a = chord(['A5', 'B5', 'C5', tempo(150), 'D5', pitch_bend(50), 'E5', 'F5', tempo(170)])
print(a.split(tempo))
>>> [tempo change to 150, tempo change to 170] with interval [0, 0]
print(a.split(pitch_bend))
>>> [pitch bend up by 50.0 cents] with interval [0]
print(a.split(note))
>>> [A5, B5, C5, D5, E5, F5] with interval [0, 0, 0, 0, 0, 0, 0]
# The chord type returned is the set of music types you want to extract and can be used as a list.
```
## Next chapter [Basic syntax of musicpy Part 7](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-7)

