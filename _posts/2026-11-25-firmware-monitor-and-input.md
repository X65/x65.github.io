---
title: Copy a file, plug in a pad
category: news
author: smokku
---

The X65 monitor can copy, move and remove files. The firmware update also
fixes button mappings for the PlayStation Classic and six-button Manta
controllers.

The commands are `COPY`, `MOVE` and `RM`. Putting a ROM in a directory
used to trip up `INSTALL`, which tried to use the whole path as the
installed name. It now takes the name from the file itself, or you can
pick one with `INSTALL "my game.xex" MYGAME`. Names with spaces go in
double quotes. If you're looking for a Wi-Fi network, `HELP SET SSID`
now shows what's nearby.

There's a French keyboard layout and the Swedish symbols are fixed. A
program can switch layouts through the RIA API, and your configured layout
comes back when it exits. Bluetooth devices need pairing again once after
this update.

The PlayStation Classic controller was being decoded as a DualShock 4.
The firmware now uses the PlayStation Classic mapping from
SDL_GameControllerDB and supplies a mapping for the six-button Manta.
Those fixes apply in native Emu too.

[Firmware source](https://git.chrome.pl/X65/firmware)
