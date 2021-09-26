### 使用musicpy的取样机模块，你可以制作更加真实的音乐，也可以不仅限于MIDI文件，可以读取和输出mp3, ogg, wav等音频文件，加载音频采样，SoundFont音源文件等作为取样机的音轨上的音源。这个章节是一些使用musicpy的取样机模块作曲的代码示例。

### **请注意，这些示例里加载的音源文件，有些是SoundFont文件，因为可能的版权问题，在这里不提供下载，可以到网上按照名字找这些SoundFont文件。在每个示例的最后都会提供这些代码示例生成的音乐文件的试听链接。**

### 1.
### 一小段电子舞曲
```python
from musicpy.sampler import *

current_sampler = sampler(3)
current_sampler.load(1, 'EMU II ACOUSTIC GUITAR.sf2')
current_sampler.load(2, 'Arachno.sf2')

bass1 = chord('A1') % (1,) % 4
bass2 = (chord('A1, A2') % (1/16, 1/8) % 4 |
         chord('G1, G2') % (1/16, 1/8) % 4 |
         chord('F1, F2') % (1/16, 1/8) % 4 |
         chord('D1, D2') % (1/16, 1/8) % 4)

guitar1 = (C('Am/A', 3) @ [1,2,3,4,2,3,4,3] % (1, 1/8) |
C('G/A', 3) @ [1,2,3,4,2,3,4,3] % (1, 1/8) |
C('F/A', 3) @ [1,3,1.1,2.1,3,1.1,2.1,1.1] % (1, 1/8) |
C('Dm/A', 3) @ [1,3,1.1,2.1,3,1.1,2.1,1.1] % (1, 1/8))

guitar2 = (C('Am', 4) @ [2,3,1.1,2.1,3,1.1,2.1,1.1] % (1, 1/8) |
C('G', 4) @ [2,3,1.1,2.1,3,1.1,2.1,1.1] % (1, 1/8) |
C('F', 4) @ [2,3,1.1,2.1,3,1.1,2.1,1.1] % (1, 1/8) |
C('Dm', 4) @ [2,3,1.1,2.1,3,1.1,2.1,1.1] % (1, 1/8))

drum1 = drum('2,2,2,2,{!.8;.},2[.16;.],2[.8;.],2[.16;.],2[.8;.],2[.8;.]').notes
drum2 = drum('1,1,1,1,{!.16;.|4}').notes
drum1 &= drum2
drum3 = drum('0,1,2,1,0[.16;.],0[.8;.],1[.16;.],2[.8;.],1[.8;.]').notes

synth_pad1 = chord('E5, G5, C6') % (1,) | chord('E5, B5, D6') % (1,) | chord('E5, A5, C6') % (1,) | chord('D5, F5, A5') % (1,)
synth_pad1.setvolume(80)

bass_part = (bass1 % 2 | bass2 % 4) + 3
guitar_part = (guitar1 % 2 | guitar2 % 4) + 3
drum_part = (drum1 % 4 | drum3 % 16)
synth_pad_part = (synth_pad1 % 4) + 3

result = P([bass_part, guitar_part, drum_part, synth_pad_part], [34, 3, 1, 51], channels=[1, 0, 1, 1], start_times=[0, 0, 4, 8], bpm=165)
result.change_instruments([26, 128], 3)
current_sampler.play(result)
```
[点击这里试听](https://drive.google.com/file/d/1j66Ux0KYMiOW6yHGBidIhwF9zcbDG5W0/view?usp=sharing)

### 2.
### 使用musicpy还原一小段Iron Maiden的The Trooper
```python
from musicpy.sampler import *

current_sampler = sampler(3)
current_sampler.load(1, 'G:/fl studio files/sound modules/sf2 files/16-Bit Style Soundtrack/Music/Arachno.sf2')

guitar11 = translate('D,G,D,{!1/8;.},E[1/4;.],G[1/8;.],{},F#,G,F#,G,{!1/16;.|$1},\
B[1/8;.],G[1/8;.],$1,G[1/8;.],E[1/8;.],E[1/4;.]') % 2

guitar12 = translate('D,G,D,{!1/8;.},E[1/4;.]')

guitar1_part = guitar11 * 2 + guitar12

bass1 = translate('D2,G2,D2,{!1/8;.}')

bass2 = translate('E2[.4;.],{},E2(2)[.16;.],E2[.8;.],{$1},$1(4),E2(2)[.16;.],D2(3)[.8;.]')

bass3 = translate('C2[.4;.],{},C2(2)[.16;.],C2[.8;.],{$1},$1(4),C2(2)[.16;.],D2(3)[.8;.]')

bass4 = translate('D2,G2,D2,{!1/8;.},E2[.4;.]')

bass_part = bass1 + bass2 * 2 + bass3 + bass2[:-3] + bass4

drum_part = drum('8;2;0[1/4;.],1,2,1,0,1,2,1,0,1,2,1,2(3),{4},8;2;0[1/4;.]').notes

guitar21 = translate('F#,G,F#,{!1/8;.},G[1/4;.],B4[1/8;.],{},A,B,A,B,{!1/16;.|$1},\
D5[1/8;.],B4[1/8;.],$1,B[1/8;.],G[1/8;.],G[1/4;.]') % 2

guitar22 = translate('F#,G,F#,{!1/8;.},G[1/4;.]')

guitar2_part = guitar21 * 2 + guitar22

guitar2_part.setvolume(80)

result = P([guitar1_part, bass_part, drum_part, guitar2_part], [31, 34, 1, 31], channels=[0, 0, 0, 0], bpm=165, start_times=[0, 0, 3/8, 0])
result.change_instruments([1, 128], 3)
current_sampler.play(result)
```
[点击这里试听](https://drive.google.com/file/d/1lspnOVY4GGQGQTkV8j-yOA581hESkD8-/view?usp=sharing)
