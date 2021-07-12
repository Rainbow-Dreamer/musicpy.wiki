Importing
=======
Firstly, navigate to `musicpy/musicpy` folder, open cmd/terminal and run `pip install -r "requirements for sampler.txt"` to install all of the required python modules and packages to run musicpy sampler.


Note: If you are on macOS, please delete `simpleaudio` folder first and add a new line `simpleaudio` to the file `requirements for sampler.txt` and save the file before you install the required python modules and packages. Then you can just do the same thing in cmd/terminal.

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
