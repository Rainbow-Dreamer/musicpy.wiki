### Here are some issues you may encounter when using musicpy with the solutions, some of them are existing bugs of the python libraries that musicpy has dependencies with, or just not give you satisfying result when the function parameters are set as default.

## Contents
- [I read a MIDI file using the read function of musicpy, but all of the messages of tracks are read into one track]

## I read a MIDI file using the read function of musicpy, but all of the messages of tracks are read into one track
Normally, a MIDI file is made with multiple individual tracks that is actually separated when read by python MIDI libraries such as mido, midiutil (which are the MIDI libraries that are used in musicpy), but some producers or the software that exports the MIDI files put them into a single track.

You may encounter this issue when you try to read some MIDI files that are back in the past, when the producers made the MIDI files with only one track but still with multiple individual tracks that each has its own instruments, this is actually possible since each note on/off messages (and other MIDI messages) could has its own channel number, so when you playback the MIDI files like this, you can still hear all of the individual tracks. 

You can separate the tracks by setting the parameter `split_channels` of the `read` function to True, musicpy will automatically separate the messages in the single track to multiple individual tracks which stores in a piece instance as the return value.
