# Super Dungeon Plot II

This is an Apple II double high resolution (DHR) graphics package.  Components include

* `dhrlib.S` - assembly language subroutines with Applesoft ampersand interface
* `tile.bas` - program to build tile sets, e.g., for fonts or scrolling maps
* `paint.bas` - program to create and encode artwork
* `repaint.bas` - program to modify artwork
* `font1.json` - file image for a DHR font

## Build

Building requires PowerShell 7.4, Merlin32, and a2kit.  From PowerShell get to the project directory and run `build.ps1`.  You should now have a bootable WOZ in the `build` directory containing everything needed.  By default every level of [bounds checking](Optimizing) is enabled.

## Quick Start

To try the ampersand library in immediate mode, just boot the floppy. You should get the FP prompt with the ampersands and a font preloaded.  Try this:
```bas
&dhr
&hcolor = 11
&trap at 10,50,10 to 20,30,50
&hcolor = 1,1,2,2
&stroke #7 at 500,100
&print "Hello World!" at 1,1
```
The (232) pointer is shared by `&PRINT`, `&TILE`, and `&DRAW`, so be sure to reset it as needed.
