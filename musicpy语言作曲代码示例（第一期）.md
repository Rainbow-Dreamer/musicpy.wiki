### 1. 
### 东方主旋律：
```python
play((getchord_by_interval('D#4', [5,7,10,7,5], 1/2, 1/8)*3 + getchord_by_interval('F4', [1,0,-4], 1/2, 1/8)) * 3, 150)
```
### 2. 
```python
a = C('Am7')
play(a.period(1/8)*4 + a.up(2).period(1/8)*4 + chd(a[1].up(3), 'maj7').set(interval=1/8))
```
### 演奏出A小七和弦后接休止符半拍4遍，然后B小七和弦后接休止符半拍4遍，然后C大七和弦分解和弦1遍。
### (以上这两个例子都是没有使用进阶写法的，使用进阶写法可以让musicpy语言看起来更加紧凑，简短)
### 3. 
```python
a = C('Dmaj7') % (1/4,1/4) | C('Cmaj7') | C('Fadd9',3) | C('D#maj7',4) | (C('Dmaj7',3)/-2) % (5/4,)
b = chord(['F#5','G5','A5','B5','G5'], 1/8,1/8)   
play(a & b, 140, instrument=1)
```
### (第3个例子使用了很多进阶写法，代码看起来紧凑了很多，而且对于两个和弦类型的连接的进阶写法使用分隔符'|'也可以有类似小节线的感觉，可以增强代码的可读性。除此之外，和弦连接的分隔符'|'也可以使用'//'来替代，可以看个人喜好使用)
### 4.
```python
a = (C('Amaj7')@2|0.25)*4 + (C('G#m7')@2|0.25)*4 + (C('Gmaj7')@2|0.25)*4 + (C('F#m7')@2|0.25)*4    
play(a + a % (1/4,1/4), 165, instrument=9)
```
### (半音下行大七小七和弦交替)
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
### (一段有恐怖氛围的音乐，管弦乐音色)
### 6. 
```python
q = scale('C4', 'major')
r = q%(6451, 0.3/4, 0.5/4, 5)
r = [i.omit(3).inversion_highest(3) for i in r]
/r*2, instrument=47
```
### (很好听的6451和弦配置，竖琴音色)
### 7. 
```python
q = scale('C4', 'major')
r = q%(6451, 0.3/4, 0.5/4, 5)
r = [i.omit(4).inversion_highest(2) for i in r]
/r*2, instrument=47
```
### (另一个很好听的6451和弦配置，竖琴音色)
### 8.
```python
a = C('Baug9', 4) @ [2, 3, 4, 1.1, 5, 1.1, 4, 3] % (1/8,1/8)
b = C('BmM9', 4) @ [2, 3, 4, 1.1, 5, 2.1, 5, 1.1] % (1/8,1/8)
part1 = (a + b)*2
part2 = (C('Baug9',4, 1, 0) | C('BmM9',4, 1, 0)) % 2
part2.setvolume('all', 80)
/P([part1, part2], [26,49], 100, [0,0])
```
### (恐怖阴森的配乐，使用到的乐器：民谣吉他(steel-string acoustic guitar)和管弦乐)
### 9.
```python
q = scale('C4', 'major')
r = q%(64516458, 0.3/4, 2/4, 5)
r = [i.omit(4).inversion_highest(2) for i in r]
/r*2, instrument=5
```
### (很好听的6451和弦配置，电钢琴音色)
### 10.
```python
a = chord(['C2','G1','C2','Ab1','Bb1','G1'],[15/8,1/8,2,2,1.5,3/4], [15/8,1/8,2,2,1.5,3/4])
b = C('Cm', 5, 1/8) | 3/8 | C('Bb', 4, 1/8) | 3/8 | C('Ab', 4, 1/8) | 3/8 | C('Bb', 4, 1/2)
b2 = C('Cm', 5, 1/8) | 3/8 | C('Bb', 4, 1/8) | 3/8 | C('Abmaj7', 4, 1/8) | 3/8 | C('Gsus', 4, 3/4)
c = ((b | 7/8) % 3) | b2 | 7/8
a2 = chord(['C2'],1/8,1/8)*32 + chord(['Ab1'],1/8,1/8)*16 + chord(['Bb1'],1/8,1/8)*12 + chord(['G1'],1/8,1/8)*4
/piece([a, c, a2%2, c%2], [1, 81, 34, 81], 130, [0, 1/4, 8, 33/4])
```
### (80年代硬摇滚或者流行金属风格，使用到的乐器：钢琴，合成器音色，电贝斯)
### 11.
```python
a = chd('B4','maj9').sort([2,3,4,1,5])
b = chd('B4','maj9').sort([2,3,4,1,5,2])
q = a + a[2:-1].reverse()
q2 = b + b[4:-1].reverse()
/(q.set(1/8,1/8) + q2.set(1/8,1/8))*2, 100, instrument=50
```
### (恐怖氛围音乐，管弦乐音色)
## 后续会有更多作曲示例，敬请期待
### （打开musicpy文件夹里musicpy editor.pyw这个我专门为musicpy这门语言编写的代码编辑器，复制粘贴代码进去输入框就可以马上听到音乐了。musicpy editor.pyw这个程序需要的额外的库有pillow, pygame,如果电脑里还没有安装这两个库请先安装，以正常使用此编辑器。或者你也可以打开你用的python的IDE，先写
```python
from musicpy import *
```
然后直接复制粘贴代码运行，不过需要注意的是播放音乐的play函数的语法在我写的代码编辑器里是有我设计的语法糖的，play函数可以在代码编辑器里简化成"/"放在开头，后面直接跟着音乐代码，不需要括号，比如
```python
/r*2, instrument=5
```
这样，如果是在python的IDE里运行代码，请将例子中的任何有"/"开头的语句换成"play(斜杠后的语句)"才可以正常地运行，比如
```python
play(r*2, instrument=5)
```
在IDE里运行代码之前要记得先在cmd里运行
```shell
pip install musicpy
```

## 下一章 [musicpy语言作曲代码示例（第二期）](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy%E8%AF%AD%E8%A8%80%E4%BD%9C%E6%9B%B2%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B%EF%BC%88%E7%AC%AC%E4%BA%8C%E6%9C%9F%EF%BC%89)

