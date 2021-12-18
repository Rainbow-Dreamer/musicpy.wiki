## This section I will talk about some new features added in the beginning of 2021 (date of typing now: 2021/2/2)
## Contents
- [Inserting real-time tempo changes into a piece](#Inserting-real-time-tempo-changes-into-a-piece)
- [Inserting real time pitch bends, glissandos, and vibrato changes into a piece](#Inserting-real-time-pitch-bends-glissandos-and-vibrato-changes-into-a-piece)
- [Another way to set the volume of a chord type](#Another-way-to-set-the-volume-of-a-chord-type)
- [You can use the setvolume method to set the volume of a chord type](#You-can-use-the-setvolume-method-to-set-the-volume-of-a-chord-type)
- [Reading midi files will now also read tempo change and pitch bend messages](#Reading-midi-files-will-now-also-read-tempo-change-and-pitch-bend-messages)
- [Removing all types of a chord type except note types](#Removing-all-types-of-a-chord-type-except-note-types)
- [Read a midi file converted to a piece type (with instrument information for each midi channel)](#read-a-midi-file-converted-to-a-piece-type-with-instrument-information-for-each-midi-channel)
- [Get the chord type according to the guitar's fret count and guitar tuning standard](#Get-the-chord-type-according-to-the-guitars-fret-count-and-guitar-tuning-standard)
- [List of piece type editing operations](#List-of-piece-type-editing-operations)
- [Calculate the actual playing time of a chord type according to the specified BPM](#Calculate-the-actual-playing-time-of-a-chord-type-according-to-the-specified-BPM)
- [Slicing chord types by range of bars](#Slicing-chord-types-by-range-of-bars)
- [Calculate the total number of bars of a chord type](#Calculate-the-total-number-of-bars-of-a-chord-type)
- [Slice chord types according to the range of realistic playing times](#Slice-chord-types-according-to-the-range-of-realistic-playing-times)
- [Extract the first n bars of a chord type](#Extract-the-first-n-bars-of-a-chord-type)
- [Extract the part of a chord type for a particular bar](#Extract-the-part-of-a-chord-type-for-a-particular-bar)
- [Extract the contents of each bar of a chord type](#Extract-the-contents-of-each-bar-of-a-chord-type)
- [Count the number of occurrences of a note name within a chord type](#Count-the-number-of-occurrences-of-a-note-name-within-a-chord-type)
- [Get the most occurrences of a chord type](#Get-the-most-occurrences-of-a-chord-type)

## Inserting real-time tempo changes into a piece
You can use tempo types to insert into a chord type, and you can set the exact position where the tempo type is inserted.  
It is also possible to directly follow the position of the insertion as the position of the tempo change. Inserting a real-time tempo change allows you to dynamically change the tempo of your piece.
### The composition of tempo type
```python
tempo(bpm, start_time=None, channel=None, track=None)
```
- bpm: the speed of the piece you want to change to
- start_time: the time at which you want to change position, in bars, can be an integer, decimal or fraction, can be unset, default is None. If start_time is not set, the start_time will be the exact position of the chord type tempo is inserted into
- channel: MIDI channel number
- track: MIDI track number

### The tempo type is inserted into the chord type
Just insert the tempo type as a note type into the chord type.
```python
a = chord(['C5', 'D5', 'E5', tempo(150), 'F5', 'G5', 'A5', 'B5', 'C6']) % (1/8,1/8)
play(a, 80)
# The chord type a will be played at 80 BPM from the beginning to E5, and 150 BPM thereafter
```

### Set start_time to choose where to start the tempo change
```python
a = chord(['C5', 'D5', 'E5', 'F5', 'G5', 'A5', 'B5', tempo(150, 0.5)]) % (1/8,1/8)
play(a, 80)
# Chord type a will play at 80 BPM from the beginning to bar 0.5, and 150 BPM thereafter (starting with bar 0)
```

### Syntax for tempo type construction written in a string
```python
a = chord('C5, D5, E5, tempo;150, F5, G5, A5, B5, C6') % (1/8,1/8)
a = chord('C5, D5, E5, F5, G5, A5, B5, C6, tempo;150;1.5') % (1/8,1/8)
# Note that since the tempo type is not a note type per se, but just a message informing of a change in tempo, in the syntax written in a string
# There is no syntax for setting the length, interval, etc. of the note type using parentheses, e.g. tempo;150(.8;.) This will not work.
```

## Inserting real time pitch bends, glissandos, and vibrato changes into a piece
You can use the pitch_bend type to insert into a chord type, which can change the pitch of a note in a fragment in real time, and can change the pitch very subtly.
When constructing the pitch_bend type, three different units can be selected using the mode parameter:
* semitone (any integer, decimal or fraction between -2 and 2, not including -2 and 2 itself)
* cent (1 semitone = 100 cents, any integer, decimal or fraction between -200 and 200, not including -200 and 200 itself, cent is the default unit)
* midi pitch bend value (any integer between -8192 and 8192, not including -8192 and 8192 itself)
### The composition of pitch_bend type
```python
pitch_bend(value, start_time=None, mode='cents', channel=None, track=None)
```
- value: the amount of pitch change of the note
- start_time: the position of the pitch change of the note in bars, if not set, the exact position of the pitch_bend type inserted into the chord type
- mode: mode == 'cents' selects cents as unit, default value, mode selects cents as unit if not set; mode == 'semitones' selects semitones as the unit; mode == 'values' selects midi pitch bend values as the unit
- channel: MIDI channel number
- track: MIDI track number

### pitch_bend type is inserted into the chord type
Just insert pitch_bend type as a note type into the chord type
```python
a = chord(['C5', 'D5', 'E5', pitch_bend(30), 'F5', 'G5', 'A5', 'B5', 'C6']) % (1/8,1/8)
play(a, 80)
# The chord type a will be played at normal pitch from the beginning to E5, and the notes after that will be played 30 cents higher (that's 0.3 semitones)
```

### Set time to choose where to start changing the pitch of the notes
```python
a = chord(['C5', 'D5', 'E5', 'F5', 'G5', 'A5', 'B5', pitch_bend(30, 0.5)]) % (1/8,1/8)
play(a, 80)
# The chord type a will be played at normal pitch from the beginning to bar 0.5, and subsequent notes will be played at a pitch of 30 cents (that is, 0.3 semitone) (with bar 0 as the beginning)
```

### Syntax for pitch_bend type construction written in a string
```python
a = chord('C5, D5, E5, pitch;30, F5, G5, A5, B5, C6') % (1/8,1/8)
a = chord('C5, D5, E5, F5, G5, A5, B5, C6, pitch;30;1.5') % (1/8,1/8)
a = chord('C5, D5, E5, F5, G5, A5, B5, C6, pitch;1.37;1.5;semitones') % (1/8,1/8)
# Note that since the pitch_bend type is not a note type per se, but just a message informing of a change in pitch of a note, in the syntax written in a string
# There is no syntax for setting the length, interval, etc. of a note type using parentheses, e.g. pitch_bend;30(.8;.) This does not work.
# In syntax written in a string, the mode argument is the third argument, after value and start_time, and the next two arguments are channel and track
```

## Another way to set the volume of a chord type
```python
## You can use the setvolume method to set the volume of a chord type
a = C('Emaj7')
a.setvolume(80)
# You can also use the set function or the advanced syntax % to set the volume as the third argument after the first note length and interval
a = a.set(1/8,1/8,80)
a = a % (1/8,1/8,80)
```

## Reading midi files will now also read tempo change and pitch bend messages
In the current version of musicpy, when reading a midi file with the `read` function, it also reads the real-time tempo change and pitch bend messages of the midi file.  
It is converted to tempo type and pitch_bend type, and the time of occurrence parameter is stored in the information, so that when the `play` function is used again to play  
chord type after reading the midi file, it will reproduce exactly the real time tempo changes and pitch bends of the original midi file.

## Removing all types of a chord type except note types
If you want to keep only the note types of a chord type and remove all other types (such as tempo types, pitch_bend types, etc.)  
then you can use the built-in function `only_notes`.
```python
bpm, a, start_time = read('example.mid')
a = a.only_notes()
```

## Read a midi file converted to a piece type (with instrument information for each midi channel)
The `read` function now has the ability to convert each midi channel's instrument type and notes, tempo changes, pitch bends, etc. into a piece type when reading the midi file. The converted piece type stores the names of all the midi channels, the midi channel number, the notes, the instrument type, the start time, the tempo, and any tempo changes and pitch bends messages can be edited using all functions of musicpy's music theory system.
```python
# Set the to_piece parameter to True and the mode parameter to 'all' to convert the entire midi file to a piece type
a = read('example.mid', mode='all', to_piece=True)
```

## Get the chord type according to the guitar's fret count and guitar tuning standard
You can use the `guitar_chord` function to get the chord type by the number of frets of the guitar's 6 strings and the guitar's string standard (which can be left unset, the default is the standard 6 string guitar tuning)
```python
guitar_chord(frets,
             return_chord=False,
             tuning=['E2', 'A2', 'D3', 'G3', 'B3', 'E4'],
             duration=0.25,
             interval=0,
             **detect_args)
# frets: A list of the number of frets from the lowest to the highest note of the 6 strings of your guitar, the number of frets is an integer, if it is an empty string write 0, if it is a non-playing string write None
# return_chord: Whether or not to return the chord type, if False it will determine what chord is played by the number of frets you pressed and return the specific chord name, default is False.
# tuning: the tuning of the guitar, the default value is the standard tuning of a 6-string guitar, you can also customize the tuning of your guitar
# duration: a list of note lengths for the type of chord returned
# interval: A list of note intervals for the chord type
# detect_args: parameters to determine the specific type of chord, i.e. parameters of the detect function, set by keyword parameters

# For example, if a standard guitar C major triad in the first three frets is 3 frets on the 5th string, 2 frets on the 4th string, 3 frets on the 3rd string, 1 frets on the 2nd string, and 1 frets on the 1st string, then you can write
>> guitar_chord([None, 3, 2, 0, 1, 0], True)
[C3, E3, G3, C4, E4] with interval [0, 0, 0, 0, 0, 0]
>> guitar_chord([None, 3, 2, 0, 1, 0])
'Cmajor'
```

## List of piece type editing operations
The piece type (piece type) can store information about a whole song with several different instruments and different midi channels.  
In addition to editing the chord type of any midi channel in a piece type, you can also edit the chord type of the whole piece type.  
You can also do a lot of editing on the whole genre level.
```python
# First build a piece type, A1, B1, C1, D1 are all chord types already written
a = piece(tracks=[A1, B1, C1, D1],
          instruments_list=[1, 35, 1, 49],
          bpm=150,
          start_times=[0, 8, 8, 16],
          channels=[0,1,9,2],
          track_names=['piano', 'electric bass', 'drums', 'strings'])

# If you want to repeat this track type exactly n times, then you can write
b = a | n

# If you want to copy and paste all midi channels of this instrument type n times, then you can write
b = a * n
b = a % n
# The chord types are written in different add modes, see the symbolic logic of the chord types

# You can use the index value to see the information of a channel of a piece type, 1 as the first channel
# Using the syntax of a[n] you can get the nth track type
>>> a[1]
[track] 
BPM: 150
channel 0 piano | instrument: Acoustic Grand Piano | start time: 0 | [C4, E4, G4, B4] with interval [0, 0, 0, 0]

# Use the syntax of a(n) to get a list with the chord type, instrument, BPM, start time,
# channel number, track name, channel pan, channel volume of the nth midi channel
>>> a(1)
[[C4, E4, G4, B4] with interval [0, 0, 0, 0], 'Acoustic Grand Piano', 150, 0, 0, 'piano', [], []]

# Raise/lower the whole piece by n semitones, again with the same syntax as the note type, chord type, either using the up/down function or the +/- progression syntax
b = a.up()
b = +a
b = a + 2
b = a.down()
b = -a
b = a - 2

# You can add a real-time speed change to the specified position
a.add_tempo_change(bpm=100, start_time=None, ind=None, track_ind=None)
# bpm: the speed you want to change to, in BPM
# start_time: time when the speed change occurs, in bars, if not set then ind prevails
# ind: the position where the tempo change message is inserted, needs to be used with track_ind
# track_ind: you can choose how many midi channels to insert the tempo change message, with 0 as the first midi channel, ind is the selected midi channel in the first position
# If ind and track_ind are not set, then by default the tempo change message is added to the end of the first midi channel

# You can add real-time pitch bend to the specified position (pitch bend can simulate the effect of note bend, glissando, vibrato, etc.)
a.add_pitch_bend(value, time=1, channel='all', track=0, mode='cents', ind=None)
# value: the amount of pitch change of the note
# start_time: the time at which the pitch change of the note occurs, in bars
# channel: select the channel to insert the pitch bend message into, 0 is the first midi channel, if 'all' then the same pitch bend message is inserted into all midi channels
# track: midi track, normally no need to set it
# mode: the unit of the pitch bend messages, as explained in detail before
# ind: the position where the pitch bend messages is inserted, if start_time is set, then the position of start_time is used

# View the number of midi channels of the piece type
>> len(a)
4

# Add a new midi channel
a.append(new_track)
# new_track: the newly added track, must be a track type

# you can use build function to construct a piece type with multiple track types
new_piece = build(track(A1, instrument=1, start_time=0, channel=0, track_name='piano'),
                  track(B1, instrument=35, start_time=1, channel=1, track_name='electric bass'),
                  track(C1, instrument=1, start_time=8, channel=9, track_name='drums'),
                  track(D1, instrument=49, start_time=16, channel=2, track_name='strings'),
                  bpm=150)
# please note, when you pass in track types to the build function to construct a piece type,
# the BPM of the piece type you get only depends on the bpm parameter of the build function,
# which has nothing to do with the BPM of the track types you pass in
```

## Calculate the actual playing time of a chord type according to the specified BPM
You can use the built-in function `eval_time` to calculate the actual playing time of a chord type by specifying a BPM
```python
a = C('Cmaj7') | C('Dm7') | C('E9sus') | C('Amaj9', 3)
>>> a.eval_time(80)
'3.0s'

eval_time(bpm, ind1=None, ind2=None, mode='seconds', start_time=0)
# bpm: the specified speed BPM
# ind1, ind2: select the bar interval, 1 as the first bar, if not set then default to the whole song
# mode: you can choose 'seconds' to return the format of seconds, or 'hms' to return the format of hours, minutes, seconds time
```

## Slicing chord types by range of bars
If we want to extract a slice of a chord type from bar 6 to bar 8, we can use the built-in function ``cut``
```python
cut(ind1=1, ind2=None, start_time=0)
# ind1, ind2: the range of the number of bars to extract, ind2 if not set, then extract to the end, ind1 default value is 1, that is, from the beginning of the first bar to extract.
# start_time: When reading a midi file, the notes of a midi channel will have their own start time, which can be set here as a chord type delay, the unit here is bars
# The cut function returns a new chord type with a slice in the range of the specified number of bars
a.cut(6, 8)
# Extracts the part of the chord type a from the 6th bar to the 8th bar (from the beginning of the 6th bar to the beginning of the 8th bar)
```

## Calculate the total number of bars of a chord type
Use the built-in function ``bars`` to get the total number of bars of a chord type
```python
a = C('Cmaj7') | C('Dm7') | C('E9sus') | C('Amaj9', 3)
>>> a.bars()
1.0
```

## Slice chord types according to the range of realistic playing times
Using the built-in function `cut_time`, specifying a BPM, you can select a time range for slicing chord types.  
For example, if chord type a is played at 100 BPM, and the part from the 10th to the 20th second is extracted, you can write
```python
a.cut_time(100, 10, 20)
# If the right side of the range is not set, then it will extract to the end by default, and the left side will default to extract from the very beginning
```

## Extract the first n bars of a chord type
```python
a.firstnbars(n)
```

## Extract the part of a chord type for a particular bar
```python
a.get_bar(n)
```

## Extract the contents of each bar of a chord type
```python
a.split_bars()
# You can get a list of chord types consisting of parts of each bar of the chord type a
```

## Count the number of occurrences of a note name within a chord type
```python
## If you want to get the number of occurrences of the note named F# in chord type a, you can write
a.count('F#')
# You can also specify the number of octaves and count only the notes with the same name and octave
a.count('F#5')
```

## Get the most occurrences of a chord type
```python
a.most_appear()
## The choices parameter sets which notes to select from, if not it defaults to all 12 notes
```
## Next chapter [Basic syntax of musicpy Part 6](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-6)

