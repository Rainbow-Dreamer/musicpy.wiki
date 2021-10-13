### 在这一部分，我将会讲解如何使用musicpy这门语言来做一些音乐上比较实际的应用。

## 目录
  - [读取midi文件，转换成和弦类型，以便于进行各种乐理上的操作](#读取midi文件转换成和弦类型以便于进行各种乐理上的操作)
  - [把和弦类型写入midi文件，以方便DAW中查看和编辑](#把和弦类型写入midi文件以方便DAW中查看和编辑)
  - [判断任意一组音组成的和弦类型的乐理逻辑算法](#判断任意一组音组成的和弦类型的乐理逻辑算法)
  - [我专门为musicpy这个项目写了一个高效的IDE供大家使用](#我专门为musicpy这个项目写了一个高效的IDE供大家使用)

## 读取midi文件，转换成和弦类型，以便于进行各种乐理上的操作
使用read函数可以读取一个midi文件，将midi文件的内容转换成和弦类型。

```python
read(name,
     trackind=1,
     mode='find',
     is_file=False,
     merge=False,
     get_off_drums=False,
     to_piece=False,
     split_channels=False,
     clear_empty_notes=False,
     clear_other_channel_msg=True,
     add_pan_volume=True)
```

* name: midi文件名（包括.mid文件扩展名）

* trackind: midi文件要读取的轨道数，默认值为1（也就是midi文件的第二个轨道，因为第一个轨道经常用来标记midi文件的初始信息）

* mode: 读取模式，分为`find`, `all`和普通模式。mode的默认值为`find`。

    1. 在find模式下，mode的值为`find`, read函数会智能查找midi文件第一个有音符信息的轨道，并且转换成和弦类型，伴随着BPM（曲速）和音符开始时间（单位为小节）一起返回，返回的是一个元素为BPM，和弦类型，开始时间的列表。

    2. 在all模式下，mode的值为`all`, read函数会查找midi文件的所有的非空的轨道（有音符信息的轨道），并且把每个轨道都转换为和弦类型，返回的是一个列表，元素为每个轨道的BPM，每个轨道的和弦类型，每个轨道的开始时间（单位为小节）组成的列表。

    3. 当mode的值设置为不是`find`或者`all`的时候，就按照普通模式来执行读取，按照参数trackind的值来提取对应的轨道的内容，并且转换为和弦类型，返回的结果也是一个元素为BPM，和弦类型，开始时间的列表。

* is_file: 是用来处理当第一个参数name传入的是一个midi文件流的情况。第一个参数name如果是midi文件流，is_file需要设置为True以进行正常的读取。默认值为False，第一个参数为midi文件名的时候用不到这个参数。

* merge: 设置为True的时候，在all模式下，会合并所有读取到的非空的轨道到一个新的和弦类型，按照每个轨道的开始时间，重新计算每个音符的长度的间隔，并且排序好，返回的是BPM，合并过后的和弦类型，最早的音符的开始时间。  
merge的默认值为False。

* get_off_drums: 设置为True的时候，在all模式下，会智能查找内容为鼓的轨道（channel为9），并且在转换和弦类型之前过滤掉这些轨道，只转换那些不是鼓的轨道，返回的列表中的轨道都为不是鼓的轨道。  
get_off_drums的默认值为False。

* to_piece: 设置为True的时候，在mode为`all`的时候，会把读取的midi文件转换为piece类型，每个乐器和轨道的信息都会存储在里面，默认值为False。

* split_channels: 当读取的midi文件是把所有不同的乐器的音符全部放在一个midi通道里，设置这个参数为True以转换为正确的乐曲类型。

* clear_empty_notes: 设置为True时，在转换每个音轨为和弦类型时将所有duration <= 0的音符类型去除。

* clear_other_channel_msg: 设置为True时，会清除返回的每一个音轨中不属于当前音轨的通道编号的midi信息，如果merge设置为True，则会清除合并的音轨中所有含有`channel`属性的midi信息。

* add_pan_volume: 设置为True时，当mode为`all`, merge为True时，读取到的pan和volume信息会转换为MIDI的CC信息存到返回的和弦类型的`other_messages`里。

### read函数使用示例：

比如现在有一个midi文件`Clair de Lune.mid`，这个midi文件只有一个有音符的轨道，里面存储着整首曲子的所有音符的信息，

这个midi文件放在musicpy的文件夹里，现在使用read函数读取

```python
bpm, A, start_time = read('Clair de Lune.mid')
```

因为mode的默认值是find，所以默认是使用find模式读取midi文件，也就是智能查找第一个有音符信息的轨道，转换成和弦类型，

返回的结果是BPM，和弦类型，开始时间，在这里使用bpm, A, start_time三个变量来分别对应。

现在我们可以对和弦类型A进行各种乐理上的操作了。

和弦类型A里面存储的是整首曲子的信息，包括所有的音符，音符的间隔。

可以使用基础语法部分里面讲到的很多语法来对曲子A进行乐理上的玩转，比如转调，升调，降调，切片，倒序等等。

我目前正在开发的一首曲子的调性判断算法也可以直接用在这里，不过目前还在开发阶段，还有很多地方需要改进，详情可以看detect_scale函数。

## 把和弦类型写入midi文件，以方便DAW中查看和编辑

使用write函数即可把任意一个音符类型，和弦类型或者任意一句musicpy语言的代码写入midi文件。

实际上play函数里面就有使用到write函数，然后调用pygame播放生成的midi文件。

```python
write(current_chord, 
      bpm=80,
      track_ind=0,
      channel=0,
      start_time=None,
      track_num=1,
      name='temp.mid',
      instrument=None,
      i=None,
      save_as_file=True,
      midi_io=None,
      **other_args,
      msg=None,
      nomsg=False)
```

* current_chord: 想要写入的和弦类型，或者任意的musicpy的代码（只要最后得到的结果是和弦类型或者音符类型即可）。

* bpm: 想要写入的曲子的BPM（曲速）。

* track_ind: 想要写入的轨道编号。

* channel: 想要写入的频道编号，需要注意的是9对应的是鼓的轨道。

* start_time: 想要写入的曲子的起始时间（单位为小节），如果为None，则使用和弦类型自带的start_time。

* track_num: 想要写入的midi文件的轨道数量。

* name: 想要的midi文件名，生成的midi文件的名字。

* instrument: 想要写入的轨道的乐器类型，对应的是General Midi的乐器，编号从0~127,可以输入乐器名（General Midi的乐器列表里的乐器名），也可以直接输入数字（0-127之间的任何一个整数）。

* i: 与instrument参数一样

* save_as_file: 设置为True的时候，在本地写入或者生成midi文件，不返回任何值。save_as_file设置为False的时候，返回一个midi文件流。默认值为True。

* midi_io: 在save_as_file设置为False的时候，在函数调用中起到传参作用的参数，用来在函数之间传递midi文件流。

* other_args: 其他的midi文件写入的一些配置参数，包括：  
deinterleave=False,  
ticks_per_quarternote=960,  
remove_duplicates=False,  
file_format=1,  
adjust_origin=False,  
eventtime_is_ticks=False  
(这些参数具体请参考midiutil的文档)

* msg: 你想要写入midi文件的其他的midi信息，可支持的类型请看基础语法(八)

* nomsg: 可以设置是否写入其他的midi信息,为True的时候将不会写入

## 判断任意一组音组成的和弦类型的乐理逻辑算法

这个乐理逻辑算法是我完全使用musicpy语言以及其数据结构开发出来的，可以判断非常复杂的和弦组成，

包括原位和弦，转位和弦，省略音，变化音，voicings, 复合和弦等等，这个算法有很多乐理逻辑参数可以设置，

不同的乐理逻辑参数的设置可能会导致不同的判断结果。默认的参数设置适用程度最广泛。

这个乐理逻辑算法判断和弦类型的速度也很快，对于绝大部分的和弦都是极速判断出结果。

这个和弦判断的算法在detect函数里，detect函数本身的内容就是这个和弦判断的算法，接下来讲讲detect函数的用法。（伴随着算法的更新改进，一直有新的乐理配置参数加入，所以最后是省略号）
```python
detect(a,
       mode='chord',
       inv_num=False,
       rootpitch=4,
       change_from_first=True,
       original_first=True,
       same_note_special=False,
       whole_detect=True,
       return_fromchord=False,
       two_show_interval=True,
       poly_chord_first=False,
       root_position_return_first=True,
       alter_notes_show_degree=False,
       ...)
```
具体的使用的例子如下：
```python
detect('A5, C5, E5, G5')
>>> Am7
```
会对A5, C5, E5, G5这组音符进行乐理逻辑分析，返回的是这组音符组成的和弦类型（包括根音的音名）`Am7`。

这里只稍微提一下这个算法的大概，这个算法想要详细讲解的话需要一整个章节，如果想了解这个算法的完整的细节请看我在wiki为这个算法写的章节[我在musicpy的基础上开发的原创的按照乐理逻辑判断任意一组音组成的和弦类型的算法](https://github.com/Rainbow-Dreamer/musicpy/wiki/%E6%88%91%E5%9C%A8musicpy%E7%9A%84%E5%9F%BA%E7%A1%80%E4%B8%8A%E5%BC%80%E5%8F%91%E7%9A%84%E5%8E%9F%E5%88%9B%E7%9A%84%E6%8C%89%E7%85%A7%E4%B9%90%E7%90%86%E9%80%BB%E8%BE%91%E5%88%A4%E6%96%AD%E4%BB%BB%E6%84%8F%E4%B8%80%E7%BB%84%E9%9F%B3%E7%BB%84%E6%88%90%E7%9A%84%E5%92%8C%E5%BC%A6%E7%B1%BB%E5%9E%8B%E7%9A%84%E7%AE%97%E6%B3%95)  
detect函数的这些参数的具体含义和用法也在这里有写。

## 我专门为musicpy这个项目写了一个高效的IDE供大家使用

musicpy editor.pyw这个文件是我专门为musicpy语言开发的一个IDE，电脑上有安装python的可以直接打开musicpy editor.pyw使用，因为这个编辑器需要的依赖库pygame和pillow在pip install musicpy的时候已经顺带安装了，不需要再安装其他的依赖库。电脑上没有安装python的可以到release那边下载最新版的musicpy.editor.exe，放到`musicpy editor`这个文件夹里的`English Version/中文版`文件夹里，打开exe文件就可以使用了。

这个编辑器里面有很多方便快速写musicpy代码的功能，并且可以实时听到对应的音乐。

接下来详细介绍一下这个编辑器。

首先，在上面的框输入musicpy代码，在下方的框显示结果，实时运行，不使用print和自动补全都是默认打开的，不用的时候也可以到对应的打钩框关闭。自动补全让你在写代码时可以只打一两个字符就给出一个包含这几个字符的函数方法的列表，让你快速选择，鼠标点击和方向盘上下键加上回车选择都可以。自动补全在一个对象的"."之后也会开启，此时的自动补全列表是这个对象所拥有的类方法和属性。小括号和中括号自动配对补全（打出左边的括号，会自动填上右边的括号），并且输入的光标自动放在两个括号之间。文件栏里面有打开musicpy代码文件（只要是文本文件格式都可以），保存当前写的musicpy代码为文件，以及设置。这个编辑器也支持语法高亮，同时大家也可以在设置里自己定制语法高亮的内容和对应的颜色。

我还给这个编辑器加入了输入以及输出界面的开灯/关灯功能，让大家可以在白底黑字主题和黑底白字主题来回切换，以适应不同程序员的的口味。同时，大家可以自己选择字体类型和字体大小，以及自己定制编辑器的部件的背景颜色，字体颜色以及鼠标光标移到部件上显示的颜色。设置文件config.py里的所有参数都可以修改，而且不需要打开config.py修改，只需要打开编辑器，然后点击左上角的文件——设置，在弹出的设置窗口里修改参数，然后点击保存按钮就可以了。某些参数修改后需要重启编辑器才会看到修改后的效果，我接下来在介绍设置里的参数的部分会说。

在设置里的参数的说明：
* bakground_image: 可以选择背景图片的文件路径，点击“更改”按钮就可以打开一个文件浏览框，选择自己想要设置的背景图片的文件路径，也可以手动输入文件路径。修改之后点击保存就会重新加载背景图片。

* background_places: 背景图片的位置，第一项为x（横向）的坐标，第二项为y（纵向）的坐标，以编辑器的左上角为0, 0（原点），x从左往右加大，y从上往下加大。修改之后点击保存就会重新加载背景图片的位置。

* eachline_character: 自动换行每一行的最大字数。

* pairing_symbols: 自动补全符号的列表，大家可以自己定制想要自动补全的符号，比如打一个`(`会自动补全`)`。

* wraplines_number： 自动换行的时候每两行之间的空行数。

* font_type: 输入和输出窗口的字体类型。

* font_size: 输入和输出窗口的字体大小。

* background_mode: 开灯/关灯模式的参数，`white`表示开灯模式，`black`表示关灯模式，在编辑器的主界面会有一个按钮可以切换开灯和关灯。

* grammar_highlight: 语法高亮的字典，键为颜色名称，值为需要语法高亮为这种颜色的单词的列表。

* background_color: 编辑器里的部件的背景颜色。（需要重启编辑器才能看到修改后的效果）

* foreground_color: 编辑器里的部件的字体颜色。（需要重启编辑器才能看到修改后的效果）

* active_background_color: 鼠标光标移到编辑器里的部件上显示的颜色。（需要重启编辑器才能看到修改后的效果）

* day_and_night_colors: 开灯/关灯模式分别对应的输入窗口和输出窗口的背景颜色名称。（需要重启编辑器才能看到修改后的效果）

* search_highlight_color: 搜索关键词时的匹配片段的高亮的颜色，依次为一般高亮颜色，选中高亮颜色

不使用print如果打勾，在输入一行代码时，在每一行，如果有可以显示出来的东西，下面的框就会显示，等价于自动加上了print。实时运行如果打勾，编辑器会在你写的代码发生改变时实时运行你写的代码，并且在下方的框里显示出结果（如果不使用print打勾的话）。在这个musicpy编辑器里，除了实时运行，自动补全，不使用print的几个打勾框和文件栏之外，还有保存的按钮，保存当下写的代码为文件；运行的按钮，运行当下写的代码，如果当前的代码运行会出现错误，则显示出错误信息在下方的框里，并且不会影响到编辑器的正常工作。在实时运行的时候，如果当前的代码运行会出现错误，则在下方的框不会显示任何东西，此时点击运行的按钮可以看到错误信息；自动换行的按钮，可以让下面的框显示的运行结果自动换行。

这个musicpy编辑器有几个非常好用的功能，接下来一一介绍。
```python
1.在一行musicpy代码之前加上`/`,就会直接播放这段代码代表的音乐，并且是内部播放，并不会打开任何电脑上的播放器。
与此同时也会在musicpy文件夹里生成当前的musicpy代码对应的midi文件。这个语法等价于在这行代码放在play函数里面，
play函数的参数设置可以用英文的逗号跟在代码的后面，比如bpm（曲速），instrument(乐器)等等的选择。
建议实时运行同时打开（默认是打开的），就可以musicpy代码写到哪，加上`/`就可以马上听到。
比如在编辑器里写
/C('Dmaj7') % 4 | C('Em7') % 4, 150
就可以直接听到这段musicpy语言对应的音乐了。
2.在一行musicpy代码前（特别是表示一个和弦的代码）加上`?`可以得到这个和弦按照乐理逻辑判断出来的和弦类型名称，比如
?chord(['C','E','G','B'])
会得到Cmaj7（原位和弦的时候会返回一个列表，列表里是这个和弦类型的各种版本的称呼）。
这个语法等价于表示一个和弦的musicpy代码放在detect函数里面，detect函数的参数配置也可以用英文的逗号跟在代码的后面。
```
点击鼠标右键可以弹出IDE的菜单，可以选择播放选中的musicpy语句，也可以选择可视化播放选中的musicpy语句，可视化的窗口是我写的另一个音乐相关的项目，智能钢琴[Ideal Piano](https://github.com/Rainbow-Dreamer/Ideal-Piano)的主体。

在鼠标右键菜单中，可以选择导入midi文件，（在文件栏里也有）选择一个midi文件之后会自动生成一个默认参数的read函数的代码，并且赋值给一个变量new_midi_file，
变量名可以自行修改。停止播放是用来在播放musicpy代码时，如果只想听一段，不想听完整首曲子，那么可以马上停止播放。使用搜索功能可以搜索关键词。

这个编辑器里有内置很多电脑键盘的快捷键的组合，分别对应多种不同的功能。

ctrl + f 弹出搜索框  

ctrl + e 停止播放  

ctrl + d 导入midi文件  

ctrl + w 打开文件(文本文件)  

ctrl + s 保存当前的代码为文本文件  

ctrl + q 关闭编辑器  

ctrl + r 运行当前的代码  

ctrl + g 开灯/关灯  

ctrl + b 打开设置  

ctrl + t 打开可视化钢琴的设置  

ctrl + c, ctrl + a, ctrl + v, ctrl + x, ctrl + z, ctrl + y这些快捷键组合与大部分的文本编辑器的功能相同，分别为复制，全选，粘贴，剪切，撤销，恢复

ctrl + 鼠标滚轮可以调节字体大小，往上滚字体变大，往下滚字体变小，并且会自动保存改变后的字体大小的设置。

右下角的Line Col显示的是当前输入光标所在的行数和列数，以方便在代码出错的时候查看对应的位置。

alt + z 播放选中的musicpy代码  

alt + x 可视化播放选中的musicpy代码

这个musicpy编辑器我之后还会多加完善，希望大家用的开心~
```
(以下这些算法都是我已经在musicpy里开发出来的算法，其中大部分的算法都已经有很不错的效果了，以后我会找时间把这些算法写到wiki中)
把任意一首曲子的主旋律与和弦分离出来的算法
把曲子的所有和弦按照乐理逻辑逐个提取出来的算法
对曲子的调性进行分析与判断的算法（可以选择曲子的某个部分）
对曲子进行和弦功能分析的算法（作曲分析）
输入吉他的按弦状态（品数），得到具体的和弦类型的算法
我写的智能钢琴软件Ideal Piano的应用
负面和声转换的算法
```