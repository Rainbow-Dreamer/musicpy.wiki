### 1.
### 非功能和声游戏bgm（正常速度，160BPM）
### a = C('Cm7',4,1,1/8) @ [1,3,4,2.1,4.1] | 3/8
### #/a % 4 | (a - 3) % 4, 165, instrument=5
### piano = a % 4 | (a - 3) % 4
### bass = (chord('C2, C2, G2, C2, A#2, C2, C3, C2') % 4) % (1/8, 1/8)
### bass += (bass - 3)
### /P([piano, bass], [1, 34], 165, [0, 0]) * 2<br/><br/>

### 2.
### 非功能和声游戏bgm（speedcore，330BPM）
### a = C('Cm9',4,1,1/8) @ [1,3,5,2.1,4.1] | 3/8
### piano = a % 4 | (a + 3) % 4
### bass = (chord('C2, C2, G2, C2, A#2, C2, C3, C2') % 4) % (1/8, 1/8)
### bass += (bass + 3)
### import random
### drum = concat([chord(random.choice(['D2','E2','G2'])) for i in range(64)]) % (1/8, 1/8)
### /P([piano, bass, drum], [1, 34, 1], 500, [0, 0, 0], channels=[1,2,9]) * 2<br/><br/>

### 3.
### 非功能和声游戏bgm（doom metal，25BPM）
### a = C('Cm9',2,1/4,1/8) @ [1,3,5,2.1,4.1] | 3/8
### piano = a % 4 | (a + 3) % 4
### bass = (chord('C2, C2, G2, C2, A#2, C2, C3, C2') % 4) % (1/8, 1/8)
### bass += (bass + 3)
### import random
### drum = concat([chord(random.choice(['D2','E2','G2'])) for i in range(64)]) % (1/8, 1/8)
### /P([piano, bass, drum], [31, 34, 1], 25, [0, 0, 0], channels=[1,2,9]) * 8<br/><br/>

### 4.
### 恐怖氛围配乐
### a = C('Caug9') @ [1,3,5,2.1,4.1,5.1] % (1, 1/8) | 1/4
### bass = chord('C2, A#1') % ([1, 1], [1, 1]) * 4
### piano = (a | a - 2) * 4
### string = C('Caug9', 4) % (1, 0)
### string |= string - 2
### string.setvolume('all', 60)
### /P([piano, bass, string%4], [9, 34, 49], 80, [0, 0, 0])<br/><br/>

### 5.
### 吉他分解和弦演奏 (nylon string)
### piano = C('CM7',4, 1)^2 | C('G7sus', 3, 1)^2 | C('A7sus', 3, 1)^2 | C('FM7', 3, 1)^2
### bass = chord('C3') % (1,1)
### import random
### drum = concat([chord(random.choice(['D2','E2','G2'])) for i in range(32)]) % (1/4, 1/4)
### #/P([piano, bass, drum], [1, 34, 1], 100, [0, 0, 0], channels=[1,2,9]) * 2
### /(piano%(1/4, 1/8) * 2)-octave, 100, instrument=25<br/><br/>

### 6.
### 吉他分解和弦演奏另一个和弦进行 (nylon string)
### guitar = (C('CM7',4, 1/4, 1/8)^2 | C('G7sus', 3, 1/4, 1/8)^2 
### | C('A7sus', 3, 1/4, 1/8)^2 | C('Em7', 3, 1/4, 1/8)^2 | 
### C('FM7', 3, 1/4, 1/8)^2 | C('CM7', 4, 1/4, 1/8)@1 |
### C('AbM7', 3, 1/4, 1/8)^2 | C('G7sus', 3, 1/4, 1/8)^2)
### /(guitar * 2)-octave, 100, instrument=25<br/><br/>

### 7.
### 电钢琴演奏和弦进行，按照一定的规则演奏和弦内音
### rule = lambda x: x @ [1, 3, 4, 2.1, 3.1, 4, 1.1, 3.1] % (1/4, 1/8)
### rule2 = lambda x: x @ [1, 3, 4, 2.1, 3.1, 4, 2.1, 3.1] % (1/4, 1/8)
### a = (rule(C('Cmaj7',4)) |
###      rule(C('Fmaj7',3)) |
###      rule2(C('G7, b9, omit 5',3)) |
###      rule(C('Bdim7',3)) |
###      rule(C('Am7', 3)) |
###      rule2(C('D7', 3) ^ 2) |
###      rule2(C('FmM7', 3) ^ 2) |
###      rule2(C('G7,#5', 3)))
### /a * 2, 150, instrument=5<br/><br/>


