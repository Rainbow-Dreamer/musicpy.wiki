### In this section, I'll explain how to use the language musicpy for some more practical applications in music.

## Contents
  - [Read midi files and convert them to chord types for various music theory operations](#Read-midi-files-and-convert-them-to-chord-types-for-various-music-theory-operations)
  - [Write chord types to midi files for easy viewing and editing in DAW](#Write-chord-types-to-midi-files-for-easy-viewing-and-editing-in-DAW)
  - [Music logic algorithm to determine the type of chord formed by any set of notes](#Music-logic-algorithm-to-determine-the-type-of-chord-formed-by-any-set-of-notes)
  - [I wrote an efficient IDE specifically for musicpy for everyone to use](#I-wrote-an-efficient-IDE-specifically-for-musicpy-for-everyone-to-use)

## Read midi files and convert them to chord types for various music theory operations
Using the read function you can read a midi file and convert the contents of the midi file to chord types.

```python
read(name,
     trackind=1,
     mode='find',
     is_file=False,
     merge=False,
     get_off_drums=False,
     to_piece=False,
     split_channels=False,
     clear_empty_notes=False,
     clear_other_channel_msg=True,
     add_pan_volume=True)
```

* name: the name of the midi file (including the .mid filename extension)

* trackind: the number of tracks to read from the midi file, default value is 1 (that is, the second track of the midi file, because the first track is often used to mark the initial information of the midi file)

* mode: reading mode, could be divided into `find`, `all` and normal mode. The default value of mode is `find`.

    1. In find mode, the value of mode is `find`, the read function will intelligently find the first track of the midi file with note information, and convert it to chord type, along with BPM and note start time (in bars), the return value is a list with BPM, chord type and start time as the elements.

    2. In all mode, the value of mode is `all`, the read function will look for all non-empty tracks (tracks with note information) in the midi file and converts each track to a chord type. The return value is a list with a list of the BPM of each track, the chord type of each track, and the start time (in bars) of each track as the elements.

    3. When the value of mode is set to something other than find or all, the reading is performed in normal mode, extracting the contents of the corresponding track according to the value of the trackind parameter, and converting it to a chord type. The return value is also a list with BPM, chord type and start time as the elements.

* is_file: is used to handle the case when the first parameter name is passed in as a midi file stream. If the first parameter name is a midi file stream, is_file needs to be set to True for normal reading. The default value is False, which is not used when the first parameter is a midi file name.

* merge: When set to True, in all mode, all non-empty tracks read will be merged into a new chord type.
The length of each note is recalculated and sorted according to the start time of each track, returning the BPM, the merged chord type, and the start time of the earliest note.  
The default value of merge is False.

* get_off_drums: When set to True, in all mode, it intelligently finds tracks with drums (channel 9 or drum in the instrument name), and filters them before converting the chord type, and filters out these tracks before converting chord types, and only converts tracks that are not drums, returning a list of tracks that are not drums.  
The default value of get_off_drums is False.

* to_piece: When set to True, when mode is `all`, it will convert the read midi file to piece type, and the information of each instrument and track will be stored in it, the default value is False.

* split_channels: When reading a midi file that puts all the notes of all the different instruments in one midi channel, set this parameter to True to convert to the correct piece type.

* clear_empty_notes: set to True to remove all note types with duration <= 0 when converting each track to a chord type.

* clear_other_channel_msg: When it is set to True, it will clear the midi messages that do not belong to the channel number of current track of each track returned, if merge is set to True, it will clear all of the midi messages with the `channel` attribute of the merged track.

* add_pan_volume: When it is set to True, when mode is `all`, merge is True, the pan and volume messages read will be converted to MIDI cc messages and stored in the `other_messages` of the returned chord type.

### Example of read function usage:

For example, now there is a midi file `Clair de Lune.mid`, this midi file has only one track with notes, the information of all the notes of the whole song is stored in it.

This midi file is placed in the musicpy folder, now read it using the read function

```python
bpm, A, start_time = read('Clair de Lune.mid')
```

Since the default value of mode is find, the default is to read the midi file using find mode, which means intelligently finding the first track with note information, converting it to chord type.

The result is BPM, chord type, and start time, where the three variables bpm, A, and start_time are used to correspond to each other.

Now we can perform various music theory operations on chord type A.

The chord type A stores information about the whole piece, including all the notes and their intervals.

You can use many of the syntaxes mentioned in the basic syntax section to play with the music theory of chord type A, such as modulation, key changes upwards and downwards, slice, invert, etc.

The algorithm for determining the tonality of a piece I am currently developing can also be used here directly, but it is still in the development stage and there is still a lot of room for improvement, see the detect_scale function for details.

## Write chord types to midi files for easy viewing and editing in DAW

Use the write function to write any note type, chord type or any line of musicpy language code to a midi file.

In fact, the write function is used in the play function, which then uses pygame to play the generated midi file.

```python
write(current_chord, 
      bpm=80,
      track_ind=0,
      channel=0,
      start_time=None,
      track_num=1,
      name='temp.mid',
      instrument=None,
      i=None,
      save_as_file=True,
      midi_io=None,
      **other_args,
      msg=None,
      nomsg=False)
```

* current_chord: the type of chord you want to write, or any musicpy code (as long as the final result is a chord type or note type).

* bpm: the BPM of the piece you want to write.

* track_ind: the track number you want to write.

* channel: the channel number you want to write to, note that 9 corresponds to the drum track.

* start_time: the start time of the track to be written (in bars), if it is None, then use the start_time attribute of the chord type.

* track_num: the number of tracks in the midi file you want to write.

* name: the name of the generated midi file you want to have.

* instrument: the instrument type of the track you want to write, corresponding to the instrument of General Midi, numbered from 0 to 127, you can enter the instrument name (the instrument name in the instrument list of General Midi), or you can enter the number (0 to 127) directly.

* i: same as instrument

* save_as_file: When save_as_file is set to True, the midi file is written or generated locally and no value is returned. save_as_file is set to False, a midi file stream is returned. The default value is True.

* midi_io: a parameter that acts as a pass-through parameter in function calls when save_as_file is set to False, and is used to pass a midi file stream between functions.

* other_args: some other config parameters when midi file is written, including:  
deinterleave=False,  
ticks_per_quarternote=960,  
remove_duplicates=False,  
file_format=1,  
adjust_origin=False,  
eventtime_is_ticks=False  
(please refer to the midiutil documentation for details of these parameters)

* msg: other midi messages you want to write to the midi file, you can see supported types of midi messages at Basic Syntax 8

* nomsg: set whether write other midi messages to midi file or not, if set to True, then not written

## Music logic algorithm to determine the type of chord formed by any set of notes

This logic algorithm, which I developed entirely using the musicpy language and its data structures, can determine the composition of very complex chords.

It can determine very complex chord compositions, including root position chords, inverted chords, omitted notes, voicings, polychords, etc. The algorithm has a number of logic parameters that can be set.

The algorithm has many logical parameters that can be set, and different logical parameters can lead to different results. The default parameter settings are the most widely used.

The algorithm is also very fast in determining chord types, and the results are very fast for most of the chords.

The algorithm for determining chords is in the detect function, which itself contains the algorithm for determining chords, and the usage of the detect function is described next. (Along with the update of the algorithm, new parameters are added all the time, so the last is an ellipsis)
```python
detect(a,
       mode='chord',
       inv_num=False,
       rootpitch=4,
       change_from_first=True,
       original_first=True,
       same_note_special=False,
       whole_detect=True,
       return_fromchord=False,
       two_show_interval=True,
       poly_chord_first=False,
       root_position_return_first=True,
       alter_notes_show_degree=False,
       ...)
```
An example of the specific usage is as follows.
```python
detect('A5, C5, E5, G5')
>> Am7
```
The musical logic of the notes A5, C5, E5, G5 is analyzed and the chord type (including the root note's name) `Am7` is returned.

If you want to know the complete details of this algorithm, please see my wiki for this algorithm.  
See the chapter I wrote for this algorithm in the wiki [my original algorithm for determining the chord type of any set of notes according to music logic, developed on the basis of musicpy](https://github.com/Rainbow-Dreamer/musicpy/wiki/My-original-algorithm-based-on-musicpy-to-determine-the-chord-type-of-any-group-of-notes-according-to-the-logic-of-music-theory)  
The exact meaning and usage of these parameters of the detect function are also written here.

## I wrote an efficient IDE specifically for musicpy for everyone to use

musicpy editor.pyw is an IDE I developed specifically for musicpy language, you can open musicpy editor.pyw directly if you have python installed on your computer, because this editor needs dependencies pygame and pillow in pip install musicpy is already installed when you install musicpy, so you don't need to install other dependencies. If you don't have python installed on your computer, you can download the latest version of musicpy.editor.exe from the release side, put it in the `English Version/中文版` folder in `musicpy editor` folder, open the exe file and you can use it.

This editor has a lot of features to facilitate the quick writing of musicpy code, and you can hear the corresponding music in real time.

Next, we will introduce this editor in detail.

First of all, type musicpy code in the box above, and the box below will show you the result, running in real time, not using print and auto-completion are all open by default, you can also go to the corresponding tick box to close when not using. Auto-completion allows you to write code with only one or two characters to give you a list of functions and methods containing those characters, allowing you to quickly select them with mouse clicks and arrow keys plus carriage returns. Auto-completion is also turned on after an object's "." is also turned on after, when the autocomplete list is the class methods and properties owned by this object. Parentheses and brackets are automatically paired (typing the left bracket will automatically fill in the right bracket) and the input cursor is automatically placed between the two brackets. Inside the file bar there are open musicpy code file (as long as it is in text file format), save the currently written musicpy code as a file, and settings. This editor also supports syntax highlighting, and you can customize the syntax highlighting content and corresponding colors in the settings.

I also added a light-on/light-off function for the input and output screens, so that you can switch back and forth between the black-on-white theme and the white-on-black theme to suit the tastes of different programmers. At the same time, you can choose your own font type and font size, as well as customize the background color of the editor's widget, font color and the color of the mouse cursor on the widget. All parameters in the settings file config.py can be modified, and you don't need to open config.py to modify it, just open the editor, then click File - Settings in the upper left corner, modify the parameters in the pop-up settings window, and then click the Save button. Some parameters need to restart the editor after modification to see the modified effect, which I will talk about in the next part of the introduction of the parameters in the settings.

The description of the parameters in the settings.
* bakground_image: You can choose the file path of the background image, click the "Change" button to open a file browser box, select the file path of the background image you want to set, you can also manually enter the file path. Click "Save" to reload the background image after modification.

* background_places: the position of the background image, the first item is the x (horizontal) coordinates, the second item is the y (vertical) coordinates, the upper left corner of the editor as 0, 0 (origin), x from the left to the right to increase, y from the top to the bottom to increase. Clicking save after the modification will reload the position of the background image.

* eachline_character: the maximum number of characters in each line of the auto line feed.

* pairing_symbols: the list of auto-complete symbols, you can customize the symbols you want to auto-complete, for example, type a `(` will auto-complete `)`.

* wraplines_number: the number of blank lines between each line when auto-wrap.

* font_type: the font type of the input and output windows.

* font_size: the font size of the input and output windows.

* background_mode: the parameter of light on/off mode, `white` means light on mode, `black` means light off mode, there will be a button to toggle light on/off in the editor's main interface.

* grammar_highlight: Dictionary for grammar highlighting, key is the color name, value is the list of words that need grammar highlighting to this color.

* background_color: The background color of the widget in the editor. (need to restart the editor to see the modified effect)

* foreground_color: The font color of the widget in the editor. (Need to restart the editor to see the modified effect)

* active_background_color: The color displayed when the mouse cursor is moved over the widget in the editor. (Need to restart the editor to see the modified effect)

* day_and_night_colors: The names of the background colors of the input and output windows corresponding to the light-on/light-off modes respectively. (Need to restart the editor to see the modified effect)

* search_highlight_color: the color of the highlight of the matching fragment when searching for keywords, in order of general highlight color, selected highlight color

Without print if you check the box, when you type a line of code, in each line, if there is something that can be shown, the box below will be shown, equivalent to automatically adding print. real-time run if you check the box, the editor will run the code you wrote in real time when the code you wrote changes, and the result will be shown in the box below (if you do not use print to check the box). In this musicpy editor, in addition to the live run, auto-completion, no-print checkboxes and the file bar, there is also a save button, which saves the current code as a file; a run button, which runs the current code, and displays the error message in the box below if the current code runs with an error, and does not affect the normal work of the editor. When running in real time, if the current code will run with errors, nothing will be shown in the box below, at this time click the run button to see the error message; the auto line feed button, you can make the following box show the running result automatically line feed.

This musicpy editor has several very useful functions, which will be introduced one by one.
```python
1. Adding `/` before a line of musicpy code will play the music represented by this code directly and internally, without opening any player on your computer.
At the same time it will also generate the midi file corresponding to the current musicpy code in the musicpy folder. This syntax is equivalent to putting this line of code inside the play function.
The parameters of the play function can be set with English commas followed by the code, such as bpm (song speed), instrument (instrument) and so on.
It is recommended to run in real time while open (the default is open), you can musicpy code to write where, plus `/` can immediately hear.
For example, in the editor write
/C('Dmaj7') % 4 | C('Em7') % 4, 150
Then you can hear the music corresponding to this musicpy language directly.
2. Add a `?` before a line of musicpy code (especially a chord code) You can get the name of the chord type according to the music logic, for example
? chord(['C','E','G','B'])
will return a list of the various versions of the chord type called Cmaj7 (root position chords).
This syntax is equivalent to representing a musicpy code for a chord placed inside the detect function. The parameters of the detect function can also be configured with English commas following the code.
```
Click the right mouse button to bring up the IDE menu, you can choose to play the selected musicpy statement, you can also choose to play the selected musicpy statement visually, the visualization window is the body of another music-related project I wrote, [Ideal Piano](https://github.com/Rainbow-Dreamer/Ideal-Piano).

In the right mouse menu, you can choose to import a midi file, (also available in the file bar) and after selecting a midi file a code for the read function with default parameters is automatically generated and assigned to a variable new_midi_file.
The variable name can be changed by yourself. Stop play is used when playing musicpy code, if you only want to listen to a section, but not the whole song, then you can stop playing immediately. Use the search function to search for keywords.

There are many combinations of computer keyboard shortcuts built into this editor, each corresponding to a variety of different functions.

ctrl + f pops up the search box  

ctrl + e to stop playback  

ctrl + d import a midi file  

ctrl + w open file (text file)  

ctrl + s Save the current code as a text file  

ctrl + q Close the editor  

ctrl + r Run the current code  

ctrl + g Turn on/off lights  

ctrl + b Open settings  

ctrl + t Open the settings of the visual piano  

ctrl + c, ctrl + a, ctrl + v, ctrl + x, ctrl + z, ctrl + y These shortcut key combinations have the same function as most text editors: Copy, Select All, Paste, Cut, Undo, Restore

ctrl + mouse wheel can adjust the font size, scroll up to make the font bigger, scroll down to make the font smaller, and will automatically save the changed font size settings.

The Line Col in the lower right corner shows the number of lines and columns where the current input cursor is located, so that it is easy to check the corresponding position when the code is wrong.

alt + z plays the selected musicpy code  

alt + x to play the selected musicpy code visually

I will improve this musicpy editor afterwards, hope you will have fun with it!
```
(The following algorithms are the algorithms I have developed in musicpy, most of them already have very good results, I will find time to write these algorithms to the wiki later)
Algorithm for separating the main melody from the chords of any song
Algorithm to extract all chords of a piece one by one according to the logic of music theory
Algorithm to analyze and determine the tonality of a piece (you can select a part of the piece)
Algorithm to analyze the chord function of a piece (composition analysis)
Algorithm for inputting the state of the guitar press (pin number) and getting the specific chord type
Application of Ideal Piano, a smart piano software I wrote
Algorithm for negative harmony conversion
```

