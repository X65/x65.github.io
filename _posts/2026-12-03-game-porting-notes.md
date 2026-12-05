---
title: Three ways to port a game to X65
category: news
author: smokku
---

The [game-porting skill](https://git.chrome.pl/X65/examples/src/branch/main/skills/x65-game-porting/SKILL.md)
in the X65 examples shows three ways to port a game with AI. The games
come from two machines that inspired X65, the Atari XL/XE and the
Commodore 64. What each port wanted to keep shaped how it was built.

The goal for *The Great Giana Sisters* was to make the best version of
the game ever. That started with the C64 disk. The game was unpacked in
VICE and reassembled byte for byte before the X65 drivers went in.
The port took its upgraded graphics from the Amiga Special Edition
and expanded the movement code so Giana feels as agile as *Super Mario*.

*Lasermania* already had Atari assembly source. The trick was to run it
on X65 with its memory layout intact. The game still expects to find its
levels at their Atari addresses, so the port leaves them there and fits
the X65 runtime into the gaps. CGIA reads the original character
maps and animated fonts directly. The port kept the original Atari music
and used the updated graphics from MatoSimi's 2020 version. I've also
replaced the font in the title upscroller with a high-res version X65 can handle.

*BOOM!65* took the well tuned assembly and rules of *Dynakillers Unchained* and built a new
twelve-player game around them. Its native 65816 engine recreates the
movement and timing from the Atari source and traces of the game in
motion. When a player straddles two tiles, the Atari game checks the
diagonal too. That quirk survived. You can pick up an item there even when
the move itself is blocked.  
I bought pixel art packs from online asset stores and worked them into
the BOOM!65 engine to replace all the original Atari graphics. The Atari
music and sampled sound effects survived. They're awesome!
