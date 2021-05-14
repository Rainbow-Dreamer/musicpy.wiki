### 1. 

### Touhou Project main theme:

```python
play((getchord_by_interval('D#4', [5,7,10,7,5], 1/2, 1/8)*3 + getchord_by_interval('F4', [1,0,-4], 1/2, 1/8)) * 3, 150)
```

### 2. 

```python
a = C('Am7') % (1/8,0)
play(a%4 | a.up(2)%4 | chd(a[1].up(3), 'maj7').set(interval=1/8))
```

### Play the A minor seventh chord followed by a rest half beat 4 times, then the B minor seventh chord followed by a rest half beat 4 times, then the C major seventh chord breaking up the chord 1 time.

### (Both of these examples are written without using progressions, using progressions makes the musicpy language look more compact and shorter)

### 3. 

```python
a = C('Dmaj7') % (1/4,1/4) | C('Cmaj7') | C('Fadd9',3) | C('D#maj7',4) | (C('Dmaj7',3)/-2) % (5/4,)
b = chord(['F#5','G5','A5','B5','G5'], 1/8,1/8)   
play(a & b, 140, instrument=1)
```

### (The 3rd example uses a lot of progressions, the code looks much more compact, and the use of the separator '|' for progressions that connect two chord types can also have a similar feel to bar lines, which can enhance the readability of the code. (In addition, the chord separation '|' can also be replaced by '//', depending on your preference.)

### 4.

```python
a = C('Amaj7')@2%4 | C('G#m7')@2%4 | C('Gmaj7')@2%4 | C('F#m7')@2%4    
play(a | a % (1/4,1/4), 165, instrument=9)
```

### (chromatic downward alternating major seventh and minor seventh chords)

### 5. 

```python
a = C('Bmaj9',3)/[2,3,4,1,5]
b = C('Bmaj9',3)/[2,3,4,1,5,2]
q = a + ~a[2:-1]
q2 = b + ~b[4:-1]
t = (q % (1/8,1/8) + q2 % (1/8,1/8)) * 2    
adding = chord(['Bb5','Ab5','Gb5','Ab5']) % (1/2,1/2) * 2
t2 = t & adding
play(t2 + (t2 - 3), 100, instrument=47)
```

### (a piece of music with a scary atmosphere, orchestral sound)

### 6. 

```python
q = scale('C4', 'major')
r = q%(6451, 0.5/4, 0.3/4, 5)
r = [i.omit(3).inversion_highest(3) for i in r]
/r*2, instrument=47
```

### (very nice 6451 chord configuration, harp tone)

### 7. 

``` python
q = scale('C4', 'major')
r = q%(6451, 0.5/4, 0.3/4, 5)
r = [i.omit(4).inversion_highest(2) for i in r]
/r*2, instrument=47
```

### (Another great sounding 6451 chord configuration, harp tone)

### 8.

```python
a = C('Baug9', 4) @ [2, 3, 4, 1.1, 5, 1.1, 4, 3] % (1/8,1/8)
b = C('BmM9', 4) @ [2, 3, 4, 1.1, 5, 2.1, 5, 1.1] % (1/8,1/8)
part1 = (a + b)*2
part2 = (C('Baug9',4, 1, 0) | C('BmM9',4, 1, 0)) % 2
part2.setvolume(80)
/P([part1, part2], [26,49], 100, [0,0])
```

### (scary and eerie soundtrack, instruments used: steel-string acoustic guitar and orchestra)

### 9.

```python
q = scale('C4', 'major')r = q%(64516458, 1/2, 0.3/4, 5)r = [i.omit(4).inversion_highest(2) for i in r]/r*2, instrument=5
```

### (very nice 6451 chord configuration, electric piano sound)

### 10.

``` python
a = chord('C2, G1, C2, Ab1, Bb1, G1', [15/8,1/8,2,2,1.5,3/4], [15/8,1/8,2,2,1.5,3/4])b = C('Cm', 5, 1/8) | 1/4 | C('Bb', 4, 1/8) | 1/4 | C('Ab', 4, 1/8) | 1/4 | C('Bb', 4, 1/2) | 3/8b2 = C('Cm', 5, 1/8) | 1/4 | C('Bb', 4, 1/8) | 1/4 | C('Abmaj7', 4, 1/8) | 1/4 | C('Gsus', 4, 3/4) | 1/8c = (b % 3) | b2a2 = chord('C2',1/8,1/8)*32 + chord('Ab1',1/8,1/8)*16 + chord('Bb1',1/8,1/8)*12 + chord('G1',1/8,1/8)*4/piece([a, c, a2%2, c%2], [1, 81, 34, 81], 130, [0, 1/4, 8, 33/4])
```

### (80s hard rock or pop metal style, instruments used: piano, synthesizer tone, electric bass)

### 11.

```python
a = chd('B4','maj9').sort([2,3,4,1,5])b = chd('B4','maj9').sort([2,3,4,1,5,2])q = a + a[2:-1].reverse()q2 = b + b[4:-1].reverse()/(q.set(1/8,1/8) + q2.set(1/8,1/8))*2, 100, instrument=50
```

### (horror ambient music, orchestral tones)

## More composition examples will follow, stay tuned

### (Open musicpy editor.pyw in the musicpy folder, a code editor I wrote specifically for the musicpy language, and copy and paste the code into the input box to hear the music immediately. musicpy editor.pyw requires additional libraries such as pillow, pygame, If you don't have these two libraries installed on your computer, please install them first in order to use this editor properly. Or you can open the IDE you use for python and write

```python
from musicpy import *
```

Then copy and paste the code directly to run, but it should be noted that the syntax of the play function to play music is in the code editor I wrote with the syntax sugar I designed, the play function can be simplified to "/" at the beginning of the code editor, followed directly by the music code, no brackets are needed, for example

```python
/r*2, instrument=5
```

So, if you are running the code in python's IDE, please replace any statement that starts with "/" in the example with "play (after the slash)" to run it properly, e.g.

```python
play(r*2, instrument=5)
```

Remember to run the code in cmd before running it in the IDE

```shell
pip install musicpy
```

## Next chapter [musicpy composition code examples part 2](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy%E8%AF%AD%E8%A8%80%E4%BD%9C%E6%9B%B2%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B%EF%BC%88%E7%AC%AC%E4%BA%8C%E6%9C%9F%EF%BC%89)

