### In this section, I'll explain some important applications of musicpy in music.



## Contents

  - [Play a chord, a note, or any piece of musicpy language code](#Play-a-chord-a-note-or-any-piece-of-musicpy-language-code)
  - [Read midi files and convert them to chord types for various music theory operations](#Read-midi-files-and-convert-them-to-chord-types-for-various-music-theory-operations)
  - [Write chord types to midi files for easy viewing and editing in DAW](#Write-chord-types-to-midi-files-for-easy-viewing-and-editing-in-DAW)
  - [I wrote an efficient IDE specifically for musicpy for everyone to use](#I-wrote-an-efficient-IDE-specifically-for-musicpy-for-everyone-to-use)
  - [Storing musicpy's data structures as a separate data file](#Storing-musicpys-data-structures-as-a-separate-data-file)
  - [Conversion between notes and frequencies](#Conversion-between-notes-and-frequencies)



## Play a chord, a note, or any piece of musicpy language code

musicpy has a function called `play`, which plays any sentences that matches the correct syntax of musicpy, and generates a midi file at the same time.
The first argument of the `play` function is sentences which results in musicpy data structures, followed by several important keyword arguments: `bpm` (tempo), `name` (name of the midi file), `instrument` (the type of instrument). For other parameters, you can refer to the parameters of the `write` function, which I will talk about in the documentation later.

**Note: In some IDEs (e.g. VS Code) this play function may not make sound, this is because the program exits early before the playing starts. You can set the `wait` parameter in the `play` function to True, this will allow the program to wait before the playing is guaranteed to finish and you will be able to hear the sound.**

* ### Play notes

```python
a = note('A', 5)
play(a)
```

Run it and you'll hear the piano sound of note A5.

```python
# in some IDEs you need to set the `wait` parameter to True in order to hear the sound
a = note('A', 5)
play(a, wait=True)
```

* ### Play the chords

```python
b = chd('C', 'maj7', intervals=1, duration=2)
play(b, 150)
```

Play a broken chord of a C major seventh chord at 150 BPM.

* ### Play any piece of musicpy language code

  As long as the code matches the musicpy syntax, the result can be played as long as it is a note type or a chord type, e.g.

```python
c = chd('D', 'm7', intervals=1)*2 + chd('E', 'maj9', intervals=0.5).reverse()
play(c, 100)
```

Play the D minor seventh chord twice at 100 BPM (each note spacing is 1 bar), then play the E major ninth chord backwards (each note spacing is 0.5 bars).
There is much, much more grammar left to cover, so the examples given here can only be demonstrated by taking what we have covered first.

* ### Selecting the instrument type

  The instrument argument in the play function is the instrument name, which defaults to None and corresponds to the list of instruments in General Midi. In addition to entering the instrument name, you can also directly enter the instrument number (any integer between 0 and 127), for example

```python
play(c, 100, instrument='Violin')
```

will play the same thing as before with the midi sound of a violin.

* ### The mechanism for running the play function

  When the play function is run, it automatically generates a midi file in the musicpy folder, which contains the musicpy code that the play function receives.

In fact, the mechanism of the play function is to write the content of the musicpy code to a new midi file, and then call pygame's function to play the midi file (previously, the local player was called, recently it has been improved to play directly internally with pygame, without calling the local player).

This generated midi file is also easy to keep in the DAW for later viewing and use.

In addition, any of the note and chord types can also be played by calling their own play function, for example, to play chord A, you can write

```python
A.play(150)
```

play chord A with 150 BPM

## Read midi files and convert them to chord types for various music theory operations

Using the read function you can read a midi file and convert the contents of the midi file to a piece type.

```python
read(name,
     is_file=False,
     get_off_drums=False,
     split_channels=False,
     clear_empty_notes=False,
     clear_other_channel_msg=False)
```

* name: the name of the midi file (including the .mid filename extension)

* is_file: is used to handle the case when the first parameter name is passed in as a midi file stream. If the first parameter name is a midi file stream, is_file needs to be set to True for normal reading. The default value is False, which is not used when the first parameter is a midi file name.

* get_off_drums: When set to True, filter out the drum track. The default value of get_off_drums is False.

* split_channels: When reading a midi file that puts all the notes of all the different instruments in one midi channel, set this parameter to True to convert to the correct piece type.

* clear_empty_notes: set to True to remove all note types with duration <= 0 when converting each track to a chord type.

* clear_other_channel_msg: When it is set to True, it will clear the midi messages that do not belong to the channel number of current track of each track returned.

### Example of read function usage:

For example, now there is a midi file `Clair de Lune.mid`, this midi file has only one track with notes, the information of all the notes of the whole song is stored in it. This midi file is placed in the musicpy folder, now read it using the read function

```python
current_piece = read('Clair de Lune.mid')
A = current_piece.tracks[0]
```

Now we can perform various music theory operations on chord type A. The chord type A stores information about the whole piece, including all the notes and their intervals. You can use many of the syntaxes mentioned in the basic syntax section to play with the music theory of chord type A, such as modulation, key changes upwards and downwards, slice, invert, etc.

The algorithm for determining the tonality of a piece I am currently developing can also be used here directly, but it is still in the development stage and there is still a lot of room for improvement, see the detect_scale function for details.

## Write chord types to midi files for easy viewing and editing in DAW

Use the write function to write a music theory type like note type, chord type, piece type to a midi file.

In fact, the write function is used in the play function, which then uses pygame to play the generated midi file.

```python
write(current_chord,
      bpm=120,
      channel=0,
      start_time=None,
      name='temp.mid',
      instrument=None,
      i=None,
      save_as_file=True,
      msg=None,
      nomsg=False,
      deinterleave=False,
      remove_duplicates=False,
      **midi_args)
```

* current_chord: the music theory type you want to write, could be note type, chord type, piece type, track type, drum type or a list of chord types.

* bpm: the BPM of the piece you want to write.

* channel: the channel number you want to write to, note that 9 corresponds to the drum track.

* start_time: the start time of the track to be written (in bars), if it is None, then use the start_time attribute of the chord type.

* name: the name of the generated midi file you want to have.

* instrument: the instrument type of the track you want to write, corresponding to the instrument of General Midi, numbered from 0 to 127, you can enter the instrument name (the instrument name in the instrument list of General Midi), or you can enter the number (0 to 127) directly.

* i: same as instrument

* save_as_file: When set to True, the midi file is written or generated locally and no value is returned. When set to False, a midi file stream is returned. The default value is True.

* msg: other midi messages you want to write to the midi file, you can see supported types of midi messages at Basic Syntax 8

* nomsg: set whether write other midi messages to midi file or not, if set to True, then not written

* other_args: some other config parameters when midi file is written, including:  
  deinterleave=False,  
  remove_duplicates=False,  
  **midi_args  
  (please refer to the midiutil documentation for details of these parameters)

## I wrote an efficient IDE specifically for musicpy for everyone to use

[musicpy_editor](https://github.com/Rainbow-Dreamer/musicpy_editor) is an IDE I developed specifically for musicpy language.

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

1.Adding `/` before a line of musicpy code will play the music represented by this code directly and internally, without opening any player on your computer. At the same time it will also generate the midi file corresponding to the current musicpy code in the musicpy folder. This syntax is equivalent to putting this line of code inside the play function. The parameters of the play function can be set with English commas followed by the code, such as bpm (song speed), instrument (instrument) and so on. It is recommended to run in real time while open (the default is open), you can musicpy code to write where, plus `/` can immediately hear. For example, in the editor write

```python
/C('Dmaj7') % 4 | C('Em7') % 4, 150
```

Then you can hear the music corresponding to this musicpy language directly.

2.Add a `?` before a line of musicpy code (especially a chord code) You can get the name of the chord type according to the music logic, for example

```python
?chord(['C','E','G','B'])
```

will return `Cmaj7`.

This syntax is equivalent to representing a musicpy code for a chord placed inside the detect function. The parameters of the detect function can also be configured with English commas following the code.

3.Click the right mouse button to bring up the IDE menu, you can choose to play the selected musicpy statement, you can also choose to play the selected musicpy statement visually, the visualization window is the body of another music-related project I wrote, [Ideal Piano](https://github.com/Rainbow-Dreamer/Ideal-Piano).

4.In the right mouse menu, you can choose to import a midi file, (also available in the file bar) and after selecting a midi file a code for the read function with default parameters is automatically generated and assigned to a variable new_midi_file.
The variable name can be changed by yourself. Stop play is used when playing musicpy code, if you only want to listen to a section, but not the whole song, then you can stop playing immediately. Use the search function to search for keywords.

5.There are many combinations of computer keyboard shortcuts built into this editor, each corresponding to a variety of different functions.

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

## Storing musicpy's data structures as a separate data file

You can use `write_data` function to store any of musicpy's data structures as a single binary data file, with the suggested file extension `mpb` (musicpy binary), for example

```python
write_data(C('C'), name='C major chord.mpb')
```

This line of code creates a binary data file of musicpy's data structures called `C major chord.mpb` in the current file directory.

You can use `load_data` function to load any mpb file as musicpy's data structures, for example

```python
result = load_data('C major chord.mpb')

>>> result
[C4, E4, G4] with interval [0, 0, 0]
```

There are times when you don't want to store musicpy code or its generated MIDI files, storing them as binary data files is a good option.

## Conversion between notes and frequencies

You can use the `get_freq` function to get the frequency of a note, and you can set the frequency of the standard pitch A4 to get the frequency of a note at a different standard.  
You can use the `freq_to_note` function to convert a frequency to the note closest to that frequency, and you can set the frequency of standard pitch A4 to get the note closest to that frequency under different standards.

```python
# The arguments to the get_freq function can be either a string representing a note or a note type
>>> get_freq('C5') # Get the frequency of the note C5, the default standard pitch A4 is 440 hz
523.2511306011972

>>> get_freq('C5', standard=415) # Get the frequency of the note C5, using the baroque standard pitch of 415 hz
493.5209527261292

>>> freq_to_note(500) # Get the frequency of the note closest to 500 hz, the default standard pitch A4 is 440 hz, the type of note is returned
B4

>>> freq_to_note(500, to_str=True) # Set to_str parameter to True, return the string representing the note
B4

>>> freq_to_note(500, standard=415) # Get the note with the frequency closest to 500 hz, using the baroque standard pitch of 415 hz
C5
```
