# Welcome to musicpy wiki!

[English [中文](#欢迎来到musicpy百科)]

Musicpy is a music programming language in Python designed to write music in very handy syntax through music theory and algorithms for musicians. 

Musicpy can not only compose music, but also has many algorithms in analyzing music notes, including complex chord detection based on music theory, 
split main melody and chords for any music and so on.

In this wiki, I am going to talk about the data structures and basic syntax of musicpy, and how to use it. 

The initial purpose of why I design this language is to write music in codes with handy syntax, and the most important thing is, this language is completely designed for music theory, which means you can do anything you want in music theory when using this language.

I am trying my best to completely transform the entire music theory system into pure mathematical models (and structures) and computerized system in this project, to build a whole system of music theory that the computers could understand easily, which makes everybody can do researches in designing and developing algorithms about music theory and music itself, intellectualized analysis of music, making experimental music and so on in the world of musicpy. (and of course you can use musicpy to compose any genres of music you like, classical music, jazz, rock, pop, edm and so on)

For the data structure of musicpy, just see the page ["Data structures of musicpy"](https://github.com/Rainbow-Dreamer/musicpy/wiki/Data-structures-of-musicpy).

For the basic syntax of musicpy, just see the page ["Basic syntax of musicpy"](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-1).

For how to use musicpy, just see the page ["How to use musicpy"](https://github.com/Rainbow-Dreamer/musicpy/wiki/How-to-use-musicpy).

For musicpy composition codes examples, just see the page ["musicpy composition code examples"](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy-composition-code-examples-part-1)

I added a new module called `sampler` for musicpy in June 2021, this module can load sound modules such as audio files and soundfonts files (.sf2, .sf3, .dls) and play or export audio files with musicpy, it is very easy and convenient to use.  
To learn how to use this module, please refer to the documentation here ["musicpy sampler module"](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy-sampler-module)

If you want to explore more on the music analysis algorithms side with musicpy, you can start from here ["split the main melody and chords from a piece of music"](https://github.com/Rainbow-Dreamer/musicpy/wiki/My-original-algorithm-for-extracting-the-main-melody-and-all-chords-from-a-complete-piano-piece-based-on-musicpy)

I will add more pages for explaning more details of musicpy.

## Contents
* [Data structures of musicpy](https://github.com/Rainbow-Dreamer/musicpy/wiki/Data-structures-of-musicpy)
* [Basic syntax of musicpy](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-1)
* [How to use musicpy](https://github.com/Rainbow-Dreamer/musicpy/wiki/How-to-use-musicpy)
* [musicpy composition codes examples](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy-composition-code-examples-part-1)
- The analyzing algorithms based on music theory I designed using musicpy
  - [split the main melody and chords from a piece of music](https://github.com/Rainbow-Dreamer/musicpy/wiki/My-original-algorithm-for-extracting-the-main-melody-and-all-chords-from-a-complete-piano-piece-based-on-musicpy)
  - [analyze and detect chord types of any set of notes based on music theory](https://github.com/Rainbow-Dreamer/musicpy/wiki/My-original-algorithm-based-on-musicpy-to-determine-the-chord-type-of-any-group-of-notes-according-to-the-logic-of-music-theory)
* [musicpy sampler module](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy-sampler-module)

# 欢迎来到musicpy百科！

[[English](#Welcome-to-musicpy-wiki) 中文]

Musicpy是一门基于python的领域特定的音乐编程语言，是设计给音乐人通过乐理逻辑和算法在非常简洁的语法下创作音乐的。

Musicpy不只可以用来写代码作曲，它还有一些我自己开发的音乐分析算法，包括判断任何一组音组成的和弦类型的乐理逻辑算法，分离出一首曲子的主旋律与和弦部分的算法。

在这个百科，我将主要讲解musicpy的数据结构，基础语法以及如何使用。

我写这门语言的初衷就是能够用简洁的代码来作曲，更重要的是这门语言完全融入了乐理逻辑，因此你可以在乐理上面做出各种尝试。

我致力于在这个项目中将整个乐理体系彻底地数学模型化，计算机化，构建一整个计算机能够理解的乐理系统，让大家可以在musicpy这个世界里研究任何跟音乐，乐理相关的算法，智能分析，实验性作曲等等。（除此之外，你可以用musicpy来写任何你喜欢的类型的音乐，古典音乐，爵士，摇滚，流行，电音，等等）

关于musicpy的数据结构，请看 ["musicpy的数据结构"](https://github.com/Rainbow-Dreamer/musicpy/wiki/Data-structures-of-musicpy-%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)

关于musicpy的基本语法，请看 ["musicpy的基础语法"](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-1-%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95%EF%BC%88%E4%B8%80%EF%BC%89)

关于如何使用musicpy，请看 ["如何使用musicpy"](https://github.com/Rainbow-Dreamer/musicpy/wiki/How-to-use-musicpy-%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8musicpy)

关于musicpy作曲代码的例子，请看 ["musicpy语言作曲代码示例"](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy%E8%AF%AD%E8%A8%80%E4%BD%9C%E6%9B%B2%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B%EF%BC%88%E7%AC%AC%E4%B8%80%E6%9C%9F%EF%BC%89)

我在2021年6月为musicpy添加了一个新的模块sampler (取样机)，这个模块可以加载音源，比如音频文件和soundfonts音源文件(.sf2, .sf3, .dls)，使用musicpy播放或导出音频文件，使用起来非常简单和方便。
如果你想了解如何使用这个模块，请阅读这里的使用文档 ["musicpy取样机模块"](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy-sampler-module-musicpy%E5%8F%96%E6%A0%B7%E6%9C%BA%E6%A8%A1%E5%9D%97)

如果你想在musicpy在音乐分析算法方面进行更多的探索，你可以从这里开始 ["从一首完整的钢琴曲里提取主旋律以及所有和弦"](https://github.com/Rainbow-Dreamer/musicpy/wiki/%E6%88%91%E5%9C%A8musicpy%E7%9A%84%E5%9F%BA%E7%A1%80%E4%B8%8A%E5%BC%80%E5%8F%91%E7%9A%84%E5%8E%9F%E5%88%9B%E7%9A%84%E4%BB%8E%E4%B8%80%E9%A6%96%E5%AE%8C%E6%95%B4%E7%9A%84%E9%92%A2%E7%90%B4%E6%9B%B2%E9%87%8C%E6%8F%90%E5%8F%96%E4%B8%BB%E6%97%8B%E5%BE%8B%E4%BB%A5%E5%8F%8A%E6%89%80%E6%9C%89%E5%92%8C%E5%BC%A6%E7%9A%84%E7%AE%97%E6%B3%95)

我之后会加入更多的pages解释musicpy的细节。

## 目录
* [musicpy的数据结构](https://github.com/Rainbow-Dreamer/musicpy/wiki/Data-structures-of-musicpy-%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)
* [musicpy的基础语法](https://github.com/Rainbow-Dreamer/musicpy/wiki/Basic-syntax-of-musicpy-Part-1-%E5%9F%BA%E6%9C%AC%E8%AF%AD%E6%B3%95%EF%BC%88%E4%B8%80%EF%BC%89)
* [如何使用(musicpy的具体应用)](https://github.com/Rainbow-Dreamer/musicpy/wiki/How-to-use-musicpy-%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8musicpy)
* [musicpy语言作曲代码示例](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy%E8%AF%AD%E8%A8%80%E4%BD%9C%E6%9B%B2%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B%EF%BC%88%E7%AC%AC%E4%B8%80%E6%9C%9F%EF%BC%89)
- 我在musicpy的基础上开发的乐理分析算法
  - [我在musicpy的基础上开发的原创的从一首完整的钢琴曲里提取主旋律以及所有和弦的算法](https://github.com/Rainbow-Dreamer/musicpy/wiki/%E6%88%91%E5%9C%A8musicpy%E7%9A%84%E5%9F%BA%E7%A1%80%E4%B8%8A%E5%BC%80%E5%8F%91%E7%9A%84%E5%8E%9F%E5%88%9B%E7%9A%84%E4%BB%8E%E4%B8%80%E9%A6%96%E5%AE%8C%E6%95%B4%E7%9A%84%E9%92%A2%E7%90%B4%E6%9B%B2%E9%87%8C%E6%8F%90%E5%8F%96%E4%B8%BB%E6%97%8B%E5%BE%8B%E4%BB%A5%E5%8F%8A%E6%89%80%E6%9C%89%E5%92%8C%E5%BC%A6%E7%9A%84%E7%AE%97%E6%B3%95)
  - [我在musicpy的基础上开发的原创的按照乐理逻辑判断任意一组音组成的和弦类型的算法](https://github.com/Rainbow-Dreamer/musicpy/wiki/%E6%88%91%E5%9C%A8musicpy%E7%9A%84%E5%9F%BA%E7%A1%80%E4%B8%8A%E5%BC%80%E5%8F%91%E7%9A%84%E5%8E%9F%E5%88%9B%E7%9A%84%E6%8C%89%E7%85%A7%E4%B9%90%E7%90%86%E9%80%BB%E8%BE%91%E5%88%A4%E6%96%AD%E4%BB%BB%E6%84%8F%E4%B8%80%E7%BB%84%E9%9F%B3%E7%BB%84%E6%88%90%E7%9A%84%E5%92%8C%E5%BC%A6%E7%B1%BB%E5%9E%8B%E7%9A%84%E7%AE%97%E6%B3%95)
* [musicpy取样机模块](https://github.com/Rainbow-Dreamer/musicpy/wiki/musicpy-sampler-module-musicpy%E5%8F%96%E6%A0%B7%E6%9C%BA%E6%A8%A1%E5%9D%97)
