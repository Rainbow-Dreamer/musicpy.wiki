## 目录
- [快速制作和弦琶音](#快速制作和弦琶音)
- [重新设定和弦类型的整体八度数](#重新设定和弦类型的整体八度数)
- [与其他midi信息一起构建和弦类型](#与其他midi信息一起构建和弦类型)
- [清除音色改变的midi信息](#清除音色改变的midi信息)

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

## 重新设定和弦类型的整体八度数
你可以使用`reset_octave`函数来把一个和弦类型的整体八度数进行设定，以和弦类型的第1个音的八度数为标准，把和弦类型整体移动到你设定的八度数，返回的是一个新的和弦类型。这个方法在你不知道本来的和弦的整体八度数的情况下很有用。
```python
a = C('Cmaj7', 5)

>>> a
[C5, E5, G5, B5] with interval [0, 0, 0, 0]

b = a.reset_octave(3)

>>> b
[C3, E3, G3, B3] with interval [0, 0, 0, 0]
```

## 与其他midi信息一起构建和弦类型
一般来说，你可以在构建和弦类型时传入`other_messages`的属性来添加其他的midi信息，但是如果你想在和弦类型构建之后再添加其他的midi信息，你可以直接设定和弦类型的`other_messages`属性，也可以使用和弦类型的`with_other_messages`函数来获得新的有着其他的midi信息的和弦类型。请注意`other_messages`是一个其他的midi信息的列表。
```python
a = C('Cmaj7')

b = a.with_other_messages([controller_event(controller_number=1, parameter=50)])

>>> b.other_messages

[<musicpy.structures.controller_event object at 0x000001AA05730188>]
```

## 清除音色改变的midi信息
