# Thunder Cross for Neo Geo

An unofficial fan port of Konami's 1988 arcade shooter *Thunder Cross* to the
SNK Neo Geo (MVS and AES). Not affiliated with or endorsed by Konami or SNK.

**→ https://saebaryo.github.io/thundercross-neogeo/**

This repository holds the distribution page and nothing else.

## What the page does

Add the 19 ROM files you already have (from MAME's `thunderx` and `thunderxj`
sets — the two program ROMs must be from the Japanese version). The page
converts them in your browser and gives you a single zip containing:

- `ThunderCross.neo` — the whole cartridge in one file, for flash cartridges
  such as NeoSD and for the MiSTer FPGA Neo Geo core
- a folder for the Darksoft multi cartridge, which the MiSTer FPGA Neo Geo core
  can run too
- the cartridge for MAME with its software list, plus a batch file that starts
  the game

Your ROMs are never uploaded — the conversion runs entirely on your own
machine. You can even save the page and open it offline; it works the same.

**No game data is published here.** Neither this repository nor the page
contains any data from the original game. The graphics, sprites and sound in
your cartridge are converted from the ROM files you supply. No Neo Geo BIOS or
other SNK software is included either.

The port has been tested on a real Neo Geo AES with NeoSD, on the MiSTer FPGA
Neo Geo core and with MAME 0.289. The Darksoft folder has been checked on the
MiSTer core but not on a real Darksoft cartridge.

## Third-party code

The page includes a JavaScript port of [ymfm](https://github.com/aaronsgiles/ymfm)
by Aaron Giles, the Yamaha YM2151 FM sound emulator used to convert the
original music and sound effects. ymfm is distributed under the BSD 3-Clause
License, and its full license text is shown on the page.

## Terms

Free of charge, non-commercial, not for sale. If you paid for this, you paid
someone who had no right to charge you.

*Thunder Cross* and everything in it belong to Konami. Neo Geo is a trademark
of SNK.
