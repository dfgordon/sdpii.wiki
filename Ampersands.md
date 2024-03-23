
# Core Graphics

## `& dhr`

Initializes double high resolution graphics.

* set soft switches for DHR
* clear the screen
* reset mode and color
* reset cursor

## `& mode=aexpr`

Set the control and status bits directly.  The bits are stored in zero page at location 249.  The bits are as follows.

* bits 0,1,2 contain the last drawing op-code that was issued
* bits 3,4 are not used
* bit 5 is the scanning bit, if set drawing commands are not rendered, but may be recorded.
* bit 6 is the recording bit, if set drawing commands are recorded.
* bit 7 is the exlusive or (XOR) bit, if set then drawing will flip screen bits, rather than coloring the screen.

## `& hcolor = c1[,c2,c3,c4]`

Sets a color (one argument), or a 16 bit dither pattern (4 arguments).

* `c1` (aexpr) - color in odd rows and even nibbles, from 0-15.
* `c2` (aexpr) - color in odd rows and odd nibbles, from 0-15.
* `c3` (aexpr) - color in even rows and even nibbles, from 0-15.
* `c4` (aexpr) - color in even rows and odd nibbles, from 0-15.


row | nib0 | nib1 | ...
---|---|---|---
0 | c3 | c4 | ...
1 | c1 | c2 | ...

The above table shows how the colors are arranged by row and screen nibble.  If only `c1` is given, all cells have the value `c1`.
As an example, `&hcolor = 1,2,2,1` leads to a checkerboard of blue and green, assuming an "ideal" display.

## `& hplot [to] x,y [{to xn,yn}]`

This works exactly the same way as the Applesoft `HPLOT`.

## `& stroke #n at x,y`

Brush stroke at the given point.  See also [Drawing Elements](DrawingElements).

* n (aexpr) - brush number from 0-7
* x (aexpr) - horizontal coordinate of upper left corner of brush (0-559)
* y (aexpr) - vertical coordinate of upper left corner of brush (0-191)

Behavior near right or bottom margin of the screen is controlled by conditional assembly (default is wrap).

## `& tile #n at x,y`

Render tile at column,row. Tiles must be loaded at (232). If XOR bit is set tile is inverted.

* n (aexpr) - tile number
* x (aexpr) - column number (1-40), columns are 14 pixels
* y (aexpr) - row number (1-24), rows are 8 pixels

## `& print s at x,y`

Print string to DHR screen at column (1-40),row (1-24). Font must be loaded at (232). If XOR bit is set text is inverted.

* s (sexpr) - string to print
* x (aexpr) - column number (1-40), columns are 14 pixels
* y (aexpr) - row number (1-24), rows are 8 pixels

N.b. the string argument has to be a strict string expression, e.g.:

* `& print "there are ";X;" items" at 1,1` does not work
* `& print "there are " + str$(X) + " items" at 1,1` does work

## `& clear x0,y0 [to x1,y1]`

Clear a range of 14x8 pixel tiles, especially useful for clearing text.  If `x1,y1` are omitted, the row is cleared from `x0,y0` to the right margin.

* x0 (aexpr) - horizontal coordinate, upper left (1-40)
* y0 (aexpr) - vertical coordinate, upper left (1-24)
* x1 (aexpr) - horizontal coordinate, lower right (1-40)
* y1 (aexpr) - vertical coordinate, lower right (1-24)

## `& trap at x0,x1,y0 to x2,x3,y1`

Fill trapezoid defined by upper and lower segments with the current dither pattern, or invert if XOR bit is set.  Degeneracy is allowed, i.e., the trapezoid can yield a triangle, line, or point, depending on how many vertices overlap. See [Drawing Elements](DrawingElements).

# Pictures

## `& draw [n] at x,y`

Draw binary encoded picture.  The seek pointer should first be set using `&seekg`.

* `n` (aexpr) - number of operations to execute, if ommited continue to end of drawing
* `x` (aexpr) - horizontal offset, wrapping works if recorded coordinates were in range 0-1023
* `y` (aexpr) - vertical offset, graceful wrapping only works downward

## `&seekg(addr,ops)`

Set the picture decoder's bitstream pointer.

* `addr` (aexpr) - address of the start of the picture, or zero
* `ops` (aexpr) - number of operations to skip from the start of picture, or if `addr=0`, the current position

## `&tellg(addr,bit,ops)`

Read the picture decoder's bistream pointer.

* `addr` (real) - variable to receive the byte address
* `bit` (real) - variable to receive the bits yet to read at `addr`
* `ops` (real) - variable to receive the operation count at the current position

## `&seekp(addr,ops)`

Set the picture encoder's bitstream pointer.

* `addr` (aexpr) - address of the start of the picture, or zero
* `ops` (aexpr) - number of operations to skip from the start of picture, or if `addr=0`, the current position

## `&tellp(addr,bit,ops)`

Read the picture encoder's bistream pointer.

* `addr` (real) - variable to receive the byte address
* `bit` (real) - variable to receive the bits yet to read at `addr`
* `ops` (real) - variable to receive the operation count at the current position

When saving a picture, remember this gives the position *before* the end of picture marker.  Therefore add 3 bits to the total bit count.

## `& rec`

Start recording a picture, shortcut for setting bit 6 of `mode`.

## `& scan`

Do not render any of the recordable drawing commands, shortcut for setting bit 5 of `mode`.

## `& stop`

Stop recording and start rendering, shortcut for un-setting bits 5 and 6 of `mode`.

## `& end`

Write the end of picture marker to the encoder's bitstream, without advancing the seek pointer.  This also flushes the output stream, which can be important to assure the last few bits are actually written.

# Utility

## `& bit (n,x)`

test bit

* `n` (aexpr) - bit to test from 0 to 7
* `x` (real) - variable holding a byte value to test, which also receives the result

## `& psh < x`

push a value onto the internal cyclic stack

* `x` (aexpr) - value to push from 0-255

## `& pul > real`

pull byte from internal cyclic stack

* `x` (real) - variable to store the value


