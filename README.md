# Buck Off

![Buck Off](images/banner.png)

Stay on Bucky the Bull as long as you can. A button pops up next to the bull: press
it fast and he bucks the way you pushed. Too slow, or the wrong button, and you slip.
Three slips and you're bucked off.

By **Jay Chugstein** (jaychugstein) · MIT License · Arduboy FX / FX-C (uses the FX flash chip).

## Get it

- **In your browser:** [play it now](https://jaychugstein.github.io/Buck-Off/) (works on phones too)
- **On your Arduboy, the easy way:** [open this page and click once](https://jaychugstein.github.io/Arduboy-Collection/). It puts all 15 of my games on an FX or FX-C, this one included, and replaces what's on there now
- **Just this game, on an Arduboy FX-C** (USB-C socket): [download BuckOff-FX-C.arduboy](https://github.com/jaychugstein/Buck-Off/raw/main/release/BuckOff-FX-C.arduboy)
- **Just this game, on an Arduboy FX** (micro USB socket): get BuckOff.arduboy from [Releases](https://github.com/jaychugstein/Buck-Off/releases/latest)
- To put a download on, open the [Arduboy Web Flasher](https://bateske.github.io/ArduboyWebFlasher/) in Chrome or Edge and pick the file
- **On your POOM:** [install it from this page](https://jaychugstein.github.io/POOM-Apps/#arduboy)
- **All 15 of my games together:** [The Jay Chugstein Collection](https://github.com/jaychugstein/Arduboy-Collection)

![](images/screenshot1.png) ![](images/screenshot2.png)
![](images/screenshot3.png) ![](images/screenshot4.png)

## Controls

| Button | What it does |
|---|---|
| Up / Down / Left / Right, A, B | Press the one shown on screen, fast |
| Up / Down | Sound on or off (sound screen) |
| A or B | Next screen · finish or turn the cowboy's speech bubble |
| Right | Ride again (score screen) |
| Left | Back to the title (score screen) |

Buttons follow the Arduboy layout: A is the inner (lower left) button and B is the outer (upper right) one,
and the controls screen shows them that way.

## How a ride works

- A prompt pops up in the open space around the bull: an arrow, or a round A or B.
- Press it before it runs out and the bull bucks. Each button has its own move:
  rear up, kick, lunge, drop, leap and spin (on the spin, the cowboy waves his hat).
- Too slow or the wrong button is a strike (top left). Three strikes and you're
  thrown up in the air and kicked clean off the screen.
- Eight hits in a row wipes a strike.
- It gets faster the longer you ride: 1.3 seconds to react at the start, about
  0.75 s at 20 seconds, 0.45 s at 40 seconds, never less than 0.3 s.
  Most rides last 25 to 40 seconds.

## Scoring

- Every hit: 10 points, plus up to 90 more for how much of the time you had left.
- Every 7 seconds without a strike: +250.
- Reaction times are measured to the millisecond, from the moment the prompt
  reaches the screen to the moment you press, not frame by frame.
- The score screen shows your time bucking, your average reaction time and your
  high score (saved).

### Ranks

| Rank | Score |
|---|---|
| Ground Beef | 0 |
| Hay Bale | 100 |
| Dust Eater | 250 |
| Buck Boy | 450 |
| Rodeo Clown | 700 |
| Saddle Sore | 1,000 |
| Buckaroo | 1,350 |
| Buckshot | 1,750 |
| Buck Wild | 2,200 |
| Ball Buster | 2,700 |
| Big Bucks | 3,300 |
| Bull Whisperer | 4,000 |
| Rodeo Legend | 4,800 |
| Buck Almighty | 6,000 |

![](images/screenshot5.png) ![](images/screenshot6.png)

## Install

Load `release/BuckOff.arduboy` (FX) or `release/BuckOff-FX-C.arduboy` (FX-C) with any FX-aware uploader (for example the
Arduboy Web Flasher or the Arduboy-Python-Utilities), or the `.hex` together
with `release/BuckOff-fxdata.bin` (these loose files are for the FX).

The game is built with `ARDUBOY_NO_USB` to save space, like most cart games:
to upload something else afterwards, press reset when the uploader asks.

## Building from source

The sketch is in `BuckOff/` and needs the **Arduboy2**, **ArduboyFX** and
**ArduboyTones** libraries. The source sets a few size-saving compiler options
itself (top of `BuckOff.ino`).

* **Arduino IDE:** open `BuckOff/BuckOff.ino`, pick an Arduboy board,
  compile, then upload `BuckOff/fxdata/fxdata.bin` as the FX data.
* **Command line:** `./build.sh` (edit the paths at the top) → `build/BuckOff.hex`.

All the art is drawn by Python scripts in `art/` (needs numpy, scipy and Pillow)
and packed into the FX data:

```
cd art
python3 head.py && python3 title.py && python3 frames.py
python3 controls.py && python3 bucko.py
python3 fxpack.py      # writes BuckOff/fxdata/fxdata.bin, BuckOff/fxdata.h and BuckOff/tables.h
```

The lettering uses the DejaVu fonts (DejaVu Serif Condensed Bold and DejaVu Sans
Condensed Bold, free license). The music is *Oh! Susanna* by Stephen Foster (1848,
public domain).

## Browser version

`docs/` is a small web page that runs the real game file in the
[Ardens](https://github.com/tiberiusbrown/Ardens) emulator (MIT, by Peter Brown).
It's served by GitHub Pages from the `docs` folder.

## Credits

Made by Jay Chugstein (jaychugstein). I didn't make the parts below. These people did, and I'm grateful to every one of them.

| What | Who | Licence |
| --- | --- | --- |
| [Arduboy2](https://github.com/MLXXXp/Arduboy2), including its small letters | Scott Allen, from the [Arduboy library](https://github.com/Arduboy/Arduboy) by Kevin Bates and others | BSD-3-Clause |
| [ArduboyFX](https://github.com/MrBlinky/ArduboyFX) | Mr.Blinky | CC0 |
| [ArduboyTones](https://github.com/MLXXXp/ArduboyTones) | Scott Allen | MIT |
| [Arduino AVR core](https://github.com/arduino/ArduinoCore-avr) | Arduino and its contributors | LGPL-2.1 |
| [Ardens](https://github.com/tiberiusbrown/Ardens), the emulator that runs the browser version | Peter Brown | [MIT](docs/ARDENS_LICENSE.txt) |
| [DejaVu](https://github.com/dejavu-fonts/dejavu-fonts) lettering | The DejaVu team, based on Bitstream Vera | Bitstream Vera licence |

**Music**, in the public domain: Oh! Susanna, by Stephen Foster (1848).

The [Arduboy](https://www.arduboy.com) was created by Kevin Bates. This is a fan-made game. It isn't made, approved or supported by Arduboy.

## License

MIT. See [LICENSE](LICENSE).
