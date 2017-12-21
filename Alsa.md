This is a place for me to put my notes on Alsa:

Notes from [here](https://www.alsa-project.org/main/index.php/Asoundrc)

### Configurations

`/usr/share/alsa/alsa.conf` calls the following paths if they exist:

`/etc/asound.conf`

`~/.asoundrc`


#### List Sound Cards:

```
 cat /proc/asound/modules
```

#### List PCMs (Pulse Code Modulation Plugins)

```
aplay -L
```

more notes from [here](https://www.raspberrypi.org/forums/viewtopic.php?t=76583#p567400)

`nano ~/.asoundrc`

```
pcm.capture
{
    type hw
    card 1
}

pcm.internal
{
    type hw
    card 0
}

pcm.!default
{
    type asym
    playback.pcm
    {
        type plug
        slave.pcm "internal"
    }
    capture.pcm
    {
        type plug
        slave.pcm "capture"
    }
}
```