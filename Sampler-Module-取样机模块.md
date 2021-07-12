Importing
=======
Firstly, navigate to `musicpy/musicpy` folder (if you use pip to install musicpy, this path could be found in `Lib/site-packages` folder in your python installation folder), open cmd/terminal and run `pip install -r "requirements for sampler.txt"` to install all of the required python modules and packages to run musicpy sampler.


Note1: If you are using macOS, please delete `simpleaudio` folder first and add a new line `simpleaudio` to the file `requirements for sampler.txt` and save the file before you install the required python modules and packages. Then you can just do the same thing in cmd/terminal.

Note2: If you are using Linux, since for Linux there are some extra dependencies needed to build and install simpleaudio, you must run `sudo apt-get install -y python3-dev libasound2-dev` in terminal in Linux firstly, and then do the same thing as in Note1.

Note3: The `simpleaudio` folder contains in `musicpy` folder in the main folder is a modified and recompiled version of simpleaudio module, which is different from the version you can download with `pip install simpleaudio`. It is modified by me where I changed some of the C source codes of it to have better compatibility with musicpy sampler's functionalities, and then I rebuilt the .pyd file with the modified C source codes. Note that this is compiled under a 32 bit python version, so if you want to start using musicpy sampler, you must use a 32 bit python version to be able to import this modified simpleaudio module. If you are using a 64 bit python version and do not want to switch to a 32 bit python version, you can do the same thing as in Note1, but some of the special functionalities of musicpy sampler may not working properly.

Next, please download `ffmpeg.rar` in [Releases](https://github.com/Rainbow-Dreamer/musicpy/releases/latest), extract the ffmpeg folder from the file, and then put the folder to `C:\` if you are on Windows or equivalent root path on macOS/Linux.

Then add the path `C:\ffmpeg\bin` to environment variables of your system (the path will be different if you are on macOS/Linux depends on the path you put the ffmpeg folder).

Finally, restart the computer.

Then you can import the sampler module in IDE or cmd/terminal using this line:
```python
from musicpy.sampler import *
```
There might be some warnings of pydub show up, but it doesn't matter.

Initialize a sampler object
=======
Let's say we want to make a new song, we'll initialize a sampler called 'my first song'.

This song will contain 3 instruments, and 1 channel for each instrument, so there will be 3 channels in total.

```python
new_song = sampler(3, name='my first song')
```
