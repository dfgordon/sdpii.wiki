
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
* bit 7 is the exlusive or bit, if set then drawing will flip screen bits, rather than coloring the screen.

## `& hcolor = aexpr[,aexpr,aexpr,aexpr]`

Sets a dither pattern, either a simple color (one argument), or a 16 bit pattern (4 arguments).
Each `aexpr` must resolve to a value from 0-15 or an error is thrown.
The dither pattern, if 4 arguments are given, is a 2x2 matrix of colors, in order upper-left, upper,right,lower-left,lower,right.
As an example, `&hcolor = 1,2,2,1` leads to a checkerboard of blue and green, assuming an "ideal" display.

## `& hplot [to] aexpr,aexpr [{to aexpr,aexpr}]`

This works exactly the same way as the Applesoft `HPLOT`.

## `& stroke #aexpr at aexpr,aexpr`

Brush stroke with the given brush at the given point.  The brushes are built-in, and number from 0-7.  Brush 0 is a single pixel.

## `& tile #aexpr at aexpr,aexpr`

render tile at column,row; tiles must be loaded at (232)

## `& print sexpr at aexpr,aexpr`

print string to DHR screen at column,row; font must be loaded at (232)

## `& trap at x0,x1,y0 to x2,x3,y1`

fill trapezoid defined by upper and lower segments (coords can be aexpr)

# Pictures

## `& draw [aexpr] at aexpr,aexpr`

Draw binary encoded picture.  The seek pointer should first be set using `&seekg`.  The first argument is the number of drawing operations to execute.  If omitted they are all executed.  The next two arguments are an offset to apply to the picture.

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

## `& bit (aexpr,real)`

test bit aexpr, real variable is tested and receives result

## `& psh < aexpr`

push value of expression onto istack

## `& pul > real`

pull byte from istack and store in real variable


