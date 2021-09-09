## 目录
- [快速制作和弦琶音](#快速制作和弦琶音)

## 快速制作和弦琶音
2021年8月新增了快速制作和弦琶音的函数`arpeggio`, 你可以指定和弦类型，和弦琶音的八度范围，音符长度和音符间隔，也可以选择播放上行琶音或者下行琶音，或者两者都生成。你也可以使用`arp`作为简写。
```python
arpeggio(chord_type,
          start=3,
          stop=7,
          durations=1 / 4,
          intervals=1 / 32,
          first_half=True,
          second_half=False)

# chord_type: 表示和弦类型的字符串，可以使用C函数支持的语法，也可以是和弦类型

# start: 和弦琶音开始的八度数

# stop: 和弦琶音结束的八度数

# durations: 和弦琶音的音符长度

# intervals: 和弦琶音的音符间隔

# first_half: 生成上行的和弦琶音

# second_half: 生成下行的和弦琶音

Cmaj7_arpeggio = arpeggio('Cmaj7')

>>> Cmaj7_arpeggio
[C3, E3, G3, B3, C4, E4, G4, B4, C5, E5, G5, B5, C6, E6, G6, B6] with interval [0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125]

Cmaj7_arpeggio = arp('Cmaj7', 3, 6)

>>> Cmaj7_arpeggio
[C3, E3, G3, B3, C4, E4, G4, B4, C5, E5, G5, B5] with interval [0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125, 0.03125]
```
