### 1.
### 使用musicpy还原Rolling Star - Yui
```python
bass11 = translate('B1(8)[.8;.],D2(8)[.8;.],A1(8)[.8;.],G1(8)[.8;.]')
bass12 = translate('G1(6)[.8;.], A1(2)[.8;.]')
bass1 = bass11 % 2 | bass12

guitar11 = translate('B3[.4;.],D4[.8;.],E4[.4.;.],D4[.8;.],E4[.8;.]')
guitar12 = guitar11.down(2, 1)
guitar13 = guitar12.down(1, [2, 4])
guitar14 = translate('G3[.4;.],B3[.8;.],A4[5/8;.]')
guitar1 = (guitar11|guitar12|guitar13|guitar14) % 2

drum_mapping['8'] = N('A3').degree
drum11 = drum('8;0,1,2,1,{1},0,1,2,1,{5},8;0,1;2(2),5,4,2;4(3)').notes
drum12 = drum('8;0;1;2,1;2(2),5,4,2;4(3)').notes
drum1 = drum11 % 2 | drum12

synth11 = translate('D5[.8;.],B5[.8;.],{16}')
synth1 = synth11

result = P([bass1, guitar1, drum1, synth1],
           [34, 31, 1, 91],
           tempo=165,
           channels=[0,1,9,2],
           start_times=[0,0,0,4])

play(result)
```
![](https://github.com/Rainbow-Dreamer/musicpy/blob/master/examples/example1.mp4)