### 1.
### 非功能和声游戏bgm（正常速度，165BPM）
```python
a = C('Cm7',4,1,1/8) @ [1,3,4,2.1,4.1] | 3/8
piano = a % 4 | (a - 3) % 4
bass = (chord('C2, C2, G2, C2, A#2, C2, C3, C2') % 4) % (1/8, 1/8)
bass += (bass - 3)
/P([piano, bass], [1, 34], 165, [0, 0]) * 2
```

### 2.
### 非功能和声游戏bgm（speedcore，500BPM）
```python
a = C('Cm9',4,1,1/8) @ [1,3,5,2.1,4.1] | 3/8
piano = a % 4 | (a + 3) % 4
bass = (chord('C2, C2, G2, C2, A#2, C2, C3, C2') % 4) % (1/8, 1/8)
bass += (bass + 3)
import random
drum = concat([chord(random.choice(['D2','E2','G2'])) for i in range(64)]) % (1/8, 1/8)
/P([piano, bass, drum], [1, 34, 1], 500, [0, 0, 0], channels=[1,2,9]) * 2
```

### 3.
### 非功能和声游戏bgm（doom metal，25BPM）
```python
a = C('Cm9',2,1/4,1/8) @ [1,3,5,2.1,4.1] | 3/8
piano = a % 4 | (a + 3) % 4
bass = (chord('C2, C2, G2, C2, A#2, C2, C3, C2') % 4) % (1/8, 1/8)
bass += (bass + 3)
import random
drum = concat([chord(random.choice(['D2','E2','G2'])) for i in range(64)]) % (1/8, 1/8)
/P([piano, bass, drum], [31, 34, 1], 25, [0, 0, 0], channels=[1,2,9]) * 8
```

### 4.
### 恐怖氛围配乐
```python
a = C('Caug9') @ [1,3,5,2.1,4.1,5.1] % (1, 1/8) | 1/4
bass = chord('C2, A#1') % ([1, 1], [1, 1]) * 4
piano = (a | a - 2) * 4
string = C('Caug9', 4) % (1, 0)
string |= string - 2
string.setvolume('all', 60)
/P([piano, bass, string%4], [9, 34, 49], 80, [0, 0, 0])
```

### 5.
### 吉他分解和弦演奏 (nylon string)
```python
guitar = C('CM7',4, 1)^2 | C('G7sus', 3, 1)^2 | C('A7sus', 3, 1)^2 | C('FM7', 3, 1)^2
/(guitar%(1/4, 1/8) * 2)-octave, 100, instrument=25
```

### 6.
### 吉他分解和弦演奏另一个和弦进行 (nylon string)
```python
guitar = (C('CM7',4, 1/4, 1/8)^2 | C('G7sus', 3, 1/4, 1/8)^2 
| C('A7sus', 3, 1/4, 1/8)^2 | C('Em7', 3, 1/4, 1/8)^2 | 
C('FM7', 3, 1/4, 1/8)^2 | C('CM7', 4, 1/4, 1/8)@1 |
C('AbM7', 3, 1/4, 1/8)^2 | C('G7sus', 3, 1/4, 1/8)^2)
/(guitar * 2)-octave, 100, instrument=25
```

### 7.
### 电钢琴演奏和弦进行，按照一定的规则演奏和弦内音
```python
rule = lambda x: x @ [1, 3, 4, 2.1, 3.1, 4, 1.1, 3.1] % (1/4, 1/8)
rule2 = lambda x: x @ [1, 3, 4, 2.1, 3.1, 4, 2.1, 3.1] % (1/4, 1/8)
a = (rule(C('Cmaj7',4)) |
     rule(C('Fmaj7',3)) |
     rule2(C('G7, b9, omit 5',3)) |
     rule(C('Bdim7',3)) |
     rule(C('Am7', 3)) |
     rule2(C('D7', 3) ^ 2) |
     rule2(C('FmM7', 3) ^ 2) |
     rule2(C('G7,#5', 3)))
/a * 2, 150, instrument=5
```

### 8.
### 大调中借用lydian调式的和弦进行
```python
a = (C('Cmaj7') | C('D7') | C('Fmaj7',3) | C('Cmaj7/-3')) % (1, 1/4) * 4
b_duration = [3/4, 1/8, 1/8, 3/4, 1/8, 1/8, 1/4, 1/4, 1/2, 1/2, 1/2]
b_interval = b_duration
b = (chord('G5, F5, E5, F5, E5, D5, E5, D5, C5, B4, G4')
        % (b_duration, b_interval)) * 2
song = build([5, a, 0],
             [49, b, 4],
             bpm=165)
/song
```

### 9.
### 大调中借用lydian调式的和弦进行（附带和声，第二段旋律线）
```python
a = (C('Cmaj7') | C('D7') | C('Fmaj7',3) | C('Cmaj7/-3')) % (1, 1/4) * 4
b_duration = [3/4, 1/8, 1/8, 3/4, 1/8, 1/8, 1/4, 1/4, 1/2, 1/2, 1/2]
b_interval = b_duration
b = (chord('G5, F5, E5, F5, E5, D5, E5, D5, C5, B4, G4')
        % (b_duration, b_interval))
cmajor = scale('C5', 'major')
b_harmony = (chord([cmajor(cmajor.names().
             index(i.name)+1)[2]-octave for i in b])
                % (b_duration, b_interval))
b_harmony.setvolume('all', 80)
b &= b_harmony
b *= 2
song = build([5, a, 0],
             [49, b, 4],
             bpm=165)

/song
```

### 10.
### 例子8的进阶写法（更简洁的写法，是我最近新加入的高级语法）
```python
a = (C('Cmaj7') | C('D7') | C('Fmaj7',3) | C('Cmaj7/-3')) % (1, 1/4) * 4
b = chord('G5[3/4;3/4], F5[.8;.8], E5[.8;.8], F5[3/4;3/4], E5[.8;.8], D5[.8;.8], E5[.4;.4], D5[.4;.4], C5[.2;.2], B4[.2;.2], G4[.2;.2]') * 2
song = build([5, a, 0],
             [49, b, 4],
             bpm=165)
/song
```

### 11.
### 轻松氛围音乐
```python
a = C('CM9') @ [1,3,5,2.1,4.1,5.1] % (1, 1/8) | 1/4
bass = chord('C2, A#1') % ([1, 1], [1, 1]) * 4
piano = (a | a - 2) * 4
string = C('CM9', 4) % (1, 0)
string |= string - 2
string.setvolume('all', 50)
/P([piano, bass, string%4], [9, 34, 49], 80, [0, 0, 0])
```

### 12.
### 超好听的6451和弦配置（进阶写法）
```python
q = S('C major', 4)
r = q%(64516458, 1/2, 0.3/4, 5)
r = [i('omit7')^2 for i in r]
/r*2, instrument=5
```

### 13.
### 轻松的都市风格氛围音乐（有转调）
```python
a = C('CM9') @ [1,3,5,2.1,4.1,5.1] % (1, 1/8) | 1/4
bass = chord('C2, A#1') % ([1, 1], [1, 1]) * 4
piano = (a | a - 2) * 4
string = C('CM9', 4) % (1, 0)
string |= string - 2
string.setvolume('all', 50)
string %= 4
oboe1 = chord('B5[.16;.16], C6[.16;.16], D6[1;1], C6[.2;.2], E6[.2;.2], D6[1;1], C6[7/8;7/8]')
part1 = P([piano | piano-4, bass | bass-4, string | string-4, oboe1 | oboe1-4], 
          [9, 34, 49, 'Pan Flute'], 
          90,
          [0, 0, 0, 3+7/8])
/part1
```

