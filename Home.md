# Super Dungeon Plot II

This is an Apple II double high resolution graphics package.  The distribution floppy includes

* `DHRLIB` - DHGR library with Applesoft ampersand interface
* `MAPLIB` - version of DHRLIB with only what is needed for maps
* `TILE` - program to build tile sets, e.g., for fonts or scrolling maps
* `MAP` - program to build uncompressed maps
* `PAINT` - program to create and encode artwork
* `REPAINT` - program to modify artwork
* `CLEAN` - program to optimize artwork

The game version of DHRLIB, and the associated header file, are intended for cross-development environments, and are kept alongside the disk image, rather than inside it.

## Quick Start

To try the ampersand library in immediate mode, just boot the floppy, which can be found on the release page. You should get the FP prompt.  Try this:
```bas
&dhr
&hcolor = 11
&trap at 10,50,10 to 20,30,50
&hcolor = 1,1,2,2
&stroke #7 at 500,100
```

To add text you have to write a small program, type `new` and then:

```bas
10 & pr#: htab 1: vtab 1: print "Hello World!"
20 print chr$(4);"pr#3"
```

Then type `run`. If the text looks bad, you may want to read [this](Details#video-models).

## Hard Drive Installation

If you want to install SDP II on a ProDOS hard drive:

* Boot the floppy
* Type `-HD.INSTALL` when you see the FP prompt.
* Follow the prompts to select the install location.

This should also work on other kinds of ProDOS volumes (e.g. MicroDrive).

## Running Components

There is no main menu, you just run things from the FP prompt.

* `-CONFIG` sets up default paths and tiles
* `-PAINT`, `-REPAINT`, and `-CLEAN` work with pictures
* `-TILE` creates tile sets (or fonts)
* `-MAP` creates maps (create a tile set first)

## Compatibility

* Apple II - no
* Apple II+ - no
* Apple //e - must be later model with 65c02, or else enhancement kit is needed
* Apple IIc - should work, but not tested on real hardware
* Apple IIc+ - should work at 4 MHz, but not tested on real hardware
* Apple IIgs - works at 2.8 MHz. No awareness of other IIgs-specific capabilities.
