Just jotting some testing notes down while I test. Page subject to change:

## Raspbery Pi Alsa:

`sudo apt-get install alsa-utils`

### Config Locations:

`/usr/share/alsa/alsa.conf`

`/etc/asound.conf`

Create Dummy Soundcard on Raspberry Pi:

`sudo modprobe snd-dummy`

Create Loopback Device:

`sudo modprobe snd-aloop`

more configs [here](https://unix.stackexchange.com/questions/127567/recording-audio-from-web-based-audio-player-using-alsa-loop-device)

add to module so it persists on reboot:

`sudo nano /etc/modules`

```
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.
# Parameters can be specified after the module name.

snd-bcm2835
snd-dummy
snd-aloop
```

[see also](https://jeffskinnerbox.wordpress.com/2012/11/15/getting-audio-out-working-on-the-raspberry-pi/) 


### UBUNTU Recording Raw Audio Data (PCM):

Tips from [HERE](http://manual.audacityteam.org/man/tutorial_recording_computer_playback_on_linux.html)

note as a prerequisite, you'll need to install lame encoder

`sudo apt-get install lame`

add the following to `/etc/asound.conf`

```
pcm.teewav {
   type copy
   slave.pcm "tee:default,'/tmp/out.raw',wav"
}
pcm.teemp3 {
    type file
    format "raw"
    slave.pcm "default"
    file '|/usr/local/bin/lame -S -r -s %r --bitwidth %b -m j - /tmp/asound-$$.mp3'
}
```
```