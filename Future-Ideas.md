### Equaliser

All the examples I've seen have just had people playing mp3s or midi files, or if there are any that use real time audio it requires the addition of external hardware (eg microphone, sound cards). I want to find a way to convert the audio stream real time into arrays through a python script that interfaces with the GPIO, possibly fluctuating with pwn.

[Link](https://stackoverflow.com/questions/24974032/reading-realtime-audio-data-into-numpy-array?noredirect=1&lq=1)

### Joypad Control

There are multiple methods out there for interfacing controllers with python (see pygame, pynput) but the problem is they require X which retropie/raspbian lite doesn't ship with. A more direct solution may be with evdev

[Link](http://ericgoebelbecker.com/2015/06/raspberry-pi-and-gamepad-programming-part-1-reading-the-device/)