# Core Graphics

## `& dhr`

Initializes double high resolution graphics.

* set soft switches for DHR
* clear the screen
* reset mode and color
* reset cursor

The 80 column mode has to be activated first, e.g., with `PR#3`.

## `& vers`

Pushes the DHRLIB version number onto the auxiliary stack.  Three successive `& pul > x` commands will retrieve the major, minor, and patch numbers in that order.

## `& mode=aexpr`

Set the control and status bits directly.  The bits are stored in zero page at location 249.  The bits are as follows.

* bits 0,1,2 contain the last drawing op-code that was issued
* bits 3,4 are not used
* bit 5 is the scanning bit, if set drawing commands are not rendered, but may be recorded.
* bit 6 is the recording bit, if set drawing commands are recorded.
* bit 7 is the exlusive or (XOR) bit, if set then drawing will flip screen bits, rather than coloring the screen.

The drawing mode does not affect text or tiles.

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

## `& move to x,y`

Position the cursor without plotting.

* x (aexpr) - horizontal coordinate (0-559)
* y (aexpr) - vertical coordinate (0-191)

## `& hplot [to] x,y [{to xn,yn}]`

This works exactly the same way as the Applesoft `HPLOT`, including its oddities.  If you need a reminder, check out [screen bits](Details#screen-bits-vs-color-nibbles), or [A2 graphics](Details#a2-graphics) for a deeper dive.

## `& stroke #n at x,y`

Brush stroke at the given point.  See also [Drawing Elements](DrawingElements).

* n (aexpr) - brush number from 0-7
* x (aexpr) - horizontal coordinate of upper left corner of brush (0-559)
* y (aexpr) - vertical coordinate of upper left corner of brush (0-191)

Behavior near right or bottom margin of the screen is controlled by conditional assembly (default is wrap).

## `& trap at x0,x1,y0 to x2,x3,y1`

Fill trapezoid defined by upper and lower segments with the current dither pattern, or invert if XOR bit is set.  Degeneracy is allowed, i.e., the trapezoid can yield a triangle, line, or point, depending on how many vertices overlap. See [Drawing Elements](DrawingElements).

# Text and Tiles

The coordinates used for text and tiles follow the Applesoft convention of numbering columns from 1-40 and rows from 1-24.  These rows and columns define the basic 14x8 pixel *cell*.  In particular, when referring to a cell we always mean a 14x8 cell, even if the glyph is, say, 28x16.  As a corollary, fractional positioning and scrolling are possible.

## `& aux`

This stashes a font in auxiliary memory.  To do this carry out the following steps.

* Load the font file at some address in main memory, `A0`
* Set the (232) pointer to `A0`
* Issue `& aux` - this copies the font data to auxiliary memory
* Issue `POKE 233,0` - this causes redirected output to use the stashed font

The following should be noted:

* This will not corrupt the RAM disk, but accessing `/RAM` can corrupt the font
    - `/RAM` access tends to overwrite pages 12 and 13 (blanks out lower case)
* This feature only works for 14x8 glyphs
* The first 96 glyphs are stored in pages 8 through 13 of auxiliary memory
* Any additional glyphs are stored in bank-switched memory, page 208, bank 2

## `& bank`

This stashes a tile set in pages 212 - 223 of bank 2.  To do this carry out the following steps.

* Load the tiles at some address in normal memory, `A0`
* Set the (232) pointer to `A0`
* Issue `& bank` - this unconditionally swaps 12 pages starting at `A0+2` with pages 212 - 223 of bank 2
* Issue `POKE 233,0` - this causes `& tile` and `& map` to use the stashed tiles

The following should be noted:

* This uses a ProDOS reserved area
* The displaced memory from bank 2 is available at `A0+2` after the swap
* This feature only works for 28x16 tiles

## `& pr#`

Redirect output so that `PRINT` works on the DHGR screen. Font must be loaded at (232), or stashed using `& aux`.
Inverse text can be handled using `INVERSE` and `NORMAL` as usual.

There is no argument.  ProDOS hooks are active, so `print chr$(4);"pr#3"` restores.

## `& clear [x0,y0] [to x1,y1]`

Clear a range of 14x8 pixel tiles, especially text.  If `x0,y0` are omitted, the starting point is the current cursor position.  If `x1,y1` are omitted, the ending point is the right margin.

* x0 (aexpr) - window corner, upper left, horizontal (1-40)
* y0 (aexpr) - window corner, upper left, vertical (1-24)
* x1 (aexpr) - window corner, lower right, horizontal (1-40)
* y1 (aexpr) - window corner, lower right, vertical (1-24)

## `& scroll at x0,y0 to x1,y1 step dx,dy`

Scroll a range of 14x8 pixel tiles, especially text.  The boundary cells are unchanged.

* x0 (aexpr) - window corner, upper left, horizontal (1-40)
* y0 (aexpr) - window corner, upper left, vertical (1-24)
* x1 (aexpr) - window corner, lower right, horizontal (1-40)
* y1 (aexpr) - window corner, lower right, vertical (1-24)
* dx (aexpr) - horizontal offset of source in units of cells
* dy (aexpr) - vertical offset of source in units of cells

N.b. the offsets are to the source data.

## `& tile #n at x,y`

Render tile at column,row. Tiles must be loaded at (232), or stashed using `& bank`. Tiles respond to `NORMAL` and `INVERSE`.

* n (aexpr) - tile number
* x (aexpr) - column number (1-40), columns are 14 pixels
* y (aexpr) - row number (1-24), rows are 8 pixels

## `& map { (addr) | at x1,y1 to x2,y2 [at x,y] | at x,y }`

The first form sets the address of the level header, which is copied to $0000, the address can also be poked in for the same effect.

The second copies a submap bounded by `x1,y1,x2,y2` to the input buffer, optionally rendering it at screen position `x,y`.

The third renders a submap already in the input buffer at screen position `x,y`.

* addr (aexpr) - address of the map level's header
* x1 (aexpr) - window corner, upper left, horizontal, tile coordinates
* y1 (aexpr) - window corner, upper left, vertical, tile coordinates
* x2 (aexpr) - window corner, lower right, horizontal, tile coordinates
* y2 (aexpr) - window corner, lower right, vertical, tile coordinates
* x (aexpr) - display corner, upper left, horizontal (1-40)
* y (aexpr) - display corner, upper left, vertical (1-24)

*Tile coordinates* are zero-indexed.  The submap does not have to be entirely within the map, e.g., `x1,y1` can be negative.

This deliberately uses the simplest possible encoding, one byte per tile.  It is envisioned that higher level code will handle expansion of compressed data.  An expansion can be inserted if the operations are factored:

```bas
10 &map(addr): &map at 1,1 to 9,7: rem copy submap to input buffer
15 rem user's own ampersand to perform a map expansion can go here
20 &map at 3,3: rem render submap at screen cell 3,3
```

The operation on line 10 will correctly setup the submap header and ghost cells even if the map is compressed, thereby reducing the scope of the tasks that the user's map expander has to do.

For more on compressed maps see [Extensions](Extensions).

## `& av #n`

Specify the avatar tile that will be displayed at the center of the map view.

## `&den (op,expr1,expr2,expr3)`

Denizen operations, the first argument selects the operation:

* init (op=0)
    - `expr1` gives the address of the extended map
    - `expr3` gives the address of the denizen buffer
    - other arguments ignored
* delete (op=255)
    - `expr3` gives the address of the map cell where the denizen is located
    - other arguments ignored
    - ignored if there is no denizen in the map cell
* insert (op=1)
    - `expr1` gives the index of the tile representing the new denizen (byte value)
    - `expr2` gives the auxiliary data (byte value)
    - `expr3` gives the address of the map cell where the denizen is inserted
    - results undefined if denizen count has already reached 64
* find (op=2)
    - `expr3` gives the address of the map cell where the denizen is located
    - other arguments ignored
    - returns the offset into the denizen buffer, or 255 if the search fails
    - return value is pushed onto the auxiliary stack

Note this ampersand is concerned with two different offsets:

1. offset from start of extended map to the denizen's tile
2. offset from start of denizen buffer to the denizen's record

Usually we know the first and are trying to find the second.

# Pictures

## `& draw [n] at x,y`

Draw binary encoded picture.  The seek pointer should first be set using `& seekg`.

* `n` (aexpr) - number of operations to execute, if ommited continue to end of drawing
* `x` (aexpr) - horizontal offset, wrapping works if recorded coordinates were in range 0-1023
* `y` (aexpr) - vertical offset, graceful wrapping only works downward

## `& seekg(addr,ops)`

Set the picture decoder's bitstream pointer.

* `addr` (aexpr) - address of the start of the picture, or zero
* `ops` (aexpr) - number of operations to skip from the start of picture, or if `addr=0`, the current position

The pointer will not go past the end of picture marker.

## `& tellg(addr,bit,ops)`

Read the picture decoder's bistream pointer.

* `addr` (real) - variable to receive the byte address
* `bit` (real) - variable to receive the bits yet to read at `addr` (1-8)
* `ops` (real) - variable to receive the operation count at the current position

## `& seekp(addr,ops)`

Set the picture encoder's bitstream pointer.

* `addr` (aexpr) - address of the start of the picture, or zero
* `ops` (aexpr) - number of operations to skip from the start of picture, or if `addr=0`, the current position

The pointer will not go past the end of picture marker.

## `& tellp(addr,bit,ops)`

Read the picture encoder's bistream pointer.

* `addr` (real) - variable to receive the byte address
* `bit` (real) - variable to receive the bits yet to read at `addr` (1-8)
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

## `& ext = addr`

Hook an external library into the DHRLIB dispatcher.

* `addr` (aexpr) - address of the external library's ampersand table, or 0 to unhook

See [Extensions](Extensions) for details.

## `& mod (x,y)`

remainder of x/y assuming 16 bit integer values.  If x<0, the Euclid remainder is returned, e.g., `x=-1: &mod(x,8): ?x` gives 7.

* `x` (real) - variable with numerator
* `y` (aexpr) - expression with denominator
* result is returned in `x`

One use is wrap-around, e.g., if a DHGR coordinate might be out of bounds execute `&mod(x,560)`.

## `& and (x,n)`

bitwise and assuming 8-bit integer values

* `x` (real) - variable with value from 0-255
* `n` (aexpr) - expression with value from 0-255
* result is returned in `x`

## `& or (x,n)`

bitwise or assuming 8-bit integer values

* `x` (real) - variable with value from 0-255
* `n` (aexpr) - expression with value from 0-255
* result is returned in `x`

## `& bit (x,n)`

test bit

* `x` (real) - variable holding an 8-bit value to test
* `n` (aexpr) - bit to test from 0 to 7
* result is returned in `x`

## `& psh < x`

Push an 8-bit value onto the auxiliary stack.

* `x` (aexpr) - value to push from 0-255

## `& psh16 < x`

Push a 16-bit value onto the auxiliary stack, the most significant byte is pushed first.  This can be a faster and more elegant way to factor an address, e.g.

```bas
10 & psh16 < addr: &pul > lo: &pul > hi
```

## `& pul > real`

Pull an 8-bit value from the auxiliary stack.

* `x` (real) - variable to store the value

## `&zoom(bits,x,y)`

This renders a byte as a linear pixel map using 8-pixel cells.  It is used for the zoom view in the Tiler.

# Game Library

The game version of the library has additional functionality, but less error checking.
It is intended to occupy the 6K between $0800 and $2000.

## `& pul > 0`

Pull a byte from the auxiliary stack and throw away the value.
If the value is not needed, this avoids dirtying a variable unnecessarily, makes the code more clear, and saves some cycles.

## `& get a[,dx,dy]`

Wait for a keypress and save the byte value, and optionally save directional values.

* `a` (real) - variable to store the ASCII code for the keypress
* `dx` (real) - can be 0, 1, or -1, depending on direction key that was pressed (or not)
* `dy` (real) - can be 0, 1, or -1, depending on direction key that was pressed (or not)

The direction keys are hard coded as arrow keys and numbers.
The numbers are treated as if originating on a numeric keypad.
This supports diagonal directions, i.e., pressing `7` would give `dx` = `dy` = -1.

## `& input (a$,m)`

Get a line of input terminated by a carriage return.  This can be used as an "input anything" routine,
but equally importantly it allows for echoing characters to the DHGR screen.

* `a$` (str) - string variable to receive the input
* `m` (aexpr) - mode

The mode refers either to a built-in filter operator, or a length limiter:

* `m = 0` - Use if the input source is not the keyboard.  Firmware will be invoked, and DHGR echo is suppressed.
* `m = 1` - Only accept characters that are consistent with a ProDOS file name, the maximum length is 13 to allow for a two-character prefix or suffix.
* `m > 1` - The maximum length of the string is `m`

It should be emphasized that `m > 0` *always* reads the keyboard with DHGR echo.