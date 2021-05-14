# My original algorithm based on musicpy to determine the chord type of any group of notes according to the logic of music theory

One of the most successful algorithms I've developed in musicpy so far is this original algorithm that determines the type of chord formed by any set of notes according to the logic of music theory.

The code part of this algorithm is in the detect function in the musicpy.py file.  

This algorithm is a logically complex one, and I would have to write a whole lot of it, so I will focus on it.  

The algorithm is very good at determining the type of chord, first of all, it can determine the chord of any group of notes.

No matter how complex the chord sounds, no matter how many notes there are in the group, the chord type can be determined.

And it must be correct in terms of music theory analysis. Although even the exact same chord may be called differently in different contexts.

Although even the exact same chord may be called differently in different contexts, because it may have a completely different function, the algorithm returns the result of the chord derivation, which will definitely give you the same set of notes in the same order as you entered them. 

The algorithm can determine a variety of complex chord types, including root position chords, transposed chords, chord voicings (various sequences of chord notes), compound chords, chords with altered notes, and chords with altered notes.

complex chords, chords with altered voicings (e.g. 7th ascending 9th chord, 7th descending 9th ascending 13th chord), chords with omitted voicings (e.g. 7th descending 9th ascending 13th chord).

chords with omitted notes (e.g. C major 9th chord with a 3rd omitted), chords with many repeated notes (one or more octaves apart).

It is also possible to display the pitch of a single note, to calculate the interval between two notes, etc. The algorithm can also determine chords with a combination of the above mentioned conditions.  

For example, chords with omission and inversions, and chords with variations. Because of the variety of chord types and situations that the algorithm can handle, you can play super complex chords.  

So you can play super complex chords, and my algorithm can analyze what chords you are playing through the logic of music theory.  

However, if it's a really complex chord (the kind that you just slam on the piano with your hands), it will take a few seconds to analyze, because it requires a lot of different musical analysis.  

Because it takes a lot of different steps of music theory to analyze such complex chords.

If it is a normal chord or a complex chord in general (in fact, it includes very complex chords, as long as they are not the kind of chords that are just slammed on the piano without tonality)

It is possible to tell immediately. This is an algorithm that analyzes the chord type of any group of notes according to the logic of music theory.

I developed this algorithm entirely using the musicpy language and its data structure, and there are many parameters that can be set for this algorithm.

Different settings of the logic parameters may lead to different results. The default parameter settings are the most widely applicable.

The algorithm for determining chords is contained in the detect function, which itself is the algorithm for determining chords, and the usage of the detect function follows.

(Along with the update of the algorithm, there are always new parameters added to the music configuration, so the last is an ellipsis)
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
The detect function returns a string with the specific name of the chord type (including the name of the root note with the chord type) of the note composition entered.

For example `Cmaj7`, `Cmaj9(omit 3)`, `Em/G`
* a is a set of notes you enter, which can be represented in many different ways, either as a chord type, or as a list of note types.  
It can also be a list of strings that represent notes, or it can be a separate string (with notes separated by commas).  
The notes can have only the note name and no octave number, in which case the chord construction will be done for the note name according to the rules of normalized chords. For example
```python
# These examples are all correct, they all perform a musical logic analysis on the group of notes A5, C5, E5, G5, and return the chord type (including the root note's name) for the group of notes.
# (The chord-like functions that construct chords can receive more than the notes in the example, which can be found in the chapter on basic syntax (IV))
detect(chord(['A5', 'C5', 'E5', 'G5']))
detect(chord('A, C, E, G'))
detect([N('A5'), N('C5'), N('E5'), N('G5')])
detect([N('A'), N('C'), N('E'), N('G')])
detect(['A5', 'C5', 'E5', 'G5'])
detect(['A', 'C', 'E', 'G'])
detect('A5, C5, E5, G5')
detect('A, C, E, G')
>> Am7
```
* mode: Selects the mode parameter to determine whether the chord type or the scale type (mode type) is the musical logic for a chord type consisting of a set of notes if `chord`, or the musical logic for a scale type (mode type) consisting of a set of notes if `scale`. The default value is `chord`.

* If inv_num: is True, the chord type is presented as "nth inversion" if it is an inversion of a chord, with n being a number, i.e. 1st inversion of a chord, 2nd inversion of a chord, etc. If inv_num is False, then If inv_num is False, the name of the transposed note is written, e.g. Am/C. The default value is False.

* rootpitch: When a is a list of strings with only the note name but no octave, it is used as the octave of the first note, and then the pitch of the other notes is derived according to the rules of normalized chords, default is 4.

* If change_from_first: is True, it gives priority to the logical analysis of whether a set of notes is a certain chord obtained by changing the pitch (e.g. #5, b5, #9, b9, #11, b13). The returned chord result is also more likely to be a chord with a change (the name of the change is given, as well as the exact rise and fall). The default value is True.

* original_first: In this algorithm, the original order of the notes of a is analyzed logically (first to check if it matches the interval of the original chord), then a is transposed (including the lowest and highest notes), and then each transposition is analyzed logically, returning the result as soon as the chord type is successfully determined on the way. When original_first is True, if the chord type of the original order of a's notes is determined, the result is returned if the chord similarity of the result is greater than or equal to 0.86 (the default chord similarity threshold, which is not provided in the function's parameters but can be modified directly in the code) and if the type of the result is not a change of note type If original_first is False, then this step is not performed, and after determining the chord type of the original order of the notes of a, the chord type of each transposition of a is then analyzed by the music logic. If the chord similarity of the original order of chord a is 1, i.e. an exact match, then the result of the original order of chord a is returned, regardless of whether the value of original_first is True or False. The reason why the original_first is True and the original order of the chord a is not a voicing type is that if the chord a is a voicing type, there may be a better and more logical analysis of the chord a after transforming or splitting the chord a into two parts (e.g. omission, voicings, compound chords, etc.). The default value is True.

* same_note_special: With True, if the set of note names of chord a is equal to the set of note names of a certain chord (same note name composition, regardless of order), then the chord similarity is set to 1 for that chord, i.e. the chord type with the same set of note names will be preferred. The default value is False.

* If the value of whole_detect: is True, when the chord a is so complex that the chord type cannot be analyzed by using the original order and various transpositions, the detector function is used to determine the chord type again for each transposition of the chord a. In other words, the chord type can be determined for almost all possible cases of the chord a's note ordering, as long as there is The result is returned as soon as the chord type is determined in one case. The default value is True.

* return_fromchord: When True, the result is returned with the chord type name and the chord type from which it came. The default value is False.

* two_show_interval: When True, when the chord a has only two notes, the interval of these two notes is determined and returned as the result. The default value is True.

* If poly_chord_first: is True, before the whole_detect is done, the chord a is split into its upper and lower parts and analyzed separately for musical logic, and the result is returned in the form of a compound chord. If the number of notes of chord a is less than 4, then the whole_detect is continued. If it is greater than or equal to 4 and less than 6, the chord a is broken into a new chord with the first note at the bottom and the remaining notes above, and the result is the result of the upper chord/the bottom note. If it is greater than 6, the chord a is divided into two chords according to its length, where the number of notes of the lower chord is the number of notes of a divided by 2 rounded down, and the upper chord is the remaining notes except for the lower chord. For example, if chord a has 7 notes, then the chord below is the first 3 notes of chord a, and the chord above is the last 4 notes of chord a. The upper and lower chords are judged separately by the detect function, and the result is the result of the upper chord / the result of the lower chord. poly_chord_first is True, which makes this algorithm much faster in very complex chord It is very suitable for jazz chord analysis (especially for real-time chord analysis). The default value is False.

* root_position_return_first: When False, if the current input note forms an root position chord, a list is returned with the various versions of what such a chord is called. When True, only a string is returned with the most common name of the chord. The default value is True.

* alter_notes_show_degree: When False, the chord type is returned, and if there is an alteration of some note in the chord that needs to be mentioned, such as an omitted note or a change, the name of the changed note is written out, e.g. `Cmaj7 (omit E)`. When True, the position (interval, or degree, of the root note) of the changed notes in the chord is calculated and displayed in degrees, e.g. `Cmaj7 (omit 3)`. The default value is False.

When the algorithm first receives a set of notes, it first normalizes the chords formed by this set of notes. This is a unique concept in musicpy's music theory system, please go to the chapter on basic syntax for the exact definition, which simply means removing all notes with repeated names (octave equivalents), and then adjusting the number of octaves of all notes without affecting their order. This is done so that the lowest note is within 15 degrees of the highest note. The key point of the standardization is that the two groups of notes before and after the standardization are actually equivalent chords, because we just remove the octave equivalents and make the group more concentrated without affecting the note order, with the benefit that the algorithm can analyze the chord types of the group of notes in a more fluid musical logic.

The chordTypes in the database.py file are the types of root position chords that are currently supported. The root position chords are determined by the interval relationship between each note from the second note and the first note of the input. If the interval of a set of notes from the second to the last note and the first note is `4, 7, 11`, then it is the original position of the major seventh chord, so it is the easiest way to determine the original chord. The information about the chromatic numbers is written directly in the chordTypes, and the first step of the algorithm in the logical analysis of the input set of notes is to calculate the interval relationship between the second to the last note and the first note, and then to see if it matches the interval relationship of a certain intonation chord. If none of the interval relationships of the original chords can be matched, then start to consider a possible inversion chord. The steps of the musical logic analysis of an inversioned chord are rather complicated, so I won't explain them here, but you can just look at the code of the detect function if you are interested. If it is not an inversion of a chord, then the logical analysis is done to see if there is an omission or a change (or both), and the algorithm for this part is also very complicated. At the same time, the music logic analyzes whether the input notes are voicings of a certain chord (one of the sequences of notes of a certain chord), and the specific algorithm is to determine whether they are the same as the constituent notes of a certain chord (the order can be different). If there is still no match, then it will consider whether it is a compound chord or not, and then the input notes will be analyzed in a musical logic from the perspective of a compound chord, and the input notes will be divided into two parts according to the number of notes (if the number of input notes is less than 6, then it will be divided into the first note and the other two parts, if it is greater than or equal to 6, then it will be divided into two parts evenly, and if it is an odd number, then the first part is the first half rounded up. (then the first part is the first half of the number of notes rounded, and the second part is the rest of the notes) The chord type of the two parts is determined separately, and then returned as a compound chord (also as a string). This algorithm takes into account almost all the complexities of chord types that can be formed by any set of notes, so you can enter any set of notes and get a result that is logically correct in music theory. You can also customize the chordTypes in database.py to include the desired root position chord type, with the syntax `List of chord type names : interval relations`.

This algorithm works very well and does not rely on the chord table (there are many websites that look up chord types and return the results directly from the chord table, not according to the algorithm of the logical analysis of the music theory, but just from the dictionary, so there are many very complicated cases that cannot be judged), and there are many logical parameters that can be set, as well as the chord The display of the returned chord type. This algorithm has already been used by a guy who writes orchestration hosts, which is a testament to my algorithm. In my piano software Ideal Piano, I use this algorithm to analyze the music logic in real time and display the chord types of the notes you are currently playing, and it works very well. This algorithm allows you to see the current chord type in real time if you want to pick up the chords of a piece, which is very convenient.

