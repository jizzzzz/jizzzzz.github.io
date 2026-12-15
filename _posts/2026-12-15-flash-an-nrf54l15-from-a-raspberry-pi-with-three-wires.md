---
layout: post
title: "Flash an nRF54L15 from a Raspberry Pi with three wires"
description: "No J-Link, no DK: OpenOCD bit-bangs SWD on the Pi's GPIO header. What it takes, the four things that bit me, and a small desktop app around it."
date: 2026-12-15
---

The bench Pi was already there, next to the board. The J-Link was not. So the question was simple: can the
Raspberry Pi program an nRF54L15 by itself, through its GPIO header, with nothing in between?

It can. OpenOCD has a `linuxgpiod` adapter that bit-bangs SWD on two GPIO lines, and a recent OpenOCD knows the
nRF54L's RRAM. Getting from "it can" to "it flashes, verifies and resets every time" took a few fixes, which I've
wrapped in a small tool, [SWD Flasher](https://github.com/jizzzzz/swd-flasher): a command line script and a
desktop app, MIT-licensed.

![SWD Flasher window](https://raw.githubusercontent.com/jizzzzz/swd-flasher/main/docs/gui.png)

## The wiring

Three wires, plus an optional fourth:

| Pi pin | GPIO | Target |
| --- | --- | --- |
| 6 | GND | GND (connect first) |
| 23 | GPIO11 | SWCLK |
| 19 | GPIO10 | SWDIO |
| 22 | GPIO25 | nRESET (optional) |

The target keeps its own power supply. The Pi only shares ground and drives the two SWD lines at 3.3 V. Keep the
wires short (under 10 cm): bit-banged SWD has no line drivers and is sensitive to long leads. GPIO10 and GPIO11 are also SPI0, so SPI
has to be off, or you pick other pins.

## What OpenOCD needs

Two things were missing from the stock packages.

**A flash driver.** Debian's OpenOCD 0.12.0 stops with `flash driver 'nrf54' not found`. A build of current OpenOCD
master has both the `linuxgpiod` adapter and the nRF54 RRAM driver (`./configure --enable-linuxgpiod`; the
[README](https://github.com/jizzzzz/swd-flasher#why-a-locally-built-openocd) has the full steps).

**A flash bank.** Even then, the upstream `target/nordic/nrf54l.cfg` doesn't declare the RRAM bank yet (OpenOCD
Gerrit change 8819), so `program` has nothing to write to. The tool adds it on the command line:

```
openocd -f gpio-swd.cfg -f target/nordic/nrf54l.cfg \
  -c "flash bank nrf54l.nvm nrf54 0x00000000 0 0 0 nrf54l.cpu" \
  -c "init" -c "program {app.hex} verify reset exit"
```

where `gpio-swd.cfg` is four lines:

```
adapter driver linuxgpiod
adapter gpio swclk 11 -chip 15
adapter gpio swdio 10 -chip 15
transport select swd
```

With that, an 87 KB image programs, verifies and resets in about a second, and the core answers with
`DPIDR 0x6ba02477`.

## Four things that bit me

**1. The GPIO chip number moves.** Most examples use `-chip 0`. On this Pi 5 it was 0, and on kernel 6.12 the
header's GPIO controller is `gpiochip15`. OpenOCD then drives pins on the wrong chip and the target
"doesn't answer". The tool now looks the chip up by its label (`pinctrl-rp1` on a Pi 5, `pinctrl-bcm2711` /
`pinctrl-bcm2835` on older Pis) through `gpiodetect` instead of assuming a number.

**2. Pins left as outputs.** If OpenOCD is killed or times out halfway, SWCLK and SWDIO can be left configured
as outputs, still connected to the target. Every run now ends, success or not, by turning the SWD lines (and the reset line) back into inputs with
pulls disabled. That runs after errors, timeouts, Ctrl+C and SIGTERM, always after OpenOCD itself has stopped. Only
`kill -9` and power loss skip it.

**3. A sleeping chip has no debug port.** The firmware I was flashing spends most of its time in System OFF, and
then SWD simply doesn't answer until something wakes it (a button press, motion, power-up). The fix is dull: retry
the flash back to back until one attempt lands in a moment the chip is awake, and stop at the first verified flash.
The important rule is to stop retrying as soon as the target *answers* but the flash still fails: that's a real
error, not sleep.

**4. A locked chip needs the other access port.** With APPROTECT on, the normal debug port refuses. The nRF54L's
CTRL-AP (access port 2, IDR `0x32880000`) can still erase everything: write ERASEALL, wait for the status to go
busy and then ready, reset. The tool does that as an explicit, confirmed "erase all", because it wipes the
application, settings and keys along with the lock.

## The desktop app

The command line tool was enough for me. It wasn't enough for handing a board to someone else, so there is now a
small Qt window around it (PyQt5, which Raspberry Pi OS already has, or PySide6). It doesn't talk to OpenOCD
itself: every button runs the command line tool, so the same checks, logs and pin cleanup apply. Stop sends SIGTERM,
which the tool turns into "stop OpenOCD, then release the pins".

It shows the steps as they happen (connecting, programming, verifying, resetting), keeps a live log, remembers
the settings, and has the retry-until-awake mode as a checkbox. When something fails it gives one plain hint:
check the wiring and power, the chip may be asleep, this OpenOCD has no nRF54 driver, and so on.

## Limits

- Bit-banged SWD runs at whatever speed the GPIO driver manages; `adapter speed` is ignored. An 87 KB image
  takes about a second; large images take proportionally longer.
- No SWO trace this way. Use RTT through a real probe if you need it.
- Erase/recover knows only the nRF54L sequence so far. Flash and verify go through OpenOCD's own target configs.
- The command line tool has been used on a Pi 5 with an nRF54L15. The desktop app passes its tests against a
  stand-in for the tool, but I haven't run it against a real board yet.

If you try it on another Pi or another chip, a report in
[issue #1](https://github.com/jizzzzz/swd-flasher/issues/1) helps, whether it worked or not.
