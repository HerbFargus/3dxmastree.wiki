Just jotting some testing notes down while I test. Page subject to change:

## Dependencies:

`sudo apt-get install alsa-utils mpg123 lame`

#### Create Loopback Device:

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
snd-aloop
```
### List Audio Devices:

`cat /proc/asound/cards`

```
 0 [ALSA           ]: bcm2835 - bcm2835 ALSA
                      bcm2835 ALSA
 1 [Loopback       ]: Loopback - Loopback
                      Loopback 1
```

### List HW

`arecord -l`

```
**** List of CAPTURE Hardware Devices ****
card 1: Loopback [Loopback], device 0: Loopback PCM [Loopback PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 1: Loopback [Loopback], device 1: Loopback PCM [Loopback PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
```

[see also](https://github.com/nvbn/soundlights#capturing-audio)

 

Add config based on this example [HERE](https://github.com/karlstav/cava/issues/102#issuecomment-220828653)

Modify `/boot/config.txt`

add `dtoverlay=i2s-mmap` and reboot

```
# /etc/asound.conf or .asoundrc
pcm.multi {
    type route
    slave.pcm {
        type multi
        slaves {
            a { channels 2 pcm "output" }  # the real device
            b { channels 2 pcm "loopin" }  # the loopback driver
        }
        bindings {
            0 { slave a channel 0 }
            1 { slave a channel 1 }
            2 { slave b channel 0 }
            3 { slave b channel 1 }
        }
    }
    ttable [
        [ 1 0 1 0 ]   # left  -> a.left,  b.left
        [ 0 1 0 1 ]   # right -> a.right, b.right
    ]
}

pcm.!default {
    type plug
    slave.pcm "multi"
} 

pcm.output {
    type hw
    card 2
}

pcm.loopin {
    type plug
    slave.pcm "hw:Loopback,0,0"
}

pcm.loopout {
    type plug
    slave.pcm "hw:Loopback,1,0"
}
```


### Config Locations:

`/usr/share/alsa/alsa.conf`

`/etc/asound.conf`

Create Dummy Soundcard on Raspberry Pi:

`sudo modprobe snd-dummy`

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


[see also](https://jeffskinnerbox.wordpress.com/2012/11/15/getting-audio-out-working-on-the-raspberry-pi/) 
```