# Super Dungeon Plot II

This is an Apple II double high resolution (DHR) graphics package.  Components include

* `DHRLIB` - DHR library with Applesoft ampersand interface
* `tile.bas` - program to build tile sets, e.g., for fonts or scrolling maps
* `paint.bas` - program to create and encode artwork
* `repaint.bas` - program to modify artwork
* `font1.json` - file image for a DHR font

## Build

Building requires PowerShell 7.4, Merlin32, and a2kit.  It should work on any major operating system.  From PowerShell get to the project directory and run `build.ps1`.  You should now have a bootable WOZ in the `build` directory containing everything needed.  Some behaviors can be controlled by conditional assembly, e.g. [bounds checking](Optimizing).

It is assumed Merlin and a2kit are in the path. You may want to set this up in, e.g., `$PROFILE.CurrentUserAllHosts`.

## Quick Start

To try the ampersand library in immediate mode, just boot the floppy. You should get the FP prompt with the ampersands and a font preloaded in auxiliary memory.  Try this:
```bas
&dhr
&hcolor = 11
&trap at 10,50,10 to 20,30,50
&hcolor = 1,1,2,2
&stroke #7 at 500,100
&print "Hello World!" at 1,1
```
In order for the stashed font to work, the (232) pointer has to be in zero-page (lo-byte is ignored).  If (232) is in any other page, then (232) is the actual address of the font.  N.b. the same pointer is used to locate tiles, so if tiles and fonts are used together, one has to devise a strategy to update the pointer.