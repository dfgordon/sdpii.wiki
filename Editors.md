# Editor Programs

The editor programs, `PAINT`, `REPAINT`, `MAP` and `TILE`, are designed to offer the user sufficient prompting.  Here are some notes to help where things may not be so obvious.

## General

* When a prompt shows the open or closed apple preceding a key, it usually means the apple key modifies the action in some way.  So if you see both apple modifiers preceding some other key, it probably means this keystroke performs three different, but related, actions.
* The tab key is often used to cycle through prompts at the bottom of the screen.
* The dither pattern selector uses tab to cycle through the four color nibbles involved, arrows to select the color of that nibble, and space to commit the pattern

## Painter

* This actually uses a "draw model", but the purpose is to achieve the look of a painting
* Drawing lines is subject to the well known pathologies of the Apple II screen, see [here](Details.md#screen-bits-vs-color-nibbles)
* Trapezoids are more efficient than triangles: a triangle is composed to two degenerate trapezoids
* After you stroke a trapezoid, the handles are advanced so you can quickly extend it downward
* After you stroke a triangle, select the handle *opposite* the side where you wish to attach the next triangle, and move it into position

## Mapper

* You can use the numeric keypad to move, including diagonally
* When tiles are loaded, they initially occupy the map workspace, before being stashed in bank 2.  This is why the program will sometimes demand that it be restarted before re-loading tiles.
* There will be an "avatar" tile always displayed at the center of the map view.  You can control which tile is used for this in settings.
* If you are using some version of ProDOS that uses the area in bank 2 above $D400, there could be a problem.  The Mapper saves this memory to disk before using it, and restores it upon exit, which hopefully mitigates any possible problems.

## Tiler

* There is a slow Applesoft loop involved with rendering the zoom view.  For a font glyph the wait is not bad, for a map tile it is a little more annoying.
* The viewer allows you to swap positions
* At present deleting a tile is not possible

## Repainter

This exists because the 6K of space available (by default) to a graphical Applesoft program is not enough to do everything we may want to do with pictures.

As of this writing, the Repainter is a work in progress.
