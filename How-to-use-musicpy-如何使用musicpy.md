# 在这一部分，我将会讲解如何使用musicpy这门语言来做一些音乐上比较实际的应用。

## 读取midi文件，转换成和弦类型，以便于进行各种乐理上的操作
使用read函数可以读取一个midi文件，将midi文件的内容转换成和弦类型。

### read(name, trackind=1, mode='find', is_file=False, merge=False, get_off_drums=True)

read函数的第一个参数name是midi文件名（包括.mid的后缀），

第二个参数trackind是midi文件要读取的轨道数，默认值为1（也就是midi文件的第二个轨道，因为第一个轨道经常用来标记midi文件的初始信息）

第三个参数mode是读取模式，分为'find', 'all'和普通模式。

在find模式下，mode的值为'find'，read函数会智能查找midi文件第一个有音符信息的轨道，

并且转换成和弦类型，伴随着BPM（曲速）和音符开始时间（单位为小节）一起返回，

返回结果的顺序为BPM，和弦类型，开始时间。

在all模式下，mode的值为'all',read函数会查找midi文件的所有的非空的轨道（有音符信息的轨道），并且把每个轨道都转换为和弦类型，

返回的是一个列表，元素为每个轨道的BPM，每个轨道的和弦类型，每个轨道的开始时间（单位为小节）组成的元祖。

当mode的值设置为不是find或者all的时候，就按照普通模式来执行读取，按照参数trackind的值来提取对应的轨道的内容，

并且转换为和弦类型，返回的结果也是BPM，和弦类型，开始时间。

mode的默认值为find。

第四个参数is_file是用来处理当第一个参数name传入的是一个midi文件流的情况。第一个参数name如果是midi文件流，

is_file需要设置为True以进行正常的读取。默认值为False，第一个参数为midi文件名的时候用不到这个参数。

第五个参数merge设置为True的时候，在all模式下，会合并所有读取到的非空的轨道到一个新的和弦类型，

按照每个轨道的开始时间，重新计算每个音符的长度的间隔，并且排序好，返回的是BPM，合并过后的和弦类型，最早的音符的开始时间。

merge的默认值为False。

第六个参数get_off_drums设置为True的时候，在all模式下，会智能查找内容为鼓的轨道（channel为9或者乐器名中含有drum），

并且在转换和弦类型之前过滤掉这些轨道，只转换那些不是鼓的轨道，返回的列表中的轨道都为不是鼓的轨道。

get_off_drums的默认值为True。

read函数使用示例：

比如现在有一个midi文件'Clair de Lune.mid'，这个midi文件只有一个有音符的轨道，里面存储着整首曲子的所有音符的信息，

这个midi文件放在musicpy的文件夹里，现在使用read函数读取
### bpm, A, start_time = read('Clair de Lune.mid')
因为mode的默认值是find，所以默认是使用find模式读取midi文件，也就是智能查找第一个有音符信息的轨道，转换成和弦类型，

返回的结果是BPM，和弦类型，开始时间，在这里使用bpm, A, start_time三个变量来分别对应。

现在我们可以对和弦类型A进行各种乐理上的操作了。

和弦类型A里面存储的是整首曲子的信息，包括所有的音符，音符的间隔。

可以使用基础语法部分里面讲到的很多语法来对曲子A进行乐理上的玩转，比如转调，升调，降调，切片，倒序等等。

我目前正在开发的一首曲子的调性判断算法也可以直接用在这里，不过目前还在开发阶段，还有很多地方需要改进，详情可以看detect_scale函数。

## 把和弦类型写入midi文件，以方便DAW中查看和编辑

使用write函数即可把任意一个音符类型，和弦类型或者任意一句musicpy语言的代码写入midi文件。

实际上play函数里面就有使用到write函数，然后调用电脑的播放器播放midi文件进行演奏。

### write(name_of_midi, chord1, tempo=80, track=0, channel=0, time1=0, track_num=1, mode='new2', instrument=None, save_as_file=True, midi_io=None)

name_of_midi是想要的midi文件名，形成的midi文件的名字。

chord1是想要写入的和弦类型，或者任意的musicpy的代码（只要最后得到的结果是和弦类型或者音符类型即可）。

tempo是想要写入的曲子的BPM（曲速）。

track是想要写入的轨道编号。

channel是想要写入的频道编号，需要注意的是9对应的是鼓的轨道。

time1是想要写入的曲子的起始时间（单位为小节）。

track_num是想要写入的midi文件的轨道数量。

mode是写入midi文件的模式，分为'new', 'new2', 'm', 'm+', 'multi'五种模式。

new模式，创建并且写入一个全新的midi文件，或者覆盖原有的同名的midi文件，只支持写入单个轨道。

new2模式，和new模式做完全一样的事情，区别在于new模式使用midiutil作为最后写入midi文件信息的工具，而new2模式使用的是mido作为最后写入midi文件信息的工具。

m模式和m+模式都是往已存在的midi文件进行追加写入，区别在于m模式是从midi文件的头部开始追加写入（直接加上新的音符，不会覆盖掉原来就有的音符），

m+模式是从midi文件的末尾追加写入。在m模式中，设置time1参数可以选择追加写入的音符的开始位置。

multi模式支持一次性写入多个轨道的音符类型，但是只接收piece类型（乐曲类型），关于piece类型我在基础语法也会进行讲解。

instrument参数是想要写入的轨道的乐器类型，对应的是General Midi的乐器，编号从0~127,可以输入乐器名（General Midi的乐器列表里的乐器名），

也可以直接输入数字（0~127之间的任何一个整数）。

save_as_file参数设置为True的时候，在本地写入或者生成midi文件，不返回任何值。save_as_file设置为False的时候，返回一个midi文件流。默认值为True。

midi_io是在save_as_file设置为False的时候，在函数调用中起到传参作用的参数，用来在函数之间传递midi文件流。

## 判断任意一组音组成的和弦类型的乐理逻辑算法

这个乐理逻辑算法是我完全使用musicpy语言以及其数据结构开发出来的，可以判断非常复杂的和弦组成，

包括原位和弦，转位和弦，省略音，变化音，voicings, 复合和弦等等，这个算法有很多乐理逻辑参数可以设置，

不同的乐理逻辑参数的设置可能会导致不同的判断结果。默认的参数设置适用程度最广泛。

这个乐理逻辑算法判断和弦类型的速度也很快，对于绝大部分的和弦都是极速判断出结果。

这个和弦判断的算法在detect函数里，detect函数本身的内容就是这个和弦判断的算法，接下来讲讲detect函数的用法。

    detect(a,
           mode='chord',
           inv_num=False,
           rootpitch=5,
           ignore_sort_from=False,
           change_from_first=True,
           original_first=True,
           ignore_add_from=True,
           same_note_special=False,
           whole_detect=True,
           return_fromchord=False,
           two_show_interval=True,
           poly_chord_first=False)

