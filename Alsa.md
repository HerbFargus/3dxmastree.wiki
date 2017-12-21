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