![](https://cdn.mobygames.com/covers/1151301-albion-windows-front-cover.jpg)
Game information:
* https://www.mobygames.com/game/464/albion/
- https://www.youtube.com/watch?v=LmSVRPyQyW0

# Setup
## GOG
* [GOG.com](https://www.gog.com/en/game/albion)
* Demo
* Install script
* Config script
* Download and install demo

## Requirements

Install via Heroic

# Run
```bash
#!/bin/bash

GAME_PATH=$(dirname "$0")

cd $GAME_PATH

GAME_PATH=$(dirname "$0")/$1
COMMAND='-userconf -conf legaci.conf -conf -exit'

if which flatpak ; then
    if flatpak list | grep io.github.dosbox-staging ; then
        flatpak run io.github.dosbox-staging $GAME_PATH $COMMAND
    elif flatpak list | grep com.dosbox_x.DOSBox-X ; then
        flatpak run com.dosbox_x.DOSBox-X $GAME_PATH $COMMAND
    elif flatpak list | grep com.dosbox.DOSBox; then
        flatpak run com.dosbox.DOSBox $GAME_PATH $COMMAND    
    fi
else
    echo 'Unable to start Dosbox, please install dosbox staging from https://flathub.org/apps/details/io.github.dosbox-staging'
fi

cd -
```

| Environment         |      | Comments |
|---------------------|-----------|------------|
| Steamdeck Gamemode  |      |        |
| Steamdeck Desktopmode  |      |         |
| Linux                 |  |        |

## Gamemode
## Desktop mode

## Config
### Dosbox
```
[sdl]
fullscreen = true
output = openglnb

[cpu]
cycles = 70000

[midi]
mpu401 = intelligent
mididevice = fluidsynth

[fluidsynth]
soundfont = ~/.config/dosbox/soundfonts/FluidR3_GM.sf2

[autoexec]
imgmount d game.gog -t iso -fs iso
ALBION.EXE
```

### Controller
* Template
* Example
* Controls from manual



