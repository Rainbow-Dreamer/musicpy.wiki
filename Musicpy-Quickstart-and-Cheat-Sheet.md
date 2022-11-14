This is a chapter for a quickstart and cheat sheet for musicpy, in case you find the documentation are too long and complicated to read and hard to find what you want.

# Quickstart

# Cheat Sheet
(in case you import musicpy as `from musicpy import *`)

|                 functionality                 |                     syntax (recommended)                     |                         alternatives                         |
| :-------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|              construct a note C5              |                           N('C5')                            |                    N('c5');  note('C', 5)                    |
|            construct a chord Cmaj7            |                          C('Cmaj7')                          |  chd('C', 'maj7'); chord('C, E, G, B'); chord('c, e, g, b')  |
| construct a chord Cmaj7 with starting note C5 |                         C('C5:maj7')                         | C('Cmaj7', pitch=5); chord('C5, E5, G5, B5'); chord('c5, e5, g5, b5') |
|    construct a chord with notes C5, E5, G6    |                     chord('C5, E5, G6')                      | chord('c5, e5, g6'); chord(['c5', 'e5', 'g6']); chord([N('C5'), N('E5'), N('G6')]) |
|           construct a C major scale           |                         S('C major')                         |                     scale('C', 'major')                      |
|               construct a piece               | build(track(content=C('C'), instrument=1, start_time=0),<br/>track(content=C('D'), instrument=47, start_time=1), bpm=150) | P(tracks=[C('C'), C('D')],<br/>instruments=[1, 47],<br/>start_times=[0, 1],<br/>bpm=150) |
|               construct a track               |      track(content=C('C'), instrument=1, start_time=0)       |                                                              |
|         construct a set of drum beats         |             drum('K, H, H, K, S, H, H, H, t:1')              |                                                              |
|    transpose a chord A up/down n semitones    |                         A + n; A - n                         |                                                              |
|        concatenate chord A and chord B        |                            A \| B                            |                            A + B                             |
|              stack chord A and B              |                            A & B                             |                                                              |
|            repeat chord A n times             |                            A * n                             |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              |
|                                               |                                                              |                                                              
